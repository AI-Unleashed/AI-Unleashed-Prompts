# RBAC Prompt: Simple Path (publicMetadata)

Use this prompt to build a basic Role-Based Access Control system using Clerk's publicMetadata.

---

Build a lightweight Role-Based Access Control (RBAC) system for this Next.js App Router project using Clerk's publicMetadata.

CRITICAL INSTRUCTION: You have access to the official Clerk skill. Use the clerk skill (which I added via npx skills add https://github.com/clerk/skills --skill clerk) to RESEARCH the latest Clerk documentation regarding publicMetadata and Next.js App Router middleware before writing any code. Do not rely on your training data for Clerk syntax.

Roles: admin, manager, fulfilment

**Access matrix:**
| Route / Nav item | fulfilment | manager | admin |
|---|---|---|---|
| Dashboard | ✅ | ✅ | ✅ |
| Fulfilment | ✅ | ✅ | ✅ |
| Orders | ❌ | ✅ | ✅ |
| Inventory | ❌ | ✅ | ✅ |
| Products | ❌ | ✅ | ✅ |
| Customers | ❌ | ✅ | ✅ |
| Admin | ❌ | ❌ | ✅ |

**Build the following:**

1. **`src/types/globals.d.ts`** — Define a `Roles` type (`'admin' | 'manager' | 'fulfilment'`) and extend Clerk's `CustomJwtSessionClaims` interface to include `metadata: { role?: Roles }`.

2. **`src/utils/roles.ts`** — Create a `checkRole(role: Roles)` async helper that uses `auth()` from `@clerk/nextjs/server` to read `sessionClaims?.metadata?.role` and return a boolean.

3. **Middleware** — Update the existing middleware to protect:
   - `/admin` route: require `admin`, redirect to `/` if not
   - `/orders`, `/inventory`, `/products`, `/customers` routes: require `manager` OR `admin`, redirect to `/` if neither
   - `/fulfilment` route: require 'fulfilment', 'manager', OR 'admin', redirect to '/' if they have no role or an invalid role

4. **`src/app/admin/layout.tsx`** — Server component that calls `checkRole('admin')` and redirects to `/` if it fails. Defence in depth behind middleware.

5. **Navigation** — In the sidebar nav component, use `useAuth()` from `@clerk/nextjs` to read `sessionClaims.metadata.role`. Apply the access matrix:
   - Always show: Dashboard, Fulfilment
   - Show for `manager` and `admin` only: Orders, Inventory, Products, Customers
   - Show for `admin` only: Admin
   - Show a role badge below the user's email in the sidebar user section for any signed-in user that has a role set (e.g. displays `admin`, `manager`, `fulfilment`)
   - Guard with `isLoaded && isSignedIn` before reading role to avoid errors during sign-out

**Notes:**
- Roles are assigned manually per user in the Clerk Dashboard under User → Public metadata: `{ "role": "admin" }`
- The Clerk session token must be customised to include `"metadata": "{{user.public_metadata}}"` under Sessions → Customize session token in the Clerk Dashboard
- Guard with `isLoaded && isSignedIn` from `useAuth()` before reading role to avoid errors during sign-out
