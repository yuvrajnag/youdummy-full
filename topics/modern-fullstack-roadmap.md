# Full-Stack Web Developer Roadmap

---

## 1. HTML5

### Module 1: Document Fundamentals
- DOCTYPE declaration
- HTML document structure
- Head vs body
- Meta tags (charset, viewport, description)
- `lang` attribute

### Module 2: Text & Semantics
- Headings (h1–h6)
- Paragraphs, line breaks
- Strong, em, span
- Blockquote, cite
- Semantic elements (article, section, aside, header, footer, main, nav)

### Module 3: Lists & Tables
- Ordered and unordered lists
- Nested lists
- Table structure (thead, tbody, tfoot, th, td)
- `colspan` and `rowspan`
- Accessible table markup

### Module 4: Links & Media
- Anchor tags and href types
- Target attribute
- Images and alt text
- Responsive images (srcset, sizes)
- Picture element
- Audio and video elements

### Module 5: Forms
- Form element and action/method
- Input types (text, email, password, number, date, checkbox, radio, file, range, color)
- Textarea and select
- Label and fieldset
- Required, disabled, readonly, placeholder
- Form validation attributes (minlength, maxlength, pattern, min, max)

### Module 6: Accessibility
- ARIA roles
- ARIA labels and labelledby
- Tab order and tabindex
- Skip navigation links
- Screen reader considerations
- Keyboard accessibility

### Module 7: SEO & Meta
- Open Graph tags
- Favicon

### Module 8: HTML APIs & Modern Features
- Data attributes
- Custom data storage (dataset)
- `<details>` and `<summary>`
- Web Storage (localStorage, sessionStorage) — markup side
- Iframe and sandbox attribute

### Module 9: Performance & Best Practices
- Script loading (defer, async)
- Lazy loading images
- HTML minification concepts
- Proper heading hierarchy

---

## 2. CSS3

### Module 1: Fundamentals
- Syntax and selectors (element, class, id)
- Specificity and cascade
- Inheritance
- The box model (margin, padding, border, content)
- `box-sizing: border-box`

### Module 2: Selectors & Combinators
- Descendant, child, adjacent sibling, general sibling
- Attribute selectors
- Pseudo-classes (:hover, :focus, :nth-child, :first-child, :last-child, :not, :is, :where)
- Pseudo-elements (::before, ::after, ::placeholder, ::selection)

### Module 3: Typography
- Font properties (family, size, weight, style, line-height, letter-spacing)
- Web fonts with @font-face
- Google Fonts integration
- Text properties (align, transform, decoration, overflow, white-space)
- CSS units (px, em, rem, %, vw, vh, ch)

### Module 4: Colors & Backgrounds
- Color formats (hex, rgb, hsl, named)
- Opacity and rgba/hsla
- Background properties (color, image, size, position, repeat, attachment)
- Linear and radial gradients
- Multiple backgrounds

### Module 5: Layout — Flexbox
- Flex container (display: flex)
- flex-direction, flex-wrap, flex-flow
- justify-content, align-items, align-content
- Flex children (flex-grow, flex-shrink, flex-basis, flex shorthand)
- align-self, order

### Module 6: Layout — Grid
- Grid container (display: grid)
- grid-template-columns, grid-template-rows
- `fr` unit, `minmax()`, `repeat()`
- Grid gap
- Grid placement (column-start/end, row-start/end)
- Grid template areas
- Auto-fill vs auto-fit
- Implicit grid

### Module 7: Positioning & Z-Index
- position: static, relative, absolute, fixed, sticky
- top, right, bottom, left
- z-index and stacking contexts
- Overflow (hidden, auto, scroll, clip)

### Module 8: Responsive Design
- Media queries (@media breakpoints)
- Mobile-first approach
- Fluid typography
- Responsive images in CSS
- Container queries

### Module 9: Animations & Transitions
- `transition` (property, duration, timing, delay)
- `@keyframes`
- `animation` shorthand
- animation-fill-mode, animation-iteration-count
- `transform` (translate, rotate, scale, skew)
- will-change and performance

### Module 10: Variables & Custom Properties
- CSS custom properties (--variables)
- `var()` function
- Fallback values
- Dynamic theming with variables
- Scope and inheritance of variables

### Module 11: CSS Functions
- `calc()`
- `clamp()`, `min()`, `max()`
- `env()`
- `url()`

### Module 12: Modern Layout Patterns
- Centering techniques
- Card layouts
- Sidebar layouts
- Responsive grid patterns

### Module 13: Theming & Dark Mode
- prefers-color-scheme media query
- Dark mode with CSS variables
- System-level theme switching

