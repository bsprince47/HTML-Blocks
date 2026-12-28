This guide explains the HTML data-attribute schema used by the supplied page. It covers when each attribute is used, how to add more buttons or pages, and what the current JavaScript actually does.

## 1. How the system works

The page has three main parts:

1. **Page content** — sections identified by `data-page-content`.
2. **Action definitions** — hidden button templates inside `#actionDefinitions`.
3. **Action containers** — `#navbarActions` and `#sidebarActions`, where matching buttons are cloned and displayed.

When the active page changes, `renderActions()` checks every action definition and places a clone in the navbar, sidebar, or both.

```html
<div id="navbarActions"></div>
<div id="sidebarActions"></div>

<div hidden id="actionDefinitions">
  <!-- Put action button templates here -->
</div>
```

Keep the original definitions inside `#actionDefinitions`. JavaScript clones them into the visible containers.

## 2. Attribute reference

| Attribute | Put it on | Purpose | Required? |
|---|---|---|---|
| `data-page` | Action button | Says which page the action belongs to | Yes, for an action definition |
| `data-show` | Action button | Says where the action should appear | Yes, for an action definition |
| `data-action` | Action button | Gives the action an identifier | Recommended; needed by the current click handler |
| `data-page-content` | Page section | Identifies the page content section | Yes, for a page section |
| `data-navigate` | Navigation button | Identifies the page to open | Yes, for a navigation button |
| `data-sidebar-trigger` | Any clickable element | Opens the sidebar | Yes, for a sidebar opener |
| `data-sidebar-close` | Any clickable element | Closes the sidebar | Yes, for a sidebar closer |

### `data-page`

Determines on which page an action is eligible to appear.

```html
data-page="edit"
data-page="format"
data-page="*"
```

- `edit`: show this action while the Edit page is active.
- `format`: show this action while the Format page is active.
- `*`: show this action on every page.

The wildcard works because the JavaScript uses this condition:

```js
if (page !== "*" && page !== currentPage) return;
```

The value must match the page key used by `data-navigate` and `data-page-content`, unless it is `*`.

### `data-show`

Controls the action's location.

| Value | Navbar | Sidebar |
|---|---:|---:|
| `navbar` | Yes | No |
| `sidebar` | No | Yes |
| `both` | Yes | Yes |

Example:

```html
<button
  data-page="edit"
  data-show="both"
  data-action="preview"
>
  Preview
</button>
```

Use exactly `navbar`, `sidebar`, or `both` with the current JavaScript.

### `data-action`

Gives the button an action name:

```html
data-action="save"
```

In the supplied code, clicking an action currently runs:

```js
console.log("Action:", action.dataset.action);
```

**Important:** `data-action` does not automatically save, preview, reset, or perform another operation. It only identifies the clicked action and logs its name. Add your own application logic in the global click handler or route the identifier to a function.

## 3. Add another action button

To add an action, copy one button inside `#actionDefinitions` and change its three attributes and label.

```html
<button
  data-page="edit"
  data-show="navbar"
  data-action="export"
  class="rounded-md border px-3 py-2 text-sm"
>
  Export
</button>
```

This means:

- `data-page="edit"` — eligible only on the Edit page.
- `data-show="navbar"` — appears in the navbar.
- `data-action="export"` — identifies the clicked action as `export`.
- `Export` — visible button text.

No changes to `renderActions()` are needed for another definition that follows this schema.

### Add one action to both locations

```html
<button
  data-page="edit"
  data-show="both"
  data-action="preview"
>
  Preview
</button>
```

The script creates one clone for the navbar and another for the sidebar.

### Add an action to every page

```html
<button
  data-page="*"
  data-show="sidebar"
  data-action="help"
>
  Help
</button>
```

This action is eligible on every page and appears in the sidebar.

## 4. Add a new page

A new page needs three matching pieces:

### A. Add a navigation button

```html
<button data-navigate="reports">
  Reports
</button>
```

### B. Add its content section

```html
<section data-page-content="reports" hidden>
  <h1>Reports</h1>
  <p>Reports page content.</p>
</section>
```

### C. Add actions for that page

```html
<button
  data-page="reports"
  data-show="navbar"
  data-action="refresh-reports"
>
  Refresh
</button>

<button
  data-page="reports"
  data-show="sidebar"
  data-action="report-settings"
>
  Report Settings
</button>
```

All three use the same page key: `reports`.

The current script starts with:

```js
let currentPage = "edit";
```

So the initial page should have a matching `data-page-content="edit"` section. Clicking the Reports navigation button changes the current page to `reports`, hides the other page sections, and renders the matching actions.

## 5. Add sidebar navigation links

The links inside the sidebar are ordinary HTML links. They are not generated by the action-definition system.

