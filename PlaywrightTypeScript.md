# Playwright with TypeScript – 81-Topic Interview & Learning Study Guide

> Expanded companion to the topic notes. Use it to understand concepts, implement them, and prepare clear interview explanations. Examples should be checked against the Playwright and TypeScript versions in your project.

## How to study each topic

For every topic: understand the concept, explain why it matters, implement the practice task, then answer the interview checkpoint aloud without reading. Do not memorize definitions without being able to demonstrate them.

## Topic-by-topic explanations and interview preparation

### 1. Automation testing fundamentals

Automation testing uses scripts and tools to execute checks that would otherwise be performed manually. A test script performs actions, supplies data, and verifies actual results against expected results. Automation is useful for repeatable regression, smoke, API, and cross-browser checks. It does not replace exploratory testing or guarantee that an application is defect-free. Good automation focuses on stable, valuable scenarios and produces useful failure evidence.

**Deeper understanding**

Automation is most valuable when a scenario is repeated, business-critical, deterministic and has a clear expected result. Manual exploratory testing remains important for discovering unexpected behavior.

**Interview checkpoint**

Explain the difference between automation and manual testing. Which test cases would you automate first, and why?

**Hands-on practice**

Choose three repeatable regression scenarios from a sample application. Rank them by risk, repeatability and maintenance cost.

### 2. What is Playwright?

Playwright is an open-source browser automation framework. Its Playwright Test runner supports end-to-end testing, assertions, fixtures, parallel execution, retries, and reporting. It automates Chromium, Firefox, and WebKit. Tests interact with a page through locators and browser APIs, then verify behavior with assertions. Playwright can also test APIs through APIRequestContext.

**Deeper understanding**

Playwright has two important layers: browser automation APIs and the Playwright Test runner. The runner adds fixtures, assertions, projects, parallel workers, retries and reports. It can automate browser UI and make direct HTTP requests.

**Interview checkpoint**

What is Playwright, and how is it different from Selenium? Explain browser support, auto-waiting, contexts and the test runner.

**Hands-on practice**

Create one UI test and one API test in the same Playwright project.

### 3. Playwright tools and ecosystem

The Playwright ecosystem includes the test runner, browser binaries, Inspector, Codegen, UI Mode, Trace Viewer, HTML reporter, and APIs for browser, context, page, and requests. Inspector helps debug and inspect locators; Codegen records browser actions as starter code; Trace Viewer helps investigate failures using action history, DOM snapshots, screenshots, and network information. Generated code should be reviewed rather than accepted blindly.

**Deeper understanding**

Use each tool for a specific job: Codegen helps draft interactions, Inspector helps inspect and debug, UI Mode helps explore runs, and Trace Viewer helps diagnose failures after execution. These tools accelerate investigation but do not replace review of generated code or test intent.

**Interview checkpoint**

When would you use Codegen, Inspector, UI Mode and Trace Viewer? What information does a trace provide?

**Hands-on practice**

Generate a login flow, refactor its locators, then inspect a failed run in Trace Viewer.

### 4. JavaScript vs TypeScript

JavaScript is the runtime language executed by Node.js and browsers. TypeScript adds a static type system and is compiled or transformed into JavaScript before execution. Types help catch mistakes during development, improve editor completion, and make framework contracts clearer. TypeScript types do not normally perform runtime validation of data received from an API or file.

## 2. TypeScript Programming

**Deeper understanding**

TypeScript is checked during development but executes as JavaScript after transformation. Its types are erased at runtime, so API payloads still need runtime validation if their shape cannot be trusted.

**Interview checkpoint**

Does TypeScript run directly in the browser? Do TypeScript types validate API responses at runtime?

**Hands-on practice**

Define a typed interface for a login request and safely validate an unknown response.

### 5. TypeScript overview and setup

TypeScript is a typed superset of JavaScript. A typical project installs TypeScript and uses a tsconfig.json file to control compiler behavior such as target, module system, strictness, and source folders. In a Playwright project, tests are commonly written in .ts files and executed through Playwright's test runner, which handles TypeScript test files.

**Deeper understanding**

The compiler configuration controls strictness and module behavior. In a Playwright project, the test runner can execute TypeScript test files; a separate build step is not normally required just to run tests.

**Interview checkpoint**

What is tsconfig.json used for? Which strict settings help catch automation defects?

**Hands-on practice**

Create a small TypeScript helper and enable strict type checking.

### 6. Dynamic vs static typing

In a dynamically typed language, type checking is primarily performed while the program runs. TypeScript provides static checking during development and compilation, even though the resulting JavaScript is dynamically executed. Static checking can catch incompatible assignments and incorrect function calls before a test runs. It cannot prove that every runtime value from an external system has the expected shape.

**Deeper understanding**

Static checking catches certain errors before execution, while runtime behavior still depends on actual values. TypeScript does not make JavaScript statically typed at runtime. Narrowing is required when a value may have multiple possible types.

**Interview checkpoint**

What errors can static typing catch, and what errors can it not catch?

**Hands-on practice**

Write a function accepting string or number and narrow the type safely.

### 7. Type annotations and inference

A type annotation explicitly declares the expected type, such as `const retries: number = 2`. Type inference means TypeScript works out a type from the assigned value or expression, so every variable does not need an annotation. Use explicit types for public interfaces, function contracts, fixtures, and complex data; allow inference for straightforward local variables.

**Deeper understanding**

Annotations are most useful at boundaries: function parameters and returns, fixtures, shared test data and public helper interfaces. Inference keeps local code concise. Avoid annotating every trivial variable when the compiler already knows its type.

**Interview checkpoint**

What is the difference between type annotation and type inference? When would you explicitly type a function return?

**Hands-on practice**

Create a typed helper that accepts credentials and returns a Promise of a typed result.

### 8. Data types

Common TypeScript types include string, number, boolean, arrays, tuples, object types, null, undefined, void, never, any, and unknown. `any` disables much of the type checking; `unknown` requires narrowing before use and is safer for untrusted values. Union types allow a value to be one of several types. Types help describe test data, API responses, configuration, and helper functions.

**Deeper understanding**

Use unknown for untrusted values and narrow it before access. Avoid any because it disables checking and allows mistakes to spread. Union types and literal types are useful for constrained states such as test environments or order statuses.

**Interview checkpoint**

Compare any and unknown. Explain union types, null and undefined.

**Hands-on practice**

Type an API response with optional fields and handle missing values safely.

### 9. Functions

Functions package reusable behavior. TypeScript supports named functions, arrow functions, optional and default parameters, rest parameters, and explicit return types. In automation frameworks, functions can represent reusable actions such as login, creating test data, or validating a response. Prefer functions with clear inputs and outputs over large helpers that hide many unrelated actions.

**Deeper understanding**

A well-designed helper has one clear responsibility, explicit inputs and a predictable result. Async helpers should expose their Promise return and callers should await them. Avoid helpers that hide several unrelated UI actions or swallow errors.

**Interview checkpoint**

Explain optional parameters, default parameters, rest parameters and async function return types.

**Hands-on practice**

Write reusable login and API-user-creation helpers with typed inputs.

### 10. Classes and constructors

A class defines a blueprint for objects, including properties and methods. A constructor initializes an instance when it is created. In a Page Object Model, a page class often receives a Playwright Page object in its constructor and stores locators or exposes methods representing user actions. Keep page methods focused on a page's behavior rather than putting every test assertion into one large class.

**Deeper understanding**

A constructor receives dependencies and initializes the instance. In POM, injecting the Playwright Page makes the page object explicit and testable. Do not create a new browser or page inside every page-object method.

**Interview checkpoint**

Why does a page object receive Page in its constructor? What is the role of this?

**Hands-on practice**

Create a LoginPage class with locators and login actions.

