<template>
  <!-- DESKTOP SIDEBAR -->
  <el-aside
    width="250px"
    class="hidden md:flex bg-gray-800 text-white flex-col transition-all duration-300 shrink-0"
  >
    <div class="h-16 flex items-center justify-center border-b border-gray-700 text-xl font-bold">
      Repair CRM
    </div>

    <el-menu
      active-text-color="#409eff"
      background-color="#1f2937"
      text-color="#fff"
      class="border-none flex-grow sidebar-menu"
      router
      :default-active="route.path"
    >
      <template v-for="item in menuItems" :key="item.index">
        <!-- Dropdown Group -->
        <el-sub-menu v-if="item.children" :index="item.index">
          <template #title>
            <el-icon><component :is="item.icon" /></el-icon>
            <span>{{ item.label }}</span>
          </template>
          <el-menu-item
            v-for="child in item.children"
            :key="child.index"
            :index="child.index"
          >
            <el-icon><component :is="child.icon" /></el-icon>
            <span>{{ child.label }}</span>
          </el-menu-item>
        </el-sub-menu>

        <!-- Single Link -->
        <el-menu-item v-else :index="item.index">
          <el-icon><component :is="item.icon" /></el-icon>
          <span>{{ item.label }}</span>
        </el-menu-item>
      </template>
    </el-menu>
  </el-aside>

  <!-- MOBILE SIDEBAR DRAWER -->
  <el-drawer
    v-model="drawerVisible"
    direction="ltr"
    size="250px"
    :with-header="false"
    style="--el-drawer-bg-color: #1f2937; --el-drawer-padding-primary: 0px"
  >
    <div class="h-16 flex items-center justify-center border-b border-gray-700 text-xl font-bold text-white bg-gray-800">
      Repair CRM
    </div>

    <el-menu
      active-text-color="#409eff"
      background-color="#1f2937"
      text-color="#fff"
      class="border-none flex-grow sidebar-menu"
      router
      :default-active="route.path"
      @select="drawerVisible = false"
    >
      <template v-for="item in menuItems" :key="item.index">
        <!-- Dropdown Group -->
        <el-sub-menu v-if="item.children" :index="item.index">
          <template #title>
            <el-icon><component :is="item.icon" /></el-icon>
            <span>{{ item.label }}</span>
          </template>
          <el-menu-item
            v-for="child in item.children"
            :key="child.index"
            :index="child.index"
          >
            <el-icon><component :is="child.icon" /></el-icon>
            <span>{{ child.label }}</span>
          </el-menu-item>
        </el-sub-menu>

        <!-- Single Link -->
        <el-menu-item v-else :index="item.index">
          <el-icon><component :is="item.icon" /></el-icon>
          <span>{{ item.label }}</span>
        </el-menu-item>
      </template>
    </el-menu>
  </el-drawer>
</template>

<script setup>
import { computed } from 'vue';
import { useRoute } from 'vue-router';
import {
  Menu,
  Document,
  Box,
  Memo,
  DocumentAdd,
  Key,
  House,
} from '@element-plus/icons-vue';

const props = defineProps({
  mobileOpen: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(['update:mobileOpen']);
const route = useRoute();

const drawerVisible = computed({
  get: () => props.mobileOpen,
  set: (val) => emit('update:mobileOpen', val),
});

const menuItems = [
  {
    index: '/',
    label: 'Dashboard',
    icon: Menu,
  },
  {
    index: 'tickets-group',
    label: 'Tickets',
    icon: Document,
    children: [
      { index: '/tickets', label: 'Repair Tickets', icon: Document },
      // Add additional ticket views here when created
    ],
  },
  {
    index: 'inventory-group',
    label: 'Inventory',
    icon: Box,
    children: [
      { index: '/inventory', label: 'Stock Inventory', icon: Box },
      { index: '/Material-requests', label: 'Material Requests', icon: DocumentAdd },
    ],
  },
  {
    index: 'billing-group',
    label: 'Billing',
    icon: Memo,
    children: [
      { index: '/invoices', label: 'All Invoices', icon: Memo },
      { index: '/invoices/create', label: 'Create Invoice', icon: DocumentAdd },
      { index: '/receipts', label: 'Payment Receipts', icon: Document },
    ],
  },
  {
   index:'HR-group',
   label:'Human Resource',
   icon: Memo,
   children:[
    {index:'/staff',label:'Staff',icon:Memo},
    {index:'/staff/create',label:'Add Staff',icon:DocumentAdd},
   ]
  },
  {
    index: '/roles',
    label: 'Roles',
    icon: Key,
  },
  {
    index: '/facilities',
    label: 'Facilities',
    icon: House,
  },
];
</script>

<style>
.sidebar-menu .el-sub-menu .el-menu-item {
  background-color: #111827 !important;
  padding-left: 44px !important;
}

.sidebar-menu .el-sub-menu .el-menu-item:hover {
  background-color: #1e293b !important;
}
</style>