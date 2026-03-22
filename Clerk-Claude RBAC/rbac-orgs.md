# RBAC Prompt: Robust Path (Clerk Organizations)

Build a production-grade Role-Based Access Control system using Clerk's native Organization roles.
CRITICAL INSTRUCTION: You have access to the official Clerk skill. Use the clerk skill (which I added via npx skills add https://github.com/clerk/skills --skill clerk) to RESEARCH the latest Clerk documentation regarding RBAC and Next.js App Router middleware before writing any code. Do not rely on your training data for Clerk syntax.

**Custom org role keys (already configured in Clerk Dashboard):** `org:admin`, `org:fulfilment`, `org:manager`

**Access matrix:**
| Route / Nav item | org:fulfilment | org:manager | org:admin |
|---|---|---|---|
| Dashboard | ✅ | ✅ | ✅ |
| Fulfilment | ✅ | ✅ | ✅ |
| Orders | ❌ | ✅ | ✅ |
| Inventory | ❌ | ✅ | ✅ |
| Products | ❌ | ✅ | ✅ |
| Customers | ❌ | ✅ | ✅ |
| Admin | ❌ | ❌ | ✅ |

**Build the following:**

1. **`src/components/OrgActivator.tsx`** — A client component that uses `useAuth()` and `useOrganizationList({ userMemberships: true })` from `@clerk/nextjs` to automatically call `setActive()` with the user's first org on mount if no org is currently active (`orgId` is null). Renders `null`. Add this to the root layout so it runs on every page.

2. **Middleware** — Update the existing middleware to protect using `has()` from `await auth()`:
   - `/admin` route: require `org:admin`, redirect to `/` if not
   - `/orders`, `/inventory`, `/products`, `/customers` routes: require `org:manager` OR `org:admin`, redirect to `/` if neither
   - `/fulfilment` route: require 'fulfilment', 'manager', OR 'admin', redirect to '/' if they have no role or an invalid role
3. **`src/app/admin/layout.tsx`** — Server component using `auth()` from `@clerk/nextjs/server`. Call `has({ role: 'org:admin' })` and redirect to `/` if false. Defence in depth behind middleware.

4. **Navigation** — In the sidebar nav component, import `Protect` from `@clerk/nextjs` and apply the access matrix:
   - Always show: Dashboard, Fulfilment
   - Wrap Orders, Inventory, Products, Customers in `<Protect role="org:manager" fallback={null}>`
   - Wrap Admin link in `<Protect role="org:admin" fallback={null}>`
   - Use `orgRole` from `useAuth()` to show a role badge below the user's email in the sidebar user section — strip the `org:` prefix for display (e.g. `org:fulfilment` → `fulfilment`). Only render the badge when `isLoaded && isSignedIn && orgRole` are all truthy to avoid flicker during sign-out

**Notes:**
- `has()` and `<Protect>` require an **active organization** in the session. The `OrgActivator` component handles this automatically on mount.
- Roles are assigned per user via Clerk Dashboard → Organizations → CrackerCo → Members
- No session token customisation needed — org roles are included in the JWT automatically
- `<Protect>` is the preferred client-side pattern; `has()` is for server components and middleware
- Verify in the Clerk Dashboard that `org:admin` is configured as a superset of `org:manager` permissions, otherwise add `org:admin` as a fallback alongside `org:manager` in each `<Protect>` using the `condition` prop
