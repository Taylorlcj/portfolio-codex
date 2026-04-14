<script>
  import { goto } from "$app/navigation";
  import { page } from "$app/state";
  import Logo from "$lib/Logo.svelte";

  let { children } = $props();

  let mode = $derived(
    page.url.pathname.startsWith("/codex") ? "codex" : "portfolio",
  );

  function toggleMode() {
    goto(mode === "portfolio" ? "/codex" : "/portfolio");
  }
</script>

<div class={mode}>
  <!-- 🌐 NAVBAR -->
  <nav class="navbar">
    {#if mode === "portfolio"}
      <a
        class="btn logo"
        href="/portfolio"
        class:selected={page.url.pathname === "/portfolio"}
      >
        <Logo />
      </a>

      <a
        class="btn"
        href="/portfolio/about"
        class:selected={page.url.pathname === "/portfolio/about"}
      >
        About
      </a>

      <a
        class="btn"
        href="/portfolio/resume"
        class:selected={page.url.pathname === "/portfolio/resume"}
      >
        Resume
      </a>

      <a
        class="btn"
        href="/portfolio/contact"
        class:selected={page.url.pathname === "/portfolio/contact"}
      >
        Contact
      </a>
      <a class="btn" href="https://github.com/Taylorlcj" target="_blank">
        Programming
      </a>
    {:else}
      <a
        class="btn logo"
        href="/portfolio"
        class:selected={page.url.pathname === "/codex"}
      >
        <Logo />
      </a>

      <a
        class="btn"
        href="/codex/realms"
        class:selected={page.url.pathname === "/codex/realms"}
      >
        Realms
      </a>

      <a
        class="btn"
        href="/codex/icons"
        class:selected={page.url.pathname === "/codex/icons"}
      >
        Icons
      </a>

      <a
        class="btn"
        href="/codex/artifacts"
        class:selected={page.url.pathname === "/codex/artifacts"}
      >
        Artifacts
      </a>

      <a
        class="btn"
        href="/codex/settings"
        class:selected={page.url.pathname === "/codex/settings"}
      >
        Settings
      </a>
    {/if}

    <button class="mode-toggle" onclick={toggleMode}>
      {mode === "portfolio" ? "Switch to Codex" : "Switch to Portfolio"}
    </button>
  </nav>

  <!-- PAGE CONTENT -->
  <main>
    {@render children()}
  </main>
</div>

<style>
  :global(html),
  :global(body) {
    margin: 0rem;
    padding: 0rem;
  }
  /* =========================
     🌐 PORTFOLIO THEME
  ========================== */
  .portfolio {
    --primary: #0b8f8a; /* teal */
    --text: #f5f1e2; /* cream */
    --neutral: #353333e6; /* gray 90%*/
    --muted: #35333380; /* gray 50% */
    --bg-gradient: radial-gradient(
      circle at center,
      #0b8f8a 0%,
      #353333e6 100%
    );
  }

  /* =========================
     📚 CODEX THEME
  ========================== */
  .codex {
    --primary: #800020; /* maroon */
    --text: #e2dcc1; /* cream */
    --neutral: #7d5943e6; /* brown 90%*/
    --muted: #7d594380; /* brown 50% */
    --bg-gradient: radial-gradient(
      circle at center,
      #800020 0%,
      #7d5943e6 100%
    );
  }

  /* =========================
     🌍 GLOBAL LAYOUT
  ========================== */
  .portfolio,
  .codex {
    min-height: 100dvh;
    width: 100%;
    background: var(--bg-gradient);
    color: var(--text);
    transition:
      background 0.3s ease,
      color 0.3s ease;
    font-family: system-ui, sans-serif;
  }

  main {
    padding-top: 50px;
  }

  /* =========================
     🧭 NAVBAR (pill container)
  ========================== */
  .navbar {
    position: fixed;
    top: 20px;
    left: 50%;
    transform: translateX(-50%);

    display: flex;
    gap: 0.5rem;
    align-items: center;

    padding: 0.5rem;
    border-radius: 999px;

    background: var(--neutral);
    box-shadow: 0 10px 30px var(--muted);
    backdrop-filter: blur(10px);
  }

  /* =========================
     🔘 NAV BUTTONS (filled pills)
  ========================== */
  .btn {
    background: var(--muted);
    color: var(--text);

    padding: 0.45rem 0.9rem;
    border-radius: 999px;

    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 500;

    transition: all 0.2s ease;
    white-space: nowrap;
  }

  .btn:hover {
    background: var(--primary);
    transform: translateY(-1px);
  }

  .btn.selected {
    background: var(--primary);
    box-shadow: 0 0 20px var(--primary);
    opacity: 1;
  }

  /* =========================
     🔘 MODE TOGGLE BUTTON
  ========================== */
  .mode-toggle {
    background: var(--text);
    color: var(--primary);

    border: none;
    padding: 0.45rem 0.9rem;
    border-radius: 999px;

    cursor: pointer;
    font-weight: 600;

    transition: all 0.2s ease;
  }

  .mode-toggle:hover {
    opacity: 0.85;
    transform: translateY(-1px);
  }

  .logo {
    width: 40px;
    height: 40px;
    padding: 0;

    display: flex;
    align-items: center;
    justify-content: center;
  }
</style>