### 11. Readonly and static members

A `readonly` property can be assigned during declaration or initialization but cannot normally be reassigned afterward. A `static` member belongs to the class itself rather than to each instance. These can be useful for fixed configuration or shared utility behavior, but avoid using mutable global static state for test data because parallel tests may interfere with one another.

**Deeper understanding**

Readonly protects a property from reassignment through the TypeScript type system; it does not deeply freeze nested objects at runtime. Static members belong to the class, not an instance. Avoid shared mutable static test data in parallel execution.

**Interview checkpoint**

Compare readonly and static. Can readonly guarantee deep immutability at runtime?

**Hands-on practice**

Define immutable role names and a utility method; explain why test records should not be static.

### 12. Inheritance and super

Inheritance lets a class extend another class and reuse or specialize its behavior. The `super` keyword calls a parent constructor or parent method. In test frameworks, inheritance can share common behavior, but deep page-object inheritance often creates tight coupling. Prefer composition and small helper objects when they make dependencies clearer.

**Deeper understanding**

Inheritance models an “is-a” relationship. A subclass can call the parent constructor with super. Deep inheritance in page objects often makes behavior hard to trace; composition is usually easier when pages merely share helpers.

**Interview checkpoint**

What does extends do? Why must super be called before using this in a derived constructor?

**Hands-on practice**

Compare a BasePage inheritance design with a composed navigation helper.

### 13. Access modifiers and encapsulation

TypeScript provides public, private, and protected access modifiers. They control where class members can be accessed in TypeScript code. Encapsulation means hiding internal implementation details and exposing a clear public interface. A page object might keep locator details private while exposing methods such as `signIn()` or `openProfile()`.

**Deeper understanding**

Public members form the usable interface; private members hide implementation details within a class; protected members are available to subclasses. Encapsulation helps page objects expose business actions without exposing every locator to every test.

**Interview checkpoint**

Compare public, private and protected. How does encapsulation improve maintainability?

**Hands-on practice**

Make locators private and expose methods such as signIn() and getErrorMessage().

### 14. Abstract classes and method overloading

An abstract class cannot be instantiated directly and can define shared behavior plus abstract methods that subclasses must implement. TypeScript method overloading uses multiple call signatures with one implementation; it is a compile-time type feature, not multiple runtime implementations. Use abstraction only when it genuinely clarifies a shared contract.

**Deeper understanding**

Abstract classes define a shared contract and may provide common implementation, but cannot be instantiated. Overload signatures improve compile-time call checking; one implementation must handle all supported signatures. Do not add abstractions without multiple real consumers.

**Interview checkpoint**

Can an abstract class be instantiated? Is TypeScript overloading the same as runtime method overloading?

**Hands-on practice**

Create an abstract notification client with two concrete implementations.

### 15. Interfaces, type aliases and enums

An interface describes the shape of an object or class contract. A type alias can name unions, intersections, primitives, tuples, and object shapes. An enum defines a set of named constants, although string unions are often a lighter alternative. These constructs are useful for typed test data, environment names, user roles, and API response contracts.

**Deeper understanding**

Interfaces are commonly used for object contracts and can be extended or implemented. Type aliases are more flexible for unions and intersections. String unions often provide a lightweight alternative to enums for a fixed set of values.

**Interview checkpoint**

When would you choose an interface, a type alias or an enum?

**Hands-on practice**

Model a User, an OrderStatus union and an Environment type.

### 16. Async/await and Promises

A Promise represents the eventual completion or failure of an asynchronous operation. `async` functions return Promises, and `await` pauses that function until a Promise settles. Playwright browser actions and many assertions are asynchronous, so they must be awaited. Missing `await` can cause tests to finish before an action or assertion has completed. Use try/catch when you need to handle or add context to errors.

## 3. Web Automation using Playwright

**Deeper understanding**

A Promise can be pending, fulfilled or rejected. Await unwraps a fulfilled value or throws a rejection inside the async function. Playwright actions and assertions return Promises, so missing await can cause race conditions or unhandled failures.

**Interview checkpoint**

What happens when you forget await on a Playwright action? How do Promise rejection and try/catch work?

**Hands-on practice**

Write two dependent asynchronous steps and demonstrate why the second must await the first.

### 17. Install Playwright and project setup

A typical setup creates a Node.js project, installs `@playwright/test`, and downloads browser binaries with the Playwright install command. The project usually contains a Playwright config, test files, and optional folders for page objects, fixtures, test data, and utilities. Keep dependencies and lockfiles committed so teammates and CI use reproducible package versions.

**Deeper understanding**

The package lockfile records the dependency tree. Browser binaries must be compatible with the installed Playwright version, so install them through the project’s Playwright command. Keep tests, configuration and supporting code organized as the project grows.

**Interview checkpoint**

What packages and commands are needed to create a Playwright Test project? Why commit the lockfile?

**Hands-on practice**

Set up a clean project, install browsers and run the sample test.

### 18. First Playwright test

A Playwright test commonly imports `test` and `expect` from `@playwright/test`. The `test()` function defines a scenario, and `expect()` checks the result. For example: `test('page title', async ({ page }) => { await page.goto('/'); await expect(page).toHaveTitle(/Home/); });`. A useful test has a clear purpose, controlled preconditions, meaningful assertions, and independent cleanup where required.

```ts
import { test, expect } from '@playwright/test';

test('home page has the expected title', async ({ page }) => {
  await page.goto('/');
  await expect(page).toHaveTitle(/Home/);
});
```

**Deeper understanding**

A test should arrange the starting state, perform an action and assert an observable outcome. A test that only navigates or clicks without checking the result gives weak confidence. Use a meaningful title that identifies the behavior being verified.

**Interview checkpoint**

Explain the test() and expect() functions. What makes an automated test reliable?

**Hands-on practice**

Write a login test that verifies both successful navigation and a visible dashboard element.

### 19. Headed and headless execution

Headed mode opens a visible browser and is useful while learning or debugging. Headless mode runs without displaying the browser window and is commonly used in CI because it is more convenient for automated execution. A test should pass in both modes; differences can reveal timing, viewport, or environment assumptions.

**Deeper understanding**

Headed mode is useful for observing behavior; headless mode is usually efficient for CI. Headless does not mean a different test API. A failure only in one mode often points to timing, viewport, rendering or environment assumptions.

**Interview checkpoint**

What is the difference between headed and headless execution? Why is headless common in CI?

**Hands-on practice**

Run the same test in both modes and compare behavior.

### 20. Playwright configuration

The Playwright config file controls settings such as test directory, baseURL, timeout, retries, workers, reporter, projects, browser/device settings, and whether tests may run fully in parallel. Use projects to run the same tests against multiple browsers or configurations. Keep environment-specific values configurable and avoid hard-coding secrets.

**Deeper understanding**

Configuration is the central place for defaults and projects. Projects can represent browsers, devices or environments. Avoid putting secrets in config files; read them from environment variables or a secret store and validate required values early.

**Interview checkpoint**

Explain baseURL, projects, workers, retries, timeout and reporter in playwright.config.ts.

**Hands-on practice**

Configure Chromium and Firefox projects with a baseURL and HTML reporter.

### 21. Built-in locators

Locators identify elements on a page and are the recommended way to interact with them. Prefer user-facing locators such as `getByRole`, `getByLabel`, `getByText`, and `getByPlaceholder`, or a stable test ID when appropriate. Locators are re-evaluated when used, which helps with dynamic pages. Scope locators to a parent when repeated labels or buttons exist.

```ts
await page.getByRole('button', { name: 'Sign in' }).click();
await page.getByLabel('Email').fill('qa@example.com');
await expect(page.getByText('Welcome')).toBeVisible();
```

**Deeper understanding**

