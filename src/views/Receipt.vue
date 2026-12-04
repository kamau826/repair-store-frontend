<template>
  <div class="min-h-screen bg-gray-100 p-8 print:bg-white print:p-0">
    <!-- Action Buttons (Hidden during printing) -->
    <div class="max-w-3xl mx-auto mb-4 flex justify-between print:hidden">
      <el-button @click="router.push('/invoices')">Back to Invoices</el-button>
      <el-button type="primary" @click="printReceipt">Print Receipt</el-button>
    </div>

    <!-- Printable Area -->
    <div
      id="printable-receipt"
      class="max-w-3xl mx-auto bg-white p-10 shadow-md print:shadow-none font-sans text-gray-900"
      v-loading="loading"
    >
      <!-- Top Header & Logo -->
      <div class="flex justify-between items-start mb-6 border-b-2 border-blue-900 pb-6">
        <div class="flex items-center gap-5">
          <img
            src="../assets/logo.jpg"
            alt="Destiny Modern Electronics"
            class="h-20 w-auto object-contain mix-blend-multiply"
          />
          <div>
            <h1 class="text-xl font-black text-blue-900 uppercase tracking-wide">
              Destiny Modern Electronics
            </h1>
            <p class="text-xs text-gray-600 mt-1">Luthuli Avenue, Nairobi, Kenya</p>
            <p class="text-xs text-gray-600">P.O. Box 5377-00100, Nairobi</p>
            <p class="text-xs text-gray-600">Tel: +254 712 005 088</p>
          </div>
        </div>

        <div class="text-right shrink-0">
          <h2 class="text-2xl font-extrabold text-blue-900 tracking-widest uppercase">
            Official Receipt
          </h2>
          <p class="text-red-600 font-bold text-lg mt-1">
            {{ receiptData?.receipt_number || 'REC-PENDING' }}
          </p>
          <p class="text-xs text-gray-600 mt-1">
            Date: <span class="font-medium">{{ formatDate(receiptData?.payment_date) }}</span>
          </p>
        </div>
      </div>

      <!-- Customer & Payment Metadata Grid -->
      <div class="grid grid-cols-2 gap-6 mb-8 text-sm">
        <!-- Received From -->
        <div class="bg-gray-50 p-4 rounded border border-gray-200">
          <h3 class="text-xs font-bold text-blue-900 uppercase mb-2 border-b border-gray-300 pb-1">
            Received From
          </h3>
          <p class="font-bold text-base text-gray-800">
            {{ receiptData?.customer_name || 'Customer' }}
          </p>
          <p v-if="receiptData?.customer_phone" class="text-gray-600 mt-0.5">
            Tel: {{ receiptData.customer_phone }}
          </p>
          <p v-if="receiptData?.customer_address" class="text-gray-600">
            {{ receiptData.customer_address }}
          </p>
        </div>

        <!-- Payment Details -->
        <div class="bg-gray-50 p-4 rounded border border-gray-200">
          <h3 class="text-xs font-bold text-blue-900 uppercase mb-2 border-b border-gray-300 pb-1">
            Payment Details
          </h3>
          <div class="grid grid-cols-[120px_1fr] gap-y-1.5">
            <span class="text-gray-600">Payment Method:</span>
            <span class="font-bold text-gray-900">{{ receiptData?.payment_method || '—' }}</span>

            <span class="text-gray-600">Reference / Code:</span>
            <span class="font-semibold text-gray-900 uppercase">
              {{ receiptData?.transaction_reference || 'N/A' }}
            </span>

            <span class="text-gray-600">Invoice Ref:</span>
            <span class="font-semibold text-blue-900">
              {{ receiptData?.invoice_number || '—' }}
            </span>

            <span class="text-gray-600">Invoice Status:</span>
            <span
              class="font-bold"
              :class="receiptData?.invoice_status === 'Paid' ? 'text-green-700' : 'text-amber-600'"
            >
              {{ receiptData?.invoice_status || '—' }}
            </span>
          </div>
        </div>
      </div>

      <!-- Payment Allocation Table -->
      <table class="w-full text-left text-sm border-collapse border border-blue-900 mb-6">
        <thead>
          <tr class="bg-blue-800 text-white print:bg-blue-800 print:text-white print:-webkit-print-color-adjust-exact">
            <th class="border border-blue-900 py-2 px-3 uppercase tracking-wide">Description</th>
            <th class="border border-blue-900 py-2 px-3 text-right uppercase tracking-wide">Invoice Total (KES)</th>
            <th class="border border-blue-900 py-2 px-3 text-right uppercase tracking-wide">Amount Paid (KES)</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td class="border border-blue-900 py-3 px-3">
              <span class="font-medium text-gray-900">
                Payment for Invoice {{ receiptData?.invoice_number }}
              </span>
              <span v-if="receiptData?.transaction_reference" class="block text-xs text-gray-500 mt-0.5">
                {{ receiptData.payment_method }} Ref: {{ receiptData.transaction_reference }}
              </span>
            </td>
            <td class="border border-blue-900 py-3 px-3 text-right">
              {{ Number(receiptData?.invoice_total || 0).toLocaleString() }}
            </td>
            <td class="border border-blue-900 py-3 px-3 text-right font-bold text-gray-900">
              {{ Number(receiptData?.allocated_amount ?? receiptData?.amount ?? 0).toLocaleString() }}
            </td>
          </tr>
        </tbody>
      </table>

      <!-- Summary Box -->
      <div class="flex justify-between items-end mb-10 text-sm">
        <div class="text-xs text-gray-600 space-y-4">
          <p class="font-semibold text-green-700 uppercase tracking-wider border border-green-700 inline-block px-3 py-1 rounded">
            Payment Received
          </p>
          <div class="pt-4">
            <div class="w-48 border-b border-gray-500"></div>
            <p class="mt-1">Authorized Signature / Stamp</p>
          </div>
        </div>

        <div class="w-64">
          <div class="grid grid-cols-[1fr_auto] text-right gap-y-1">
            <div class="pr-3 py-1 text-gray-600">Invoice Total:</div>
            <div class="border border-blue-900 px-3 py-1 bg-gray-50">
              {{ Number(receiptData?.invoice_total || 0).toLocaleString() }}
            </div>

            <div class="pr-3 py-1.5 font-bold text-blue-900">Amount Paid:</div>
            <div class="border-2 border-blue-900 px-3 py-1.5 font-bold bg-blue-50 print:bg-blue-50 print:-webkit-print-color-adjust-exact">
              KES {{ Number(receiptData?.allocated_amount ?? receiptData?.amount ?? 0).toLocaleString() }}
            </div>

            <div class="pr-3 py-1 text-gray-600">Balance Due:</div>
            <div
              class="border border-blue-900 px-3 py-1 font-semibold"
              :class="Number(receiptData?.balance_due || 0) > 0 ? 'text-red-600' : 'text-green-700'"
            >
              KES {{ Number(receiptData?.balance_due || 0).toLocaleString() }}
            </div>
          </div>
        </div>
      </div>

      <!-- Footer -->
      <div class="text-xs text-gray-600 border-t border-gray-300 pt-4 text-center italic">
        <p>Thank you for choosing Destiny Modern Electronics Services!</p>
        <p class="mt-1">This is an official computer-generated payment receipt.</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { ElMessage } from 'element-plus';
