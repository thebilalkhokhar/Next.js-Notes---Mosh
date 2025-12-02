Here is a **clear, detailed, beginner-friendly explanation** of all four concepts in **Next.js Routing & Navigation**, written in English and easy to understand.

---

# **1. Routing Overview**

Next.js uses a **file-system based router**, meaning:

### ✔ The folder and file structure inside the **app/** (or pages/) directory automatically becomes your routes.

Example:

```
app/
 ├─ page.tsx            → route: /
 ├─ about/
 │    └─ page.tsx       → route: /about
 └─ users/
      └─ page.tsx       → route: /users
```

You don’t manually create routes like in Express.
Next.js automatically detects folder names and creates URLs.

### ✔ Routes are created by folder names

If you add:

```
app/contact/page.tsx
```

Your route becomes:

```
/contact
```

### ✔ Server Components by default

Every page is rendered on the server by default (Page Router uses CSR but App Router uses SSR by default).

---

# **2. Dynamic Routing**

Dynamic routing lets you make routes that accept **variables** inside the URL.

### Example structure:

```
app/users/[id]/page.tsx
```

This creates a dynamic route:

```
/users/123
/users/hello
/users/bilal
```

### How it works:

- The folder name `[id]` acts like a **placeholder**
- Whatever you type in the URL becomes `params.id`

### Accessing the param:

```ts
type Props = {
  params: {
    id: string;
  };
};

export default function UserDetailPage({ params }: Props) {
  return <div>User ID: {params.id}</div>;
}
```

If you visit:

```
/users/55
```

You’ll see:

```
User ID: 55
```

---

# **3. Catch-All Segments**

Sometimes you want a route that handles **multiple levels** of nested paths.

### Two types:

---

## **a) Catch-all: `[...slug]`**

Folder:

```
app/docs/[...slug]/page.tsx
```

Matches:

```
/docs/a
/docs/a/b
/docs/a/b/c
/docs/anything/here
```

`params.slug` becomes an **array**:

```
/docs/a/b/c  → params.slug = ["a", "b", "c"]
```

---

## **b) Optional catch-all: `[[...slug]]`**

Same as above but also matches `/docs` without anything after it.

Example:

```
app/docs/[[...slug]]/page.tsx
```

Matches:

```
/docs
/docs/a
/docs/a/b
```

If no nested path:

```
params.slug = undefined
```

---

# **4. Accessing Query String Parameters**

Query string parameters are the values in the URL after a `?`

Example:

```
/products?category=mobile&sort=price
```

In the **App Router**, you access query params using:

### ✔ **`searchParams`** (recommended)

In your page:

```ts
type Props = {
  searchParams: {
    category?: string;
    sort?: string;
  };
};

export default function ProductsPage({ searchParams }: Props) {
  const { category, sort } = searchParams;

  return (
    <div>
      Category: {category} <br />
      Sort: {sort}
    </div>
  );
}
```

Visiting:

```
/products?category=mobile&sort=price
```

You get:

```
Category: mobile
Sort: price
```

### ✔ Why not use `useSearchParams()` in server components?

Because hooks only work in client components.
`searchParams` is built-in and works in server components without turning the file into `'use client'`.

---

# **Summary (Easy to Remember)**

| Concept                | Meaning                                      |
| ---------------------- | -------------------------------------------- |
| **Routing Overview**   | Folder structure = URL paths                 |
| **Dynamic Routing**    | `[id]` for variable routes like `/users/123` |
| **Catch-All Segments** | `[...slug]` matches `/docs/a/b/c`            |
| **Query Params**       | Use `searchParams` to read `/page?key=value` |

---

---

# **5. Layouts**

Layouts let you create **shared UI** across multiple pages.

### ✔ Global Layout

File: `app/layout.tsx`

This layout wraps **all routes**:

```tsx
export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <Navbar />
        {children}
        <Footer />
      </body>
    </html>
  );
}
```

Every page is injected into `{children}`.

---

### ✔ Nested Layouts (e.g., Admin Layout)

Folder structure:

```
app/
 ├─ layout.tsx            (global)
 ├─ admin/
 │    ├─ layout.tsx       (admin-specific)
 │    └─ page.tsx
```

Admin layout:

```tsx
export default function AdminLayout({ children }) {
  return (
    <div>
      <AdminSidebar />
      <main>{children}</main>
    </div>
  );
}
```

Visiting `/admin` will apply:

1. Global `app/layout.tsx`
2. Nested `app/admin/layout.tsx`
3. Page UI

---

# **6. Navigation with `<Link>`**

Next.js `<Link>` is a special client-side navigation component.

### ✔ Benefits of `<Link>`:

### **1. Only downloads the target page content**

It does NOT reload the entire page like a normal anchor tag.

Example:

```tsx
<Link href="/users/10">View User</Link>
```

When clicked:

- Browser does **not** refresh
- Only the new route's components load

---

### **2. Pre-fetches pages in the viewport**

When a link becomes visible on screen, Next.js **automatically preloads** its code.

This makes navigation instant.

You can disable prefetch:

```tsx
<Link prefetch={false} href="/about">
  About
</Link>
```

---

### **3. Caches visited pages on client**

Once you visit a page, Next.js **stores it client-side**.

If you visit again:

- It loads instantly from cache
- No network request unless data needs refresh

---

# **7. Programmatic Navigation (useRouter)**

Sometimes you need navigation without clicking a link—for example:

- after form submission
- redirect based on user role
- go back automatically

Use:

```tsx
import { useRouter } from "next/navigation";
```

Example:

```tsx
"use client";

const router = useRouter();

function GoToHome() {
  router.push("/home");
}
```

### Other methods:

- `router.push('/path')`
- `router.replace('/path')` (no back button)
- `router.back()`
- `router.refresh()` (refetches server component data)

Works **only in client components**.

---

# **8. Showing Loading UIs**

There are two ways to show loading states in App Router, and global level loading(app/loading.tsx):

---

## **A) Route-Level Loading — `loading.tsx`**

File example:

```
app/users/loading.tsx
```

Whenever `/users` or its child routes are loading, this file shows automatically.

```tsx
export default function Loading() {
  return <div>Loading users…</div>;
}
```

---

## **B) React Suspense (component-level loading)**

You can wrap a component in Suspense:

```tsx
import { Suspense } from "react";

<Suspense fallback={<div>Loading data...</div>}>
  <UserList />
</Suspense>;
```

Used when only **part of a page** needs loading UI.

---

# **9. Handling Not Found Pages**

Two types of "not found" handling:

---

## **A) Global 404 — `app/not-found.tsx`**

This replaces the default Next.js 404 page.

```tsx
export default function NotFound() {
  return <h1>Page Not Found</h1>;
}
```

---

## **B) Route-Specific 404**

Example:

```
app/users/not-found.tsx
```

When a user detail page cannot find a user:

```tsx
import { notFound } from "next/navigation";

if (!user) {
  notFound();
}
```

Next.js automatically loads:

```
app/users/not-found.tsx
```

If missing, it loads global `not-found.tsx`.

---

# **10. Handling Unexpected Errors**

Next.js provides structured error handling for unexpected exceptions.

---

## **A) Global Error — `app/error.tsx`**

Used for all routes without their own error files.

```tsx
"use client";

export default function Error({ reset }) {
  return (
    <div>
      <p>Something went wrong.</p>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```

---

## **B) Route-Specific Errors**

Example:

```
app/products/error.tsx
```

This handles errors **only for `/products`**.

---

## **C) Layout Error Boundary — `global-error.tsx`**

Handles errors in **layout files**, because layout components wrap routes.

Example:

```
app/global-error.tsx
```

Used when something fails inside:

- app/layout.tsx
- nested layout.tsx files

Allows you to gracefully handle layout failures.

---

# **Summary Table**

| Topic                  | Purpose                                                      |
| ---------------------- | ------------------------------------------------------------ |
| **Layouts**            | Shared UI (global or nested like admin layout)               |
| **Link Navigation**    | Prefetching, caching, fast transitions                       |
| **useRouter**          | Programmatic navigation in client components                 |
| **Loading UIs**        | Route-level (`loading.tsx`) and component-level (`Suspense`) |
| **Not Found Handling** | Global & route-specific 404                                  |
| **Error Handling**     | Global & route-specific error boundaries, layout errors      |

---