Role and label locators align tests with how users and assistive technologies perceive the page. getByTestId is appropriate when a stable test contract is needed. Locators are lazy and re-resolve elements when actions run, which helps with dynamic DOM updates.

**Interview checkpoint**

Why are getByRole and getByLabel preferred? What makes a locator resilient?

**Hands-on practice**

Replace brittle CSS selectors in a form test with accessible locators.

### 22. CSS selectors and XPath

CSS selectors identify elements by attributes, classes, IDs, and relationships. XPath can express more complex document relationships. Both can be useful when accessible or user-facing locators are unavailable, but selectors tied to generated classes or deep DOM structure are brittle. Prefer stable attributes and readable locators; use XPath only when it offers a clear advantage.

**Deeper understanding**

CSS and XPath are selector languages, not inherently bad. Their reliability depends on what they target. Stable IDs, data attributes and semantic relationships are safer than generated classes, positional indexes or long absolute XPath expressions.

**Interview checkpoint**

When would you use CSS or XPath instead of role-based locators? Why are absolute XPath selectors fragile?

**Hands-on practice**

Write a scoped selector for a specific table row and its action button.

### 23. Dynamic element handling

Dynamic elements may appear after network responses, animations, or user actions. Playwright locators and web-first assertions automatically wait for relevant conditions and retry within their timeout. Check visibility, enabled state, text, or count using locator assertions. Avoid fixed sleeps because they slow tests and do not guarantee the page is ready.

**Deeper understanding**

A locator can represent an element before it exists; Playwright resolves it when used. Assertions such as toBeVisible retry until success or timeout. Use the condition that reflects readiness, such as a result row appearing, rather than waiting a fixed number of milliseconds.

**Interview checkpoint**

How do you handle an element that appears after an API response? Why avoid waitForTimeout?

**Hands-on practice**

Wait for a search result to appear after submitting a query.

### 24. UI interactions

Playwright supports actions such as `click()`, `fill()`, `check()`, `uncheck()`, `selectOption()`, and keyboard input. Choose the action that matches the control's behavior. After an action, assert the meaningful outcome—for example, a confirmation message or updated value—rather than merely checking that the click did not throw an error.

**Deeper understanding**

Choose an action that matches the control: fill for text inputs, check for checkboxes, selectOption for native selects and click for buttons. Playwright checks actionability before many actions. Always assert the business outcome after interaction.

**Interview checkpoint**

Compare fill(), type(), click(), check() and selectOption(). What do you assert after an action?

**Hands-on practice**

Automate a form containing text, checkbox, dropdown and submit controls.

### 25. Web tables and date pickers

For tables, locate the correct row using a unique cell value and then inspect or interact with cells in that row. Avoid selecting a row only by its position unless ordering is part of the requirement. Date pickers may be native inputs or custom widgets; use `fill()` for supported date inputs or interact with the calendar controls and assert the selected date.

**Deeper understanding**

A robust table test finds a row by business data, then scopes the action to that row. Date pickers vary: native date inputs can often be filled, while custom calendars require user-like selection. Validate the final selected date and any business rules around it.

**Interview checkpoint**

How do you click Edit for the row containing a particular customer? How do native and custom date pickers differ?

**Hands-on practice**

Find a record by unique text, edit only that row and select a date.

### 26. iFrames

An iframe contains a separate browsing context embedded in a page. Playwright's `frameLocator()` lets a test locate elements inside an iframe, for example `page.frameLocator('#payment-frame').getByLabel('Card number')`. Identify the correct frame and use normal locator and assertion practices within it.

**Deeper understanding**

An iframe has its own document context. frameLocator scopes subsequent locators into that frame and can be chained with normal locator methods. If a frame is cross-origin, browser security restricts direct page JavaScript access, but browser automation can still interact through the frame context.

**Interview checkpoint**

What is an iframe? How do you locate an element inside one?

**Hands-on practice**

Fill and submit a form embedded in an iframe.

### 27. Multiple tabs and windows

A new tab or popup is represented by another Page in the same browser context. Wait for the `popup` event while performing the action that opens it, then interact with the returned page. For example, use `const popupPromise = page.waitForEvent('popup'); await page.getByRole('link', { name: 'Open' }).click(); const popup = await popupPromise;`. Waiting before clicking avoids missing a fast popup event.

**Deeper understanding**

A popup is another Page in the same BrowserContext. Register the popup wait before the click that triggers it to avoid missing the event. Then use the returned Page for navigation, locators and assertions.

**Interview checkpoint**

What is the difference between a new page and a new browser context? How do you capture a popup?

**Hands-on practice**

Click a link that opens a new tab and verify its heading and URL.

### 28. Alerts and dialogs

Browser dialogs include alert, confirm, and prompt. Playwright emits a dialog event; a test can accept or dismiss it and optionally provide prompt text. Register the handler before triggering the action. If no handler is registered, Playwright generally dismisses dialogs automatically, so explicitly handle them when dialog behavior is part of the scenario.

**Deeper understanding**

Dialog handling must be registered before the action that triggers the dialog. The handler can accept, dismiss or supply prompt text. Dialogs are different from HTML modal dialogs, which are ordinary DOM elements and should be handled with locators.

**Interview checkpoint**

Compare JavaScript alert/confirm/prompt dialogs with HTML modals. What happens if no dialog handler is registered?

**Hands-on practice**

Accept a confirm dialog and verify the resulting page state.

### 29. Mouse and keyboard actions

The mouse API supports movement, clicks, and more advanced pointer interactions; the keyboard API supports key presses and text entry. Locator methods such as `hover()` and `press()` are often simpler and more resilient. Use low-level mouse coordinates only when the behavior genuinely requires coordinate-based interaction, such as a canvas or drag operation.

**Deeper understanding**

High-level locator actions should be preferred because they include locator resolution and actionability checks. The low-level mouse and keyboard APIs are useful for drag paths, canvas interactions or exact key sequences. Coordinate-based actions are more sensitive to layout changes.

**Interview checkpoint**

When would you use page.mouse instead of locator.click? How do you press keyboard shortcuts?

**Hands-on practice**

Implement a keyboard shortcut and a drag operation where the UI supports it.

### 30. Scrolling and file uploads

Scroll into view with `locator.scrollIntoViewIfNeeded()` when necessary; Playwright actions often scroll automatically. Upload a file with `setInputFiles()` on a file input. For a file chooser triggered by a button, wait for the `filechooser` event before clicking, then set the selected file. Keep test files in a controlled test-data folder.

**Deeper understanding**

Most Playwright actions scroll targets into view automatically. Explicit scrolling is useful when testing lazy-loaded content or when a specific scroll container matters. File uploads use setInputFiles or a filechooser event; do not automate the operating system file dialog with coordinate clicks.

**Interview checkpoint**

How do you upload a file? How do you handle a file chooser?

**Hands-on practice**

Upload a valid file and an invalid file, then assert validation feedback.

### 31. Browser, context and page

A Browser represents the browser process. A BrowserContext is an isolated session with its own cookies and storage, similar to a separate browser profile. A Page is a tab within a context. Playwright Test creates isolated contexts for tests by default through fixtures, helping prevent one test's session data from leaking into another.

**Deeper understanding**

The hierarchy is Browser → BrowserContext → Page. A context isolates session state and can contain multiple tabs. Playwright Test’s page fixture is typically created in a fresh context for each test, providing isolation without launching a separate browser process for every test.

**Interview checkpoint**

Explain Browser, BrowserContext and Page with a real example. Why use multiple contexts?

**Hands-on practice**

Create two contexts representing two users and prove their cookies are isolated.

### 32. Cookies and storage state

