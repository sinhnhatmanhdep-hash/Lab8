<template>
  <div>
    <NuxtRouteAnnouncer />
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark mb-4">
      <div class="container">
        <NuxtLink class="navbar-brand fw-bold" to="/">Nuxt.js Lab</NuxtLink>
        <div class="navbar-nav">
          <NuxtLink class="nav-link" active-class="active" to="/">Trang chủ</NuxtLink>
          <NuxtLink class="nav-link" active-class="active" to="/about">So sánh</NuxtLink>
          <NuxtLink class="nav-link" active-class="active" to="/benefits">Lợi ích</NuxtLink>
        </div>
      </div>
    </nav>
    <NuxtPage />
  </div>
</template>
