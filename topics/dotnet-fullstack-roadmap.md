# .NET Full Stack Developer Roadmap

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
- BEM naming convention (brief overview)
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

### Module 11: Enums & Const Assertions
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

## 7. Tailwind CSS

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

## 8. C#

### Module 1: Introduction & Setup
- .NET ecosystem overview
- C# vs other languages (brief)
- Installing .NET SDK
- dotnet CLI basics
- Creating a console application
- Project structure

### Module 2: Variables & Data Types
- Value types vs reference types
- Primitive types (int, long, double, float, decimal, bool, char, byte)
- string type
- object type
- var keyword and type inference
- Nullable types (int?, string?)
- Null-coalescing operator (??, ??=)

### Module 3: Operators
- Arithmetic operators
- Comparison operators
- Logical operators
- Bitwise operators (overview)
- Assignment operators
- Null-conditional operator (?.)
- Pattern matching with is

### Module 4: Control Flow
- if / else if / else
- switch statements
- switch expressions
- for loop
- while and do-while
- foreach loop
- break, continue, return

### Module 5: Methods
- Method declaration and return types
- Parameters and arguments
- Optional parameters (default values)
- Named arguments
- ref and out parameters
- params keyword
- Method overloading
- Expression-bodied methods

### Module 6: Object-Oriented Programming
- Classes and objects
- Constructors (primary constructors in C# 12)
- Access modifiers (public, private, protected, internal)
- Instance vs static members
- Inheritance (: base class)
- Method overriding (virtual, override)
- Abstract classes and methods
- sealed classes
- Object initializers

### Module 7: Properties
- Auto-implemented properties
- Getters and setters
- Read-only properties
- Init-only setters (init)
- Computed properties

### Module 8: Interfaces
- Interface declaration
- Implementing interfaces
- Explicit interface implementation
- Interface inheritance
- Default interface methods (C# 8+)
- When to use interfaces vs abstract classes

### Module 9: Records & Structs
- record types (positional and nominal)
- Record immutability and with expressions
- record struct
- struct vs class differences
- When to use records
- Value equality with records

### Module 10: Collections
- Arrays (single and multi-dimensional)
- List<T>
- Dictionary<TKey, TValue>
- HashSet<T>
- Queue<T> and Stack<T>
- IEnumerable<T>
- ICollection<T>
- IList<T>
- Collection initialization syntax
- Span<T> overview

### Module 11: LINQ
- What is LINQ
- Method syntax vs query syntax
- Where, Select, SelectMany
- OrderBy, OrderByDescending, ThenBy
- GroupBy
- Join and GroupJoin
- First, FirstOrDefault, Single, SingleOrDefault
- Any, All, Count
- Sum, Min, Max, Average
- Take, Skip, TakeWhile, SkipWhile
- Distinct, Union, Intersect, Except
- ToList, ToArray, ToDictionary
- Deferred vs immediate execution

### Module 12: Generics
- Generic classes
- Generic methods
- Generic interfaces
- Type constraints (where T : class, new(), interface)
- Covariance and contravariance (overview)
- Common generic patterns

### Module 13: Delegates & Events
- delegate keyword
- Func<> and Action<>
- Predicate<>
- Multicast delegates
- Event keyword
- EventHandler and EventArgs
- Lambda expressions
- Closures in lambdas

### Module 14: Exception Handling
- try / catch / finally
- Exception types hierarchy
- Custom exceptions
- throw vs throw ex
- When to catch vs propagate
- Global exception handling patterns

### Module 15: File I/O
- File and Directory classes
- Reading and writing text files
- StreamReader and StreamWriter
- Async file operations (ReadAllTextAsync, WriteAllTextAsync)
- Path class
- FileInfo and DirectoryInfo

### Module 16: Async/Await & Tasks
- Task and Task<T>
- async / await
- ConfigureAwait
- Task.Run
- Task.WhenAll, Task.WhenAny
- CancellationToken
- ValueTask
- Avoiding async pitfalls (deadlocks, fire-and-forget)

### Module 17: Dependency Injection
- DI concepts (constructor injection)
- Service lifetimes (Singleton, Scoped, Transient)
- IServiceCollection and IServiceProvider
- Registering services
- Injecting services
- Interface-based DI patterns

### Module 18: Attributes
- Built-in attributes ([Obsolete], [Required], [Serializable])
- Custom attributes
- Attribute targets
- Retrieving attributes at runtime

### Module 19: Reflection (Overview)
- typeof and GetType()
- Type information at runtime
- Getting properties, methods, constructors
- Invoking methods via reflection
- When and when not to use reflection

### Module 20: Logging
- ILogger<T>
- Log levels (Trace, Debug, Information, Warning, Error, Critical)
- Structured logging
- Logging with Microsoft.Extensions.Logging
- Serilog basics

### Module 21: Unit Testing with xUnit
- xUnit setup
- [Fact] and [Theory]
- Arrange-Act-Assert pattern
- Assert methods
- [InlineData] and [MemberData]
- Mocking with Moq
- Testing services and repositories
- Test naming conventions

### Module 22: Modern C# Features
- Pattern matching (switch expressions, property patterns, positional patterns)
- Top-level statements
- Global usings
- File-scoped namespaces
- Raw string literals
- List patterns
- Required members (C# 11)
- Primary constructors (C# 12)
- Collection expressions (C# 12)
- Nullable reference types

---

## 9. .NET

### Module 1: .NET Runtime & SDK
- .NET vs .NET Framework (historical context)
- .NET 8/9 LTS
- CLR (Common Language Runtime) overview
- JIT compilation
- SDK vs Runtime
- Runtimes (Core, Mono, NativeAOT overview)

### Module 2: .NET CLI
- `dotnet new` (templates)
- `dotnet build`
- `dotnet run`
- `dotnet publish`
- `dotnet test`
- `dotnet add package`
- `dotnet restore`

### Module 3: Project Structure
- .csproj file structure
- Solution files (.sln)
- Multi-project solutions
- Project references
- Output types (console, library, web)

### Module 4: NuGet
- What is NuGet
- Package.json vs .csproj
- Adding and removing packages
- NuGet.org
- Package versioning
- Private feeds

### Module 5: Configuration
- appsettings.json
- appsettings.{Environment}.json
- IConfiguration interface
- ConfigurationBuilder
- Environment variable overrides

### Module 6: Dependency Injection
- Built-in DI container
- IServiceCollection
- Service lifetimes (Singleton, Scoped, Transient)
- IServiceProvider
- DI in console apps vs web apps

### Module 7: Logging
- Microsoft.Extensions.Logging
- ILogger<T>
- Log providers (Console, Debug, File)
- Serilog integration
- Structured logging

### Module 8: Options Pattern
- IOptions<T>
- IOptionsSnapshot<T>
- IOptionsMonitor<T>
- Binding config sections to POCOs
- Validation with DataAnnotations

---

## 10. ASP.NET Core

### Module 1: Project Structure
- ASP.NET Core project anatomy
- Program.cs (minimal hosting model)
- WebApplication and WebApplicationBuilder
- launchSettings.json
- appsettings.json in web context

### Module 2: Middleware
- Request pipeline concept
- Built-in middleware
- app.Use, app.Run, app.Map
- Custom middleware
- Middleware ordering

### Module 3: Routing
- Conventional routing
- Attribute routing
- Route templates and constraints
- Route parameters
- MapControllers vs MapGet/MapPost

### Module 4: Controllers
- ControllerBase vs Controller
- [ApiController] attribute
- Action methods
- Route attributes on controllers and actions
- Returning IActionResult vs ActionResult<T>
- ProducesResponseType

### Module 5: Minimal APIs
- MapGet, MapPost, MapPut, MapDelete
- Route parameters and query strings
- Returning results (Results.Ok, Results.NotFound, etc.)
- Grouping with MapGroup
- Filters on minimal APIs
- When to use Minimal APIs vs Controllers

### Module 6: Model Binding
- Binding from route, query, body, header, form
- [FromRoute], [FromQuery], [FromBody], [FromHeader], [FromForm]
- Custom model binders
- Complex type binding

### Module 7: Validation
- Data Annotations ([Required], [Range], [StringLength], [EmailAddress])
- ModelState validation
- Automatic 400 responses with [ApiController]
- FluentValidation integration
- Custom validation attributes

### Module 8: Dependency Injection
- Service registration in Program.cs
- Constructor injection in controllers
- Scoped services in HTTP requests
- IHttpContextAccessor
- Keyed services (.NET 8)

### Module 9: Configuration
- IConfiguration in web context
- Strongly-typed config with Options pattern
- Environment-specific settings
- User Secrets (development)
- Secret management in production

### Module 10: Environment Variables
- ASPNETCORE_ENVIRONMENT
- Development, Staging, Production
- IWebHostEnvironment
- Conditional middleware per environment

### Module 11: Filters
- Action filters
- Authorization filters
- Exception filters
- Result filters
- IActionFilter and IAsyncActionFilter
- Global filters

### Module 12: Exception Handling
- UseExceptionHandler middleware
- ProblemDetails (RFC 7807)
- Custom exception middleware
- IExceptionHandler (.NET 8)
- Validation error responses

### Module 13: File Uploads
- IFormFile
- Multiple file uploads
- File size and type validation
- Saving to disk vs cloud storage
- Streaming large files

### Module 14: Static Files
- UseStaticFiles middleware
- wwwroot folder
- Default files
- Custom static file options

### Module 15: Background Services
- IHostedService
- BackgroundService base class
- Scoped services in background tasks
- Periodic background tasks
- Worker services

### Module 16: Health Checks
- AddHealthChecks()
- MapHealthChecks()
- Custom health checks
- Database health checks
- Health check UI

### Module 17: Logging
- Built-in logging in ASP.NET Core
- Request logging
- Serilog with ASP.NET Core
- Log enrichment
- Filtering log levels per category

### Module 18: Swagger / OpenAPI
- Swashbuckle setup
- Swagger UI
- XML comments in docs
- Annotating with [ProducesResponseType]
- Bearer token auth in Swagger
- NSwag alternative

---

## 11. Entity Framework Core

### Module 1: Setup & Overview
- What is EF Core
- EF Core vs Dapper
- Installing EF Core packages
- Database providers (SQL Server, PostgreSQL, SQLite)
- Code-First vs Database-First

### Module 2: DbContext
- Creating a DbContext
- DbContextOptions
- Registering DbContext with DI
- DbContext lifetime (Scoped)
- Disposing DbContext

### Module 3: DbSet & Models
- DbSet<T> properties
- Entity classes
- Configuring primary keys
- Configuring column names and types
- Table and column mapping

### Module 4: Relationships
- One-to-many (navigation properties and foreign keys)
- Many-to-many (implicit and explicit join table)
- One-to-one
- Required vs optional relationships
- Self-referencing relationships

### Module 5: Data Annotations
- [Key], [Required], [MaxLength], [MinLength]
- [Column], [Table]
- [ForeignKey]
- [NotMapped]
- [ConcurrencyCheck]

### Module 6: Fluent API
- OnModelCreating override
- HasKey, HasIndex
- HasRequired, HasOptional
- HasMany, WithMany, HasOne, WithOne
- HasForeignKey
- Property configuration (IsRequired, HasMaxLength, HasDefaultValue)
- Owned entities

### Module 7: Migrations
- `dotnet ef migrations add`
- `dotnet ef database update`
- `dotnet ef migrations remove`
- Migration files anatomy
- Applying migrations at startup
- Production migration strategy
- Seeding data with migrations

### Module 8: LINQ Queries
- Basic CRUD (Add, Update, Remove, SaveChanges)
- Querying with Where, Select, OrderBy
- Async queries (ToListAsync, FirstOrDefaultAsync, etc.)
- Projections with Select
- Filtering on related data

### Module 9: Eager & Lazy Loading
- Eager loading with Include and ThenInclude
- Explicit loading (Load)
- Lazy loading (proxies)
- Choosing the right loading strategy
- N+1 problem awareness

### Module 10: Transactions
- Implicit transactions (SaveChanges)
- Explicit transactions (BeginTransactionAsync)
- SavepointAsync
- Distributed transactions (overview)

### Module 11: Pagination
- Skip and Take
- Cursor-based pagination
- Counting total records
- Returning paginated results

### Module 12: Optimistic Concurrency
- [ConcurrencyCheck]
- [Timestamp] / RowVersion
- Handling DbUpdateConcurrencyException

### Module 13: Raw SQL & Stored Procedures
- FromSqlRaw and FromSqlInterpolated
- ExecuteSqlRawAsync
- Stored procedure execution
- When to use raw SQL

### Module 14: Performance Optimization
- AsNoTracking for read-only queries
- Compiled queries
- Avoiding N+1 queries
- Batch operations (EF Core 7+)
- Query splitting
- Index configuration via Fluent API

### Module 15: Advanced Features
- Global query filters
- Soft deletes with query filters
- Value converters
- Owned entity types
- Table splitting
- EF Core interceptors

---

## 12. Authentication & Authorization

### Module 1: Fundamentals
- Authentication vs authorization
- Token-based vs session-based auth
- Stateless authentication with JWTs
- HTTPS requirement

### Module 2: ASP.NET Core Identity
- Identity setup and configuration
- IdentityUser and IdentityRole
- UserManager<T> and RoleManager<T>
- Password hashing
- User registration and login flow
- Custom Identity user properties

### Module 3: JWT Authentication
- JWT structure (header, payload, signature)
- Signing algorithms (HS256, RS256)
- Generating JWTs
- Configuring JWT middleware
- Validating tokens (issuer, audience, expiry)
- Bearer token in requests

### Module 4: Refresh Tokens
- Refresh token concept
- Storing refresh tokens in DB
- Token rotation
- Refresh endpoint implementation
- Revoking refresh tokens

### Module 5: OAuth 2.0
- OAuth 2.0 flows
- Authorization Code flow with PKCE
- Client Credentials flow (service-to-service)
- Scopes and permissions
- State parameter (CSRF prevention)
- Redirect URIs

### Module 6: OpenID Connect
- OIDC vs OAuth 2.0
- ID token and claims
- UserInfo endpoint
- Google and GitHub login integration

### Module 7: Role-Based Access Control
- [Authorize] attribute
- Role-based authorization ([Authorize(Roles = "Admin")])
- Claims-based authorization
- Policy-based authorization (AddPolicy)
- IAuthorizationHandler and IAuthorizationRequirement

### Module 8: Claims & Policies
- ClaimsPrincipal and ClaimsIdentity
- Adding custom claims to JWT
- Claim-based policies
- Resource-based authorization

### Module 9: Protecting Endpoints
- [Authorize] on controllers and actions
- AllowAnonymous
- Middleware-level auth
- Minimal API auth
- Role and policy checks in code

### Module 10: Security Best Practices
- HTTPS enforcement
- httpOnly cookies
- CSRF protection
- XSS prevention
- Brute-force protection and rate limiting
- Account enumeration prevention

---

## 13. REST API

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
- Error response format (ProblemDetails)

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
- CORS configuration in ASP.NET Core
- Rate limiting
- Input validation
- OWASP API Security Top 10 awareness

### Module 8: Documentation & Testing
- OpenAPI / Swagger
- Documenting endpoints
- Request/response schemas
- Authentication in docs
- Postman collections
- API testing with Postman / HTTP files

### Module 9: Best Practices
- Consistent error format
- Meaningful status codes
- API response consistency
- Deprecation strategy
- Backward compatibility

---

## 14. SQL Server

### Module 1: Fundamentals
- Relational database concepts
- SQL Server vs other databases
- SQL Server Management Studio (SSMS)
- Azure Data Studio
- Connecting to SQL Server

### Module 2: Data Types
- Integer types (int, bigint, smallint, tinyint)
- Text types (varchar, nvarchar, char, text)
- Numeric, decimal, float, real
- bit (boolean)
- datetime, datetime2, date, time, datetimeoffset
- uniqueidentifier (GUID)
- varbinary

### Module 3: DDL — Schema Design
- CREATE TABLE
- ALTER TABLE
- DROP TABLE
- Constraints (NOT NULL, UNIQUE, CHECK, DEFAULT)
- PRIMARY KEY and FOREIGN KEY
- ON DELETE (CASCADE, SET NULL, RESTRICT)
- Schemas in SQL Server

### Module 4: DML — CRUD
- INSERT (single and multi-row, OUTPUT clause)
- SELECT (basic to complex)
- UPDATE (with WHERE, with OUTPUT)
- DELETE (with WHERE)
- MERGE (upsert)

### Module 5: Querying
- WHERE clause and operators
- AND, OR, NOT
- LIKE and wildcards
- IN, BETWEEN
- IS NULL, IS NOT NULL
- TOP and OFFSET/FETCH
- ORDER BY (ASC, DESC, NULLS LAST)

### Module 6: Joins
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN
- SELF JOIN
- CROSS JOIN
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
- Recursive CTEs
- Views (CREATE VIEW)
- Indexed views overview

### Module 9: Indexes
- Why indexes matter
- Clustered vs non-clustered indexes
- CREATE INDEX, DROP INDEX
- Unique indexes
- Composite indexes
- Covering indexes (INCLUDE)
- EXPLAIN / Execution plans
- When not to index

### Module 10: Stored Procedures & Functions
- Creating stored procedures
- Input and output parameters
- Scalar functions
- Table-valued functions
- When to use stored procedures vs application logic

### Module 11: Transactions
- BEGIN TRANSACTION, COMMIT, ROLLBACK
- SAVEPOINT
- Isolation levels (READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE, SNAPSHOT)
- Deadlocks and prevention

### Module 12: Window Functions
- ROW_NUMBER, RANK, DENSE_RANK
- LEAD, LAG
- SUM OVER, AVG OVER
- PARTITION BY
- ROWS BETWEEN

### Module 13: JSON Support
- FOR JSON (AUTO, PATH)
- OPENJSON
- JSON_VALUE, JSON_QUERY
- Querying JSON data

### Module 14: Security & Permissions
- Logins vs users
- Roles (db_datareader, db_datawriter)
- GRANT, REVOKE, DENY
- Row-level security basics
- Schema-based permission management

### Module 15: Performance & Maintenance
- Query execution plans
- Index fragmentation and rebuilding
- Statistics and STATISTICS IO
- Query hints (overview)
- Connection pooling
- Database backups (FULL, DIFFERENTIAL, LOG)

---

## 15. Redis

### Module 1: Fundamentals
- What Redis is and why use it
- In-memory vs persistent storage
- Redis vs Memcached
- Redis data model (key-value)
- Connecting to Redis from .NET (StackExchange.Redis)

### Module 2: Core Data Structures
- Strings (SET, GET, MSET, MGET, INCR, DECR)
- Lists (LPUSH, RPUSH, LRANGE, LPOP, RPOP)
- Hashes (HSET, HGET, HGETALL, HDEL)
- Sets (SADD, SMEMBERS, SISMEMBER, SINTER, SUNION)
- Sorted Sets (ZADD, ZRANGE, ZRANK, ZREM)

### Module 3: Key Management
- Key naming conventions
- TTL and expiry (EXPIRE, TTL, PERSIST)
- KEYS vs SCAN (production-safe patterns)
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
- Pub/Sub pattern (PUBLISH, SUBSCRIBE)
- Leaderboards with Sorted Sets

### Module 6: Redis in .NET / ASP.NET Core
- StackExchange.Redis setup
- IDistributedCache integration
- Output caching with Redis (.NET 8)
- IConnectionMultiplexer
- Error handling and reconnection

### Module 7: Job Queues
- Background job concepts
- Hangfire with Redis
- Reliable queuing patterns
- Job retry and failure handling

### Module 8: Performance & Persistence
- RDB vs AOF persistence
- Memory management
- Eviction policies (LRU, LFU, volatile-*)
- Redis Cluster overview
- Monitoring with Redis INFO

---

## 16. SignalR

### Module 1: Fundamentals
- What is SignalR
- WebSocket vs SSE vs Long Polling
- SignalR transport negotiation
- When to use SignalR vs plain WebSockets

### Module 2: Hub Setup
- Creating a Hub class
- Registering SignalR in Program.cs
- MapHub endpoint
- Hub context and lifetime

### Module 3: Real-Time Messaging
- Calling client methods from the server (Clients.All, Clients.Caller)
- Receiving messages from clients (Hub methods)
- Strongly-typed hubs (IHubContext<THub, TClient>)
- Returning values from hub methods

### Module 4: Groups
- Adding and removing connections from groups
- Sending to a group (Clients.Group)
- Use cases for groups (chat rooms, notifications)
- Removing users from groups on disconnect

### Module 5: Authentication in SignalR
- Passing JWT in query string or header
- [Authorize] on hubs
- Accessing user identity in hub methods
- Secure connection handling

### Module 6: Notifications & Events
- Server-to-client push notifications
- Broadcasting from services using IHubContext
- Notification patterns (user-specific, broadcast)
- Real-time dashboard patterns

### Module 7: Connection Lifecycle
- OnConnectedAsync
- OnDisconnectedAsync
- Connection IDs
- Reconnection handling on client

### Module 8: Scaling Basics
- SignalR Redis backplane
- Azure SignalR Service overview
- Sticky sessions concept
- Horizontal scaling considerations

---

## 17. Docker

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

### Module 4: Dockerizing ASP.NET Core
- Base images (mcr.microsoft.com/dotnet/aspnet, dotnet/sdk)
- Build and runtime image separation
- Publishing .NET app for Docker
- Environment variable configuration in containers
- Health checks in Docker

### Module 5: Multi-Stage Builds
- Multi-stage build syntax
- Builder stage vs production stage
- Reducing final image size
- .NET multi-stage example

### Module 6: Docker Compose
- `docker-compose.yml` structure
- Services, networks, volumes
- `depends_on`
- Environment variables in compose
- `docker compose up/down/build/logs`
- Named volumes
- Composing ASP.NET Core + SQL Server + Redis

### Module 7: Networking
- Bridge networks
- Host networking
- Service name DNS resolution in compose
- Exposing ports vs internal ports

### Module 8: Volumes & Data Persistence
- Anonymous volumes
- Named volumes
- Bind mounts
- Volume backup concepts

### Module 9: Production Patterns
- Non-root user in containers
- Health checks in Dockerfile
- Environment-based config
- Secrets in Docker
- Resource limits

### Module 10: Container Registry
- Docker Hub
- GitHub Container Registry (ghcr.io)
- Azure Container Registry (ACR)
- Tagging images (latest, git SHA, semver)
- Pushing and pulling from registries

### Module 11: Docker in CI/CD
- Building images in GitHub Actions
- Caching Docker layers in CI
- Pushing to registry from CI
- Deploying with Docker in CD pipeline

### Module 12: Docker Best Practices
- Minimal base images (alpine variants)
- One process per container
- Externalize configuration
- Logging to stdout/stderr
- Image scanning for vulnerabilities

---

## 18. CI/CD (GitHub Actions)

### Module 1: Concepts
- CI vs CD (continuous delivery vs deployment)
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
- `actions/setup-dotnet`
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

### Module 6: .NET Build & Test Workflows
- Restoring NuGet packages
- Building with `dotnet build`
- Running tests with `dotnet test`
- Code coverage reporting
- PR status checks

### Module 7: Docker Build & Push Workflow
- Building Docker images in Actions
- Layer caching (`cache-from`, `cache-to`)
- Pushing to GitHub Container Registry
- Tagging with git SHA or version

### Module 8: Deployment Workflows
- Deploy to Azure App Service
- Deploy to Railway
- Environment-based deploy (staging vs production)
- Rollback patterns
- Notifications on failure

---

## 19. Deployment

### Module 1: Deployment Concepts
- Environments (local, staging, production)
- Zero-downtime deployment
- Environment parity
- Blue-green deployment overview
- Rolling deployments overview

### Module 2: DNS & Domains
- Domain registrar and DNS provider
- A, CNAME, TXT records
- DNS propagation
- Subdomain configuration
- Custom domains
- SSL/TLS certificate basics

### Module 3: Azure App Service
- App Service overview
- Deploying ASP.NET Core to App Service
- App Service plans
- Deployment slots (staging vs production swap)
- Environment variables in Azure
- Custom domains and SSL

### Module 4: Docker-Based Deployment
- Azure App Service with Docker
- Railway with Docker
- Container-based deployment flow
- Environment variables in containers
- Health checks in production

### Module 5: Railway
- Project and service creation
- Deploying ASP.NET Core apps
- Docker-based deployment on Railway
- SQL Server / PostgreSQL on Railway
- Redis on Railway
- Private networking between services
- Custom domains

### Module 6: Environment Variables in Production
- Secrets management in cloud platforms
- Avoiding .env in version control
- Runtime vs build-time variables
- Validation on startup

### Module 7: Databases in Production
- Managed SQL Server (Azure SQL)
- Connection pooling in production
- Database backups
- Migration strategy for production
- Connection string management

### Module 8: Logging & Observability
- Centralized logging (Azure Monitor, Application Insights)
- Structured logging in production
- Error tracking (Sentry basics)
- Uptime monitoring
- Alerting

### Module 9: Security in Production
- HTTPS enforcement
- HTTP security headers
- Environment isolation
- Least privilege access
- Secrets rotation basics

### Module 10: Monitoring & Maintenance
- Health check endpoints
- Uptime monitoring (Better Uptime, UptimeRobot)
- Application performance monitoring
- Incident response basics
- Deployment rollback process
