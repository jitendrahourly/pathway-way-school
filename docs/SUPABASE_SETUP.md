# Supabase Setup, Migration and Security Guide

Project: Bright Way School  
Frontend: Angular 22  
Backend / Database: Supabase (PostgreSQL 17)

This document explains how to create a new Supabase project, connect this repository to it,
apply the finalized migrations, configure Angular, create the first administrator safely,
and verify database security.

No remote Supabase project is modified by anything in this repository. All commands below
target the **local** Supabase stack unless explicitly stated otherwise.

---

## 1. Current Supabase implementation (audit summary)

### Application tables

- `public.admin_profiles` - administrator profiles (1:1 with `auth.users`)
- `public.page_contents` - editable public page content (JSONB)
- `public.facilities` - facilities cards and detail data
- `public.gallery_images` - gallery photographs
- `public.announcements` - notices and updates
- `public.site_settings` - site-wide settings (single `site` row)
- `public.contact_messages` - messages submitted from the public Contact form

### Storage buckets

- `gallery` (public)
- `school-assets` (public)

### Authorization model

- A single role: `admin`.
- `is_admin()` returns `true` only for rows in `admin_profiles` with `role = 'admin'`.
- `is_editor()` and `is_editor_or_admin()` are retained for compatibility and currently
  resolve to `is_admin()` / `false` as appropriate.
- Content writes require `is_editor_or_admin()` (effectively admin only).
- `site_settings` writes and all Storage writes require `is_admin()`.
- `admin_profiles` has no client INSERT policy; provisioning is service-role only.

### Finalized migration files (in `supabase/migrations/`)

1. `20261114000000_remote_baseline.sql` - initial schema, indexes, functions, RLS, policies,
   grants, sequences, Storage buckets and Storage policies.
2. `20261114020000_correct_database_grants.sql` - least-privilege grants and default privileges.
3. `20261114030000_publish_announcements_immediately.sql` - announcements visibility depends
   only on `is_published`.
4. `20261117000000_contact_messages.sql` - contact form table, policies and grants.
5. `20261117010000_site_settings_access.sql` - site settings policies, grants and seed row.
6. `20261122000000_seed_home_page_content.sql` - published `home` page content.
7. `20261122010000_seed_facilities.sql` - built-in facilities.
8. `20261122020000_facilities_image_alt.sql` - `image_alt` column.
9. `20261122030000_facilities_caption_highlights.sql` - `caption`, `highlights` columns and
   backfill.
10. `20261122040000_facilities_subpage_url.sql` - `subpage_url` column and backfill.

Obsolete / superseded migrations have been moved to `supabase/migration-archive/`
(`0001_initial_schema.sql`, `0002_security_hardening.sql`, `0003_simplify_roles_to_admin.sql`,
`0004_cleanup_legacy_policies.sql`) and are **not** applied by the CLI. They are kept for
historical reference only. A legacy project that still has the old duplicate policies can
run `supabase/migration-archive/0004_cleanup_legacy_policies.sql` manually in the SQL Editor.

---

## 2. New account readiness (what must change)

- `src/environments/environment.ts` and `src/environments/environment.development.ts` contain
  the Supabase project URL and the **publishable (anon)** key. Replace both values with the
  new project's URL and anon key.
- No service-role key, database password or secret is stored in the frontend. Keep it that way.
- Development and production should use separate Supabase projects and separate keys.
- `supabase/config.toml` `project_id = "bright-way-school"` may be changed to match the new
  project; it only affects the local stack name.
- Storage buckets and policies are created by the baseline migration; no manual bucket
  creation is required, but verify them (see section 7).

---

## 3. Create a new Supabase project

1. Sign in to https://supabase.com and create a new project.
2. Note the project URL (`https://<ref>.supabase.co`) and the anon / publishable key from
   Project Settings -> API.
3. Do not commit the service-role key. Keep it only in a trusted context (SQL Editor / server).

---

## 4. Connect the repository to the new project

PowerShell:

```powershell
Set-Location "C:\Users\User\Desktop\Office Projects\pathway-way-school"

# Optional: link the CLI to the new project (creates/updates supabase/.temp)
npx supabase link --project-ref <NEW_PROJECT_REF>
```

Update Angular environment files (edit both):

```powershell
# src/environments/environment.ts  and  src/environments/environment.development.ts
# supabase.url      = 'https://<NEW_PROJECT_REF>.supabase.co'
# supabase.anonKey  = '<NEW_ANON_OR_PUBLISHABLE_KEY>'
```

---

## 5. Apply the finalized migrations

### 5.1 Local validation (recommended first)

```powershell
Set-Location "C:\Users\User\Desktop\Office Projects\pathway-way-school"

# Start the local stack (first run downloads images)
npx supabase start

# Reset and re-apply all migrations from scratch
npx supabase db reset

# Stop when finished
npx supabase stop --no-backup
```

`npx supabase db reset` runs every file in `supabase/migrations/` in filename order and then
`supabase/seed.sql` (intentionally empty).

### 5.2 Remote (new project) - only with explicit approval

```powershell
Set-Location "C:\Users\User\Desktop\Office Projects\pathway-way-school"

# Push migrations to the linked (NEW) project. Never run against the old project.
npx supabase db push
```

Alternatively, paste each migration file into the Supabase SQL Editor in filename order.

---

