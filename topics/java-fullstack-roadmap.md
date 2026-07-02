# Java Full Stack Developer — Master Learning Roadmap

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
- BEM naming convention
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
- IntersectionObserver
- History API

### Module 15: Timers & Scheduling
- setTimeout and clearTimeout
- setInterval and clearInterval
- requestAnimationFrame
- Debounce and throttle patterns

### Module 16: Iterables & Generators
- Iterables and the iterator protocol
- for...of loop
- Generator functions basics

### Module 17: JavaScript Runtime
- Call stack
- Event loop
- Task queue vs microtask queue
- Understanding async execution order

### Module 18: Modern JavaScript Tooling
- npm and package.json
- Bundlers (Vite basics)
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
- GitHub Actions basics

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
- Vite + React setup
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

### Module 14: Component Patterns
- Compound components
- Controlled vs uncontrolled patterns
- Headless components

### Module 15: Error Handling & Code Splitting
- Error boundaries
- React.lazy
- Suspense basics

### Module 16: Routing
- React Router v6 setup
- Route, Routes, Link
- useNavigate, useParams, useLocation
- Nested routes
- Protected routes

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
- Installation (Vite, standalone)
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

## 8. Java

### Module 1: Language Foundations
- JDK vs JRE vs JVM
- Compiling and running Java programs
- main method
- Primitive types (int, long, double, boolean, char, byte, short, float)
- Variables and constants (final)
- Type casting (implicit and explicit)
- Operators (arithmetic, relational, logical, bitwise, ternary)

### Module 2: Strings
- String class and immutability
- String methods (length, charAt, substring, indexOf, contains, replace, toUpperCase, toLowerCase, trim, strip, split)
- String comparison (equals, equalsIgnoreCase, compareTo)
- StringBuilder and StringBuffer
- String.format and formatted()
- Text blocks

### Module 3: Control Flow
- if / else / else if
- switch statement
- Switch expressions (arrow syntax)
- for, while, do-while loops
- break, continue, labeled breaks
- Pattern matching in switch (Java 21)

### Module 4: Arrays
- Single-dimensional arrays
- Multi-dimensional arrays
- Array traversal and manipulation
- Arrays utility class (sort, fill, copyOf, binarySearch)
- Varargs

### Module 5: Object-Oriented Programming — Basics
- Classes and objects
- Fields and methods
- Constructors (default, parameterized, overloaded)
- `this` keyword
- Access modifiers (public, private, protected, package-private)
- Encapsulation and getters/setters
- static fields and methods
- Instance vs class members

### Module 6: Object-Oriented Programming — Intermediate
- Inheritance (extends)
- Method overriding (@Override)
- `super` keyword
- Abstract classes
- Interfaces (default and static methods)
- Multiple interface implementation
- Polymorphism (compile-time and runtime)

### Module 7: Object-Oriented Programming — Advanced
- Inner classes (static nested, inner, local, anonymous)
- Sealed classes
- Records
- Enums (fields, methods, constructors)
- Object class methods (equals, hashCode, toString)
- Instanceof pattern matching

### Module 8: Exception Handling
- Exception hierarchy (Throwable, Error, Exception)
- Checked vs unchecked exceptions
- try / catch / finally
- try-with-resources
- Multi-catch
- throw and throws
- Custom exceptions
- Best practices (never swallow exceptions)

### Module 9: Generics
- Generic classes
- Generic methods
- Bounded type parameters (extends, super)
- Wildcards (?, ? extends, ? super)
- Type erasure
- Generic interfaces

### Module 10: Collections Framework
- Collection hierarchy (Iterable, Collection, List, Set, Queue, Map)
- ArrayList vs LinkedList
- HashSet, LinkedHashSet, TreeSet
- HashMap, LinkedHashMap, TreeMap
- ArrayDeque
- PriorityQueue
- Collections utility class
- Choosing the right collection

### Module 11: Iterators & Enhanced For Loop
- Iterator interface
- ListIterator
- Enhanced for loop
- Iterable implementation
- fail-fast vs fail-safe iterators

### Module 12: Lambda Expressions & Functional Interfaces
- Lambda syntax
- Functional interfaces (@FunctionalInterface)
- Built-in functional interfaces (Function, Predicate, Consumer, Supplier, BiFunction, UnaryOperator, BinaryOperator)
- Method references (static, instance, constructor)
- Capturing variables (effectively final)

