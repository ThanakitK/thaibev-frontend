<script setup>
import { ref, reactive, onMounted } from 'vue';
import FormPopup from './FormPopup.vue';


const items = ref([]);
const isModalVisible = ref(false);
const isViewModalVisible = ref(false);
const error = ref(null); 
const currentItem = ref(null);
const newUserData = reactive({
  Name: '',
  Address: '',
  DateOfBirth: ''
});

const fetchData = async () => {
  try {
    const response = await fetch('http://127.0.0.1:3000/api/get');
    if (!response.ok) {
      throw new Error('Network response was not ok');
    }
    
    const responseData = await response.json();
    items.value = responseData.data;
    
  } catch (err) {
    error.value = err.message;
    console.error("Failed to fetch data:", err);
  } 
};

const addData = async (newData) => {
  try {
    const response = await fetch('http://127.0.0.1:3000/api/create', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(newData),
    });

    if (!response.ok) {
      throw new Error('Failed to add data.');
    }

    await fetchData();

  } catch (err) {
    error.value = err.message;
    console.error("Failed to add data:", err);
  }
};

const handleSubmission = async () => {
  await addData(newUserData);
  
  isModalVisible.value = false;

  newUserData.Name = '';
  newUserData.Address = '';
  newUserData.DateOfBirth = '';
};

const close = () =>{
  isModalVisible.value = false;
  newUserData.Name = '';
  newUserData.Address = '';
  newUserData.DateOfBirth = '';
}

const viewItem = (item) => {
  currentItem.value = item;
  isViewModalVisible.value = true;
};

const calculateAge = (dateOfBirth) => {
  if (!dateOfBirth) return ''; 
  const today = new Date();
  const birthDate = new Date(dateOfBirth);
  
  let age = today.getFullYear() - birthDate.getFullYear();
  const monthDifference = today.getMonth() - birthDate.getMonth();
  
  if (monthDifference < 0 || (monthDifference === 0 && today.getDate() < birthDate.getDate())) {
    age--;
  }
  
  return age;
};


onMounted(() => {
  fetchData();
});
</script>

<template>
  <div class="container">
    <button @click="isModalVisible = true" class="add-button" >ADD</button>
    <FormPopup v-model="isModalVisible" @form-submit="handleSubmission">
        <div class="form-group">
            <label for="name">ชื่อ-สกุล:</label>
            <input type="text" id="name" v-model="newUserData.Name" required />
        </div>
        <div class="form-group">
            <label for="address">ที่อยู่:</label>
            <input type="text" id="address" v-model="newUserData.Address" required />
        </div>
        <div class="form-group">
          <label>อายุ:</label>
          <label>{{ calculateAge(newUserData.DateOfBirth) }}</label>
        </div>
        <div class="form-group">
            <label for="dob">วันเกิด:</label>
            <input type="date" id="dob" v-model="newUserData.DateOfBirth" required />
        </div>
        <template #footer>
          <button type="submit" class= "submit-btn">บันทึก</button>
          <button type="button" class= "close-btn" @click="close">ยกเลิก</button>
        </template>
    </FormPopup>
    
    <div v-if="error" class="error-message">{{ error }}</div>

    <table>
      <thead>
        <tr>
          <th>id</th>
          <th>ชื่อ-สกุล</th>
          <th>ที่อยู่</th>
          <th>วันเกิด</th>
          <th>อายุ</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in items" :key="item.Id">
          <td>{{ item.Id }}</td>
          <td>{{ item.Name }}</td>
          <td>{{ item.Address }}</td>
          <td>{{ new Date(item.DateOfBirth).toLocaleDateString(('en-GB')) }}</td>
          <td>{{ calculateAge(item.DateOfBirth) }}</td>
          <td><button class="view-button" @click="viewItem(item)">view</button></td> 
        </tr>
      </tbody>
    </table>
    <FormPopup v-model="isViewModalVisible">
      <div class="form-group">
        <label>ชื่อ-สกุล:</label>
        <input type="text" :value="currentItem?.Name" disabled />
      </div>
      <div class="form-group">
        <label>ที่อยู่:</label>
        <input type="text" :value="currentItem?.Address" disabled />
      </div>
      <div class="form-group">
        <label>วันเกิด:</label>
        <input type="text" id="edit-dob" v-model="currentItem.DateOfBirth" disabled />
      </div>
      <div class="form-group">
        <label>อายุ:</label>
        <p>{{ calculateAge(currentItem?.DateOfBirth) }}</p>
      </div>
      <template #footer>
        <button class="close-btn" @click="isViewModalVisible = false">ปิด</button>
      </template>
    </FormPopup>
  </div>
</template>

<style scoped>
.container {
  padding: 2rem;
  font-family: Arial, sans-serif;
}

.add-button {
  background-color: blue; 
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  margin-bottom: 20px;
  
}

.add-button:hover {
  background-color: rgb(0, 174, 255);
}


.submit-btn, .close-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.submit-btn{
  background-color: blue;
  color: white;
}

.close-btn{
  margin-left: 20px;
  background-color: red;
  color: white;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

th, td {
  border: 1px solid #ddd;
  padding: 12px;
  text-align: center;
}

th {
  background-color: #f2f2f2;
  font-weight: bold;
}

tr:hover {
  background-color: #f1f1f1;
}

.view-button {
  background-color: blue;
  color: white;
  padding: 5px 10px;
  border: none;
  border-radius: 3px;
  cursor: pointer;
}

.view-button:hover {
  background-color: rgb(0, 174, 255);
}

.error-message {
  color: red;
  margin-bottom: 1rem;
}

.form-group {
  margin-bottom: 1rem;
}
.form-group label {
  display: block;
  margin-bottom: 0.5rem;
}
.form-group input {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box; 
}
</style>
