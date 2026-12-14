<template>
  <div class="p-3 sm:p-6">
    <!-- Action Bar -->
    <div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-4 mb-6">
      <div>
        <h1 class="text-xl sm:text-2xl font-bold text-gray-800">Payment Receipts</h1>
        <p v-if="route.query.invoice_number" class="text-sm text-blue-700 mt-1">
          Showing receipts for Invoice <strong>{{ route.query.invoice_number }}</strong>
          <el-button link type="primary" class="ml-2" @click="clearInvoiceFilter">
            (Show All)
          </el-button>
        </p>
      </div>

      <div class="flex flex-col sm:flex-row gap-3 w-full lg:w-auto">
        <el-input
          v-model="searchQuery"
          placeholder="Search receipt #, invoice #, customer or ref..."
          clearable
          class="w-full sm:w-[290px]"
        />
        <el-select
          v-model="methodFilter"
          placeholder="Payment method"
          clearable
          class="w-full sm:w-[170px]"
        >
          <el-option label="M-Pesa" value="M-Pesa" />
          <el-option label="Cash" value="Cash" />
          <el-option label="Bank Transfer" value="Bank Transfer" />
          <el-option label="Card / PDQ" value="Card" />
        </el-select>

        <el-button @click="router.push('/invoices')" class="w-full sm:w-auto">
          View Invoices
        </el-button>
      </div>
    </div>

    <!-- Receipts Table -->
    <el-card shadow="hover" class="border-none sm:border-solid">
      <el-table
        :data="filteredReceipts"
        v-loading="loading"
        border
        style="width: 100%"
        height="calc(100vh - 220px)"
      >
        <el-table-column prop="receipt_number" label="Receipt #" width="175">
          <template #default="scope">
            <span class="font-bold text-blue-900">{{ scope.row.receipt_number }}</span>
          </template>
        </el-table-column>

        <el-table-column prop="invoice_number" label="Invoice #" width="175">
          <template #default="scope">
            <el-button
              link
              type="primary"
              @click="router.push(`/invoices/${scope.row.invoice_id}/print`)"
            >
              {{ scope.row.invoice_number }}
            </el-button>
          </template>
        </el-table-column>

        <el-table-column prop="customer_name" label="Customer" min-width="170" />

        <el-table-column label="Payment Date" width="165">
          <template #default="scope">
            {{ formatDate(scope.row.payment_date) }}
          </template>
        </el-table-column>

        <el-table-column label="Method" width="130" align="center">
          <template #default="scope">
            <el-tag :type="scope.row.payment_method === 'M-Pesa' ? 'success' : 'info'">
              {{ scope.row.payment_method }}
            </el-tag>
          </template>
        </el-table-column>

        <el-table-column label="Reference / Code" width="155">
          <template #default="scope">
            <span class="uppercase font-mono text-xs">
              {{ scope.row.transaction_reference || '—' }}
            </span>
          </template>
        </el-table-column>

        <el-table-column label="Amount Paid (KES)" width="165" align="right">
          <template #default="scope">
            <span class="font-bold text-green-700">
              {{ Number(scope.row.allocated_amount ?? scope.row.amount ?? 0).toLocaleString() }}
            </span>
          </template>
        </el-table-column>

        <el-table-column label="Actions" width="120" align="center" fixed="right">
          <template #default="scope">
            <el-button
              type="primary"
              size="small"
              plain
              @click="router.push(`/receipts/${scope.row.payment_uuid}/print`)"
            >
              Print
            </el-button>
          </template>
        </el-table-column>
      </el-table>
    </el-card>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue';
import { useRouter, useRoute } from 'vue-router';
import { ElMessage } from 'element-plus';
import api from '../api/axios';

const router = useRouter();
const route = useRoute();

const receiptsList = ref([]);
const loading = ref(false);
const searchQuery = ref('');
const methodFilter = ref('');

const formatDate = (dateStr) => {
  if (!dateStr) return '—';
  return new Date(dateStr).toLocaleString(undefined, {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit',
  });
};

const filteredReceipts = computed(() => {
  return receiptsList.value.filter((item) => {
    const q = searchQuery.value.toLowerCase();
    const matchesSearch =
      (item.receipt_number || '').toLowerCase().includes(q) ||
      (item.invoice_number || '').toLowerCase().includes(q) ||
      (item.customer_name || '').toLowerCase().includes(q) ||
      (item.transaction_reference || '').toLowerCase().includes(q);

    const matchesMethod = methodFilter.value
      ? item.payment_method === methodFilter.value
      : true;

    return matchesSearch && matchesMethod;
  });
});

const fetchReceipts = async () => {
  loading.value = true;
  try {
    const params = {};
    if (route.query.invoice_id) {
      params.invoice_id = route.query.invoice_id;
    }
    const response = await api.get('/api/payments', { params });
    receiptsList.value = response.data || [];
  } catch (error) {
    console.error('Error fetching receipts:', error);
    ElMessage.error(error.response?.data?.error || 'Failed to load receipts');
  } finally {
    loading.value = false;
  }
};

const clearInvoiceFilter = () => {
  router.replace({ path: '/receipts' });
};

watch(
  () => route.query.invoice_id,
  () => fetchReceipts()
);

onMounted(() => {
  fetchReceipts();
});
</script>