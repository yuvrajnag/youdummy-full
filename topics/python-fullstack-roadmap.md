Python Full-Stack Web Developer Roadmap

---

1. HTML5

Module 1: Document Fundamentals
DOCTYPE declaration
HTML document structure
Head vs body
Meta tags (charset, viewport, description)
`lang` attribute

Module 2: Text & Semantics
Headings (h1–h6)
Paragraphs, line breaks
Strong, em, span
Blockquote, cite
Semantic elements (article, section, aside, header, footer, main, nav)

Module 3: Lists & Tables
Ordered and unordered lists
Nested lists
Table structure (thead, tbody, tfoot, th, td)
`colspan` and `rowspan`
Accessible table markup

Module 4: Links & Media
Anchor tags and href types
Target attribute
Images and alt text
Responsive images (srcset, sizes)
Picture element
Audio and video elements

Module 5: Forms
Form element and action/method
Input types (text, email, password, number, date, checkbox, radio, file, range, color)
Textarea and select
Label and fieldset
Required, disabled, readonly, placeholder
Form validation attributes (minlength, maxlength, pattern, min, max)

Module 6: Accessibility
ARIA roles
ARIA labels and labelledby
Tab order and tabindex
Skip navigation links
Screen reader considerations
Keyboard accessibility

Module 7: SEO & Meta
Open Graph tags
Favicon

Module 8: HTML APIs & Modern Features
Data attributes
Custom data storage (dataset)
`<details>` and `<summary>`
Web Storage (localStorage, sessionStorage) — markup side
Iframe and sandbox attribute

Module 9: Performance & Best Practices
Script loading (defer, async)
Lazy loading images
HTML minification concepts
Proper heading hierarchy

---

2. CSS3

Module 1: Fundamentals
Syntax and selectors (element, class, id)
Specificity and cascade
Inheritance
The box model (margin, padding, border, content)
`box-sizing: border-box`

Module 2: Selectors & Combinators
Descendant, child, adjacent sibling, general sibling
Attribute selectors
Pseudo-classes (:hover, :focus, :nth-child, :first-child, :last-child, :not, :is, :where)
Pseudo-elements (::before, ::after, ::placeholder, ::selection)

Module 3: Typography
Font properties (family, size, weight, style, line-height, letter-spacing)
Web fonts with @font-face
Google Fonts integration
Text properties (align, transform, decoration, overflow, white-space)
CSS units (px, em, rem, %, vw, vh, ch)

Module 4: Colors & Backgrounds
Color formats (hex, rgb, hsl, named)
Opacity and rgba/hsla
Background properties (color, image, size, position, repeat, attachment)
Linear and radial gradients
Multiple backgrounds

Module 5: Layout — Flexbox
Flex container (display: flex)
flex-direction, flex-wrap, flex-flow
justify-content, align-items, align-content
Flex children (flex-grow, flex-shrink, flex-basis, flex shorthand)
align-self, order

Module 6: Layout — Grid
Grid container (display: grid)
grid-template-columns, grid-template-rows
`fr` unit, `minmax()`, `repeat()`
Grid gap
Grid placement (column-start/end, row-start/end)
Grid template areas
Auto-fill vs auto-fit
Implicit grid

Module 7: Positioning & Z-Index
position: static, relative, absolute, fixed, sticky
top, right, bottom, left
z-index and stacking contexts
Overflow (hidden, auto, scroll, clip)

Module 8: Responsive Design
Media queries (@media breakpoints)
Mobile-first approach
Fluid typography
Responsive images in CSS
Container queries

Module 9: Animations & Transitions
`transition` (property, duration, timing, delay)
`@keyframes`
`animation` shorthand
animation-fill-mode, animation-iteration-count
`transform` (translate, rotate, scale, skew)
will-change and performance

Module 10: Variables & Custom Properties
CSS custom properties (--variables)
`var()` function
Fallback values
Dynamic theming with variables
Scope and inheritance of variables

Module 11: CSS Functions
`calc()`
`clamp()`, `min()`, `max()`
`env()`
`url()`

Module 12: Modern Layout Patterns
Centering techniques
Card layouts
Sidebar layouts
Responsive grid patterns

Module 13: Theming & Dark Mode
prefers-color-scheme media query
Dark mode with CSS variables
System-level theme switching

Module 14: CSS Architecture
BEM naming convention (brief overview)
Utility-first basics
CSS Modules concept
Avoiding global conflicts
Organizing CSS at scale

