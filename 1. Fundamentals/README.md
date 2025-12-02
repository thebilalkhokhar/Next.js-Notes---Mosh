# Next.js Crash Course

# ✅ **1. Introduction to Next.js**

Next.js is a **React framework** that adds features that normal React does not have, such as:

### **Why Next.js exists**

React only handles UI. It does NOT handle:

- Routing
- Server rendering
- API backend
- File-based navigation
- Optimization
- Bundling for production
- Image optimization
- SEO

Next.js solves all of this.

### **Core strengths of Next.js**

1. **Built-in routing** (no React Router needed)
2. **Server-side Rendering (SSR)**
3. **Static Site Generation (SSG)**
4. **Hybrid rendering**
5. **API routes**
6. **Automatic optimization and caching**
7. **Better SEO** because pages can load with pre-rendered HTML

So basically: **Next.js = React + Backend Capabilities + Optimization + SEO + Routing**

---

# ✅ **2. Project Structure (App Router)**

When you use Next.js 13+ with the `/app` directory, your structure looks like this:

```
my-app/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   ├── users/
│   │   └── page.tsx
│   └── api/
│       └── route.ts
├── public/
├── next.config.js
├── package.json
└── tsconfig.json
```

### **app/**

The heart of the Next.js application.
Every folder is a **route**, and every `page.tsx` is the UI of that route.

---

### **layout.tsx**

- Works like a global wrapper.
- Common UI for all pages.
- Example: navbar, footer, theme provider.

---

### **page.tsx**

The UI for a specific route.

Route:
`app/page.tsx → /`
`app/users/page.tsx → /users`

---

### **globals.css**

Global CSS imported once inside the root layout.

---

### **api/**

Serverless backend routes.
Example:
`app/api/login/route.ts → /api/login`

---

### **public/**

Static files (images, icons, fonts).

---

### **next.config.js**

Framework configurations (images, experimental flags, etc).

---

### **tsconfig.json**

TypeScript settings.

---

# ✅ **3. Routing & Navigation**

### **File-based Routing**

No configuration.
Routes come from folder names.

Example:

```
app/users/page.tsx → /users
```

This is called **conventional routing**.

No need for react-router.

---

## **Navigation**

### **Why use `<Link>` instead of `<a>`?**

##### ❌ `<a href="/users">`

- Causes **full page reload**
- Reloads HTML + CSS + JS again
- Not optimized

##### ✅ `<Link href="/users">`

- Client-side navigation
- Very fast
- Reuses already-loaded JS bundles
- Does **not reload entire page**
- Pre-fetches the next page in the background

Example:

```jsx
import Link from "next/link";

<Link href="/users">Users</Link>;
```

---

# ✅ **4. Client and Server Components**

Next.js supports **two types of components**.

---

## **1. Server Components (default)**

- Render on the server
- Send HTML to the browser
- No JS sent to browser → light, fast, secure
- Can securely access:

  - database
  - secrets
  - file system

- Great for SEO (because HTML arrives ready)

---

## **2. Client Components**

When you need:

- `useState`
- `useEffect`
- user events (`onClick`)

You mark file with:

```tsx
"use client";
```

Client components run **in the browser**.

---

# 🆚 **React vs Next.js**

### **React (traditional) problems**

1. **CSR only → Bad SEO**
   Search engines receive **empty HTML**, and wait for JavaScript.

2. **Resource-intensive**
   Large JS bundle because everything loads on client.

3. **Less secure**
   Database, API keys must run from backend manually.

4. **Manual routing**
   Must install react-router.

5. **Manual optimization**
   No built-in caching, SSR, SSG.

---

### **Next.js benefits**

| Feature     | React           | Next                 |
| ----------- | --------------- | -------------------- |
| SSR         | ❌ No           | ✅ Yes               |
| SEO         | ❌ Poor         | ✅ Excellent         |
| Routing     | ❌ Manual       | ✅ File-based        |
| API backend | ❌ Not built-in | ✅ Built-in          |
| Performance | ❌ Heavy        | ✅ Optimized         |
| Bundle size | ❌ Large        | ✅ Split per page    |
| Security    | ❌ Client-heavy | ✅ Server components |

---

# ❓ **Why SSR?**

- Pages load faster because HTML is ready.
- SEO gets real HTML to read.
- Sensitive operations run on server.
- Less JS shipped to the browser.

---

# ✅ **5. Data Fetching (SSR)**

In Next.js App Router, server components allow:

```ts
const data = await fetch("https://api.example.com");
```

This runs **on the server**, not the browser.

### **Why no need for useState/useEffect in SSR?**

Because:

- `fetch()` already runs server-side before HTML is sent.
- HTML comes preloaded with data.
- There is no need for re-rendering inside the browser.

React CSR workflow:

```
Page loads → JS loads → useEffect runs → fetch data → render again
```

Next.js SSR workflow:

```
Server fetches → builds HTML → sends final UI to browser
```

Much faster and more efficient.

---

# ✅ **6. Caching in Next.js**

Next.js automatically caches:

- fetch responses
- static assets
- rendered pages

### **Why caching?**

- Reduce API calls
- Improve page load time
- Reduce server cost
- Improve scalability

---

## **Disabling cache**

`fetch()` has a second parameter:

```ts
await fetch(url, { cache: "no-store" });
```

Meaning:

- Fetch **every time**
- No caching
- Good for dynamic data (like dashboard stats)

Another example:

```ts
await fetch(url, { next: { revalidate: 0 } });
```

---

# ✅ **7. Static vs Dynamic Rendering**

### **Static Rendering (SSG)**

- HTML generated **once** at build time
- Very fast delivery (CDN)
- Uses cache
- Good for:

  - blogs
  - landing pages
  - documentation

---

### **Dynamic Rendering (SSR)**

- Rendered **on every request**
- Always fresh
- HTML generated on server dynamically
- Good for:

  - dashboard
  - admin panel
  - data that changes frequently

---

# ❓ **How to make a component dynamic in production?**

By disabling caching:

```ts
export const dynamic = "force-dynamic";
```

Or via fetch:

```ts
await fetch(url, { cache: "no-store" });
```

Or:

```ts
export const revalidate = 0;
```

These tell Next.js:
**“Do NOT cache, render fresh every time.”**

---
