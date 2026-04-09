<template>
  <div class="container">
    <main class="content">
      <div class="input-section">
        <label for="product-id">รหัสสินค้า</label>
        <input 
          id="product-id"
          v-model="newProductId" 
          type="text" 
          @input="handleInput"
          placeholder="XXXXXX-XXXXXX-XXXXXX-XXXXXX-XXXXXX-XXXXXX"
        />
        <button class="btn-add" @click="addItem">ADD</button>
      </div>

      <div class="table-wrapper">
        <table class="product-table">
          <thead>
            <tr>
              <th width="10%">Id</th>
              <th width="70%">รหัสสินค้า (36 หลัก)</th>
              <th width="10%">View</th>
              <th width="10%">Delete</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, index) in items" :key="item.id">
              <td>{{ index + 1 }}</td>
              <td class="text-left">{{ item.text }}</td>
              <td>
                <button class="btn-qr" @click="viewQR(item.text)">QR</button>
              </td>
              <td>
                <button class="btn-delete" @click="deleteItem(index)">ลบ</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </main>

    <!-- Modal สำหรับยืนยันการลบ -->
    <div v-if="isShowDeleteModal" class="modal-overlay">
      <div class="modal">
        <div class="modal-body">
          <p>ต้องการลบข้อมูล รหัสสินค้า {{ deleteText.text }} หรือไม่ ?</p>
        </div>
        <div class="modal-footer">
          <button class="btn-confirm" @click="confirmDelete">ตกลง</button>
          <button class="btn-cancel" @click="cancelDelete">ยกเลิก</button>
        </div>
      </div>
    </div>

    <!-- Modal สำหรับแจ้งเตือนข้อผิดพลาด -->
    <div v-if="isShowErrorModal" class="modal-overlay">
      <div class="modal error-modal">
        <div class="modal-body">
          <p>{{ errorMessage }}</p>
        </div>
        <div class="modal-footer">
          <button class="btn-confirm" @click="closeErrorModal">ตกลง</button>
        </div>
      </div>
    </div>

    <!-- Modal สำหรับแสดง QR Code -->
    <div v-if="isShowQRModal" class="modal-overlay">
      <div class="modal qr-modal">
        <div class="modal-body qr-body">
          <canvas ref="qrCanvas" id="qrCanvas"></canvas>
        </div>
        <div class="modal-footer">
          <button class="btn-close" @click="closeQR">close</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

const apiClient = axios.create({
  baseURL: 'http://localhost:5108/api'
});

export default {
  data() {
    return {
      newProductId: '',
      items: [],
      isShowDeleteModal: false,
      deleteIndex: null,
      deleteText: null,
      isShowQRModal: false,
      selectedCode: '',
      isShowErrorModal: false,
      errorMessage: '',
      isLoading: false
    };
  },
  mounted() {
    this.getData();
  },
  methods: {
    async getData() {
      try {
        this.isLoading = true;
        const response = await apiClient.get('/order');
        this.items = response.data;
      } catch (error) {
        console.error('Get data error:', error);
        this.showErrorModal('ไม่สามารถดึงข้อมูลได้');
      } finally {
        this.isLoading = false;
      }
    },
    applyProductFormat(value) {
      // ลบทุกอย่างที่ไม่ใช่ตัวอักษรและตัวเลข + ทำให้เป็นตัวใหญ่
      let cleanValue = value.replace(/[^A-Za-z0-9]/g, '').toUpperCase();
      cleanValue = cleanValue.substring(0, 36);

      // แบ่งกลุ่มละ 6 ตัวแล้วเชื่อมด้วยขีด (-)
      const matched = cleanValue.match(/.{1,6}/g);
      return matched ? matched.join('-') : cleanValue;
    },

    handleInput(event) {
      const inputValue = event.target.value;
      this.newProductId = this.applyProductFormat(inputValue);
    },

    addItem() {
      if (this.newProductId.length === 41) {
        this.saveItem();
      } else {
        this.showErrorModal('รูปแบบรหัสสินค้าไม่ถูกต้อง');
      }
    },

    async saveItem() {
      try {
        this.isLoading = true;
        const response = await apiClient.post('/order', {
          text: this.newProductId
        });
        this.items.push(response.data);
        this.newProductId = '';
      } catch (error) {
        console.error('Add item error:', error);
        this.showErrorModal('ไม่สามารถเพิ่มข้อมูลได้');
      } finally {
        this.isLoading = false;
      }
    },
    
    deleteItem(index) {
      this.deleteIndex = index;
      this.deleteText = this.items[index];
      this.isShowDeleteModal = true;
    },

    confirmDelete() {
      if (this.deleteIndex !== null && this.deleteText) {
        this.deleteItemFromAPI();
      }
    },

    async deleteItemFromAPI() {
      try {
        this.isLoading = true;
        await apiClient.delete(`/order/${this.deleteText.id}`);
        this.items.splice(this.deleteIndex, 1);
        this.cancelDelete();
      } catch (error) {
        console.error('Delete item error:', error);
        this.showErrorModal('ไม่สามารถลบข้อมูลได้');
      } finally {
        this.isLoading = false;
      }
    },

    cancelDelete() {
      this.isShowDeleteModal = false;
      this.deleteIndex = null;
      this.deleteText = null;
    },

    viewQR(code) {
      this.selectedCode = code;
      this.isShowQRModal = true;
      this.$nextTick(() => {
        this.generateQRCode(code);
      });
    },

    closeQR() {
      this.isShowQRModal = false;
      this.selectedCode = '';
    },

    generateQRCode(text) {
      const canvas = this.$refs.qrCanvas;
      if (!canvas) return;

      const ctx = canvas.getContext('2d');
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      const img = new Image();
      const encodedText = encodeURIComponent(text);
      img.src = `https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=${encodedText}`;
      
      img.onload = () => {
        canvas.width = 300;
        canvas.height = 300;
        ctx.drawImage(img, 0, 0);
      };
    },

    showErrorModal(message) {
      this.errorMessage = message;
      this.isShowErrorModal = true;
    },

    closeErrorModal() {
      this.isShowErrorModal = false;
      this.errorMessage = '';
    },
  }
};
</script>

