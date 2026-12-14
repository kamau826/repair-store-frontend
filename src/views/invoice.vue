<template>
  <div class="p-3 sm:p-6">
    <!-- Action Bar -->
    <div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-4 mb-6">
      <h1 class="text-xl sm:text-2xl font-bold text-gray-800">Invoices</h1>

      <div class="flex flex-col sm:flex-row gap-3 w-full lg:w-auto">
        <el-input
          v-model="searchQuery"
          placeholder="Search invoice # or customer..."
          clearable
          class="w-full sm:w-[250px]"
        />
        <el-select
          v-model="statusFilter"
          placeholder="Filter status"
          clearable
          class="w-full sm:w-[150px]"
        >
          <el-option label="Draft" value="Draft" />
          <el-option label="Unpaid" value="Unpaid" />
          <el-option label="Partially Paid" value="Partially Paid" />
          <el-option label="Paid" value="Paid" />
        </el-select>

        <el-button
          type="primary"
          @click="router.push('/invoices/create')"
          class="w-full sm:w-auto"
        >
          + Create Invoice
        </el-button>
      </div>
    </div>

    <!-- Table Container -->
    <el-card shadow="hover" class="border-none sm:border-solid">
      <el-table
        :data="filteredInvoices"
        v-loading="loading"
        border
        style="width: 100%"
        height="calc(100vh - 220px)"
      >
        <el-table-column prop="invoice_number" label="Invoice #" width="175" />
        <el-table-column label="Customer" min-width="180">
          <template #default="scope">
            {{ getCustomerName(scope.row) }}
          </template>
        </el-table-column>
        <el-table-column label="Date Created" width="130">
          <template #default="scope">
            {{ formatDate(scope.row.created_at) }}
          </template>
        </el-table-column>
        <el-table-column label="Due Date" width="130">
          <template #default="scope">
            {{ formatDate(scope.row.due_date) }}
          </template>
        </el-table-column>
        <el-table-column label="Grand Total (KES)" width="160" align="right">
          <template #default="scope">
            <span class="font-semibold">
              {{ Number(scope.row.grand_total || 0).toLocaleString() }}
            </span>
          </template>
        </el-table-column>
        <el-table-column label="Status" width="130" align="center">
          <template #default="scope">
            <el-tag :type="getStatusTag(scope.row.status)">
              {{ scope.row.status }}
            </el-tag>
          </template>
        </el-table-column>
        
        <el-table-column label="Balance (KES)" width="150" align="right">
         <template #default="scope">
         <span :class="Number(scope.row.balance_due)>0? 'text-red-600 font-semibold':'text-green-600 font-semibold'">
         {{ Number(scope.row.balance_due ??scope.row.grand_total??0 ) .toLocaleString(undefined,{minimumFractionDigits:2,maximumFractionDigits:2})}}
         </span>
         </template>
        </el-table-column>
        <el-table-column label="Actions" width="235" align="center" fixed="right">
         <template #default="scope">
         <div class="flex justify-center gap-2">
            <el-button   
            v-if="scope.row.status !=='Paid'"
            type="success"
            size="small"
            @click="openPaymentModal(scope.row)"
            >
           Pay
            </el-button>
            <el-button
                  v-if="Number(scope.row.amount_paid || 0) > 0"
                  type="warning"
                  size="small"
                  plain
                  @click="openInvoiceReceipts(scope.row)"
                >
                  Receipts
              </el-button>
             <el-button
              type="primary"
              size="small"
              plain
              @click="router.push(`/invoices/${scope.row.invoice_id}/print`)"
            >
              Print
            </el-button>
           
         </div>
         </template>
        </el-table-column>
      </el-table>
    </el-card>
  </div>
  <!-- payment modal -->
  <!-- Record Payment Dialog -->