import api from '../api/axios';

const route = useRoute();
const router = useRouter();

const receiptData = ref(null);
const loading = ref(true);

const loadReceipt = async () => {
  const paymentId =
    route.params.id ||
    route.params.paymentId ||
    Object.values(route.params)[0];

  if (!paymentId || paymentId === 'undefined') {
    ElMessage.error('Invalid receipt ID in URL');
    loading.value = false;
    return;
  }

  loading.value = true;
  try {
    const response = await api.get(`/api/payments/${paymentId}`);
    receiptData.value = response.data;
  } catch (error) {
    console.error('Error loading receipt data:', error);
    ElMessage.error(error.response?.data?.error || 'Failed to load receipt');
  } finally {
    loading.value = false;
  }
};

const formatDate = (dateStr) => {
  if (!dateStr) return new Date().toLocaleDateString();
  return new Date(dateStr).toLocaleString(undefined, {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit',
  });
};

const printReceipt = () => {
  window.print();
};

onMounted(() => {
  loadReceipt();
});
</script>

<style scoped>
@media print {
  body * {
    visibility: hidden;
  }

  #printable-receipt,
  #printable-receipt * {
    visibility: visible;
  }

  #printable-receipt {
    position: absolute;
    left: 0;
    top: 0;
    width: 100%;
    margin: 0;
    padding: 20px;
    box-shadow: none;
  }
}
</style>