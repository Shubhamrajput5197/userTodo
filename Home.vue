<template>
    <div class="page-wrapper">
  
      <!-- ===== Form Card ===== -->
      <div class="card form-card">
        <h2>User Details</h2>
  
        <div class="input-group">
          <label>Name</label>
          <input type="text" placeholder="Enter name" v-model="formData.name" @input="validateForm" />
          <small v-if="errObj.name">{{ errObj.name }}</small>
        </div>
  
        <div class="input-group">
          <label>Email</label>
          <input type="email" placeholder="Enter email" v-model="formData.email" @input="validateForm" />
          <small v-if="errObj.email">{{ errObj.email }}</small>
        </div>
  
        <div class="input-group">
          <label>Age</label>
          <input type="number" placeholder="Enter age" v-model="formData.password" @input="validateForm" />
          <small v-if="errObj.password">{{ errObj.password }}</small>
        </div>
  
        <div class="input-group">
          <label>Password</label>
          <input type="password" placeholder="Enter password" v-model="formData.age" @input="validateForm" />
          <small v-if="errObj.age">{{ errObj.age }}</small>
        </div>
  
        <button @click="add">Submit</button>
      </div>
  
      <!-- ===== Table Section ===== -->
      <div v-if="storeFormData && storeFormData.length" class="card table-card">
  
        <div class="search-box">
          <input type="text" placeholder="Search by name or email..." v-model="searchData" />
        </div>
  
        <table class="data-table">
          <thead>
            <tr>
              <th>#</th>
              <th>Name</th>
              <th>Email</th>
              <th>Age</th>
              <th>Password</th>
              <th>Delete</th>
              <th>Edit</th>
            </tr>
          </thead>
  
          <tbody>
            <tr v-for="(item, index) in searchUser" :key="item.id">
              <td>{{ index + 1 }}</td>
              <td>{{ item.name }}</td>
              <td>{{ item.email }}</td>
              <td>{{ item.age }}</td>
              <td>{{ item.password }}</td>
              <td class="danger" @click="remove(index)">Delete</td>
              <td class="edit" @click="edit(item, index)">Edit</td>
            </tr>
          </tbody>
        </table>
  
      </div>
  
    </div>
  </template>
  
  <script setup>
  /* ========= SAME LOGIC (NO CHANGE) ========= */
  import { onMounted, reactive, ref, computed } from 'vue';
  
  let storeFormData = ref([]);
  let isEdit = false;
  let editIndex = -1;
  let searchData = ref('');
  
  let formData = reactive({
    name: '',
    email: '',
    password: '',
    age: '',
    id: Date.now()
  });
  
  let errObj = reactive({
    name: '',
    email: '',
    password: '',
    age: '',
  });
  
  function add() {
    if (validateForm()) return;
  
    if (isEdit) {
      storeFormData.value[editIndex] = formData;
    } else {
      storeFormData.value.unshift({ ...formData });
      localStorage.setItem('users', JSON.stringify(storeFormData.value));
    }
    emptyField();
  }
  
  function remove(index) {
    storeFormData.value.splice(index, 1);
    localStorage.setItem('users', JSON.stringify(storeFormData.value));
  }
  
  function edit(item, index) {
    isEdit = true;
    editIndex = index;
    for (const key in item) {
      formData[key] = item[key];
    }
  }
  
  function emptyField() {
    formData.name = '';
    formData.email = '';
    formData.password = '';
    formData.age = '';
  }
  
  function validateForm() {
    let hasErr = false;
    for (let key in errObj) {
      if (!formData[key]) {
        errObj[key] = 'This field is required';
        hasErr = true;
      } else {
        errObj[key] = '';
      }
    }
    return hasErr;
  }
  
  const searchUser = computed(() => {
    return storeFormData.value.filter(item =>
      item.name.toLowerCase().includes(searchData.value.toLowerCase()) ||
      item.email.toLowerCase().includes(searchData.value.toLowerCase())
    );
  });
  
  onMounted(() => {
    storeFormData.value = JSON.parse(localStorage.getItem('users')) || [];
  });
  </script>
  
  <style scoped>
  /* ===== Page Background ===== */
  .page-wrapper {
    min-height: 100vh;
    padding: 40px;
    display: flex;
    gap: 30px;
    align-items: flex-start;
    background: linear-gradient(135deg, #6366f1, #9333ea);
    font-family: "Inter", sans-serif;
  }
  
  /* ===== Common Card ===== */
  .card {
    background: #ffffff;
    border-radius: 18px;
    box-shadow: 0 20px 45px rgba(0, 0, 0, 0.15);
    padding: 30px;
  }
  
  /* ===== Form Card ===== */
  .form-card {
    width: 30%;
  }
  
  .form-card h2 {
    text-align: center;
    margin-bottom: 24px;
    font-size: 22px;
    font-weight: 600;
    color: #111827;
  }
  
  /* ===== Inputs ===== */
  .input-group {
    margin-bottom: 18px;
  }
  
  .input-group label {
    display: block;
    font-size: 13px;
    margin-bottom: 6px;
    color: #374151;text-align: left;
  }
  
  .input-group input {
    width: 100%;
    padding: 12px 14px;
    border-radius: 10px;
    border: 1px solid #d1d5db;
    font-size: 14px;
  }
  
  .input-group input:focus {
    outline: none;
    border-color: #6366f1;
    box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.25);
  }
  
  small {
    color: #ef4444;
    font-size: 12px;
  }
  
  /* ===== Button ===== */
  button {
    width: 100%;
    padding: 12px;
    border-radius: 12px;
    border: none;
    background: linear-gradient(135deg, #6366f1, #9333ea);
    color: white;
    font-weight: 600;
    cursor: pointer;
  }
  
  button:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 25px rgba(99, 102, 241, 0.45);
  }
  
  /* ===== Table Card ===== */
  .table-card {
    width: 65%;
  }
  
  .search-box {
    margin-bottom: 20px;
  }
  
  .search-box input {
    width: 100%;
    padding: 12px;
    border-radius: 10px;
    border: 1px solid #d1d5db;
  }
  
  /* ===== Table ===== */
  .data-table {
    width: 100%;
    border-collapse: collapse;
  }
  
  .data-table thead {
    background: linear-gradient(135deg, #6366f1, #9333ea);
  }
  
  .data-table th,
  .data-table td {
    padding: 14px;
    text-align: left;
    font-size: 14px;
  }
  
  .data-table th {
    color: #fff;
  }
  
  .data-table tbody tr:nth-child(even) {
    background: #f9fafb;
  }
  
  .data-table tbody tr:hover {
    background: #eef2ff;
  }
  
  /* ===== Actions ===== */
  .danger {
    color: #ef4444;
    cursor: pointer;
    font-weight: 500;
  }
  
  .edit {
    color: #2563eb;
    cursor: pointer;
    font-weight: 500;
  }
  
  /* ===== Responsive ===== */
  @media (max-width: 900px) {
    .page-wrapper {
      flex-direction: column;
    }
    .form-card,
    .table-card {
      width: 100%;
    }
  }
  </style>
  