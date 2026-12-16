<template>
  <el-container class="h-screen bg-gray-50 overflow-hidden">
    
  
   <SideLayout v-model:mobile-open="mobileMenuOpen" />

    <!-- MAIN CONTENT AREA -->
    <el-container class="flex flex-col h-screen overflow-hidden">
      
      <!-- RESPONSIVE HEADER -->
      <el-header class="bg-white shadow-sm flex items-center justify-between px-4 sm:px-6 border-b border-gray-200">
        <!-- Left Side: Hamburger & Title -->
        <div v-if="!route.meta.hideLayout" class="flex items-center gap-3">
          <el-icon 
            class="md:hidden text-gray-700 text-2xl cursor-pointer" 
            @click="mobileMenuOpen = true"
          >
            <Expand />
          </el-icon>
          <div v-if="!route.meta.hideLayout" class="text-gray-700 font-semibold text-base sm:text-lg truncate">
            {{ currentRouteName }}
          </div>
        </div>
        
        <!-- Right Side: Welcome & Logout -->
        <div v-if="!route.meta.hideLayout" class="flex items-center gap-3">
          <!-- Hidden on mobile phones (sm and below) -->
          <span  class="text-sm text-gray-600 hidden sm:block truncate max-w-[200px]">
            Welcome, {{ authStore.fullName }}
          </span>
          <el-button type="danger" plain size="small" @click="handleLogout">Logout</el-button>
        </div>
      </el-header>

      <!-- CONTENT VIEWPORT -->
      <el-main class="p-4 sm:p-6 overflow-x-hidden overflow-y-auto bg-gray-50">
        <router-view />
      </el-main>

    </el-container>
  </el-container>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue';
import {useRoute,useRouter} from 'vue-router'
import { Expand } from '@element-plus/icons-vue';
import { useAuthStore } from '../stores/auth';
import SideLayout from './SideLayout.vue';

const route = useRoute()
const router = useRouter()
const authStore = useAuthStore()

// State to control the mobile drawer
const mobileMenuOpen = ref(false)

const currentRouteName = computed(() => route.name)

onUnmounted(async () => {
  if (!authStore.staff) {
    await authStore.fetchCurrentUser()
  }
})

const handleLogout = async () => {
  await authStore.logout()
  router.push('/login')
}
</script>

<style>
/* Optional: Ensures the drawer menu inherits the dark background properly */
.el-drawer__body {
  padding: 0 !important;
  background-color: #1f2937;
}
</style>