<template>
  <div id="app">
    <header>
      <nav>
        <div class="logo">Asni</div>
        <div class="nav-links">
          <router-link to="/">Home</router-link>
          <router-link to="/about">About</router-link>
          <router-link to="/blog">Blog</router-link>
          <router-link to="/contact">Contact</router-link>
        </div>
      </nav>
    </header>
    <main>
      <router-view />
    </main>
    <footer>
      <p>&copy; 2025 Asni. All rights reserved.</p>
      <p>Follow us on 
        <a href="https://twitter.com/asni_org" target="_blank">Twitter</a>, 
        <a href="https://facebook.com/asni_org" target="_blank">Facebook</a>, 
        <a href="https://instagram.com/asni_org" target="_blank">Instagram</a>
      </p>
    </footer>
  </div>
</template>

<script>
export default {
  name: "App",
};
</script>

<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
}

header {
  background-color:#30a28f;
  padding: .5rem;
}

nav a {
  color: white;
  text-decoration: none;
  margin-right: 1rem;
}

nav a.router-link-exact-active {
  font-weight: bold;
  text-decoration: underline;
}

main {
  padding: 1rem;
}
</style>
