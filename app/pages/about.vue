<!-- pages/about.vue -->
<template>
  <div class="container py-4">
    <div class="card shadow-sm">
      <div class="card-body p-4">
        <h1 class="card-title mb-4 text-primary">So sánh Nuxt.js và Vue.js</h1>
        <div class="table-responsive">
          <table class="table table-bordered table-striped align-middle">
            <thead class="table-dark">
              <tr>
                <th>Tiêu chí</th>
                <th>Nuxt.js</th>
                <th>Vue.js</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td class="fw-semibold">Rendering</td>
                <td>SSR (Server-Side Rendering)</td>
                <td>CSR (Client-Side Rendering)</td>
              </tr>
              <tr>
                <td class="fw-semibold">Routing</td>
                <td>Tự động thông qua Pages</td>
                <td>Cần cấu hình thủ công</td>
              </tr>
              <tr>
                <td class="fw-semibold">Quản lý trạng thái</td>
                <td>Tích hợp dễ dàng với Vuex</td>
                <td>Cần cấu hình thêm</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="d-flex gap-2 mt-3">
          <NuxtLink to="/" class="btn btn-secondary">Trở về trang chính</NuxtLink>
          <NuxtLink to="/benefits" class="btn btn-outline-primary">Xem lợi ích của Nuxt.js</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>