Module 15: Performance & Best Practices
CSS specificity management
Reducing repaints and reflows
Unused CSS removal concepts

---

3. JavaScript (ES6+)

Module 1: Language Foundations
Variables (let, const, var)
Data types (string, number, boolean, null, undefined, symbol, bigint)
Type coercion and typeof
Operators (arithmetic, comparison, logical, nullish coalescing, optional chaining)
Template literals

Module 2: Control Flow
if / else / else if
switch statements
Ternary operator
Logical short-circuit evaluation

Module 3: Functions
Function declarations vs expressions
Arrow functions
Default parameters
Rest parameters
Arguments object
IIFE

Module 4: Scope & Closures
Global, function, and block scope
Lexical scope
Closures and practical use cases
Hoisting (var, function declarations)
Temporal dead zone

Module 5: Objects
Object literals
Property shorthand
Computed property names
Object destructuring
Spread and rest with objects
Object methods (Object.keys, Object.values, Object.entries, Object.assign, Object.freeze)
`this` keyword
Getter and setter

Module 6: Arrays
Array methods — mutating (push, pop, shift, unshift, splice, sort, reverse)
Array methods — non-mutating (map, filter, reduce, find, findIndex, some, every, flat, flatMap, includes, indexOf, slice, concat)
Array destructuring
Spread with arrays
Array.from, Array.of

Module 7: Strings
String methods (split, join, trim, includes, startsWith, endsWith, padStart, padEnd, replace, replaceAll, slice, substring, toUpperCase, toLowerCase)
Regular expressions basics
String.raw

Module 8: ES6+ Syntax
Modules (import / export, default vs named)
Destructuring (nested, aliases)
Spread and rest
Optional chaining (?.)
Nullish coalescing (??)
Logical assignment (&&=, ||=, ??=)