Cookies store server-side session-related values; localStorage and sessionStorage are browser storage mechanisms. Playwright can inspect or set cookies through a context and save or reuse authentication state with `storageState`. Treat saved state files as sensitive if they contain session credentials, and do not commit them to a public repository.

**Deeper understanding**

Cookies are scoped by domain, path and security attributes. localStorage persists by origin; sessionStorage is scoped to a tab session. storageState can save cookies and local storage for reuse. Treat the file as a credential because it may contain an authenticated session.

**Interview checkpoint**

Compare cookies, localStorage and sessionStorage. How does storageState help avoid repeated login?

**Hands-on practice**

Save an authenticated state, reuse it in a test and keep the state file out of Git.

### 33. Viewport, proxy and SSL

Viewport settings control the browser page's visible dimensions and help test responsive layouts. Proxy configuration routes browser traffic through a proxy server. HTTPS error handling can be configured for controlled test environments, but disabling certificate verification should not be used as a production security workaround. Test both relevant viewport sizes and real certificate behavior where appropriate.

**Deeper understanding**

Viewport emulates the visible page dimensions, not a complete physical device. Proxy settings route browser traffic through an intermediary. Ignoring HTTPS errors may be acceptable in a controlled test environment, but it hides certificate problems and should not become a production workaround.

**Interview checkpoint**

What does viewport emulate? Why is ignoring HTTPS errors risky?

**Hands-on practice**

Run responsive checks at desktop and mobile viewport sizes.

### 34. Shadow DOM and SVG

Shadow DOM encapsulates a component's internal DOM. Playwright's locators can pierce open shadow roots in many cases, while closed shadow roots are not directly accessible through normal DOM locators. SVG elements use the SVG namespace; use accessible names, text, or stable attributes to locate them. Avoid relying on complex generated SVG paths where a user-facing locator exists.

## 4. Advanced Playwright Features

**Deeper understanding**

Open shadow roots encapsulate component markup while still allowing supported locator traversal. Closed shadow roots intentionally restrict access. SVG is XML-based vector markup; target stable attributes, accessible names or text rather than brittle path coordinates.

**Interview checkpoint**

What is Shadow DOM? What is the difference between open and closed shadow roots?

**Hands-on practice**

Locate and click a button inside an open shadow-root component and inspect an SVG icon’s accessible label.

### 35. Auto-waiting

Before actions such as click, Playwright checks actionability conditions including visibility, stability, enabled state, and whether the element can receive events. Web-first assertions retry until the expected condition is met or times out. Auto-waiting reduces timing-related failures, but it does not replace correct test design or waiting for a specific business condition.

**Deeper understanding**

Auto-waiting is not a universal wait for every application process. It checks actionability before actions and retries web-first assertions. If the application has background work, wait for an observable business condition, such as a completed status or response, rather than assuming a click means completion.

**Interview checkpoint**

Which actionability checks does Playwright perform? Does auto-waiting guarantee an API workflow has finished?

**Hands-on practice**

Replace a fixed sleep with a locator assertion or response wait.

### 36. Timeout strategies

Timeouts define how long Playwright waits for tests, actions, navigation, or assertions. Set sensible defaults and override them only for operations that genuinely take longer. Increasing every timeout can hide performance problems and make failures slower. Prefer waiting for a meaningful condition over adding arbitrary delays.

**Deeper understanding**

Timeouts are safety limits, not synchronization strategies. Test timeout covers the test; expect timeout covers assertion retries; action and navigation timeouts apply to their operations. Tune them based on observed system behavior and keep failure messages actionable.

**Interview checkpoint**

Explain test, assertion and action timeouts. Why is increasing all timeouts a poor fix?

**Hands-on practice**

Set a sensible global expect timeout and a longer timeout for one genuinely slow operation.

### 37. Hard and soft assertions

A normal `expect()` assertion fails the test immediately when it does not pass. A soft assertion records the failure and allows the test to continue, with failures reported at the end of the test. Use soft assertions when collecting multiple independent checks is useful; do not continue when later steps depend on a failed prerequisite.

**Deeper understanding**

Hard assertions stop the current test at the first failure. Soft assertions record failures and continue, which is useful for independent checks on one screen. Do not use soft assertions when later actions require the failed condition to be true.

**Interview checkpoint**

When would you use expect.soft? What risk comes from continuing after a failed prerequisite?

**Hands-on practice**

Validate several independent dashboard widgets with soft assertions.

### 38. Codegen

Codegen observes browser interactions and produces starter Playwright code. It can help discover locators and accelerate initial scripting. The output often needs refactoring: add meaningful assertions, remove redundant steps, improve locator quality, extract reusable page behavior, and make test data independent.

**Deeper understanding**

Codegen records observed interactions and suggests locators. It is a starting point, not a finished framework. Remove redundant actions, add business assertions, parameterize data, and make locators stable before committing generated code.

**Interview checkpoint**

What does Codegen generate? Why should its output be reviewed?

**Hands-on practice**

Record a workflow and refactor it into a maintainable test and page object.

### 39. Debugging and UI mode

Playwright Inspector and UI Mode help run tests interactively, inspect locators, step through actions, and view test results. Debug by reproducing the failure, identifying the first incorrect assumption, inspecting the page and network state, and confirming the root cause. Do not simply increase timeouts or add sleeps without evidence.

**Deeper understanding**

Debugging should identify the first point where actual behavior diverges from expected behavior. Inspect locator resolution, DOM state, network calls, test data and environment. UI Mode and Inspector help step through tests and inspect locators; use them to find root cause rather than masking symptoms.

**Interview checkpoint**

How do you debug a test that passes locally but fails in CI?

**Hands-on practice**

Reproduce a deliberate failure and inspect it step by step in UI Mode.

### 40. Screenshots, video and Trace Viewer

Screenshots capture a page at a point in time; video records the test's browser activity; traces provide a richer timeline of actions, snapshots, and diagnostic details. Configure when evidence should be captured, commonly on failure or retry. Use the evidence to determine whether the issue is a product defect, test defect, test data issue, or environment problem.

**Deeper understanding**

Screenshots are point-in-time evidence; video shows the browser session; traces provide a timeline with actions, snapshots and diagnostic context. Capture evidence on failure or retry to balance storage and usefulness. Check whether artifacts contain confidential information before sharing them.

**Interview checkpoint**

What does a Playwright trace contain, and how is it different from a screenshot or video?

**Hands-on practice**

Configure trace capture on failure and use the trace to identify a failing locator.

### 41. Retries and flaky tests

Retries rerun a failed test, but they do not fix the underlying cause. A flaky test passes and fails inconsistently because of timing, shared data, unstable dependencies, environment variation, or poor synchronization. Investigate repeated failures, improve isolation and waiting, and track flaky tests instead of treating retries as proof of reliability.

**Deeper understanding**

A retry can distinguish a transient failure from a repeatable failure, but a test that passes only on retry is still unstable. Common causes include shared test data, race conditions, non-deterministic dependencies and poor synchronization. Track flakiness and fix the root cause.

**Interview checkpoint**

What is a flaky test? Does a passing retry mean the defect is fixed?

**Hands-on practice**

Run a test repeatedly, identify a source of nondeterminism and remove it.

### 42. Hooks and test grouping

Hooks such as `beforeEach`, `afterEach`, `beforeAll`, and `afterAll` run setup or cleanup at defined points. `test.describe()` groups related tests and can scope hooks or configuration. Keep setup minimal and avoid shared mutable state. Understand that worker and test lifecycle behavior matters when tests execute in parallel.

**Deeper understanding**

beforeEach and afterEach run around each test; beforeAll and afterAll run around a group or file scope according to runner lifecycle. Hooks should establish and clean up state, not hide the scenario. Be careful with shared state when workers execute tests concurrently.

**Interview checkpoint**

Compare beforeEach and beforeAll. What problems can shared state create?

