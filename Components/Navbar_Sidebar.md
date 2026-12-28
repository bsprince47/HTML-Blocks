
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