Module 9: Prototypes & Classes
Prototype chain
Class syntax (class, constructor, methods)
Inheritance (extends, super)
Static methods and properties
Private fields (#)
instanceof, typeof

Module 10: Async JavaScript
Callbacks and callback hell
Promises (then, catch, finally)
Promise.all, Promise.allSettled, Promise.race, Promise.any
async / await
Error handling with try/catch in async

Module 11: Error Handling
try / catch / finally
Error types (TypeError, ReferenceError, SyntaxError, RangeError)
Custom error classes
Throwing errors

Module 12: The Browser Environment
DOM tree and nodes
Selecting elements (getElementById, querySelector, querySelectorAll)
Modifying DOM (textContent, innerHTML, classList, style, attributes)
Creating and removing elements
document.createElement, appendChild, insertBefore, remove

Module 13: Events
addEventListener and removeEventListener
Event object (target, currentTarget, type)
Event bubbling and capturing
Event delegation
Preventing default behavior
Common events (click, input, submit, keydown, mouseover, resize, scroll, load, DOMContentLoaded)

Module 14: Web APIs
Fetch API (GET, POST, error handling)
FormData
URL and URLSearchParams
localStorage and sessionStorage
Clipboard API
IntersectionObserver
ResizeObserver
MutationObserver
History API

Module 15: Timers & Scheduling
setTimeout and clearTimeout
setInterval and clearInterval
requestAnimationFrame
Debounce and throttle patterns

Module 16: Iterables
Iterables and the iterator protocol
for...of loop

Module 17: JavaScript Runtime
Call stack
Event loop
Task queue vs microtask queue
Understanding async execution order

Module 18: Modern JavaScript Tooling
npm and package.json
Bundlers (Vite basics)
Babel concepts
ESLint
Prettier
ES module vs CommonJS

---

4. Git & GitHub

Module 1: Core Concepts
Version control concepts
Repository, working directory, staging area
Git vs GitHub

Module 2: Basic Git Operations
`git init`, `git clone`
`git status`, `git add`, `git commit`
`git log`, `git diff`
`.gitignore`
`git rm`, `git mv`

Module 3: Branching
`git branch` (create, list, delete)
`git checkout`, `git switch`
`git merge` (fast-forward vs 3-way)
Merge conflicts and resolution
`git stash`

Module 4: Remote Repositories
`git remote` (add, remove, rename)
`git fetch`, `git pull`, `git push`
Tracking branches
Upstream vs origin

Module 5: Advanced Git
`git rebase` (interactive rebase)
`git cherry-pick`
`git revert` vs `git reset` (soft, mixed, hard)
`git reflog`
`git tag`

Module 6: GitHub Workflows
Pull requests and code review
Forking and upstream sync
GitHub Issues
Branch protection rules
GitHub Actions basics (covered separately)

Module 7: Collaboration Conventions
Commit message conventions (Conventional Commits)
Feature branch workflow
Gitflow overview
Semantic versioning

---

5. Tailwind CSS

Module 1: Setup & Configuration
Installation (Vite, Django)
`tailwind.config.js`
Content paths
PostCSS setup

Module 2: Core Utilities
Spacing (margin, padding, gap)
Sizing (width, height, min/max)
Typography (font-size, weight, color, align)
Colors and opacity
Borders (width, radius, color)
Shadows

Module 3: Flexbox & Grid Utilities
Flex utilities (flex, justify, items, gap)
Grid utilities (grid-cols, col-span, row-span)
Container and max-width
Centering patterns

Module 4: Responsive Design
Breakpoint prefixes (sm, md, lg, xl, 2xl)
Mobile-first strategy
Hiding and showing at breakpoints

Module 5: State & Interactive Utilities
Hover, focus, active variants
Focus-visible
Group and group-hover
Peer and peer state
Dark mode (`dark:`)

Module 6: Customization
Extending the theme (colors, spacing, fonts)
Overriding defaults
Custom utilities with `@layer`
`@apply` directive (and when to avoid it)
Arbitrary values with square brackets

Module 7: Animations & Effects
Transition utilities
Transform (scale, rotate, translate)
Animation utilities (spin, ping, pulse, bounce)
Custom animations

Module 8: Best Practices
`cn()` utility with clsx
Component abstraction
Avoiding specificity conflicts
Handling dynamic classes
Class organization conventions

---

6. Python

Module 1: Language Basics
Python versions (3.10+)
Installing Python
Running scripts
REPL usage
PEP 8 style guide

Module 2: Variables & Data Types
Variables and assignment
Integers, floats, booleans
Strings and string formatting
None type
Type checking with type()

Module 3: Operators
Arithmetic operators
Comparison operators
Logical operators (and, or, not)
Assignment operators
Bitwise operators basics
Walrus operator (:=)

Module 4: Control Flow
if / elif / else
for loops
while loops
break, continue, pass
Comprehension basics

Module 5: Strings In Depth
String indexing and slicing
Common string methods
f-strings and format()
Raw strings
Multiline strings
String encoding (UTF-8 basics)

Module 6: Data Structures
Lists (creation, indexing, methods)
Tuples (immutability, unpacking)
Dictionaries (CRUD, iteration)
Sets (operations, use cases)
Nested structures

Module 7: Comprehensions
List comprehensions
Dictionary comprehensions
Set comprehensions
Generator expressions

Module 8: Functions
Defining and calling functions
Parameters and arguments
Default parameters
*args and **kwargs
Return values
Lambda functions

Module 9: Scope & Namespaces
Local, enclosing, global, built-in (LEGB)
global and nonlocal keywords
Namespace basics

Module 10: Modules & Packages
import statement
from ... import
Aliasing (as)
Standard library overview
Creating your own modules
__name__ == "__main__"

Module 11: File Handling
Opening and closing files
Reading (read, readline, readlines)
Writing (write, writelines)
with statement
File modes
Pathlib module

Module 12: Exception Handling
try / except / else / finally
Common exception types
Catching multiple exceptions
Raising exceptions
Custom exception classes

Module 13: Object-Oriented Programming
Classes and instances
__init__ method
Instance methods and attributes
Class methods and static methods
Inheritance and super()
Method overriding
Dunder methods (__str__, __repr__, __len__, __eq__)
Properties (@property)

Module 14: Iterators & Generators
Iterables vs iterators
__iter__ and __next__
Generator functions (yield)
Generator expressions
Chaining generators

Module 15: Decorators
Functions as first-class objects
Closure review
Writing decorators
@wraps
Decorators with arguments
Common decorators (@staticmethod, @classmethod, @property)

Module 16: Context Managers
with statement in depth
__enter__ and __exit__
contextlib.contextmanager
Use cases (file handling, DB connections)

Module 17: Collections Module
Counter
defaultdict
OrderedDict
deque
namedtuple
ChainMap

Module 18: Dataclasses
@dataclass decorator
Field defaults
__post_init__
frozen dataclasses
Comparison with NamedTuple

Module 19: Type Hints & Typing Module
Basic type annotations
List, Dict, Tuple, Optional, Union
Any, Callable, TypeVar
Generics basics
Annotating function signatures
Type checking with mypy basics

Module 20: Asyncio
Event loop concept
async / await syntax
asyncio.run()
Coroutines vs threads
asyncio.gather()
When to use asyncio

Module 21: Multithreading & Multiprocessing
GIL explanation
threading module basics
multiprocessing module basics
Thread safety basics
When to use each

Module 22: Logging
logging module
Log levels (DEBUG, INFO, WARNING, ERROR, CRITICAL)
Handlers and formatters
Logging to files
Best practices for production logging

Module 23: Testing with pytest
Installing and running pytest
Writing test functions
Assertions
Fixtures
Parametrize
Mocking with unittest.mock
pytest-django basics

Module 24: Python Packaging Basics
pyproject.toml basics
setup.py vs setup.cfg vs pyproject.toml
Building a package
Publishing to PyPI (overview)

---

7. pip & Virtual Environments

Module 1: pip Basics
Installing pip
pip install, uninstall, upgrade
pip list and pip show
pip freeze
requirements.txt

Module 2: Virtual Environments
What a virtual environment is
venv module
Creating and activating environments
Deactivating environments
Environment isolation

Module 3: Dependency Management
requirements.txt workflow
pip install -r requirements.txt
Pinning versions
Separating dev and production dependencies

Module 4: Modern Tools
pipenv overview
Poetry basics (pyproject.toml, lock files)
uv (fast package installer)
Choosing a tool for projects

Module 5: Environment Variables
.env files
python-dotenv
Keeping secrets out of version control

---

8. Django

Module 1: Introduction & Setup
What Django is and its architecture
Installing Django
django-admin startproject
Development server (runserver)
Project structure overview

Module 2: Apps
Creating apps (startapp)
App structure (models, views, urls, admin)
INSTALLED_APPS
App config (AppConfig)

Module 3: URL Routing
urls.py and urlpatterns
path() and re_path()
include() for app-level URLs
URL parameters (str, int, slug, uuid)
URL namespacing (app_name)
Reverse URL resolution (reverse(), {% url %})

Module 4: Views — Function-Based
Function-based views (FBVs)
HttpRequest and HttpResponse
Rendering templates
Redirects (redirect())
HttpResponseNotFound, Http404
get_object_or_404, get_list_or_404

Module 5: Views — Class-Based
Class-based views (CBVs)
View, TemplateView, RedirectView
ListView and DetailView
CreateView, UpdateView, DeleteView
Mixins
LoginRequiredMixin, PermissionRequiredMixin

Module 6: Templates
Django template engine
Template inheritance ({% extends %}, {% block %})
Template tags ({% if %}, {% for %}, {% url %}, {% static %})
Template filters
Including templates ({% include %})
Custom template tags and filters (overview)

Module 7: Models
Model definition and fields
Field types (CharField, IntegerField, DateTimeField, etc.)
Model methods
__str__ method
Meta class (ordering, verbose_name)
Model relationships (ForeignKey, ManyToManyField, OneToOneField)
related_name

Module 8: ORM — Querying
QuerySet basics
all(), filter(), exclude(), get()
Lookups (exact, contains, icontains, gte, lte, in, isnull)
Chaining querysets
Ordering (order_by)
Limiting (slicing)
Values and values_list
Aggregations (Count, Sum, Avg, Max, Min)
annotate() and aggregate()
select_related and prefetch_related

Module 9: Migrations
makemigrations and migrate
Migration files structure
Squashing migrations
Data migrations
Rolling back migrations (migrate app 0001)
Schema drift handling

Module 10: Admin Panel
Registering models
ModelAdmin class
list_display, list_filter, search_fields
readonly_fields
fieldsets
Inline admin (TabularInline, StackedInline)
Admin actions
Custom admin views (overview)

Module 11: Forms
Django Form class
ModelForm
Form fields and widgets
Form validation (clean methods)
Rendering forms in templates
Handling POST in views
CSRF protection

Module 12: Static & Media Files
STATIC_URL and STATIC_ROOT
MEDIA_URL and MEDIA_ROOT
{% static %} tag
FileField and ImageField
Serving media in development
Configuring for production (S3/CDN overview)

Module 13: File Uploads
Handling file uploads in forms
FileField and ImageField in models
upload_to parameter
Validating uploaded files
Securing file uploads

Module 14: Middleware
Built-in middleware
Writing custom middleware
Middleware order
Request and response processing
Applying middleware selectively

Module 15: Signals
pre_save and post_save
pre_delete and post_delete
m2m_changed
Connecting signals (receiver decorator)
Disconnecting signals
Avoiding circular imports with signals

Module 16: Caching
Cache backends (in-memory, Redis, Memcached)
Cache settings
Per-view caching
Template fragment caching
Low-level cache API (cache.get, cache.set)
Cache invalidation

Module 17: Email
EMAIL_BACKEND settings
Sending email (send_mail, send_mass_mail)
EmailMessage class
HTML email
Email templates
Testing email in development (console backend)

Module 18: Custom Management Commands
BaseCommand
Adding arguments
handle() method
Logging in commands
Scheduling with cron vs Celery Beat

Module 19: Environment Variables & Settings
Settings module patterns
django-environ or python-dotenv
Separate settings for dev/prod
SECRET_KEY management
DEBUG flag
ALLOWED_HOSTS

Module 20: Performance & Best Practices
Django Debug Toolbar
select_related and prefetch_related optimization
Database query count awareness
Pagination (Paginator)
Transactions (atomic())
Connection pooling overview

---

9. Django REST Framework (DRF)

Module 1: Introduction & Setup
Installing DRF
Adding to INSTALLED_APPS
DEFAULT_RENDERER_CLASSES and DEFAULT_PARSER_CLASSES
Browsable API

Module 2: Serializers
Serializer class
Fields and their types
validate() method
Field-level validation (validate_<field>)
create() and update() methods
Nested serializers

Module 3: ModelSerializers
ModelSerializer class
fields and exclude in Meta
depth option
Overriding fields in ModelSerializer
SerializerMethodField

Module 4: API Views
APIView class
Request and Response objects
request.data, request.query_params
Response status codes
Handling methods (get, post, put, patch, delete)

Module 5: Generic Views
ListAPIView, RetrieveAPIView
CreateAPIView, UpdateAPIView, DestroyAPIView
ListCreateAPIView
RetrieveUpdateDestroyAPIView
queryset and serializer_class
get_queryset() override

Module 6: ViewSets & Routers
ModelViewSet
ReadOnlyModelViewSet
Custom actions (@action decorator)
DefaultRouter and SimpleRouter
URL registration

Module 7: Authentication
SessionAuthentication
TokenAuthentication (DRF built-in)
JWT authentication (djangorestframework-simplejwt)
BasicAuthentication
DEFAULT_AUTHENTICATION_CLASSES

Module 8: Permissions
IsAuthenticated, IsAdminUser, AllowAny
IsAuthenticatedOrReadOnly
Custom permission classes
Object-level permissions
DEFAULT_PERMISSION_CLASSES

Module 9: Pagination
PageNumberPagination
LimitOffsetPagination
CursorPagination
Custom pagination
DEFAULT_PAGINATION_CLASS

Module 10: Filtering
django-filter integration
DjangoFilterBackend
FilterSet classes
SearchFilter (search_fields)
OrderingFilter (ordering_fields)

Module 11: Validation
Validators on serializer fields
UniqueValidator, UniqueTogetherValidator
Custom validators
Running validation in views

Module 12: File Upload APIs
FileField in serializers
Handling multipart/form-data
Storing uploaded files
Returning file URLs in responses

Module 13: Versioning
URLPathVersioning
NamespaceVersioning
QueryParameterVersioning
DEFAULT_VERSION and ALLOWED_VERSIONS

Module 14: Exception Handling
DRF exception handling
EXCEPTION_HANDLER setting
Custom exception handler
Standard error response format

Module 15: Throttling
AnonRateThrottle, UserRateThrottle
ScopedRateThrottle
DEFAULT_THROTTLE_CLASSES
Custom throttle classes

Module 16: OpenAPI & Swagger
drf-spectacular setup
@extend_schema decorator
Generating schema (spectacular)
Swagger UI and ReDoc
Documenting authentication

---

10. Authentication

Module 1: Authentication Fundamentals
Authentication vs authorization
Session-based vs token-based auth
Stateful vs stateless authentication
HTTPS requirement

Module 2: Password Security
Hashing vs encryption
Django's password hashing (PBKDF2, bcrypt, argon2)
Password validation (AUTH_PASSWORD_VALIDATORS)
Timing attack prevention
Password change and reset flows

Module 3: Session Authentication
How Django sessions work
SESSION_ENGINE and backends
Session expiry
httpOnly and Secure cookie flags
CSRF protection in Django

Module 4: Token Authentication
DRF Token model
Token generation and storage
Authorization header pattern
Token expiry limitations
Per-user token management

Module 5: JWT Authentication
JWT structure (header, payload, signature)
djangorestframework-simplejwt setup
Access token and refresh token
Token lifetimes (ACCESS_TOKEN_LIFETIME)
Blacklisting refresh tokens
Rotating refresh tokens

Module 6: OAuth 2.0
OAuth 2.0 concepts (Authorization Code, Client Credentials)
Authorization Code flow with PKCE
Scopes and permissions
State parameter (CSRF prevention)
Redirect URIs

Module 7: Social Login
django-allauth setup
Google OAuth integration
GitHub OAuth integration
Linking social accounts to existing users
Email conflict handling

Module 8: Permissions & RBAC
Django's built-in permissions (add, change, delete, view)
Groups and user permissions
Custom permissions
Object-level permissions
Role-based access control patterns

Module 9: Email Verification & Password Reset
Django's built-in password reset views
Customizing password reset templates
Email verification flow
Time-limited signed tokens
One-time token storage

Module 10: Security Best Practices
CSRF middleware and tokens
XSS prevention
SameSite cookie attribute
Brute-force protection (django-axes)
Account enumeration prevention
Rate limiting login endpoints

---

11. REST API

Module 1: HTTP Fundamentals
HTTP/1.1 vs HTTP/2
Request and response structure
HTTP methods (GET, POST, PUT, PATCH, DELETE, OPTIONS, HEAD)
Idempotency
Safe methods

Module 2: Status Codes
2xx (200, 201, 204)
3xx (301, 302, 304)
4xx (400, 401, 403, 404, 409, 422, 429)
5xx (500, 502, 503)
When to use each

Module 3: REST Principles
Statelessness
Resource naming conventions
URL structure best practices
Singular vs plural nouns
Nested resources
REST constraints

Module 4: Request & Response Design
Request headers (Authorization, Content-Type, Accept)
Response headers (Cache-Control, ETag, Location)
JSON response structure conventions
Envelope vs flat responses
Error response format

Module 5: Versioning
URI versioning (/v1/)
Header versioning
Query param versioning
Versioning strategy tradeoffs

Module 6: Filtering, Sorting & Pagination
Query param-based filtering
Sorting by field and direction
Limit/offset pagination
Cursor-based pagination
Total count in responses

Module 7: Security
HTTPS
Authentication (Bearer tokens)
CORS configuration (django-cors-headers)
Rate limiting
Input validation
OWASP API security top 10 awareness

Module 8: Documentation & Testing
OpenAPI / Swagger basics
Documenting endpoints
Request/response schemas
Authentication in docs
Postman collections
API testing with Postman

Module 9: Best Practices
Consistent error format
Meaningful status codes
API response consistency
Deprecation strategy
Backward compatibility

---

12. PostgreSQL

Module 1: Fundamentals
Relational database concepts
Tables, rows, columns
Primary keys and foreign keys
PostgreSQL vs MySQL basics
psql CLI basics

Module 2: Data Types
Integer types (int, bigint, smallint, serial, bigserial)
Text types (varchar, text, char)
Numeric, decimal, float
Boolean
Date, time, timestamp, timestamptz
UUID
JSONB

Module 3: DDL — Schema Design
CREATE TABLE
ALTER TABLE
DROP TABLE
Constraints (NOT NULL, UNIQUE, CHECK, DEFAULT)
FOREIGN KEY and references
ON DELETE (CASCADE, SET NULL, RESTRICT)

Module 4: DML — CRUD
INSERT (single and multi-row, INSERT ... RETURNING)
SELECT (basic to complex)
UPDATE (with WHERE, with RETURNING)
DELETE (with WHERE, with RETURNING)
UPSERT (INSERT ... ON CONFLICT)

Module 5: Querying
WHERE clause and operators
AND, OR, NOT
LIKE and ILIKE
IN, BETWEEN
IS NULL, IS NOT NULL
LIMIT and OFFSET
ORDER BY (ASC, DESC, NULLS LAST)

Module 6: Joins
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL OUTER JOIN
SELF JOIN
JOIN on multiple conditions
Joining 3+ tables

Module 7: Aggregation
COUNT, SUM, AVG, MIN, MAX
GROUP BY
HAVING
DISTINCT
COUNT(*) vs COUNT(column)

Module 8: Subqueries, CTEs & Views
Subqueries in WHERE, FROM, SELECT
EXISTS and NOT EXISTS
CTEs (WITH clause)
Views (CREATE VIEW)

Module 9: Indexes
Why indexes matter
B-tree indexes
CREATE INDEX, DROP INDEX
Unique indexes
Composite indexes
Partial indexes
Covering indexes
EXPLAIN and EXPLAIN ANALYZE
When not to index

Module 10: Transactions
BEGIN, COMMIT, ROLLBACK
SAVEPOINT
Isolation levels
Deadlocks basics

Module 11: Window Functions
ROW_NUMBER, RANK, DENSE_RANK
LEAD, LAG
SUM OVER, AVG OVER
PARTITION BY
ROWS BETWEEN

Module 12: JSON & JSONB
Storing JSON data
JSONB operators (->, ->>, @>, #>)
Querying JSON fields
Indexing JSONB

Module 13: Schemas & Roles
Public schema
Creating schemas
Search path
Roles and permissions (GRANT, REVOKE)
Row-level security basics

Module 14: Performance & Maintenance
ANALYZE
Table statistics
Slow query identification
pg_stat_statements
Connection pooling (PgBouncer concepts)

---

13. Redis

Module 1: Fundamentals
What Redis is and why use it
In-memory vs persistent storage
Redis vs Memcached
Redis data model (key-value)
Connecting with redis-py or django-redis

Module 2: Core Data Structures
Strings (SET, GET, MSET, MGET, INCR, DECR, APPEND)
Lists (LPUSH, RPUSH, LRANGE, LPOP, RPOP)
Hashes (HSET, HGET, HGETALL, HDEL)
Sets (SADD, SMEMBERS, SISMEMBER, SINTER, SUNION)
Sorted Sets (ZADD, ZRANGE, ZRANK, ZREM)

Module 3: Key Management
Key naming conventions
TTL and expiry (EXPIRE, TTL, PERSIST)
KEYS vs SCAN (production safe patterns)
DEL and UNLINK
EXISTS

Module 4: Caching Patterns
Cache-aside pattern
Cache invalidation strategies
TTL-based expiry
Cache stampede prevention
Cache warming

Module 5: Use Cases in Production
Session storage
Rate limiting with Redis
Distributed locks (SET NX with TTL)
Pub/Sub pattern (PUBLISH, SUBSCRIBE)
Celery broker backend

Module 6: Redis in Django
django-redis setup
CACHES setting
Using Redis as session backend
Cache versioning
Error handling and connection pooling

---

14. Celery

Module 1: Introduction & Setup
What Celery is and why use it
Celery architecture (broker, worker, backend)
Installing Celery and celery[redis]
celery.py configuration file
CELERY_BROKER_URL and CELERY_RESULT_BACKEND

Module 2: Redis as Broker
Using Redis as message broker
Connection URL format
Broker reliability basics
Result backend with Redis

Module 3: Tasks
Defining tasks with @shared_task
@app.task decorator
Calling tasks (delay(), apply_async())
Task arguments and kwargs
Return values and results
Task state (PENDING, STARTED, SUCCESS, FAILURE)

Module 4: Periodic Tasks & Celery Beat
django-celery-beat setup
PeriodicTask model
Crontab and interval schedules
beat_schedule in settings
Running the beat scheduler

Module 5: Task Retries & Error Handling
autoretry_for
max_retries
retry_backoff
on_failure, on_success, on_retry callbacks
Handling exceptions in tasks
Dead letter queue concept

Module 6: Task Chaining & Workflows
Chains (chain())
Groups (group())
Chords (chord())
Callbacks

Module 7: Task Monitoring
Flower setup and usage
Task result inspection
Revoking tasks
Monitoring task queues
django-celery-results

Module 8: Production Patterns
Multiple queues and routing
Worker concurrency settings
Task time limits (time_limit, soft_time_limit)
Idempotent tasks
Celery in Docker

---

15. Docker

Module 1: Fundamentals
Containers vs virtual machines
Docker architecture (client, daemon, registry)
Images vs containers
Docker Hub
Docker Desktop

Module 2: Docker CLI Basics
`docker pull`, `docker run`
`docker ps`, `docker stop`, `docker rm`
`docker images`, `docker rmi`
`docker exec -it`
`docker logs`
Port mapping (-p)
Volume mounting (-v)

Module 3: Dockerfile
FROM, RUN, COPY, ADD
WORKDIR, EXPOSE, CMD, ENTRYPOINT
ENV and ARG
Layer caching
`.dockerignore`

Module 4: Dockerizing Django
Python base image selection
Installing dependencies (requirements.txt)
Collectstatic in build
Gunicorn as WSGI server
Environment variable injection

Module 5: Multi-Stage Builds
Multi-stage build syntax
Builder stage vs production stage
Reducing final image size
Python multi-stage example

Module 6: Docker Compose
`docker-compose.yml` structure
Services, networks, volumes
`depends_on`
Environment variables in compose
`docker compose up/down/build/logs`
Named volumes
Django + PostgreSQL + Redis compose example

Module 7: Networking
Bridge networks
Host networking
Service name DNS resolution in compose
Exposing ports vs internal ports

Module 8: Volumes & Data Persistence
Anonymous volumes
Named volumes
Bind mounts
Volume backup and restore concepts

Module 9: Production Patterns
Non-root user in containers
Health checks in Dockerfile
Environment-based config
Secrets in Docker
Resource limits

Module 10: Docker in CI/CD
Building images in GitHub Actions
Caching Docker layers in CI
Pushing to registry from CI
Deploying with Docker in CD pipeline

---

16. CI/CD (GitHub Actions)

Module 1: Concepts
CI vs CD (continuous delivery vs deployment)
Pipeline stages (build, test, deploy)
Triggers and automation
GitHub Actions vs alternatives

Module 2: Workflow Basics
`.github/workflows/` directory
YAML syntax
`on` trigger types (push, pull_request, schedule, workflow_dispatch)
`jobs` and `steps`
`runs-on`

Module 3: Actions & Steps
`uses` (third-party actions)
`run` (shell commands)
`actions/checkout`
`actions/setup-python`
Action versions and pinning

Module 4: Environment & Secrets
Repository secrets
Environment secrets
`env` in workflows
`${{ secrets.SECRET_NAME }}`
Environment files

Module 5: Job Strategies
`needs` (job dependencies)
Matrix strategy
`if` conditions
Job outputs and artifact passing
`continue-on-error`
Timeouts

Module 6: Testing & Linting Workflows
Running pytest in CI
Linting with flake8 or ruff
Type checking with mypy
Code coverage reporting
PR status checks

Module 7: Docker Build & Push Workflow
Building Docker images in Actions
Layer caching (`cache-from`, `cache-to`)
Pushing to GitHub Container Registry
Tagging with git SHA or version

Module 8: Deployment Workflows
Deploy to Railway via CLI
Deploy to AWS (ECR + ECS overview)
Environment-based deploy (staging vs production)
Running Django migrations in CD
Rollback patterns
Notifications on failure (Slack, email)

---

17. Deployment

Module 1: Deployment Concepts
Environments (local, staging, production)
Zero-downtime deployment
Environment parity
WSGI vs ASGI overview

Module 2: DNS & Domains
Domain registrar and DNS provider
A, CNAME, TXT records
DNS propagation
Subdomain configuration
Custom domains
SSL/TLS certificate basics

Module 3: Gunicorn & Nginx
Gunicorn as WSGI server
Worker processes and concurrency
Nginx as reverse proxy
Serving static and media files via Nginx
Rate limiting at Nginx level

Module 4: Railway Deployment
Project and service creation
Deploying Django apps
Docker-based deployment on Railway
PostgreSQL and Redis on Railway
Environment variables and private networking
Custom domains

Module 5: AWS Overview (Essential)
EC2 basics (for context)
Elastic Beanstalk for Django (overview)
ECS with Fargate (Docker-based)
RDS for PostgreSQL
ElastiCache for Redis
S3 for static and media files
IAM roles and least privilege

Module 6: Environment Variables in Production
Secrets management in cloud platforms
Avoiding .env in version control
Runtime vs build-time variables
Validation on startup

Module 7: Static & Media in Production
Whitenoise for static files
AWS S3 + django-storages for media
CloudFront CDN (overview)
collectstatic in deployment pipeline

Module 8: Database in Production
Managed PostgreSQL (Railway, Supabase, Neon, RDS)
Connection pooling in production (PgBouncer)
Database backups
Migration strategy for production
Zero-downtime migrations

Module 9: Logging & Observability
Centralized logging basics
Sentry for error tracking
Django logging configuration
Log aggregation services
Uptime monitoring (UptimeRobot)
Alerting basics

Module 10: Security in Production
HTTPS enforcement
SECURE_SSL_REDIRECT and HSTS
HTTP security headers (django-csp, SecurityMiddleware)
Environment isolation
Secrets rotation basics