<style scoped>
.container {
  font-family: 'Inter', sans-serif;
  max-width: 900px;
  margin: 20px auto;
  border: 1px solid #ccc;
  background-color: #fff;
}

.header {
  background-color: #28a745;
  color: black;
  padding: 10px;
  text-align: center;
  font-weight: bold;
  border-bottom: 2px solid #333;
}

.content {
  padding: 20px;
}

.input-section {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 20px;
}

.input-section label {
  font-weight: bold;
  white-space: nowrap;
}

.input-section input {
  flex-grow: 1;
  padding: 8px;
  border: 1px solid #333;
  font-size: 14px;
}

.btn-add {
  background-color: #4472c4;
  color: white;
  border: none;
  padding: 8px 25px;
  border-radius: 5px;
  cursor: pointer;
}

.btn-qr {
  background-color: #00b050;
  color: white;
  border: 1px solid #333;
  padding: 4px 12px;
  border-radius: 4px;
  cursor: pointer;
}

.btn-delete {
  background-color: #ff0000;
  color: white;
  border: 1px solid #333;
  padding: 4px 12px;
  border-radius: 4px;
  cursor: pointer;
}

.table-wrapper {
  overflow-x: auto;
}

.product-table {
  width: 100%;
  border-collapse: collapse;
  text-align: center;
}

.product-table th {
  background-color: #00b0f0;
  color: black;
  border: 1px solid #333;
  padding: 10px;
}

.product-table td {
  border: 1px solid #333;
  padding: 8px;
  font-size: 13px;
}

.text-left {
  text-align: left;
}

tr:hover {
  background-color: #f5f5f5;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  min-width: 600px;
  animation: slideIn 0.3s ease-out;
}

@keyframes slideIn {
  from {
    transform: translateY(-50px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal-header {
  background-color: #f8f9fa;
  padding: 20px;
  border-bottom: 1px solid #dee2e6;
  border-radius: 8px 8px 0 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.modal-header h3 {
  margin: 0;
  font-size: 18px;
  color: #333;
}

.modal-body {
  display: flex;
  padding: 20px;
  font-size: 16px;
  color: #555;
}

.modal-body p {
  margin: 0;
}

.modal-footer {
  padding: 15px 20px;
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  border-radius: 0 0 8px 8px;
  background-color: #ffffff;
}

.btn-cancel {
  background-color: #ff0000;
  color: white;
  border: none;
  padding: 8px 20px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.btn-cancel:hover {
  background-color: #e93434;
}

.btn-confirm, .btn-close {
  background-color: #4472c4;
  color: white;
  border: none;
  padding: 8px 20px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.btn-confirm:hover, .btn-close:hover {
  background-color: #3a68b4;
}

.delete-item-info {
  margin-top: 15px;
  padding: 12px;
  background-color: #fff3cd;
  border: 1px solid #ffc107;
  border-radius: 4px;
}

.delete-item-info strong {
  color: #856404;
  display: block;
  margin-bottom: 5px;
}

.product-code {
  margin: 0;
  color: #333;
  font-weight: 500;
  word-break: break-all;
  font-family: 'Courier New', monospace;
}

.qr-modal {
  min-width: auto;
  max-width: 400px;
}

.qr-body {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  padding: 30px 20px;
}

.qr-body canvas {
  border-radius: 8px;
  background-color: white;
}

.error-modal {
  min-width: auto;
  max-width: 350px;
}

.error-body {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
  padding: 30px 20px;
  text-align: center;
}

.error-icon {
  font-size: 48px;
}

.error-body p {
  margin: 0;
  font-size: 16px;
  color: #d32f2f;
  font-weight: 500;
}

</style>