### Module 13: Streams API
- Stream pipeline (source, intermediate, terminal)
- Creating streams (of, from collections, generate, iterate)
- Intermediate operations (filter, map, flatMap, distinct, sorted, peek, limit, skip)
- Terminal operations (collect, forEach, reduce, count, findFirst, findAny, anyMatch, allMatch, noneMatch, min, max)
- Collectors (toList, toSet, toMap, groupingBy, partitioningBy, joining)
- Parallel streams (basics and caveats)
- Optional integration

### Module 14: Optional
- Creating Optional (of, ofNullable, empty)
- Checking presence (isPresent, isEmpty)
- Retrieving values (get, orElse, orElseGet, orElseThrow)
- Transforming (map, flatMap, filter)
- ifPresent and ifPresentOrElse

### Module 15: Date & Time API
- LocalDate, LocalTime, LocalDateTime
- ZonedDateTime and ZoneId
- Instant and Duration
- Period
- DateTimeFormatter
- Parsing and formatting
- Converting legacy Date to modern API

### Module 16: File I/O & NIO
- Path and Paths
- Files utility class (readAllLines, readString, write, copy, move, delete)
- File walking (Files.walk, Files.list)
- BufferedReader and BufferedWriter
- Serialization basics

### Module 17: Multithreading & Concurrency
- Thread class and Runnable
- Thread lifecycle
- synchronized keyword
- volatile keyword
- Executor framework (Executors, ExecutorService, Future)
- Callable
- CompletableFuture (thenApply, thenCompose, thenCombine, exceptionally, allOf, anyOf)
- Thread safety and race conditions
- Locks (ReentrantLock)
- Concurrent collections (ConcurrentHashMap, CopyOnWriteArrayList, BlockingQueue)
- Atomic classes (AtomicInteger, AtomicReference)
- Deadlock prevention

### Module 18: Java Memory Model & JVM
- Stack vs heap
- Garbage collection overview (G1, ZGC)
- Object lifecycle and GC roots
- Strong, weak, soft, phantom references (overview)
- JVM flags basics (-Xmx, -Xms)
- ClassLoader basics

### Module 19: Java Modules (JPMS Basics)
- Module declaration (module-info.java)
- requires, exports
- Named vs unnamed modules
- Practical impact on classpath vs module path

### Module 20: Modern Java Features (Java 17–21)
- Sealed classes and interfaces
- Records
- Pattern matching for instanceof
- Switch expressions
- Text blocks
- Structured concurrency (overview)
- Virtual threads (Project Loom basics)

### Module 21: Testing with JUnit 5
- JUnit 5 annotations (@Test, @BeforeEach, @AfterEach, @BeforeAll, @AfterAll)
- Assertions (assertEquals, assertThrows, assertAll)
- Parameterized tests
- Mockito basics (mock, when, verify)
- Test coverage concepts

---

## 9. Maven

### Module 1: Fundamentals
- What Maven is and why use it
- Maven vs Gradle
- Project Object Model (pom.xml)
- Maven coordinates (groupId, artifactId, version)
- Maven Central Repository

### Module 2: Project Structure
- Standard directory layout
- src/main/java, src/main/resources
- src/test/java, src/test/resources
- target directory

### Module 3: Lifecycle & Phases
- Build lifecycles (default, clean, site)
- Key phases (validate, compile, test, package, verify, install, deploy)
- Running phases and goals
- Plugin goals vs lifecycle phases

### Module 4: Dependency Management
- Adding dependencies
- Dependency scope (compile, test, provided, runtime)
- Transitive dependencies
- Dependency exclusions
- BOM (Bill of Materials)
- `dependencyManagement` section
- Dependency version resolution

### Module 5: Plugins & Configuration
- Common plugins (compiler, surefire, failsafe, jar, shade)
- Plugin configuration in pom.xml
- Maven Wrapper (mvnw)

### Module 6: Multi-Module Projects
- Parent POM
- Module declaration
- Inheritance and aggregation
- Shared configuration

---

## 10. Spring Framework

### Module 1: Core Concepts
- Spring Framework overview
- Spring vs Spring Boot
- ApplicationContext
- BeanFactory vs ApplicationContext

### Module 2: Inversion of Control
- IoC principle
- Dependency Injection types (constructor, setter, field)
- Benefits of IoC