```html
<nav>
  <a href="#home">Home</a>
  <a href="#reports">Reports</a>
  <a href="#settings">Settings</a>
</nav>
```

Add or remove these links directly in the sidebar `<nav>`. The supplied JavaScript does not currently connect these links to `navigateTo()`.

If a link should switch the page using the existing page system, give it `data-navigate` instead:

```html
<a href="#reports" data-navigate="reports">Reports</a>
```

The delegated click handler will then call `navigateTo("reports")`.

## 6. Sidebar open and close conditions

### Open the sidebar

Add `data-sidebar-trigger` to the opener:

```html
<button data-sidebar-trigger aria-expanded="false">
  Open menu
</button>
```

The script opens the sidebar, opens the backdrop, sets the sidebar's `aria-hidden` to `false`, and sets triggers' `aria-expanded` to `true`.

### Close the sidebar

Add `data-sidebar-close` to a close button or the backdrop:

```html
<button data-sidebar-close>Close</button>
<div id="backdrop" data-sidebar-close></div>
```

The sidebar also closes when the user presses `Escape` or navigates to another page.

## 7. Decision logic

The action-rendering rule is:

```js
if (page !== "*" && page !== currentPage) return;

if (placement === "navbar" || placement === "both") {
  navbarActions.appendChild(original.cloneNode(true));
}

if (placement === "sidebar" || placement === "both") {
  const clone = original.cloneNode(true);
  clone.classList.add("w-full", "text-left");
  sidebarActions.appendChild(clone);
}
```

In plain language:

1. Read the action's `data-page`.
2. Skip it if it is not for the active page and is not `*`.
3. Read `data-show`.
4. Clone it into the navbar if the value is `navbar` or `both`.
5. Clone it into the sidebar if the value is `sidebar` or `both`.

Before rendering, the script clears both containers. This prevents old page actions from remaining visible after navigation.

## 8. Valid combinations

| `data-page` | `data-show` | Result |
|---|---|---|
| `edit` | `navbar` | Edit-only navbar action |
| `edit` | `sidebar` | Edit-only sidebar action |
| `edit` | `both` | Edit-only action in both places |
| `format` | `navbar` | Format-only navbar action |
| `format` | `sidebar` | Format-only sidebar action |
| `format` | `both` | Format-only action in both places |
| `*` | `navbar` | Navbar action on every page |
| `*` | `sidebar` | Sidebar action on every page |
| `*` | `both` | Action in both places on every page |

## 9. Important limitations and implementation notes

- An action definition must have both `data-page` and `data-show`, because the script selects definitions with `[data-page][data-show]`.
- `data-action` is not used to decide visibility. It identifies the action when clicked.
- The current click handler only logs the action name. It does not implement the action's business logic.
- `data-show` values other than `navbar`, `sidebar`, and `both` will not place the button anywhere.
- A new page requires a navigation control and a content section whose page key matches.
- The script uses `cloneNode(true)`. HTML attributes and child markup are copied, but JavaScript event listeners attached directly to the original button are not copied. The supplied delegated document click handler still works for `data-action`.
- `renderActions()` runs at initialization and after navigation. If definitions are added later at runtime, call `renderActions()` again from code that can access that function. In the supplied IIFE it is private, so expose a deliberate refresh method or add the definitions before initialization.
- The supplied code does not validate duplicate page keys or duplicate action names. Keep identifiers clear and unique where practical.

## 10. Quick template

Copy this template whenever you need a new action:

```html
<button
  data-page="PAGE_KEY_OR_*"
  data-show="navbar_OR_sidebar_OR_both"
  data-action="unique-action-name"
  class="rounded-md border px-3 py-2 text-sm"
>
  Button Label
</button>
```

Replace:

- `PAGE_KEY_OR_*` with a page key such as `edit`, `format`, or `*`.
- `navbar_OR_sidebar_OR_both` with one of the three supported placement values.
- `unique-action-name` with an identifier your JavaScript can handle.
- `Button Label` with the text users should see.

