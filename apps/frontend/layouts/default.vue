<template>
  <div class="app-layout">
    <header class="app-header">
      <h1>DocuSum</h1>
    </header>
    <main class="app-main">
      <slot />
    </main>
  </div>
</template>

<style>
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    "Helvetica Neue", Arial, sans-serif;
  color: #1a1a2e;
  background-color: #f8f9fa;
}

.app-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-header {
  padding: 1rem 2rem;
  background-color: #1a1a2e;
  color: #ffffff;
}

.app-header h1 {
  font-size: 1.25rem;
  font-weight: 600;
}

.app-main {
  flex: 1;
  padding: 2rem;
}
</style>
