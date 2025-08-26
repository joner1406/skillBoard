<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <header>
    <nav class="bg-white fixed w-full h-10 z-20 top-0 start-0 border-b border-gray-200 dark:border-gray-600">
      <div class="">
        <ul
          class="flex flex-col p-4 md:p-0 mt-4 font-medium border border-gray-100 rounded-lg bg-gray-50 md:space-x-8 rtl:space-x-reverse md:flex-row md:mt-0 md:border-0 md:bg-white md:justify-center mb-8">
          <li>
            <RouterLink
              class="block py-2 px-3 rounded-sm md:bg-transparent md:p-0 text-xl bg-gradient-to-r from-blue-600 to-red-700 bg-clip-text text-transparent"
              to="/">Home</RouterLink>
          </li>
          <li>
            <RouterLink
              class="block py-2 px-3 rounded-sm md:bg-transparent md:p-0 text-xl bg-gradient-to-r from-blue-600 to-red-700 bg-clip-text text-transparent"
              to="/">Skills</RouterLink>
          </li>
          <li>
            <RouterLink
              class="block py-2 px-3 rounded-sm md:bg-transparent md:p-0 text-xl bg-gradient-to-r from-blue-600 to-red-700 bg-clip-text text-transparent"
              to="/">Badges</RouterLink>
          </li>
        </ul>
      </div>
    </nav>
  </header>

    

  <RouterView />
</template>