### Module 3: Beans
- Bean definition
- Bean scopes (singleton, prototype, request, session)
- Bean lifecycle (init, destroy)
- `@Bean`, `@Component`, `@Service`, `@Repository`, `@Controller`
- Component scanning

### Module 4: Configuration Styles
- XML-based configuration (awareness only)
- Java-based configuration (`@Configuration`, `@Bean`)
- Annotation-based configuration
- `@ComponentScan`

### Module 5: Dependency Injection in Depth
- `@Autowired`
- Constructor injection (preferred)
- `@Qualifier`
- `@Primary`
- `@Value`

### Module 6: Spring AOP
- AOP concepts (aspect, advice, pointcut, join point, weaving)
- `@Aspect`, `@Before`, `@After`, `@Around`, `@AfterReturning`, `@AfterThrowing`
- Pointcut expressions
- Common AOP use cases (logging, transactions)

### Module 7: Spring Events
- ApplicationEvent
- `@EventListener`
- Publishing events
- Async event handling

### Module 8: Validation
- Bean Validation API (JSR-380)
- `@Valid` and `@Validated`
- Common constraints (@NotNull, @NotBlank, @Size, @Email, @Min, @Max, @Pattern)
- Custom validators

### Module 9: Spring Expression Language (SpEL)
- Basic SpEL syntax
- Using SpEL in `@Value`
- Conditional beans with `@ConditionalOnExpression`

### Module 10: Transaction Management
- `@Transactional`
- Propagation levels
- Isolation levels
- Rollback rules
- Declarative vs programmatic transactions

---

## 11. Spring Boot

### Module 1: Introduction
- Spring Boot vs Spring Framework
- Auto-configuration concept
- Spring Initializr
- Project structure
- Running the application

### Module 2: Auto-Configuration
- How auto-configuration works
- `@SpringBootApplication`
- `@EnableAutoConfiguration`
- spring.factories and AutoConfiguration.imports
- Overriding auto-configured beans

### Module 3: Starters
- What starters are
- Common starters (web, data-jpa, security, test, validation, mail, cache)
- Creating a custom starter (overview)

### Module 4: Configuration Properties
- `application.properties` vs `application.yml`
- `@Value`
- `@ConfigurationProperties`
- Type-safe configuration
- Configuration metadata

### Module 5: Profiles
- `@Profile`
- `spring.profiles.active`
- Profile-specific config files
- Multi-document YAML
- Default profile

### Module 6: Logging
- Default logging (Logback)
- Log levels (TRACE, DEBUG, INFO, WARN, ERROR)
- Configuring log levels in properties
- `logback-spring.xml` customization
- MDC (Mapped Diagnostic Context) basics
- Structured logging overview

### Module 7: Validation
- Bean Validation with Spring Boot
- `@Valid` in controllers
- `@Validated` for groups
- Custom constraint annotations
- Validation error handling

### Module 8: Exception Handling
- `@ExceptionHandler`
- `@ControllerAdvice` / `@RestControllerAdvice`
- `ResponseEntityExceptionHandler`
- Custom error response structure
- `ProblemDetail` (RFC 7807)

### Module 9: REST Controllers
- `@RestController`
- `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`
- `@PathVariable`, `@RequestParam`, `@RequestBody`, `@RequestHeader`
- `ResponseEntity`
- HTTP status codes

### Module 10: Actuator
- Spring Boot Actuator setup
- Built-in endpoints (health, info, metrics, env, beans, loggers)
- Customizing health indicators
- Securing actuator endpoints
- Micrometer metrics overview

### Module 11: Testing
- `@SpringBootTest`
- `@WebMvcTest` (slice tests)
- `@DataJpaTest` (slice tests)
- MockMvc
- `@MockBean`
- TestRestTemplate
- Testcontainers integration

### Module 12: Scheduling
- `@EnableScheduling`
- `@Scheduled` (fixedRate, fixedDelay, cron)
- Cron expression syntax
- Async scheduling

### Module 13: Caching
- `@EnableCaching`
- `@Cacheable`, `@CacheEvict`, `@CachePut`
- Cache key configuration
- Redis as cache provider
- TTL configuration

### Module 14: Email
- JavaMailSender
- `@EnableAsync` for async email
- MimeMessage vs SimpleMailMessage
- Thymeleaf email templates

### Module 15: File Upload & Download
- MultipartFile
- Configuring max file size
- Storing files (local vs cloud)
- Streaming downloads with ResponseEntity

