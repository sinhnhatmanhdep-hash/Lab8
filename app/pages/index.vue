<!-- pages/index.vue -->
<template>
  <div class="container py-4">
    <div class="card shadow-sm">
      <div class="card-body p-4">
        <h1 class="card-title mb-3 text-primary">Giới thiệu về Nuxt.js</h1>
        <p class="card-text lead">
          Nuxt.js là một framework mạnh mẽ cho Vue.js, giúp phát triển ứng dụng SSR (Server-Side Rendering) và SPA (Single Page Application) một cách dễ dàng.
        </p>
        <p class="card-text">
          Hãy tìm hiểu thêm về
          <NuxtLink to="/about" class="link-primary fw-semibold">So sánh Nuxt.js và Vue.js</NuxtLink>
          hoặc các
          <NuxtLink to="/benefits" class="link-primary fw-semibold">Lợi ích của Nuxt.js</NuxtLink>.
        </p>
        <div class="d-flex gap-2 mt-4">
          <NuxtLink to="/about" class="btn btn-primary">So sánh Nuxt.js và Vue.js</NuxtLink>
          <NuxtLink to="/benefits" class="btn btn-outline-primary">Lợi ích của Nuxt.js</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>