### Module 14: CSS Architecture
- BEM naming convention (brief overview — you'll primarily use Tailwind)
- Utility-first basics
- CSS Modules concept
- Avoiding global conflicts
- Organizing CSS at scale

### Module 15: Performance & Best Practices
- CSS specificity management
- Reducing repaints and reflows
- Unused CSS removal concepts

---

## 3. JavaScript (ES6+)

### Module 1: Language Foundations
- Variables (let, const, var)
- Data types (string, number, boolean, null, undefined, symbol, bigint)
- Type coercion and typeof
- Operators (arithmetic, comparison, logical, nullish coalescing, optional chaining)
- Template literals

### Module 2: Control Flow
- if / else / else if
- switch statements
- Ternary operator
- Logical short-circuit evaluation

### Module 3: Functions
- Function declarations vs expressions
- Arrow functions
- Default parameters
- Rest parameters
- Arguments object
- IIFE

### Module 4: Scope & Closures
- Global, function, and block scope
- Lexical scope
- Closures and practical use cases
- Hoisting (var, function declarations)
- Temporal dead zone

### Module 5: Objects
- Object literals
- Property shorthand
- Computed property names
- Object destructuring
- Spread and rest with objects
- Object methods (Object.keys, Object.values, Object.entries, Object.assign, Object.freeze)
- `this` keyword
- Getter and setter

### Module 6: Arrays
- Array methods — mutating (push, pop, shift, unshift, splice, sort, reverse)
- Array methods — non-mutating (map, filter, reduce, find, findIndex, some, every, flat, flatMap, includes, indexOf, slice, concat)
- Array destructuring
- Spread with arrays
- Array.from, Array.of

### Module 7: Strings
- String methods (split, join, trim, includes, startsWith, endsWith, padStart, padEnd, replace, replaceAll, slice, substring, toUpperCase, toLowerCase)
- Regular expressions basics
- String.raw

### Module 8: ES6+ Syntax
- Modules (import / export, default vs named)
- Destructuring (nested, aliases)
- Spread and rest
- Optional chaining (?.)
- Nullish coalescing (??)
- Logical assignment (&&=, ||=, ??=)

### Module 9: Prototypes & Classes
- Prototype chain
- Class syntax (class, constructor, methods)
- Inheritance (extends, super)
- Static methods and properties
- Private fields (#)
- instanceof, typeof

### Module 10: Async JavaScript
- Callbacks and callback hell
- Promises (then, catch, finally)
- Promise.all, Promise.allSettled, Promise.race, Promise.any
- async / await
- Error handling with try/catch in async

### Module 11: Error Handling
- try / catch / finally
- Error types (TypeError, ReferenceError, SyntaxError, RangeError)
- Custom error classes
- Throwing errors

### Module 12: The Browser Environment
- DOM tree and nodes
- Selecting elements (getElementById, querySelector, querySelectorAll)
- Modifying DOM (textContent, innerHTML, classList, style, attributes)
- Creating and removing elements
- document.createElement, appendChild, insertBefore, remove

### Module 13: Events
- addEventListener and removeEventListener
- Event object (target, currentTarget, type)
- Event bubbling and capturing
- Event delegation
- Preventing default behavior
- Common events (click, input, submit, keydown, mouseover, resize, scroll, load, DOMContentLoaded)

### Module 14: Web APIs
- Fetch API (GET, POST, error handling)
- FormData
- URL and URLSearchParams
- localStorage and sessionStorage
- Clipboard API
- IntersectionObserver
- ResizeObserver
- MutationObserver
- History API

### Module 15: Timers & Scheduling
- setTimeout and clearTimeout
- setInterval and clearInterval
- requestAnimationFrame
- Debounce and throttle patterns

### Module 16: Iterables
- Iterables and the iterator protocol
- for...of loop

### Module 17: JavaScript Runtime
- Call stack
- Event loop
- Task queue vs microtask queue
- Understanding async execution order

### Module 18: Modern JavaScript Tooling
- npm and package.json
- Bundlers (Vite basics)
- Babel concepts
- ESLint
- Prettier
- ES module vs CommonJS

---

## 4. Git & GitHub

### Module 1: Core Concepts
- Version control concepts
- Repository, working directory, staging area
- Git vs GitHub

### Module 2: Basic Git Operations
- `git init`, `git clone`
- `git status`, `git add`, `git commit`
- `git log`, `git diff`
- `.gitignore`
- `git rm`, `git mv`

### Module 3: Branching
- `git branch` (create, list, delete)
- `git checkout`, `git switch`
- `git merge` (fast-forward vs 3-way)
- Merge conflicts and resolution
- `git stash`

### Module 4: Remote Repositories
- `git remote` (add, remove, rename)
- `git fetch`, `git pull`, `git push`
- Tracking branches
- Upstream vs origin

### Module 5: Advanced Git
- `git rebase` (interactive rebase)
- `git cherry-pick`
- `git revert` vs `git reset` (soft, mixed, hard)
- `git reflog`
- `git tag`

### Module 6: GitHub Workflows
- Pull requests and code review
- Forking and upstream sync
- GitHub Issues
- Branch protection rules
- GitHub Actions basics (covered separately)

### Module 7: Collaboration Conventions
- Commit message conventions (Conventional Commits)
- Feature branch workflow
- Gitflow overview
- Semantic versioning

---

## 5. TypeScript

### Module 1: Introduction
- Why TypeScript
- TypeScript compiler (tsc)
- tsconfig.json fundamentals
- Strict mode

### Module 2: Basic Types
- string, number, boolean, null, undefined
- any, unknown, never, void
- Type annotations
- Type inference

### Module 3: Arrays & Tuples
- Typed arrays
- Readonly arrays
- Tuples
- Named tuples

### Module 4: Objects & Interfaces
- Object type annotations
- Interface declaration
- Optional properties
- Readonly properties
- Index signatures
- Extending interfaces

### Module 5: Type Aliases & Unions
- `type` keyword
- Union types
- Intersection types
- Literal types
- Template literal types

### Module 6: Functions
- Parameter types and return types
- Optional and default parameters
- Rest parameters
- Function overloads
- `void` vs `undefined`
- `never`

### Module 7: Narrowing & Type Guards
- typeof narrowing
- instanceof narrowing
- in operator narrowing
- Custom type guards (is)
- Discriminated unions
- Exhaustive checks with never

### Module 8: Generics
- Generic functions
- Generic interfaces
- Generic classes
- Generic constraints (extends)
- Default type parameters
- `keyof`, `typeof` in generics

### Module 9: Utility Types
- Partial, Required, Readonly
- Pick, Omit, Exclude, Extract
- NonNullable
- Record
- ReturnType, Parameters
- Awaited

### Module 10: Advanced Types
- Mapped types
- Conditional types
- Infer keyword
- Template literal types
- Declaration merging

### Module 11: Enums & const assertions
- Numeric and string enums
- const enums
- const assertions (as const)
- Alternatives to enums (union types)

### Module 12: TypeScript with Frameworks
- TypeScript with React (FC, event types, ref types)
- Typing API responses
- `d.ts` declaration files
- Third-party type packages (`@types/`)
- Module augmentation basics

---

## 6. React

### Module 1: Foundations
- What is React and the virtual DOM
- JSX syntax
- React vs vanilla DOM manipulation
- Create React App vs Vite
- React Developer Tools

### Module 2: Components
- Function components
- Props and prop types
- Children prop
- Component composition
- Default props

### Module 3: State
- useState hook
- State immutability
- Updating objects and arrays in state
- Lifting state up
- Derived state

### Module 4: Rendering
- Conditional rendering (&&, ternary)
- List rendering and keys
- Fragment (<>)
- React.StrictMode

### Module 5: Event Handling
- Synthetic events
- Event handlers as props
- Form handling (controlled inputs)
- Preventing default

### Module 6: Effects
- useEffect hook
- Dependency array
- Cleanup functions
- Common patterns (fetch on mount, subscriptions)
- Avoiding infinite loops

### Module 7: Refs
- useRef for DOM access
- Persisting values with useRef
- Forwarding refs (forwardRef)
- useImperativeHandle

### Module 8: Context
- createContext
- useContext
- Context provider pattern
- When not to use context
- Multiple contexts

### Module 9: Reducers
- useReducer hook
- Action pattern
- Reducer function
- Combining context and reducer

### Module 10: Performance Optimization
- React.memo
- useMemo
- useCallback
- When to optimize (premature optimization)
- Profiler DevTools

### Module 11: Custom Hooks
- Extracting logic into custom hooks
- Rules of hooks
- Common custom hooks (useFetch, useLocalStorage, useDebounce)

### Module 12: Forms
- Controlled vs uncontrolled components
- React Hook Form
- Zod integration with React Hook Form
- Form validation patterns

### Module 13: Data Fetching
- Fetch + useEffect pattern
- TanStack Query (useQuery, useMutation, query keys)
- Stale-while-revalidate
- Optimistic updates
- Loading, error, and success states
- React Query DevTools

### Module 14: Component Patterns
- Compound components
- Controlled vs uncontrolled patterns
- Headless components

### Module 15: Error Handling & Code Splitting
- Error boundaries
- React Error Boundary library
- React.lazy
- Suspense basics

### Module 16: Portals & Advanced DOM
- ReactDOM.createPortal
- Use cases (modals, tooltips)

### Module 17: State Management Libraries
- Context API limitations
- Zustand (store, actions, selectors)
- Choosing state management

### Module 18: Testing
- Testing Library basics (@testing-library/react)
- Rendering components
- Querying elements
- Simulating events
- Mocking with vitest / jest

### Module 19: TypeScript with React
- Typing props
- Typing state
- Typing events
- Typing refs
- Typing context
- Generic components

---

## 7. Next.js

### Module 1: Core Concepts
- App Router (file-based routing)
- Next.js project structure
- `next.config.js`

### Module 2: App Router Fundamentals
- Layout and page files
- Nested layouts
- Route groups
- Dynamic routes ([slug])
- Catch-all routes ([...slug])

### Module 3: Server & Client Components
- React Server Components (RSC)
- `use client` directive
- When to use server vs client
- Passing data between server and client
- Serialization constraints

### Module 4: Data Fetching
- fetch with caching in Server Components
- `cache: 'no-store'` vs `cache: 'force-cache'`
- `revalidate` option
- Server-side data fetching patterns
- Parallel and sequential data fetching

### Module 5: Loading & Streaming
- loading.tsx convention
- Suspense boundaries
- Streaming with React Suspense
- Error boundaries (error.tsx)
- not-found.tsx

### Module 6: Server Actions
- `use server` directive
- Form actions
- Revalidating data (revalidatePath, revalidateTag)
- Optimistic UI with useOptimistic

### Module 7: Routing Features
- Link component
- Programmatic navigation (useRouter)
- usePathname, useSearchParams
- Parallel routes
- Intercepting routes
- redirect()
- notFound()

### Module 8: Middleware
- middleware.ts
- Matcher config
- Request and response manipulation
- Auth-based redirects in middleware

### Module 9: Route Handlers
- Route handlers (route.ts)
- HTTP method exports (GET, POST, PUT, DELETE)
- Request and Response objects
- NextResponse
- Dynamic API routes
- cookies()
- headers()

### Module 10: Metadata API & SEO
- Static metadata
- Dynamic metadata with generateMetadata
- Open Graph images
- robots.txt and sitemap.xml

### Module 11: Image & Font Optimization
- next/image (width, height, fill, priority)
- next/font (Google fonts, local fonts)
- Image formats and optimization

### Module 12: Authentication Patterns
- Auth.js (NextAuth) integration
- Session handling
- Protected pages with middleware
- Server-side session access

### Module 13: Environment & Configuration
- .env files (.env.local, .env.production)
- NEXT_PUBLIC_ prefix
- Environment variable validation

### Module 14: Deployment & Build
- `next build` and output types
- Static export
- Edge runtime vs Node.js runtime
- Deploying to Vercel
- Standalone build for Docker

### Module 15: Performance & Best Practices
- Bundle analysis
- Code splitting and dynamic imports
- Prefetching behavior
- Turbopack basics
- Caching strategies

---

## 8. Tailwind CSS

### Module 1: Setup & Configuration
- Installation (Vite, Next.js)
- `tailwind.config.js`
- Content paths
- PostCSS setup

### Module 2: Core Utilities
- Spacing (margin, padding, gap)
- Sizing (width, height, min/max)
- Typography (font-size, weight, color, align)
- Colors and opacity
- Borders (width, radius, color)
- Shadows

### Module 3: Flexbox & Grid Utilities
- Flex utilities (flex, justify, items, gap)
- Grid utilities (grid-cols, col-span, row-span)
- Container and max-width
- Centering patterns

### Module 4: Responsive Design
- Breakpoint prefixes (sm, md, lg, xl, 2xl)
- Mobile-first strategy
- Hiding and showing at breakpoints

### Module 5: State & Interactive Utilities
- Hover, focus, active variants
- Focus-visible
- Group and group-hover
- Peer and peer state
- Dark mode (`dark:`)

### Module 6: Customization
- Extending the theme (colors, spacing, fonts)
- Overriding defaults
- Custom utilities with `@layer`
- `@apply` directive (and when to avoid it)
- Arbitrary values with square brackets

### Module 7: Animations & Effects
- Transition utilities
- Transform (scale, rotate, translate)
- Animation utilities (spin, ping, pulse, bounce)
- Custom animations

### Module 8: Best Practices
- `cn()` utility with clsx + tailwind-merge
- Component abstraction
- Avoiding specificity conflicts
- Handling dynamic classes
- Class organization conventions

---

## 9. shadcn/ui

### Module 1: Setup & Architecture
- What shadcn/ui is (copy-paste, not a library)
- Installation with Next.js / Vite
- components.json configuration
- Theming with CSS variables
- Dark mode setup

### Module 2: Core Components
- Button, Input, Textarea, Select
- Checkbox, RadioGroup, Switch, Slider
- Form (with React Hook Form integration)
- Label

### Module 3: Layout & Overlay Components
- Card, Separator, ScrollArea
- Dialog, Sheet, Drawer
- Popover, Tooltip, HoverCard
- DropdownMenu, ContextMenu, Menubar
- AlertDialog

### Module 4: Display & Navigation Components
- Table, DataTable patterns
- Tabs, Accordion, Collapsible
- NavigationMenu, Breadcrumb, Pagination
- Badge, Avatar, Skeleton

### Module 5: Customization
- Editing component source directly
- Extending with Tailwind classes
- Theme customization (CSS variables)
- Building composite components from primitives

### Module 6: Patterns
- Form patterns with validation
- Data table with TanStack Table
- Command palette (cmdk)
- Toast notifications (Sonner)
- Combining multiple components

---

## 10. Node.js

### Module 1: Runtime Fundamentals
- Node.js vs browser JavaScript
- Event loop in Node.js
- CommonJS vs ES Modules in Node
- `__dirname`, `__filename`
- `process` object (env, argv, exit)

### Module 2: Built-in Modules
- `fs` (readFile, writeFile, readdir, watch — sync vs async)
- `path` (join, resolve, dirname, basename, extname)
- `os` module
- `crypto` module basics
- `events` module and EventEmitter

### Module 3: npm & Package Management
- `package.json` in depth
- npm install, update, uninstall
- `--save-dev` and dev dependencies
- `package-lock.json`
- npm scripts
- Versioning and semver
- npx

### Module 4: HTTP Fundamentals
- `http` module basics
- Creating a basic HTTP server
- Request and response objects
- Status codes
- Headers manipulation

### Module 5: Streams & Buffers
- Buffers
- Readable and writable streams
- Piping streams

### Module 6: Environment & Configuration
- dotenv
- Environment-based config patterns
- Secrets management basics

### Module 7: Performance & Best Practices
- Worker threads concept
- Memory management awareness
- Avoiding blocking the event loop
- Code organization patterns (MVC, services)

---

## 11. NestJS

### Module 1: Architecture Overview
- Modules, controllers, services
- Dependency injection
- NestJS CLI
- Project structure conventions

### Module 2: Modules
- @Module decorator
- Imports, exports, providers, controllers
- Feature modules
- Global modules
- Dynamic modules

### Module 3: Controllers
- @Controller decorator
- Route methods (@Get, @Post, @Put, @Patch, @Delete)
- Route parameters, query params, body
- @Param, @Query, @Body, @Headers
- Response status codes (@HttpCode)
- @Req and @Res (and when to avoid)

### Module 4: Providers & Services
- @Injectable decorator
- Dependency injection
- Service layer patterns
- Custom providers (useValue, useFactory, useClass)
- Circular dependency handling

### Module 5: Request Validation
- DTOs (Data Transfer Objects)
- class-validator decorators
- class-transformer
- ValidationPipe (global, local)
- Whitelist and forbidNonWhitelisted
- Transform option

### Module 6: Pipes
- Built-in pipes (ParseIntPipe, ParseUUIDPipe, ParseBoolPipe)
- ValidationPipe in depth
- Custom pipes
- Global pipes

### Module 7: Guards
- CanActivate interface
- JWT auth guard
- Role-based guards
- @UseGuards decorator
- Global guards

### Module 8: Interceptors
- NestInterceptor interface
- Transform response shape
- Logging interceptor
- Timeout interceptor
- @UseInterceptors

### Module 9: Decorators
- Custom param decorators
- @SetMetadata and Reflector
- Custom class decorators

### Module 10: Exception Handling
- Built-in HTTP exceptions
- HttpException base class
- Custom exceptions
- Exception filters
- Global exception filter

### Module 11: Middleware
- NestMiddleware interface
- Functional middleware
- Applying middleware per route/module
- Difference from interceptors and guards

### Module 12: Configuration
- @nestjs/config module
- ConfigService
- Environment validation with Joi or Zod
- Typed config
- Namespaced config

### Module 13: Database with Prisma
- Prisma module integration
- PrismaService
- Injecting PrismaService in other services
- Repository pattern vs direct Prisma usage

### Module 14: Authentication
- Passport integration (@nestjs/passport)
- JWT strategy
- Local strategy
- AuthGuard
- Refresh token pattern
- Protecting routes

### Module 15: WebSockets in NestJS
- @nestjs/websockets
- Gateway decorator
- @SubscribeMessage
- Socket.IO integration
- Broadcasting from services

### Module 16: Task Scheduling
- @nestjs/schedule
- Cron jobs (@Cron)
- Intervals (@Interval)
- Timeouts (@Timeout)

### Module 17: Testing in NestJS
- Unit testing with Jest
- Test module (Test.createTestingModule)
- Mocking providers
- E2E testing with Supertest
- Testing controllers and services

### Module 18: Performance & Production
- Fastify adapter
- Compression middleware
- Rate limiting (@nestjs/throttler)
- Health checks (@nestjs/terminus)
- Swagger documentation (@nestjs/swagger)

---

## 12. REST API

### Module 1: HTTP Fundamentals
- HTTP/1.1 vs HTTP/2
- Request and response structure
- HTTP methods (GET, POST, PUT, PATCH, DELETE, OPTIONS, HEAD)
- Idempotency
- Safe methods

### Module 2: Status Codes
- 2xx (200, 201, 204)
- 3xx (301, 302, 304)
- 4xx (400, 401, 403, 404, 409, 422, 429)
- 5xx (500, 502, 503)
- When to use each

### Module 3: REST Principles
- Statelessness
- Resource naming conventions
- URL structure best practices
- Singular vs plural nouns
- Nested resources
- REST constraints

### Module 4: Request & Response Design
- Request headers (Authorization, Content-Type, Accept)
- Response headers (Cache-Control, ETag, Location)
- JSON response structure conventions
- Envelope vs flat responses
- Error response format

### Module 5: Versioning
- URI versioning (/v1/)
- Header versioning
- Query param versioning
- Versioning strategy tradeoffs

### Module 6: Filtering, Sorting & Pagination
- Query param-based filtering
- Sorting by field and direction
- Limit/offset pagination
- Cursor-based pagination
- Total count in responses

### Module 7: Security
- HTTPS
- Authentication (Bearer tokens)
- CORS configuration
- Rate limiting
- Input validation
- OWASP API security top 10 awareness

### Module 8: Documentation & Testing
- OpenAPI / Swagger basics
- Documenting endpoints
- Request/response schemas
- Authentication in docs
- Postman collections
- API testing with Postman

### Module 9: Best Practices
- Consistent error format
- Meaningful status codes
- API response consistency
- Deprecation strategy
- Backward compatibility

---

## 13. PostgreSQL

### Module 1: Fundamentals
- Relational database concepts
- Tables, rows, columns
- Primary keys and foreign keys
- PostgreSQL vs MySQL basics
- psql CLI basics

### Module 2: Data Types
- Integer types (int, bigint, smallint, serial, bigserial)
- Text types (varchar, text, char)
- Numeric, decimal, float
- Boolean
- Date, time, timestamp, timestamptz
- UUID
- JSONB

### Module 3: DDL — Schema Design
- CREATE TABLE
- ALTER TABLE
- DROP TABLE
- Constraints (NOT NULL, UNIQUE, CHECK, DEFAULT)
- FOREIGN KEY and references
- ON DELETE (CASCADE, SET NULL, RESTRICT)

### Module 4: DML — CRUD
- INSERT (single and multi-row, INSERT ... RETURNING)
- SELECT (basic to complex)
- UPDATE (with WHERE, with RETURNING)
- DELETE (with WHERE, with RETURNING)
- UPSERT (INSERT ... ON CONFLICT)

### Module 5: Querying
- WHERE clause and operators
- AND, OR, NOT
- LIKE and ILIKE
- IN, BETWEEN
- IS NULL, IS NOT NULL
- LIMIT and OFFSET
- ORDER BY (ASC, DESC, NULLS LAST)

### Module 6: Joins
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN
- SELF JOIN
- JOIN on multiple conditions
- Joining 3+ tables

### Module 7: Aggregation
- COUNT, SUM, AVG, MIN, MAX
- GROUP BY
- HAVING
- DISTINCT
- COUNT(*) vs COUNT(column)

### Module 8: Subqueries, CTEs & Views
- Subqueries in WHERE, FROM, SELECT
- EXISTS and NOT EXISTS
- CTEs (WITH clause)
- Views (CREATE VIEW)

### Module 9: Indexes
- Why indexes matter
- B-tree indexes
- CREATE INDEX, DROP INDEX
- Unique indexes
- Composite indexes
- Partial indexes
- Covering indexes
- EXPLAIN and EXPLAIN ANALYZE
- When not to index

### Module 10: Transactions
- BEGIN, COMMIT, ROLLBACK
- SAVEPOINT
- Isolation levels
- Deadlocks basics

### Module 11: Window Functions
- ROW_NUMBER, RANK, DENSE_RANK
- LEAD, LAG
- SUM OVER, AVG OVER
- PARTITION BY
- ROWS BETWEEN

### Module 12: JSON & JSONB
- Storing JSON data
- JSONB operators (->, ->>, @>, #>)
- Querying JSON fields
- Indexing JSONB

### Module 13: Schemas & Roles
- Public schema
- Creating schemas
- Search path
- Roles and permissions (GRANT, REVOKE)
- Row-level security basics

### Module 14: Performance & Maintenance
- ANALYZE
- Table statistics
- Slow query identification
- pg_stat_statements
- Connection pooling (PgBouncer concepts)

---

## 14. Prisma ORM

### Module 1: Setup
- Installation
- prisma init
- schema.prisma file structure
- Database connection (DATABASE_URL)
- Prisma Client generation

### Module 2: Schema Definition
- Model syntax
- Field types (String, Int, Float, Boolean, DateTime, Json)
- Optional and required fields
- Default values
- Unique constraints
- @id, @default, @unique, @@unique, @@index

### Module 3: Relations
- One-to-many relations
- Many-to-many relations (implicit and explicit)
- One-to-one relations
- Self-relations
- @relation directive

### Module 4: Migrations
- `prisma migrate dev`
- `prisma migrate deploy` (production)
- `prisma migrate reset`
- Migration history
- Editing migration SQL
- Schema drift

### Module 5: Prisma Client — Queries
- findUnique, findFirst, findMany
- create, createMany
- update, updateMany, upsert
- delete, deleteMany
- where, select, include
- orderBy, take, skip
- Nested reads (include)
- Nested writes (create, connect, connectOrCreate)

### Module 6: Advanced Queries
- Filtering (equals, contains, startsWith, in, gt, lt, gte, lte)
- Relation filters (some, every, none)
- Transactions (`$transaction`)
- Raw queries (`$queryRaw`, `$executeRaw`)
- Aggregations (count, sum, avg, min, max)
- groupBy

### Module 7: Prisma in Production
- Connection pooling with Prisma Accelerate or PgBouncer
- Singleton Prisma client pattern
- Error handling (PrismaClientKnownRequestError)
- Logging configuration

### Module 8: Prisma Studio & Introspection
- `prisma studio`
- `prisma db pull` (introspection)
- `prisma db push` (schema push without migration)

---

## 15. Authentication

### Module 1: Authentication Fundamentals
- Authentication vs authorization
- Session-based vs token-based auth
- Stateful vs stateless authentication
- HTTPS requirement

### Module 2: Cookies & Session Management
- How cookies work (Set-Cookie, Cookie header)
- Cookie attributes (httpOnly, Secure, SameSite, Path, Domain)
- Server-side session storage
- Session ID vs session data
- Session expiry and renewal

### Module 3: Password Security
- Hashing vs encryption
- bcrypt (cost factor, salting)
- argon2 alternative
- Timing attack prevention
- Password strength requirements

### Module 4: JWT
- JWT structure (header, payload, signature)
- Signing algorithms (HS256, RS256)
- Signing and verifying tokens
- Access token vs refresh token
- Token expiry
- Storing JWTs (localStorage vs httpOnly cookie)
- Token revocation challenges

### Module 5: Refresh Token Pattern
- Refresh token rotation
- Refresh token storage in DB
- Silent refresh
- Token family invalidation on reuse detection

### Module 6: OAuth 2.0
- OAuth 2.0 flows (Authorization Code, Client Credentials)
- Authorization Code flow with PKCE
- Scopes
- Access token and ID token
- State parameter (CSRF prevention)
- Redirect URIs

### Module 7: OpenID Connect
- ID token structure
- Claims (sub, email, name)
- UserInfo endpoint
- Difference from OAuth 2.0

### Module 8: Social Login
- Implementing Google OAuth
- Implementing GitHub OAuth
- Linking social accounts to existing users
- Email conflict handling

### Module 9: Auth.js (NextAuth v5)
- Setup with Next.js
- Providers (Google, GitHub, Credentials)
- Session strategies (JWT vs database)
- Callbacks (signIn, session, jwt)
- Protecting routes with middleware
- useSession, getServerSession

### Module 10: Authorization
- Role-based access control (RBAC)
- Permission-based access control
- Resource-level authorization
- Middleware-level auth guards
- Frontend route protection

### Module 11: Security Best Practices
- CSRF protection
- XSS prevention in auth context
- httpOnly and Secure cookie flags
- SameSite cookie attribute
- Brute-force protection and rate limiting
- Account enumeration prevention

### Module 12: Email Verification & Password Reset
- Email verification flow
- Time-limited signed tokens
- Password reset flow
- One-time tokens storage in DB
- Rate limiting reset requests

---

## 16. Redis

### Module 1: Fundamentals
- What Redis is and why use it
- In-memory vs persistent storage
- Redis vs Memcached
- Redis data model (key-value)
- Connecting to Redis (ioredis, redis npm client)

### Module 2: Core Data Structures
- Strings (SET, GET, MSET, MGET, INCR, DECR, APPEND)
- Lists (LPUSH, RPUSH, LRANGE, LPOP, RPOP)
- Hashes (HSET, HGET, HGETALL, HDEL)
- Sets (SADD, SMEMBERS, SISMEMBER, SINTER, SUNION)
- Sorted Sets (ZADD, ZRANGE, ZRANK, ZREM)

### Module 3: Key Management
- Key naming conventions
- TTL and expiry (EXPIRE, TTL, PERSIST)
- KEYS vs SCAN (production safe patterns)
- DEL and UNLINK
- EXISTS

### Module 4: Caching Patterns
- Cache-aside pattern
- Cache invalidation strategies
- TTL-based expiry
- Cache stampede prevention
- Cache warming

### Module 5: Use Cases in Production
- Session storage
- Rate limiting with Redis
- Distributed locks (SET NX with TTL)
- Job queue basics (BullMQ)
- Pub/Sub pattern (PUBLISH, SUBSCRIBE)

### Module 6: Redis in Node.js / NestJS
- ioredis setup and configuration
- Connection pooling
- @nestjs/cache-manager with Redis adapter
- BullMQ for background jobs
- Error handling and reconnection

---

## 17. WebSockets (Socket.IO)

### Module 1: WebSocket Fundamentals
- WebSocket vs HTTP
- Full-duplex communication
- WebSocket handshake
- When to use WebSockets vs polling vs SSE

### Module 2: Socket.IO Basics
- Socket.IO vs native WebSocket
- Server setup (with Node.js / Express)
- Client setup
- Connection and disconnection events
- Socket ID

### Module 3: Events & Messaging
- Emitting events (emit)
- Listening to events (on)
- Custom event names
- Sending data with events
- Acknowledgements (callbacks)

### Module 4: Rooms & Namespaces
- Joining and leaving rooms
- Emitting to a room
- Namespaces
- Broadcast vs unicast
- socket.to() vs io.to()

### Module 5: Socket.IO with NestJS
- @nestjs/websockets Gateway
- @SubscribeMessage
- Emitting from services
- Guards in gateways
- Socket.IO adapter

### Module 6: Authentication & Security
- Authenticating WebSocket connections (JWT in handshake)
- Middleware for auth
- Rate limiting connections
- Handling disconnection and cleanup

### Module 7: Scaling WebSockets
- Socket.IO Redis adapter
- Sticky sessions concept
- Horizontal scaling considerations
- Graceful shutdown

---

## 18. Docker

### Module 1: Fundamentals
- Containers vs virtual machines
- Docker architecture (client, daemon, registry)
- Images vs containers
- Docker Hub
- Docker Desktop

### Module 2: Docker CLI Basics
- `docker pull`, `docker run`
- `docker ps`, `docker stop`, `docker rm`
- `docker images`, `docker rmi`
- `docker exec -it`
- `docker logs`
- Port mapping (-p)
- Volume mounting (-v)

### Module 3: Dockerfile
- FROM, RUN, COPY, ADD
- WORKDIR, EXPOSE, CMD, ENTRYPOINT
- ENV and ARG
- Layer caching
- `.dockerignore`

### Module 4: Multi-Stage Builds
- Multi-stage build syntax
- Builder stage vs production stage
- Reducing final image size
- Node.js multi-stage example

### Module 5: Docker Compose
- `docker-compose.yml` structure
- Services, networks, volumes
- `depends_on`
- Environment variables in compose
- `docker compose up/down/build/logs`
- Named volumes

### Module 6: Networking
- Bridge networks
- Host networking
- Service name DNS resolution in compose
- Exposing ports vs internal ports

### Module 7: Volumes & Data Persistence
- Anonymous volumes
- Named volumes
- Bind mounts
- Volume backup and restore concepts

### Module 8: Production Patterns
- Non-root user in containers
- Health checks in Dockerfile
- Environment-based config
- Secrets in Docker
- Resource limits

### Module 9: Docker in CI/CD
- Building images in GitHub Actions
- Caching Docker layers in CI
- Pushing to registry from CI
- Deploying with Docker in CD pipeline

---

## 19. CI/CD (GitHub Actions)

### Module 1: Concepts
- CI vs CD vs CD (continuous delivery vs deployment)
- Pipeline stages (build, test, deploy)
- Triggers and automation
- GitHub Actions vs alternatives

### Module 2: Workflow Basics
- `.github/workflows/` directory
- YAML syntax
- `on` trigger types (push, pull_request, schedule, workflow_dispatch)
- `jobs` and `steps`
- `runs-on`

### Module 3: Actions & Steps
- `uses` (third-party actions)
- `run` (shell commands)
- `actions/checkout`
- `actions/setup-node`
- Action versions and pinning

### Module 4: Environment & Secrets
- Repository secrets
- Environment secrets
- `env` in workflows
- `${{ secrets.SECRET_NAME }}`
- Environment files

### Module 5: Job Strategies
- `needs` (job dependencies)
- Matrix strategy
- `if` conditions
- Job outputs and artifact passing
- `continue-on-error`
- Timeouts

### Module 6: Testing & Linting Workflows
- Running tests in CI
- Linting with ESLint
- Type checking with TypeScript
- Code coverage reporting
- PR status checks

### Module 7: Docker Build & Push Workflow
- Building Docker images in Actions
- Layer caching (`cache-from`, `cache-to`)
- Pushing to GitHub Container Registry
- Tagging with git SHA or version

### Module 8: Deployment Workflows
- Deploy to Vercel via CLI
- Deploy to Railway
- Environment-based deploy (staging vs production)
- Rollback patterns
- Notifications on failure (Slack, email)

---

## 20. Deployment

### Module 1: Deployment Concepts
- Environments (local, staging, production)
- Zero-downtime deployment
- Environment parity

### Module 2: DNS & Domains
- Domain registrar and DNS provider
- A, CNAME, TXT records
- DNS propagation
- Subdomain configuration
- Custom domains
- SSL/TLS certificate basics

### Module 3: Vercel
- Project creation and GitHub integration
- Automatic preview deployments
- Production deployments
- Environment variables on Vercel
- Custom domains
- Vercel Edge Functions
- Deployment logs and analytics

### Module 4: Railway
- Project and service creation
- Deploying Node.js / NestJS apps
- Docker-based deployment on Railway
- PostgreSQL and Redis on Railway
- Environment variables
- Private networking between services
- Custom domains

### Module 5: Environment Variables in Production
- Secrets management in cloud platforms
- Avoiding .env in version control
- Runtime vs build-time variables
- Validation on startup

### Module 6: Logging & Observability
- Centralized logging basics
- Log aggregation services
- Error tracking (Sentry basics)
- Uptime monitoring
- Alerting

### Module 7: Databases in Production
- Managed PostgreSQL (Railway, Supabase, Neon)
- Connection pooling in production
- Database backups
- Migration strategy for production
- Seed data management

### Module 8: Security in Production
- HTTPS enforcement
- HTTP security headers
- Environment isolation
- Least privilege access
- Secrets rotation basics

### Module 9: Monitoring & Maintenance
- Health check endpoints
- Uptime monitoring (Better Uptime, UptimeRobot)
- Performance monitoring basics
- Incident response basics
- Deployment rollback process
