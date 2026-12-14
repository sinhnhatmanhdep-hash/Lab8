<!-- pages/benefits.vue -->
<template>
  <div class="container py-4">
    <div class="card shadow-sm">
      <div class="card-body p-4">
        <h1 class="card-title mb-4 text-primary">Lợi ích khi sử dụng Nuxt.js</h1>
        <ul class="list-group list-group-flush mb-4">
          <li class="list-group-item">Hỗ trợ SSR và CSR cho hiệu suất tối ưu.</li>
          <li class="list-group-item">Quản lý routing tự động thông qua hệ thống Pages.</li>
          <li class="list-group-item">Tích hợp dễ dàng với Vuex cho quản lý trạng thái.</li>
          <li class="list-group-item">Hỗ trợ SEO tốt hơn nhờ SSR.</li>
          <li class="list-group-item">Quản lý cấu hình đơn giản với các modules có sẵn.</li>
        </ul>
        <div class="d-flex gap-2">
          <NuxtLink to="/" class="btn btn-secondary">Trở về trang chính</NuxtLink>
          <NuxtLink to="/about" class="btn btn-outline-primary">Xem so sánh với Vue.js</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>