<el-dialog v-model="paymentDialogVisible" title="Record Invoice Payment" width="440px">
  <div v-if="selectedInvoice" class="mb-4 p-3 bg-gray-50 rounded border text-sm space-y-1">
    <div class="flex justify-between">
      <span class="text-gray-500">Invoice:</span>
      <span class="font-bold">{{ selectedInvoice.invoice_number }}</span>
    </div>
    <div class="flex justify-between">
      <span class="text-gray-500">Customer:</span>
      <span class="font-medium">{{ getCustomerName(selectedInvoice) }}</span>
    </div>
    <div class="flex justify-between">
      <span class="text-gray-500">Balance Due:</span>
      <span class="font-bold text-red-600">
        KES {{ Number(selectedInvoice.balance_due ?? selectedInvoice.grand_total).toLocaleString() }}
      </span>
    </div>
  </div>

  <el-form label-position="top">
    <el-form-item label="Amount Paid (KES)" required>
      <el-input-number
        v-model="paymentForm.amount"
        :min="1"
        :max="getBalanceDue(selectedInvoice)"
        class="!w-full"
      />
    </el-form-item>

    <el-form-item label="Payment Method" required>
      <el-select v-model="paymentForm.payment_method" class="w-full">
        <el-option label="M-Pesa" value="M-Pesa" />
        <el-option label="Cash" value="Cash" />
        <el-option label="Bank Transfer" value="Bank Transfer" />
        <el-option label="Card / PDQ" value="Card" />
      </el-select>
    </el-form-item>

    <el-form-item :label="paymentForm.payment_method === 'M-Pesa' ? 'M-Pesa Confirmation Code' : 'Transaction Reference (Optional)'">
      <el-input
        v-model="paymentForm.transaction_reference"
        :placeholder="paymentForm.payment_method === 'M-Pesa' ? 'e.g. SLK8X92M1P' : 'Reference / Slip #'"
      />
    </el-form-item>
    <el-form-item>
        <el-date-picker
        v-model="paymentForm.payment_date"
        type="datetime"
        placeholder="select payment date and time"
        class="!w-full"
        />
    </el-form-item>
  </el-form>

  <template #footer>
    <el-button @click="paymentDialogVisible = false">Cancel</el-button>
    <el-button type="primary" :loading="isSubmittingPayment" @click="submitPayment">
      Confirm & Generate Receipt
    </el-button>
  </template>
</el-dialog>
<!-- receipts -->
 <!-- Invoice Receipts Drawer -->
<!-- Invoice Receipts Drawer -->
<el-drawer
  v-model="receiptsDrawerVisible"
  :title="`Receipts for ${selectedInvoiceForReceipts?.invoice_number || ''}`"
  size="560px"
  style="--el-drawer-bg-color: #ffffff"
  class="!bg-white"
>
  <div class="flex flex-col justify-between h-full bg-white">
    <div>
      <!-- Payment Summary Strip -->
      <div
        v-if="selectedInvoiceForReceipts"
        class="grid grid-cols-3 gap-3 mb-4 p-3 bg-gray-50 rounded border border-gray-200 text-sm"
      >
        <div>
          <span class="block text-xs text-gray-500">Invoice Total</span>
          <span class="font-bold text-gray-800">
            KES {{ Number(selectedInvoiceForReceipts.grand_total || 0).toLocaleString() }}
          </span>
        </div>
        <div>
          <span class="block text-xs text-gray-500">Total Paid</span>
          <span class="font-bold text-green-700">
            KES {{ Number(selectedInvoiceForReceipts.amount_paid || 0).toLocaleString() }}
          </span>
        </div>
        <div>
          <span class="block text-xs text-gray-500">Balance Due</span>
          <span
            class="font-bold"
            :class="getBalanceDue(selectedInvoiceForReceipts) > 0 ? 'text-red-600' : 'text-green-700'"
          >
            KES {{ getBalanceDue(selectedInvoiceForReceipts).toLocaleString() }}
          </span>
        </div>
      </div>

      <!-- Receipts Table -->
      <el-table :data="invoiceReceipts" v-loading="loadingInvoiceReceipts" border>
        <el-table-column prop="receipt_number" label="Receipt #" width="160">
          <template #default="scope">
            <span class="font-semibold text-blue-900">{{ scope.row.receipt_number }}</span>
          </template>
        </el-table-column>
        <el-table-column prop="payment_method" label="Method" min-width="115" />
        <el-table-column label="Amount (KES)" width="130" align="right">
          <template #default="scope">
            <span class="font-semibold">
              {{ Number(scope.row.allocated_amount ?? scope.row.amount ?? 0).toLocaleString() }}
            </span>
          </template>
        </el-table-column>
        <el-table-column label="Action" width="85" align="center">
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
    </div>

    <!-- Bottom Action Bar (if balance remains) -->
    <div
      v-if="selectedInvoiceForReceipts && getBalanceDue(selectedInvoiceForReceipts) > 0"
      class="pt-4 mt-4 border-t flex justify-end"
    >
      <el-button
        type="success"
        @click="receiptsDrawerVisible = false; openPaymentModal(selectedInvoiceForReceipts)"
      >
        + Record Balance Payment
      </el-button>
    </div>
  </div>