**Core rule:** Add more buttons by adding more definitions. Add more pages by adding a matching navigation button, content section, and page-specific action definitions.
"""



---
## Full Code
```css
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Dynamic Page Sidebar</title>

    <style>
      * {
          box-sizing: border-box;
          margin: 0;
          padding: 0;
      }

      body {
          font-family: Arial, sans-serif;
          background: #09090b;
          color: #fafafa;
      }

      button, a {
          font: inherit;
          cursor: pointer;
      }

      /* NAVBAR */
      .navbar {
          height: 64px;
          display: flex;
          align-items: center;
          justify-content: space-between;
          padding: 0 20px;
          background: #111214;
          border-bottom: 1px solid #27272a;
      }

      .nav-left, .nav-right {
          display: flex;
          align-items: center;
          gap: 10px;
      }

      .navbar button,
      .action-button {
          border: 1px solid #3f3f46;
          border-radius: 7px;
          padding: 8px 12px;
          background: #18181b;
          color: white;
          font-size: 13px;
      }

      .navbar button:hover,
      .action-button:hover {
          background: #27272a;
      }

      .menu-trigger {
          font-size: 22px !important;
          border: none !important;
          background: transparent !important;
      }

      /* MAIN */
      main {
          padding: 25px;
          max-width: 1100px;
          margin: auto;
      }

      .page-navigation {
          display: flex;
          gap: 10px;
          margin-bottom: 25px;
      }

      .page-navigation button {
          padding: 9px 15px;
          background: #18181b;
          border: 1px solid #3f3f46;
          border-radius: 7px;
          color: white;
      }

      .page-navigation button.active {
          background: #4f46e5;
      }

      .page-content {
          padding: 25px;
          border: 1px solid #27272a;
          border-radius: 10px;
          background: #111214;
      }

      .page-content h1 {
          margin-bottom: 12px;
      }

      .page-content p {
          color: #a1a1aa;
          line-height: 1.7;
      }

      /* SIDEBAR BACKDROP */
      .backdrop {
          position: fixed;
          inset: 0;
          background: rgba(0,0,0,.55);
          backdrop-filter: blur(7px);
          z-index: 100;
          opacity: 0;
          visibility: hidden;
          transition: .3s;
      }

      body.sidebar-open .backdrop {
          opacity: 1;
          visibility: visible;
      }

      /* SIDEBAR */
      .sidebar {
          position: fixed;
          top: 0;
          right: 0;
          width: 400px;
          max-width: 90%;
          height: 100dvh;
          padding: 20px 16px;
          background: #09090b;
          border: 1px solid #27272a;
          border-radius: 12px 0 0 12px;
          z-index: 101;
          transform: translateX(100%);
          transition: transform .3s ease;
          display: flex;
          flex-direction: column;
      }

      body.sidebar-open .sidebar {
          transform: translateX(0);
      }

      .sidebar-header {
          display: flex;
          align-items: center;
          justify-content: space-between;
          margin-bottom: 22px;
      }

      .sidebar-header button {
          background: #d4d4d8;
          border: none;
          border-radius: 6px;
          width: 25px;
          height: 25px;
      }

      .sidebar-menu {
          display: flex;
          flex-direction: column;
          gap: 5px;
      }

      .sidebar-menu a {
          text-decoration: none;
          padding: 12px 9px;
          color: #a1a1aa;
          border-radius: 7px;
      }

      .sidebar-menu a:hover,
      .sidebar-menu a.active {
          background: #18181b;
          color: white;
      }

      /* DYNAMIC BUTTON CONTAINER */
      .dynamic-actions {
          display: flex;
          flex-wrap: wrap;
          gap: 8px;
      }

      .sidebar-actions {
          flex-direction: column;
          margin-bottom: 20px;
      }

      .sidebar-actions > * {
          width: 100%;
          text-align: left;
      }

      .empty-actions {
          color: #71717a;
          font-size: 13px;
          padding: 10px 0;
      }

      .mobile-only {
          display: none;
      }

      @media(max-width: 600px) {
          .navbar {
              padding: 0 12px;
          }

          .navbar .nav-right {
              gap: 4px;
          }

          .navbar .action-button {
              padding: 7px;
              font-size: 11px;
          }

          main {
              padding: 15px;
          }

          .sidebar {
              width: 85%;
          }

          .mobile-only {
              display: block;
          }
      }
    </style>
  </head>

  <body>
    <!-- NAVBAR -->
    <nav class="navbar">
      <div class="nav-left">
        <strong>My Application</strong>
      </div>

      <div class="nav-right">
        <div id="navbarActions" class="dynamic-actions"></div>

        <button
          class="menu-trigger"
          data-sidebar-trigger
          aria-label="Open sidebar"
        >
          ☰
        </button>
      </div>
    </nav>

    <!-- MAIN PAGE -->
    <main>
      <!-- DEMO PAGE SWITCHER -->
      <div class="page-navigation">
        <button data-navigate="edit" class="active">Edit Page</button>
        <button data-navigate="format">Format Page</button>
      </div>

      <!-- EDIT PAGE -->
      <section class="page-content" data-page-content="edit">
        <h1>Edit Page</h1>
        <p>This is the Edit page. Its buttons are loaded automatically.</p>
      </section>

      <!-- FORMAT PAGE -->
      <section class="page-content" data-page-content="format" hidden>
        <h1>Format Page</h1>
        <p>This is the Format page. Different buttons appear here.</p>
      </section>

      <!-- BUTTON DEFINITIONS -->
      <!-- These definitions can be placed anywhere in your HTML. -->

      <div hidden id="actionDefinitions">
        <!-- EDIT PAGE BUTTONS -->

        <button data-page="edit" data-show="navbar" class="action-button">
          Save
        </button>

        <button data-page="edit" data-show="sidebar" class="action-button">
          Edit Settings
        </button>

        <button data-page="edit" data-show="both" class="action-button">
          Preview
        </button>

        <!-- FORMAT PAGE BUTTONS -->

        <button data-page="format" data-show="navbar" class="action-button">
          Apply Format
        </button>

        <button data-page="format" data-show="sidebar" class="action-button">
          Format Settings
        </button>

        <button data-page="format" data-show="both" class="action-button">
          Reset Format
        </button>
      </div>
    </main>

    <!-- SIDEBAR BACKDROP -->
    <div class="backdrop" data-sidebar-close></div>

    <!-- SIDEBAR -->
    <aside class="sidebar" aria-hidden="true">
      <div class="sidebar-header">
        <h2>Menu</h2>
        <button data-sidebar-close aria-label="Close">×</button>
      </div>

      <!-- DYNAMIC SIDEBAR BUTTONS -->
      <div id="sidebarActions" class="dynamic-actions sidebar-actions"></div>

      <!-- STATIC SIDEBAR NAVIGATION -->
      <nav class="sidebar-menu">
        <a href="#home" class="active">Home</a>
        <a href="#link">Link</a>
        <a href="#menu">Menu</a>
        <a href="#disabled">Disabled</a>
      </nav>
    </aside>

    <script>
      (() => {

          const body = document.body;
          const sidebar = document.querySelector(".sidebar");

          const navbarActions = document.getElementById("navbarActions");
          const sidebarActions = document.getElementById("sidebarActions");

          const definitions = document.getElementById("actionDefinitions");

          let currentPage = "edit";
          let lastTrigger = null;

          // RENDER BUTTONS FOR CURRENT PAGE
          function renderActions() {

              navbarActions.replaceChildren();
              sidebarActions.replaceChildren();

              const items = definitions.querySelectorAll(
                  "[data-page][data-show]"
              );

              items.forEach(original => {

                  const page = original.dataset.page;
                  const placement = original.dataset.show;

                  // Only matching page buttons
                  if (page !== "*" && page !== currentPage) {
                      return;
                  }

                  // Clone button instead of moving original
                  if (placement === "navbar" || placement === "both") {
                      navbarActions.appendChild(original.cloneNode(true));
                  }

                  if (placement === "sidebar" || placement === "both") {
                      sidebarActions.appendChild(original.cloneNode(true));
                  }

              });
          }

          // CHANGE PAGE
          function navigateTo(page) {

              currentPage = page;

              document.querySelectorAll("[data-page-content]")
                  .forEach(section => {
                      section.hidden = section.dataset.pageContent !== page;
                  });

              document.querySelectorAll("[data-navigate]")
                  .forEach(button => {
                      button.classList.toggle(
                          "active",
                          button.dataset.navigate === page
                      );
                  });

              renderActions();
              closeSidebar();
          }

          // SIDEBAR
          function openSidebar(trigger) {

              lastTrigger = trigger || lastTrigger;

              body.classList.add("sidebar-open");
              sidebar.setAttribute("aria-hidden", "false");

              document.querySelectorAll("[data-sidebar-trigger]")
                  .forEach(item => item.setAttribute("aria-expanded", "true"));
          }

          function closeSidebar() {

              body.classList.remove("sidebar-open");
              sidebar.setAttribute("aria-hidden", "true");

              document.querySelectorAll("[data-sidebar-trigger]")
                  .forEach(item => item.setAttribute("aria-expanded", "false"));

              if (lastTrigger && lastTrigger.isConnected) {
                  lastTrigger.focus();
              }
          }

          // GLOBAL ATTRIBUTE EVENT HANDLING
          document.addEventListener("click", event => {

              const navigate = event.target.closest("[data-navigate]");

              if (navigate) {
                  navigateTo(navigate.dataset.navigate);
                  return;
              }

              const trigger = event.target.closest("[data-sidebar-trigger]");

              if (trigger) {
                  event.preventDefault();
                  openSidebar(trigger);
                  return;
              }

              const close = event.target.closest("[data-sidebar-close]");

              if (close) {
                  closeSidebar();
              }

              // Dynamic action buttons
              const action = event.target.closest("[data-action]");

              if (action) {
                  const actionName = action.dataset.action;

                  // Connect your application actions here
                  console.log("Action:", actionName);
              }

          });

          // ESCAPE
          document.addEventListener("keydown", event => {
              if (event.key === "Escape") {
                  closeSidebar();
              }
          });

          // INITIAL PAGE
          renderActions();

      })();
    </script>
  </body>
</html>
```