**Hands-on practice**

Group login-related tests and use per-test setup with safe cleanup.

### 43. Tags and annotations

Tags and annotations add metadata to tests, such as smoke, regression, feature area, or issue reference. Tags can be used to filter test runs. Annotations can mark tests as slow, skipped, expected to fail, or associated with a known issue. Use them transparently and remove obsolete skips or annotations when the issue is fixed.

**Deeper understanding**

Tags are metadata commonly used to select subsets of tests, such as @smoke or @regression. Annotations describe execution expectations or status, such as slow, skip, fixme or fail. Skips and expected failures should have a reason and an owner or removal condition.

**Interview checkpoint**

How do you run only smoke tests? What is the difference between a tag and an annotation?

**Hands-on practice**

Tag smoke tests and configure a command that runs only that tag.

### 44. Parallel execution

Playwright can run tests across multiple workers, reducing total execution time. Parallel execution is safe only when tests are independent: avoid shared accounts, conflicting records, fixed filenames, or global mutable state. Use unique test data, isolated contexts, and controlled cleanup. More workers can also overload a test environment, so tune concurrency based on capacity.

**Deeper understanding**

Workers execute tests concurrently in separate worker processes. Tests must not rely on execution order or shared mutable records. Use unique test data, isolated sessions and deterministic cleanup. More workers can increase load and cause failures if the test environment has limited capacity.

**Interview checkpoint**

How does Playwright parallelism work? What must be true before tests are safe to run in parallel?

**Hands-on practice**

Run tests with multiple workers and remove shared account/data collisions.

### 45. Parameterization and data-driven testing

Data-driven testing runs the same test logic with multiple input sets. In Playwright this can be done by iterating over typed test data or defining separate tests for each case. Give each case a clear name and keep data readable. Include positive, negative, boundary, and validation cases instead of repeating only similar happy paths.

**Deeper understanding**

Parameterization applies the same test logic to multiple well-named datasets. Each dataset should represent a meaningful equivalence class or boundary, not arbitrary repetition. Ensure test titles identify the data case and each test can run independently.

**Interview checkpoint**

How do you cover positive, negative and boundary cases using data-driven tests?

**Hands-on practice**

Create parameterized tests for valid, invalid and boundary input values.

### 46. HTML and Allure reporting

The built-in HTML reporter provides test results, errors, and execution details. Allure is an additional reporting ecosystem that can organize results, steps, attachments, and history when configured. Reports are only useful when tests have clear names and useful assertions. In CI, publish report folders and trace artifacts so failures can be investigated after the run.

**Deeper understanding**

The HTML reporter is built into Playwright and gives a ready-to-open report. Allure requires additional setup and can provide richer history and step organization. A report is only as useful as test names, assertions and attached evidence.

**Interview checkpoint**

Compare Playwright HTML and Allure reports. What artifacts would you publish from CI?

**Hands-on practice**

Generate an HTML report and attach a trace to a failed test.

### 47. Page Object Model (POM)

POM organizes automation code around application pages or components. A page object encapsulates locators and user actions, while test files describe the scenario and verify outcomes. It reduces duplication and makes UI changes easier to maintain. Avoid turning page objects into giant classes or hiding important assertions and business meaning behind generic methods.

**Deeper understanding**

POM separates test intent from UI implementation. A page object owns page-specific locators and actions; the test orchestrates the business scenario and asserts outcomes. Avoid returning raw implementation details everywhere or creating a giant BasePage with unrelated methods.

**Interview checkpoint**

What problem does POM solve? What belongs in a page object versus a test?

**Hands-on practice**

Build LoginPage and DashboardPage and write a readable end-to-end test.

### 48. Package.json scripts

The package.json scripts section defines repeatable project commands such as running all tests, smoke tests, API tests, or a selected browser project. Scripts make local and CI execution consistent. Use clear names and pass through supported Playwright CLI options when needed. Keep package dependencies and the lockfile synchronized.

**Deeper understanding**

Scripts provide consistent aliases for common commands and can pass CLI options to Playwright. Keep scripts predictable and document them. The package lockfile should match package.json so local and CI installs resolve the same dependency versions.

**Interview checkpoint**

Why use npm scripts instead of remembering long commands? What is the role of package-lock.json?

**Hands-on practice**

Add scripts for all tests, smoke tests, API tests and a specific browser.

### 49. Visual testing

Visual testing compares a screenshot or visual region with a previously approved baseline. Playwright supports screenshot assertions such as `toHaveScreenshot()`. Differences can be caused by real UI changes, fonts, animations, viewport, browser versions, or rendering variation. Control the environment and review baseline updates carefully; do not automatically approve every visual difference.

**Deeper understanding**

Screenshot assertions compare rendered output against a baseline with configured tolerance. Differences can result from real regressions or environmental noise such as fonts, animation, browser version and viewport. Baseline changes should be reviewed like code changes, not accepted automatically.

**Interview checkpoint**

What is a visual baseline? What causes false positives in screenshot comparison?

**Hands-on practice**

Create a stable screenshot test and control animations and viewport.

### 50. Accessibility testing with axe

Accessibility testing checks whether an interface can be used by people with different abilities and assistive technologies. Axe can identify many automated accessibility rule violations, such as missing accessible names or invalid ARIA usage. Automated scans do not prove full WCAG conformance; keyboard, screen-reader, and human evaluation may still be needed. Treat findings by impact and context.

## 5. API Testing using Playwright

**Deeper understanding**

Axe performs automated rule checks against rendered pages. It can find issues such as missing accessible names and some ARIA misuse, but it cannot fully judge usability or conformance. Combine automated scans with keyboard navigation and assistive-technology review.

**Interview checkpoint**

What can axe detect, and what can it miss? Does a clean scan prove WCAG compliance?

**Hands-on practice**

Run an axe scan on a form and classify violations by impact.

### 51. APIRequestContext

APIRequestContext sends HTTP requests without needing browser UI interaction. Playwright exposes request fixtures and methods such as `get`, `post`, `put`, `patch`, and `delete`. It is useful for API tests, creating test data, validating backend behavior, and preparing state for UI tests. Dispose manually created request contexts when they are no longer needed.

```ts
import { test, expect } from '@playwright/test';

test('GET users', async ({ request }) => {
  const response = await request.get('/api/users');
  expect(response.status()).toBe(200);
  const body = await response.json();
  expect(body).toBeTruthy();
});
```

**Deeper understanding**

The request fixture is convenient because Playwright Test manages its lifecycle. A standalone APIRequestContext is useful when you need custom isolation or configuration and should be disposed when finished. API tests can share typed helpers and environment configuration with UI tests.

**Interview checkpoint**

What is APIRequestContext? How is it different from making a request through page UI?

**Hands-on practice**

Use the request fixture to call a test endpoint and validate its response.

### 52. HTTP methods

GET retrieves a resource; POST commonly creates or submits data; PUT replaces a resource representation; PATCH partially updates a resource; DELETE requests removal. The actual semantics depend on the API contract. Tests should verify expected status codes and response behavior, and should not assume every service implements methods identically.

**Deeper understanding**

HTTP method semantics guide how clients interact with resources. GET is intended to retrieve; POST commonly creates or triggers processing; PUT generally replaces; PATCH partially modifies; DELETE requests removal. Idempotency and status codes depend on the API contract and must be tested as specified.

**Interview checkpoint**

Compare PUT and PATCH. What does idempotent mean? Is POST always non-idempotent?

**Hands-on practice**

Test create, read, update and delete operations using the service contract.

### 53. Request bodies and parameters

Request bodies carry data, commonly JSON, for methods such as POST, PUT, and PATCH. Path parameters identify a resource, such as `/users/123`; query parameters filter or modify a request, such as `/users?active=true`. Keep test payloads readable and validate both successful and invalid input behavior against the API contract.

