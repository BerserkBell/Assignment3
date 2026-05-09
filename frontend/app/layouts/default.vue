<!--Ethan Bell, u25004702-->
<template>
  <div>
    <nav>
      <NuxtLink to="/" class="logo">ComicsBlog</NuxtLink>
      <ul>
        <li><NuxtLink to="/">Home</NuxtLink></li>
        <li><NuxtLink to="/search">Search</NuxtLink></li>
      </ul>
    </nav>

    <slot />

    <footer>
      <p>ComicsBlog &mdash; DC &amp; Marvel Posts | Built with NuxtJS &amp; Strapi</p>
    </footer>
  </div>
</template>