</el-drawer>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { ElMessage } from 'element-plus';
import api from '../api/axios'

const router = useRouter();
const invoicesList = ref([]);
const loading = ref(false);
const searchQuery = ref('');
const statusFilter = ref('');

const paymentDialogVisible=ref(false)
const isSubmittingPayment=ref(false)
const selectedInvoice=ref(null)
const paymentForm=ref({
    amount:0,
    payment_method:'M-Pesa',
    transaction_reference:'',
    payment_date:new Date()

})
const receiptsDrawerVisible = ref(false);
const loadingInvoiceReceipts = ref(false);
const selectedInvoiceForReceipts = ref(null);
const invoiceReceipts = ref([]);

const openInvoiceReceipts = async (invoice) => {
  selectedInvoiceForReceipts.value = invoice;
  receiptsDrawerVisible.value = true;
  loadingInvoiceReceipts.value = true;
  try {
    const response = await api.get('/api/payments', {
      params: { invoice_id: invoice.invoice_id },
    });
    invoiceReceipts.value = response.data || [];
  } catch (error) {
    ElMessage.error('Failed to load invoice receipts');
  } finally {
    loadingInvoiceReceipts.value = false;
  }
};

const getCustomerName = (row) => {
  return (
    row.customer_name ||
    row.full_name ||
    row.name ||
    `${row.first_name || ''} ${row.last_name || ''}`.trim() ||
    'N/A'
  );
};

const formatDate = (dateStr) => {
  if (!dateStr) return '—';
  return new Date(dateStr).toLocaleDateString();
};

const getStatusTag = (status) => {
  if (status === 'Paid') return 'success';
  if (status === 'Partially Paid') return 'warning';
  return 'info';
};

const filteredInvoices = computed(() => {
  return invoicesList.value.filter((item) => {
    const searchLower = searchQuery.value.toLowerCase();
    const matchesSearch =
      (item.invoice_number || '').toLowerCase().includes(searchLower) ||
      getCustomerName(item).toLowerCase().includes(searchLower);

    const matchesStatus = statusFilter.value ? item.status === statusFilter.value : true;
    return matchesSearch && matchesStatus;
  });
});

const fetchInvoices = async () => {
  loading.value = true;
  try {
    const response = await api.get('/api/invoices/invoices');
    invoicesList.value = response.data || [];
  } catch (error) {
    ElMessage.error('Failed to load invoices');
    console.error(error);
  } finally {
    loading.value = false;
  }
};
const getBalanceDue=(invoice)=>{
  if(!invoice) return 0;
  if(invoice.balance_due!==undefined && invoice.balance_due!==null){
    return Number(invoice.balance_due)
  }
  return Math.max(0,Number(invoice.grand_total|| 0)-Number(invoice.amount_paid||0))
}
const openPaymentModal=(invoice)=>{
    selectedInvoice.value=invoice
    console.log(invoicesList.value)
    paymentForm.value={
        amount:getBalanceDue(invoice),
        payment_method:'M-Pesa',
        transaction_reference:'',
        payment_date:new Date()
    }
    paymentDialogVisible.value=true
}
const submitPayment=async()=>{
    if(!paymentForm.value.amount ||paymentForm.value.amount<=0){
        return ElMessage.warning("Please enter a valid payment amount")
    }
    if(paymentForm.value.payment_method==='M-Pesa' && !paymentForm.value.transaction_reference.trim()){
        return ElMessage.warning("Please enter the Mpesa transaction code")
    }
     isSubmittingPayment.value=true 
     try {
        const response=await api.post('/api/payments',{
            invoice_id:selectedInvoice.value.invoice_id,
            amount:paymentForm.value.amount,
            payment_method:paymentForm.value.payment_method,
            transaction_reference:paymentForm.value.transaction_reference,
            payment_date:paymentForm.value.payment_date|| new Date ()
        });
        ElMessage.success(`Receipt ${response.data.payment.receipt_number} generated!`)
        paymentDialogVisible.value=false;
        await fetchInvoices()
        //redirect to printable receipt view
        router.push(`/receipts/${response.data.payment.payment_uuid}/print`)
     } catch (error) {
        console.error("Payment error",error)
        ElMessage.error(error.response?.data?.error||'failed to record payment')
     }finally{
        isSubmittingPayment.value=false
     }
}
onMounted(() => {
  fetchInvoices();
});
</script>