**Deeper understanding**

Path parameters identify a resource; query parameters refine or filter a request; headers carry metadata such as authorization and content type; the body carries submitted data. Encode values correctly and assert how the server handles missing, malformed and boundary inputs.

**Interview checkpoint**

Compare path params, query params, headers and request body. Where would you send a filter?

**Hands-on practice**

Send a request with path, query, header and JSON body values.

### 54. API response validation

API tests should validate more than the status code. Check response headers, content type, required JSON fields, data types, business rules, and relevant values. Parse the response body and assert the contract. Avoid brittle checks on fields that are intentionally dynamic, such as generated IDs or timestamps, unless their format or behavior is what you are testing.

**Deeper understanding**

A status code alone does not prove correctness. Validate content type, schema, required fields, data types, business constraints and relevant values. Avoid asserting unstable fields exactly unless the contract defines their format or value.

**Interview checkpoint**

What should you validate in an API response besides status? How do you validate optional fields?

**Hands-on practice**

Validate a response body including required, optional and constrained fields.

### 55. API chaining

API chaining uses data from one response in a later request—for example, create a user, capture its ID, retrieve it, update it, and delete it. This verifies related operations and realistic workflows. Keep each step's dependency explicit and clean up created records so repeated or parallel runs do not pollute the environment.

**Deeper understanding**

Chained tests create dependencies between operations, so make the sequence explicit and clean up resources in finally or a dedicated teardown. Prefer unique data per run. If one step fails, report which operation failed and avoid leaving orphan records.

**Interview checkpoint**

How do you pass an ID from POST response to a later GET request? How do you clean up test data?

**Hands-on practice**

Create a unique record, retrieve and update it, then delete it.

### 56. Authentication

APIs may use Basic authentication, bearer tokens, API keys, or other schemes. Send credentials through the correct header or request option specified by the API contract. Store secrets in environment variables or a secrets manager, never in source control or logs. Test missing, invalid, expired, and valid credentials where relevant.

**Deeper understanding**

Authentication establishes identity; authorization determines what that identity is allowed to do. Tests should cover valid, invalid, missing and expired credentials plus role-based access where relevant. Never log tokens or commit secrets. Use least-privilege test credentials.

**Interview checkpoint**

Compare authentication and authorization. How would you test a 401 versus a 403 response?

**Hands-on practice**

Test valid and invalid bearer tokens and a user without the required role.

### 57. Network interception

Playwright can observe and control network traffic using APIs such as `page.route()` and `page.on('request')` or `page.on('response')`. Routing can mock responses, modify requests, or block selected resources. Mocking is useful for deterministic UI tests, but it does not replace tests against the real backend; make clear whether a test uses a mock or live service.

## 6. Playwright Integration with AI

**Deeper understanding**

Routing can mock or modify traffic for deterministic UI tests; event listeners can observe requests and responses. A mocked test verifies frontend behavior under controlled responses, not the real backend integration. Label mocks clearly and retain separate tests against the real service.

**Interview checkpoint**

How do route() and response events help testing? What is the risk of mocking every API?

**Hands-on practice**

Mock a failed API response and verify the UI error message.

### 58. Generative AI fundamentals

Generative AI models produce content such as text, code, images, or structured output based on learned patterns and prompts. In testing, they can help draft test ideas, generate data, explain failures, and create code suggestions. Outputs can be incorrect, incomplete, or fabricated, so generated tests and conclusions must be validated against requirements and actual application behavior.

**Deeper understanding**

Generative models predict outputs from learned patterns and provided context; they do not inherently know whether generated test logic matches the business requirement. Use them for drafts and analysis, then verify against acceptance criteria and real system behavior.

**Interview checkpoint**

Give examples of useful and risky uses of generative AI in QA.

**Hands-on practice**

Ask an AI model for boundary test ideas and verify each against a requirement.

### 59. Large Language Models (LLMs)

An LLM is a model trained to process and generate language-like sequences. Its output depends on the prompt, context, model, and sampling settings. LLMs can assist with test design and code, but may misunderstand requirements or invent APIs. Protect confidential test data and review model output before using it in a repository or pipeline.

**Deeper understanding**

LLMs generate tokens based on context and model parameters. They can produce plausible but incorrect explanations or code. Retrieval, tool use and structured output can improve workflows but do not eliminate hallucinations. Avoid sending secrets or customer data to unapproved services.

**Interview checkpoint**

What is an LLM? What is a hallucination? Why can a confident answer still be wrong?

**Hands-on practice**

Compare an LLM-generated test with the acceptance criteria and identify unsupported assumptions.

### 60. Prompt engineering

Prompt engineering means writing instructions and supplying context so a model can produce a more useful response. A strong testing prompt specifies the application behavior, role, input data, constraints, expected output format, and edge cases. Ask for traceable test cases rather than vague code, and verify every generated locator, assertion, and API endpoint.

**Deeper understanding**

A useful prompt includes role, application context, requirement, constraints, input data, output format and quality criteria. Ask the model to identify ambiguities instead of silently inventing missing rules. Require traceability from each test to a requirement.

**Interview checkpoint**

What information makes a prompt effective for test case generation? How do you reduce invented requirements?

**Hands-on practice**

Write a prompt that generates positive, negative and boundary tests with requirement references.

### 61. AI in test automation

AI can support test case ideation, test data generation, failure summarization, locator suggestions, and maintenance assistance. It should not be treated as an oracle that decides whether a product is correct. Define acceptance criteria independently, validate generated artifacts, protect sensitive information, and measure whether AI actually improves quality or productivity.

**Deeper understanding**

AI assistance can reduce drafting and analysis effort, but quality must be measured through review time, defect detection, stability and maintenance cost. Do not let AI decide expected business behavior without an authoritative requirement or oracle.

**Interview checkpoint**

Where would you use AI in the testing lifecycle? How would you measure whether it helps?

**Hands-on practice**

Use AI to summarize a trace, then verify its explanation against the actual trace evidence.

### 62. Model Context Protocol (MCP)

MCP is a protocol for connecting AI applications with external tools and context through a standardized client-server model. An MCP server can expose tools, resources, or prompts; an MCP client can discover and invoke supported capabilities. In an automation workflow, an MCP integration may allow an AI assistant to interact with browser automation tools. Apply permissions carefully and review actions before allowing changes to real systems.

**Deeper understanding**

MCP standardizes how an AI application connects to tools and context exposed by servers. The client discovers capabilities and invokes them under the permissions granted. MCP itself does not guarantee that a tool call is safe or correct; authorization, input validation and human oversight remain necessary.

**Interview checkpoint**

Explain MCP client, server and tools. Is MCP an AI model or an automation framework?

**Hands-on practice**

Draw the flow from AI client to MCP server to browser tool and identify trust boundaries.

### 63. GitHub Copilot for automation

GitHub Copilot can suggest code, tests, explanations, and refactoring based on the surrounding code and instructions. It can accelerate repetitive work, but suggestions may use incorrect APIs, weak assertions, or insecure patterns. Review the code, run it, inspect its behavior, and ensure that the resulting test genuinely verifies a requirement.

**Deeper understanding**

Copilot uses surrounding code and prompts to suggest completions or edits. It may generate outdated APIs, weak assertions or unsafe code. Treat suggestions as untrusted changes: inspect, run, test and review them like code from another contributor.

**Interview checkpoint**

How can Copilot help QA automation? What checks should happen before accepting generated code?

**Hands-on practice**

Use Copilot to draft a test, then review locators, assertions, waits and data handling.

### 64. Playwright MCP setup