### Module 16: Event-Driven Patterns
- ApplicationEventPublisher
- `@TransactionalEventListener`
- Async event processing

### Module 17: Asynchronous Processing
- `@EnableAsync`
- `@Async`
- CompletableFuture return type
- ThreadPoolTaskExecutor configuration

### Module 18: Spring Boot DevTools
- Automatic restart
- LiveReload
- Remote debugging
- Disabling in production

### Module 19: Production Readiness
- Fat JAR packaging
- Externalized configuration
- Graceful shutdown
- Docker integration (layered JARs)
- Health checks for orchestration
- Banner customization and startup optimization

---

## 12. Spring Data JPA (Hibernate)

### Module 1: JPA & ORM Concepts
- ORM concept
- JPA specification vs Hibernate implementation
- EntityManager
- Persistence context
- Entity lifecycle (transient, managed, detached, removed)

### Module 2: Entity Mapping
- `@Entity`, `@Table`
- `@Id`, `@GeneratedValue` strategies (IDENTITY, SEQUENCE, UUID)
- `@Column` (name, nullable, unique, length)
- `@Transient`
- Column defaults
- Basic types mapping

### Module 3: Relationships
- `@OneToOne`
- `@OneToMany` and `@ManyToOne`
- `@ManyToMany`
- `mappedBy`
- Cascade types (PERSIST, MERGE, REMOVE, ALL)
- FetchType (LAZY vs EAGER)
- `@JoinColumn` and `@JoinTable`

### Module 4: Inheritance Mapping
- SINGLE_TABLE strategy
- TABLE_PER_CLASS strategy
- JOINED strategy
- `@DiscriminatorColumn` and `@DiscriminatorValue`
- When to use each strategy

### Module 5: Spring Data Repositories
- JpaRepository interface
- CrudRepository and PagingAndSortingRepository
- Custom repository interfaces
- `@Repository`

### Module 6: Query Methods
- Derived query methods (findBy, countBy, deleteBy, existsBy)
- Keyword reference (And, Or, Between, LessThan, GreaterThan, Like, In, Not, IsNull, OrderBy)
- `@Query` with JPQL
- `@Query` with native SQL
- `@Modifying` with `@Query`

### Module 7: JPQL
- SELECT, FROM, WHERE, JOIN FETCH
- Named parameters (:param) and positional parameters
- Aggregate functions in JPQL
- Subqueries in JPQL
- Named queries (`@NamedQuery`)

### Module 8: Criteria API
- CriteriaBuilder and CriteriaQuery
- Predicates and expressions
- Dynamic query building
- Specifications pattern (`@Specification`)
- JpaSpecificationExecutor

### Module 9: Pagination & Sorting
- Pageable and PageRequest
- Page vs Slice
- Sort and Direction
- Keyset pagination (offset limitations)

### Module 10: Transactions in JPA
- `@Transactional` with Spring Data
- Transaction propagation in repositories
- Read-only transactions
- Rollback on unchecked exceptions
- `@Transactional(readOnly = true)` optimization

### Module 11: Locking
- Optimistic locking (`@Version`)
- Pessimistic locking (`@Lock`, LockModeType)
- Handling OptimisticLockException

### Module 12: Auditing
- `@CreatedDate`, `@LastModifiedDate`
- `@CreatedBy`, `@LastModifiedBy`
- `@EnableJpaAuditing`
- AuditorAware implementation

### Module 13: Performance & N+1 Problem
- N+1 query problem
- JOIN FETCH to avoid N+1
- `@EntityGraph`
- Batch fetching
- Projections (interface and DTO projections)
- `@Query` with constructor expressions

### Module 14: Hibernate-Specific Features
- Second-level cache (overview)
- `@Formula`
- Soft deletes pattern
- UUID as primary key
- `@SQLDelete` and `@Where` for soft deletes
- `@NaturalId`

---

## 13. Spring Security

### Module 1: Security Fundamentals
- Authentication vs authorization
- Security filter chain
- SecurityContext and SecurityContextHolder
- Principal and Authentication object

### Module 2: Spring Security Architecture
- FilterChain overview
- `SecurityFilterChain` bean
- `HttpSecurity` configuration
- `AuthenticationManager`
- `AuthenticationProvider`
- `UserDetailsService` and `UserDetails`

