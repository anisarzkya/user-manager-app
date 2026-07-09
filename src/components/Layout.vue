<template>
  <div class="min-h-screen bg-pink-50">

    <nav class="bg-gradient-to-r from-pink-400 to-pink-600 text-white shadow-lg">

      <div class="max-w-6xl mx-auto flex justify-between items-center p-5">

        <h1 class="text-3xl font-extrabold tracking-wide">
          🌸 User Manager App
        </h1>

        <div class="flex gap-4">

          <RouterLink
            to="/"
            class="px-4 py-2 rounded-lg hover:bg-pink-300 transition duration-300"
          >
            📋 Daftar User
          </RouterLink>

          <RouterLink
            to="/add"
            class="px-4 py-2 rounded-lg hover:bg-pink-300 transition duration-300"
          >
            ➕ Tambah User
          </RouterLink>

        </div>

      </div>

    </nav>

    <main class="max-w-6xl mx-auto p-8">
      <slot />
    </main>

  </div>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>