Setting up a Playwright MCP workflow usually involves configuring an MCP client with the correct server command or connection details, then checking which browser tools the server exposes. Follow the version-specific setup instructions from the course or official project. Verify the server starts, inspect available tools, and test against a safe sample site before using it with important environments.

**Deeper understanding**

A setup requires a compatible MCP client, server configuration and permissions for browser access. Verify the command, package version, browser availability and exposed tools. Start with a non-sensitive test site and limit permissions before connecting it to internal environments.

**Interview checkpoint**

What components are needed to connect an MCP client to a Playwright server? How do you verify the connection?

**Hands-on practice**

Configure a local sample MCP server and inspect its available browser tools.

### 65. AI-based UI/API test generation

AI-based test generation uses requirements, UI context, API schemas, or existing code as input to propose test cases or scripts. Review coverage, test data, locator stability, assertions, cleanup, and security. Run the tests and compare them with the actual requirement. A generated test that passes is not automatically valuable if it does not check the intended behavior.

**Deeper understanding**

Generated tests need traceability to requirements, valid test data, stable locators, meaningful assertions and cleanup. For APIs, validate endpoints and schemas against authoritative documentation. For UI tests, verify that the generated interaction reflects user behavior rather than incidental DOM structure.

**Interview checkpoint**

How do you review an AI-generated test before merging it?

**Hands-on practice**

Generate tests from one acceptance criterion and build a requirement-to-test coverage table.

### 66. AI agents: planner, generator and healer

An agent workflow may divide work into roles: a planner proposes scenarios, a generator creates automation code, and a healer suggests repairs when tests fail. These are workflow roles rather than guarantees of correctness. A healing agent can accidentally weaken assertions or change the test's intent, so require review, version control, and evidence before accepting changes.

## 7. Framework Design & Development

**Deeper understanding**

An agent can plan scenarios, generate scripts or propose repairs, but each stage can introduce errors. A healer is particularly risky if it changes assertions merely to make a test pass. Keep diffs reviewable, preserve original intent and require evidence before accepting modifications.

**Interview checkpoint**

What is the difference between a planner, generator and healer? How can self-healing weaken test quality?

**Hands-on practice**

Review a proposed locator repair and verify that the original business assertion remains unchanged.

### 67. Framework architecture and folder structure

Framework architecture defines how tests, page objects, fixtures, utilities, data, configuration, and reports are organized. A clear structure separates responsibilities without creating unnecessary layers. For example, UI tests can live separately from API tests, while shared fixtures and typed test data are reusable. The design should make it easy to find, run, debug, and extend tests.

**Deeper understanding**

A maintainable framework separates test intent, UI abstractions, API clients, fixtures, data, configuration and reporting. Avoid creating layers that only forward calls. A developer should be able to locate a test, understand its dependencies and run it with minimal setup.

**Interview checkpoint**

Explain your framework folder structure and the responsibility of each folder.

**Hands-on practice**

Create a small structure for UI tests, API tests, pages, fixtures, data and utilities.

### 68. Configuration management

Configuration management keeps environment-specific settings such as base URLs, credentials, feature flags, and timeouts outside test logic. Use environment variables or secure secret storage for sensitive values. Validate required configuration at startup so failures are clear. Avoid checking credentials into Git or mixing development and production settings.

**Deeper understanding**

Configuration should vary by environment without changing test code. Validate required values at startup and separate public settings from secrets. Avoid silently defaulting to production or a sensitive environment when a variable is missing.

**Interview checkpoint**

How do you manage dev, QA and staging URLs and credentials? How do you prevent secrets from entering Git?

**Hands-on practice**

Load baseURL from environment variables and fail fast when required config is absent.

### 69. Page object classes

A page object class represents a page or reusable UI component. It usually receives a Page instance, defines locators, and exposes methods for user actions. Keep method names meaningful and avoid overly generic methods that hide what the test is doing. Assertions can remain in tests when they express scenario expectations, while page-specific state checks may be encapsulated when appropriate.

**Deeper understanding**

A page object should model a page or component and expose meaningful user actions. Keep selectors close to the component they describe. Tests should remain readable and retain important business assertions rather than delegating all meaning into opaque helper methods.

**Interview checkpoint**

What methods and properties belong in a page object? How do you avoid a god class?

**Hands-on practice**

Implement a page object for a brokerage order-entry form with focused methods.

### 70. Test data management

Test data management controls the inputs and records required for repeatable tests. JSON and CSV files can store structured or tabular data, but data should be validated and selected deliberately. Avoid hard-coded shared accounts or records that multiple workers modify. Create unique data when needed and clean it up safely after the test.

**Deeper understanding**

Test data must be isolated, valid for the scenario and safe to use in the target environment. Prefer API setup where appropriate, unique identifiers for parallel runs and deterministic cleanup. Never use real customer records or production credentials in sample repositories.

**Interview checkpoint**

How do you create and clean test data? How do you avoid collisions in parallel tests?

**Hands-on practice**

Create unique test data through an API and remove it after the test.

### 71. Utilities and helper functions

Utilities and helpers centralize genuinely reusable operations such as date formatting, API data creation, or common assertions. They should have clear names, typed inputs, predictable outputs, and limited side effects. Do not create helpers for every one-line action; excessive abstraction makes tests harder to read and debug.

**Deeper understanding**

Utilities should solve repeated cross-cutting problems and avoid hidden side effects. A helper that performs many unrelated steps makes failures difficult to locate. Keep domain-specific behavior in page objects or API clients and generic transformations in utilities.

**Interview checkpoint**

How do you decide whether code belongs in a utility, page object or test?

**Hands-on practice**

Refactor repeated date formatting into a pure typed helper.

### 72. Data providers and Faker

A data provider supplies multiple inputs to a test. Faker libraries generate realistic-looking values such as names, email addresses, and phone numbers. Generated data should meet application validation rules and be reproducible when debugging; use fixed seeds or log generated values where appropriate. Faker data is synthetic and should not be mistaken for real customer data.

**Deeper understanding**

Data providers supply explicit, reviewable scenario inputs. Faker creates synthetic values but may produce values that violate application-specific rules or uniqueness constraints. Seed randomness or record generated values when reproducibility matters.

**Interview checkpoint**

Why use Faker? How do you make generated data reproducible and valid?

**Hands-on practice**

Generate unique emails and valid names, then log the seed or data identifier for debugging.

### 73. Execution and reporting strategy

An execution strategy defines which suites run, in what order, on which browsers, and with what level of parallelism. Tags can separate smoke, regression, API, or feature tests. Reports and artifacts should be retained where they help diagnose failures. Keep fast feedback suites focused and run broader regression suites at an appropriate cadence.

## 8. CI/CD, Git, GitHub & Jenkins

**Deeper understanding**

A strategy defines suite selection, browser coverage, cadence, parallelism and artifact retention. Smoke tests should provide fast critical feedback; broader regression can run on a schedule or before release. Track duration, failure patterns and flaky tests to improve the suite.

**Interview checkpoint**

How would you design smoke and regression execution for a CI pipeline?

**Hands-on practice**

Create smoke and regression tags and explain when each suite should run.

### 74. Git fundamentals

Git is a distributed version control system. The working tree contains local changes, the staging area selects changes for the next commit, and a commit records a snapshot with a message. Common commands include `git status`, `git add`, `git commit`, `git log`, and `git diff`. Commit small, meaningful changes so automation framework history is easy to review.

```bash
git status
git add .
git commit -m "Add Playwright practice"
git log --oneline
```

**Deeper understanding**

Git has a working tree, staging area and commit history. git add stages selected changes; git commit records them locally; git push sends commits to a remote. git diff and git status help inspect what will be committed. A commit message should describe the change, not merely name a file.

**Interview checkpoint**

Explain working directory, staging area, commit and remote. What does git add . do?

**Hands-on practice**