### Module 3: Password Encoding
- PasswordEncoder interface
- BCryptPasswordEncoder
- Argon2PasswordEncoder
- `DelegatingPasswordEncoder`
- Password upgrade on login

### Module 4: Form Login & Session-Based Auth
- formLogin() configuration
- Default login page
- Custom login page
- Remember-me
- Session management
- Concurrent session control

### Module 5: HTTP Basic & Stateless Auth
- httpBasic() configuration
- Stateless session policy (STATELESS)
- When to use stateless

### Module 6: JWT Authentication
- JWT structure recap
- Creating JWT (signing with secret or RSA key)
- Validating JWT (signature, expiry, claims)
- Custom `OncePerRequestFilter` for JWT
- Setting Authentication in SecurityContext
- `jjwt` library usage

### Module 7: Refresh Token Pattern
- Refresh token storage in database
- Refresh endpoint implementation
- Token rotation
- Revoking refresh tokens

### Module 8: OAuth2 Resource Server
- `oauth2ResourceServer()` configuration
- JWT decoder configuration
- Validating tokens from authorization server
- Extracting claims as authentication

### Module 9: OAuth2 Client (Social Login)
- `oauth2Login()` configuration
- Google and GitHub providers
- `OAuth2UserService`
- Linking OAuth2 accounts to local users
- Customizing OAuth2 success/failure handlers

### Module 10: Authorization
- `authorizeHttpRequests()` (requestMatchers)
- Role-based rules (hasRole, hasAuthority)
- `@PreAuthorize` and `@PostAuthorize`
- `@Secured`
- `@EnableMethodSecurity`
- Permission evaluators (SpEL in `@PreAuthorize`)

### Module 11: Security Filters & Custom Components
- Custom `OncePerRequestFilter`
- `AuthenticationEntryPoint` (401 response)
- `AccessDeniedHandler` (403 response)
- Custom `AuthenticationProvider`
- Adding filters to the filter chain

### Module 12: CORS Configuration
- `CorsConfigurationSource`
- `@CrossOrigin`
- Global CORS in `SecurityFilterChain`
- Allowed origins, methods, headers
- Preflight request handling

### Module 13: CSRF Protection
- What CSRF is
- CSRF token mechanism
- Disabling CSRF for stateless APIs
- CSRF with SPAs (cookie-to-header pattern)

### Module 14: Security Testing
- `@WithMockUser`
- `@WithUserDetails`
- MockMvc with Security
- Testing secured endpoints
- Testing method security

---

## 14. REST API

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
- REST constraints (HATEOAS awareness)

### Module 4: Request & Response Design
- Request headers (Authorization, Content-Type, Accept)
- Response headers (Cache-Control, ETag, Location)
- JSON response structure conventions
- Envelope vs flat responses
- Error response format (RFC 7807 ProblemDetail)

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
- OpenAPI / Swagger (springdoc-openapi)
- `@Operation`, `@ApiResponse`, `@Schema`
- Authentication in Swagger UI
- Postman collections
- API testing with Postman / IntelliJ HTTP Client

### Module 9: Best Practices
- Consistent error format
- Meaningful status codes
- API response consistency
- Deprecation strategy
- Backward compatibility
- Idiomatic Spring REST conventions

---

## 15. PostgreSQL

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
- Recursive CTEs
- Views (CREATE VIEW)
- Materialized views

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
- VACUUM and autovacuum basics

---

## 16. Redis

### Module 1: Fundamentals
- What Redis is and why use it
- In-memory vs persistent storage
- Redis vs Memcached
- Redis data model (key-value)
- Connecting from Java/Spring (Lettuce, Jedis)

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
- Spring Boot caching with Redis

### Module 5: Production Use Cases
- Session storage
- Rate limiting with Redis
- Distributed locks (SET NX with TTL)
- Pub/Sub pattern (PUBLISH, SUBSCRIBE)
- Spring Data Redis (`RedisTemplate`, `StringRedisTemplate`)

### Module 6: Redis in Spring Boot
- `spring-boot-starter-data-redis` setup
- `RedisTemplate` configuration
- Jackson serialization for Redis values
- `@Cacheable` with Redis backend
- Connection pooling (Lettuce pool config)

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

### Module 4: Multi-Stage Builds
- Multi-stage build syntax
- Builder stage vs production stage
- Reducing final image size
- Java multi-stage build (Maven build → JRE runtime)

