<template>
  <div class="app-wrapper">
    <header class="site-header">
      <div class="header-inner">
        <NuxtLink to="/" class="brand-wrap">
          <div class="brand-mark">B</div>
          <span>Berry Bloom</span>
        </NuxtLink>

        <nav class="nav">
          <NuxtLink to="/">Home</NuxtLink>
          <NuxtLink to="/about">About</NuxtLink>
          <NuxtLink to="/services">Services</NuxtLink>
          <NuxtLink to="/pricing">Pricing</NuxtLink>
          <NuxtLink to="/contact">Kontak</NuxtLink>
        </nav>

        <NuxtLink to="/contact" class="header-cta">Mulai proyek</NuxtLink>
      </div>
    </header>

    <main class="page-content">
      <slot />
    </main>
  </div>
</template>

<style>
/* Reset dan stabilisasi scrollbar agar posisi header tidak loncat antar halaman */
html {
  scrollbar-gutter: stable;
}

body {
  margin: 0;
  font-family: 'Inter', 'Segoe UI', sans-serif;
  background: #f3faf5;
  color: #123127;
}

*, *::before, *::after {
  box-sizing: border-box;
}
</style>

<style scoped>
.app-wrapper {
  min-height: 100vh;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 50;
  width: 100%;
  background: rgba(243, 250, 245, 0.85);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(20, 96, 72, 0.08);
}

.header-inner {
  max-width: 1100px;
  height: 76px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.brand-wrap {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  letter-spacing: 0.03em;
  color: #1d1b1a;
  text-decoration: none;
  font-weight: 700;
  flex-shrink: 0;
}

.brand-mark {
  width: 38px;
  height: 38px;
  border-radius: 11px;
  background: linear-gradient(135deg, #1bbf8a, #0d8f60);
  color: #fff;
  display: grid;
  place-items: center;
}

.nav {
  display: flex;
  align-items: center;
  gap: 8px;
}

.nav a {
  padding: 8px 14px;
  border-radius: 999px;
  color: #214f41;
  text-decoration: none;
  font-weight: 600;
  font-size: 0.95rem;
  transition: background 0.2s ease, color 0.2s ease;
}

.nav a:hover {
  background: rgba(27, 191, 138, 0.1);
  color: #0d7d5d;
}

/* Otomatis menandai menu halaman yang sedang aktif */
.nav a.router-link-exact-active {
  background: #dff8ec;
  color: #0d7d5d;
}

.header-cta {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 20px;
  border-radius: 999px;
  background: linear-gradient(135deg, #18b57d, #0f8b63);
  color: #fff;
  text-decoration: none;
  font-weight: 700;
  font-size: 0.92rem;
  flex-shrink: 0;
  transition: transform 0.15s ease, box-shadow 0.2s ease;
}

.header-cta:hover {
  transform: translateY(-1px);
  box-shadow: 0 8px 20px rgba(15, 139, 99, 0.22);
}

.page-content {
  max-width: 1100px;
  margin: 0 auto;
  padding: 28px 20px 80px;
}

@media (max-width: 720px) {
  .header-inner {
    height: auto;
    padding: 14px 16px;
    flex-wrap: wrap;
    justify-content: center;
    gap: 12px;
  }

  .nav {
    order: 3;
    width: 100%;
    justify-content: center;
    flex-wrap: wrap;
  }
}
</style>