Make a change, inspect git status and diff, stage only intended files and commit.

### 75. Git branching and collaboration

Branches let developers work on changes independently. A typical workflow creates a feature branch, commits changes, pushes it, and opens a pull request for review. Merges combine histories; conflicts occur when changes overlap and must be resolved deliberately. Run relevant tests after resolving conflicts before merging the branch.

**Deeper understanding**

A branch is a movable reference to a line of development. Pull requests enable review and CI checks before integration. Conflicts require understanding both changes; do not blindly accept one side. Re-run relevant tests after resolving conflicts.

**Interview checkpoint**

Explain feature branch, pull request, merge and conflict resolution. What do you do after resolving a conflict?

**Hands-on practice**

Create a feature branch, make a commit, merge a change and resolve a deliberate conflict.

### 76. GitHub repositories

GitHub hosts Git repositories and adds collaboration features such as pull requests, issues, reviews, and Actions. A good automation repository includes a README with setup and execution instructions, a clear folder structure, dependency lockfile, and safe handling of secrets. Do not commit generated reports, credentials, or large transient artifacts unless the project specifically requires them.

**Deeper understanding**

A repository stores source, history and collaboration metadata. A useful automation repo documents prerequisites, setup, commands, test structure and reporting. Keep secrets, local state and transient artifacts out of version control using .gitignore and secret scanning.

**Interview checkpoint**

What should a professional Playwright repository README contain? Which files should not be committed?

**Hands-on practice**

Prepare a repository README and .gitignore for a Playwright project.

### 77. CI/CD fundamentals

Continuous Integration (CI) automatically builds and tests changes as they are integrated. Continuous Delivery or Deployment extends the pipeline toward releasing software, with deployment either requiring approval or happening automatically depending on the process. A test pipeline commonly checks out code, installs dependencies and browsers, runs tests, and publishes reports and artifacts.

**Deeper understanding**

CI validates changes frequently through automated builds and tests. Continuous Delivery keeps software deployable with release approval; Continuous Deployment automatically releases qualifying changes. A pipeline should fail clearly when required quality checks fail and retain evidence for investigation.

**Interview checkpoint**

Differentiate CI, Continuous Delivery and Continuous Deployment. Where do automated tests fit?

**Hands-on practice**

Draw a pipeline from commit to test execution, report publication and deployment gate.

### 78. GitHub Actions

GitHub Actions runs automated workflows defined in YAML files under `.github/workflows`. A workflow contains triggers, jobs, runners, and steps. A Playwright job typically checks out code, sets up Node.js, installs dependencies, installs required browsers, runs tests, and uploads reports or traces. Store secrets in repository or environment secrets rather than YAML files.

**Deeper understanding**

A workflow is YAML triggered by events or schedules. Jobs run on runners and contain steps or actions. Use setup-node, dependency installation, browser installation, test execution and artifact upload. Pin or control versions and store credentials in GitHub Secrets.

**Interview checkpoint**

Explain workflow, event, job, runner, step and artifact. How do you run Playwright on a push?

**Hands-on practice**

Create a workflow that runs tests on push and uploads the HTML report on completion.

### 79. Docker integration

Docker packages an application or test environment into an image that runs as a container. A Dockerfile describes how to build the image. Running Playwright in Docker can make browser dependencies and execution environments more consistent, especially in CI. Use a compatible Playwright image/version and understand volume mounts, environment variables, and artifact collection.

**Deeper understanding**

An image is a packaged filesystem and configuration; a container is a running instance. Playwright images include browser dependencies and must match the Playwright version used by the project. Mount report directories or upload artifacts so results survive container exit.

**Interview checkpoint**

Differentiate image and container. Why should Playwright Docker image versions match package versions?

**Hands-on practice**

Run a Playwright suite in a compatible container and export its report.

### 80. Jenkins integration

Jenkins is an automation server that runs jobs and pipelines. A Jenkins Pipeline can be written in a Jenkinsfile with stages such as checkout, dependency installation, test execution, and report publishing. Jenkins agents provide the machines or containers where work runs. Manage credentials through Jenkins credentials facilities and retain test reports as build artifacts.

**Deeper understanding**

A Jenkinsfile defines pipeline stages and can run on configured agents. Credentials should be injected through Jenkins credentials facilities. Publish reports even when tests fail, using post actions or equivalent pipeline handling, so diagnosis is possible.

**Interview checkpoint**

What are Jenkins agent, stage and Jenkinsfile? How do you publish reports after a failed test stage?

**Hands-on practice**

Create a declarative pipeline with checkout, install, test and report publishing stages.

### 81. Automated test execution in pipelines

Automated pipeline execution makes tests run consistently after code changes or on a schedule. A reliable pipeline uses pinned dependencies, installs compatible browsers, configures environment variables, handles secrets securely, and publishes reports and traces. Distinguish product failures from infrastructure failures, and make the pipeline's exit status reflect test results accurately.

## Suggested practical capstone

Build a small automation framework that contains:

1. UI tests for login, search, form validation, and one multi-page workflow.
2. API tests for GET, POST, PUT/PATCH, and DELETE, including response validation and authentication where available.
3. Page Object Model classes, fixtures, typed test data, and environment configuration.
4. HTML reporting, trace capture on failure, and a GitHub Actions workflow.
5. One AI-assisted test-generation example that you manually review, correct, and execute.

## Interview readiness checklist

- [ ] Explain Browser, BrowserContext, and Page.
- [ ] Choose a robust locator and explain why it is stable.
- [ ] Explain auto-waiting and why fixed sleeps are discouraged.
- [ ] Build and explain a Page Object Model.
- [ ] Explain fixtures, hooks, test isolation, and parallel execution.
- [ ] Write and validate an API test without copying.
- [ ] Explain API authentication and request chaining.
- [ ] Debug a failing test using a trace and report.
- [ ] Explain how your CI pipeline installs browsers and runs tests.
- [ ] Explain where AI/MCP helps and why generated code needs human review.

## Important official references

- [Playwright documentation](https://playwright.dev/docs/intro)
- [Playwright Test API](https://playwright.dev/docs/api/class-test)
- [Playwright API testing](https://playwright.dev/docs/api-testing)
- [Playwright locators](https://playwright.dev/docs/locators)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Git documentation](https://git-scm.com/doc)
- [GitHub Actions documentation](https://docs.github.com/actions)

---

**Study principle:** A topic is learned when you can explain the concept, write a working example, debug a failure, and describe when you would use it in a real project.

**Deeper understanding**

A pipeline must use reproducible dependencies, compatible browsers, safe environment configuration and clear exit codes. Separate test failures from infrastructure failures where possible. Preserve traces and reports, and avoid making a green pipeline by ignoring failures or marking unstable tests as passed.

**Interview checkpoint**

How do you investigate a Playwright test that fails only in CI? What artifacts and environment details do you inspect?

**Hands-on practice**

Build a pipeline checklist covering versions, secrets, test data, retries, reports and failure status.

## Final interview readiness checklist

- [ ] I can explain each topic in my own words without reading notes.
- [ ] I can write and run a small working example for each practical topic.
- [ ] I can explain why I chose a locator, assertion, wait, fixture or design pattern.
- [ ] I can debug a failure using logs, screenshots and traces.
- [ ] I can explain how tests run locally and in CI, including reports and artifacts.
- [ ] I can discuss AI-generated code critically and explain how I verify it.

## Official references

- [Playwright documentation](https://playwright.dev/docs/intro)
- [Playwright Test API](https://playwright.dev/docs/api/class-test)
- [Playwright API testing](https://playwright.dev/docs/api-testing)
- [Playwright locators](https://playwright.dev/docs/locators)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Git documentation](https://git-scm.com/doc)
- [GitHub Actions documentation](https://docs.github.com/actions)