### Module 5: Docker Compose
- `docker-compose.yml` structure
- Services, networks, volumes
- `depends_on` and health checks
- Environment variables in compose
- `docker compose up/down/build/logs`
- Named volumes
- Running full stack locally (Spring Boot + PostgreSQL + Redis)

### Module 6: Networking
- Bridge networks
- Service name DNS resolution in compose
- Exposing ports vs internal ports
- Host networking

### Module 7: Volumes & Data Persistence
- Anonymous volumes
- Named volumes
- Bind mounts
- PostgreSQL data persistence

### Module 8: Production Patterns
- Non-root user in containers
- Health checks in Dockerfile
- Environment-based config
- Resource limits (--memory, --cpus)
- JVM memory flags in containers (-XX:MaxRAMPercentage)

### Module 9: Java-Specific Docker Patterns
- Spring Boot layered JAR for Docker
- Buildpacks (Spring Boot buildpacks)
- JVM ergonomics in containers
- Optimizing startup time (CDS, AOT)

### Module 10: Docker in CI/CD
- Building images in GitHub Actions
- Caching Docker layers in CI
- Pushing to GitHub Container Registry (GHCR)
- Deploying with Docker in CD pipeline

---

## 18. CI/CD (GitHub Actions)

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
- `actions/setup-java`
- `actions/cache`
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

### Module 6: Testing & Quality Workflows
- Running Maven tests in CI (`mvn verify`)
- Code coverage with JaCoCo
- Static analysis (Checkstyle, SpotBugs)
- PR status checks
- Failing builds on test failure

### Module 7: Docker Build & Push Workflow
- Building Docker images in Actions
- Layer caching (`cache-from`, `cache-to`)
- Pushing to GitHub Container Registry (GHCR)
- Tagging with git SHA or semantic version

### Module 8: Deployment Workflows
- Deploy to Railway via CLI
- Deploy to AWS (ECS or Elastic Beanstalk overview)
- Environment-based deploy (staging vs production)
- Rollback patterns
- Notifications on failure (Slack, email)

---

## 19. Deployment (Docker + Railway / AWS)

### Module 1: Deployment Concepts
- Environments (local, staging, production)
- Zero-downtime deployment
- Environment parity
- Immutable infrastructure

### Module 2: DNS & Domains
- Domain registrar and DNS provider
- A, CNAME, TXT records
- DNS propagation
- Subdomain configuration
- Custom domains
- SSL/TLS certificate basics (Let's Encrypt, managed certs)

### Module 3: Railway Deployment
- Project and service creation
- Deploying Spring Boot with Docker on Railway
- PostgreSQL and Redis services on Railway
- Environment variables in Railway
- Private networking between services
- Custom domains and HTTPS
- Deploy hooks and GitHub integration

### Module 4: AWS Fundamentals (Overview)
- Core services overview (EC2, ECS, RDS, ElastiCache, S3, IAM)
- Regions and availability zones
- IAM roles, users, policies
- VPC basics (public/private subnets)

### Module 5: AWS — Docker Deployment Options
- EC2 with Docker (manual)
- Elastic Beanstalk with Docker
- ECS with Fargate (recommended)
- ECR (Elastic Container Registry) for image storage
- ALB (Application Load Balancer) basics
- Auto scaling concepts

### Module 6: AWS — Managed Services
- RDS PostgreSQL (managed database)
- ElastiCache Redis
- S3 for file storage (presigned URLs)
- Secrets Manager vs Parameter Store

### Module 7: Environment Variables in Production
- Secrets management (Railway secrets, AWS Secrets Manager)
- Avoiding .env in version control
- Runtime vs build-time variables
- Spring Boot externalized config in production
- Validation on startup

### Module 8: Logging & Observability
- Centralized logging (CloudWatch Logs, Railway logs)
- Structured JSON logging
- Error tracking (Sentry for Java)
- Uptime monitoring (Better Uptime, UptimeRobot)
- Alerting basics

### Module 9: Databases in Production
- Managed PostgreSQL (Railway, AWS RDS, Supabase, Neon)
- Connection pooling in production (PgBouncer, HikariCP tuning)
- Database backups and restore
- Flyway for production migrations
- Seed data management

### Module 10: Security in Production
- HTTPS enforcement
- HTTP security headers (HSTS, X-Content-Type-Options, CSP)
- Environment isolation
- Least privilege access (IAM)
- Secrets rotation basics
- Firewall and security groups