## 6. Configure Angular environment variables

Files:

- `src/environments/environment.ts` (production)
- `src/environments/environment.development.ts` (development)

```ts
export const environment = {
  production: true, // or false for development
  supabase: {
    url: 'https://<NEW_PROJECT_REF>.supabase.co',
    anonKey: '<NEW_PUBLISHABLE_OR_ANON_KEY>',
  },
};
```

The Angular client uses only the publishable (anon) key. The service-role key must never be
added here.

---

## 7. Storage configuration

The baseline migration creates and configures both buckets:

- `gallery` (public, 5 MB, jpeg/png/webp/svg)
- `school-assets` (public, 5 MB, jpeg/png/webp/svg)

Verify in the Supabase Dashboard -> Storage. Policies:

- `storage_public_read` - public SELECT on both buckets
- `storage_admin_insert` / `storage_admin_update` / `storage_admin_delete` - admin only

Limitation: `storage.buckets` and `storage.objects` are owned by `supabase_storage_admin`.
The migration role cannot GRANT/REVOKE on them, so Storage access is enforced by the four
RLS policies above. This is expected and safe.

---

## 8. Create the first administrator safely

The first administrator is never created by the frontend or by migrations.

1. Supabase Dashboard -> Authentication -> Users -> Add user (or use the Auth admin API with
   the service-role key in a trusted context). Note the user UUID.
2. SQL Editor (service role):

```sql
SELECT id, email FROM auth.users WHERE email = 'admin@example.com';
```

3. Insert the profile:

```sql
INSERT INTO public.admin_profiles (id, full_name, role)
VALUES ('<AUTH_USER_UUID>', 'School Administrator', 'admin')
ON CONFLICT (id) DO NOTHING;
```

4. Verify:

```sql
SELECT id, full_name, role, created_at
FROM public.admin_profiles
WHERE id = '<AUTH_USER_UUID>';
```

Never expose the service-role key to Angular and never create a frontend path that grants
admin privileges.

---

## 9. Verify database security

Run in the Supabase SQL Editor (or via `docker exec` locally):

```sql
-- RLS enabled on all application tables
SELECT schemaname, tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public'
  AND tablename IN ('admin_profiles','page_contents','facilities','gallery_images',
                    'announcements','site_settings','contact_messages');
-- Expected: rowsecurity = true for all.

-- Policies present
SELECT tablename, policyname, cmd
FROM pg_policies
WHERE schemaname IN ('public','storage')
ORDER BY tablename, policyname;

-- Helper functions
SELECT proname, prosecdef, provolatile, proconfig
FROM pg_proc
WHERE proname IN ('is_admin','is_editor','is_editor_or_admin','has_role')
  AND pronamespace = 'public'::regnamespace;
-- Expected: prosecdef = true, provolatile = 's', proconfig contains search_path=.

-- Buckets
SELECT id, name, public FROM storage.buckets ORDER BY id;
```

Anonymous access check:

```sql
SET ROLE anon;
SELECT count(*) AS unpublished_pages FROM public.page_contents WHERE is_published = false;
SELECT count(*) AS unpublished_announcements FROM public.announcements WHERE is_published = false;
SELECT count(*) AS unpublished_facilities FROM public.facilities WHERE is_published = false;
SELECT count(*) AS unpublished_gallery FROM public.gallery_images WHERE is_published = false;
SELECT count(*) AS non_public_settings FROM public.site_settings WHERE is_public = false;
RESET ROLE;
-- Expected: each count returns 0 (no rows visible to anon).
```

---

## 10. Test the application after migration

```powershell
Set-Location "C:\Users\User\Desktop\Office Projects\pathway-way-school"

# Unit tests
npm test

# Production build
npm run build

# Local dev server (uses environment.development.ts)
npm start
```

Then manually verify:

- Public pages render seeded home content and facilities.
- Admin login works with the provisioned administrator.
- Admin can create/edit facilities, gallery, announcements, page content, site settings.
- Anonymous users cannot read unpublished content or write to Storage.
- Contact form submissions succeed anonymously and are visible only to admins.

---

## 11. Limitations that cannot be safely resolved through migrations

- Storage ACLs (`storage.buckets`, `storage.objects`) are owned by `supabase_storage_admin`;
  the migration role cannot change them. Access is enforced by RLS policies instead.
- The first administrator must be provisioned manually with the service-role key; migrations
  never create admin users.
- `supabase/migration-archive/0003_simplify_roles_to_admin.sql` is a proposed, opt-in
  migration for legacy projects that still allow `editor` roles. The finalized baseline
  already enforces admin-only roles, so it is not needed for a fresh project.
- Old project credentials in `src/environments/*` are the previous project's publishable
  key. Replace them for the new project before deploying.

---

## 12. Exact next steps for connecting the new Supabase account

1. Create the new Supabase project and collect the project URL and anon/publishable key.
2. Update `src/environments/environment.ts` and `src/environments/environment.development.ts`.
3. Optionally run `npx supabase link --project-ref <NEW_PROJECT_REF>`.
4. Validate locally: `npx supabase start`, then `npx supabase db reset`, then
   `npx supabase stop --no-backup`.
5. Push to the new project: `npx supabase db push` (only after explicit approval).
6. Provision the first administrator (section 8).
7. Run `npm test` and `npm run build`.
8. Deploy the Angular app.
