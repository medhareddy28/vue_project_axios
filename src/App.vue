<template>
  <div id="app">
    <h1>Employee CRUD using MockAPI + Vue + Axios</h1>
    <div class="sections">
      <EmployeeCreate />
      <EmployeeList />
      <EmployeeUpdate />
      <EmployeeDelete />
    </div>
  </div>
</template>

<script>
import EmployeeCreate from "./components/EmployeeCreate.vue";
import EmployeeList from "./components/EmployeeList.vue";
import EmployeeUpdate from "./components/EmployeeUpdate.vue";
import EmployeeDelete from "./components/EmployeeDelete.vue";

export default {
  components: {
    EmployeeCreate,
    EmployeeList,
    EmployeeUpdate,
    EmployeeDelete
  }
};
</script>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: "Segoe UI", sans-serif;
  background: #f0f2f5;
}

#app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 30px 20px;
  text-align: center;
  color: #2c3e50;
}

h1 {
  font-size: 26px;
  margin-bottom: 28px;
  color: #2c3e50;
  font-weight: 700;
}

h2 {
  font-size: 20px;
  margin-bottom: 18px;
  color: #2c3e50;
  font-weight: 600;
}

h3 {
  font-size: 16px;
  margin-bottom: 12px;
  color: #555;
}

.sections {
  display: flex;
  flex-direction: column;
  gap: 24px;
  width: 100%;
}

.card {
   border-radius: 16px;
  padding: 36px 40px;
  background: white;
  
  box-shadow: 0 4px 20px rgba(0,0,0,0.08);
  text-align: left;
  width: 100%;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
  width: 100%;
}

input {
  padding: 13px 16px;
  font-size: 15px;
  border: 1.5px solid #e0e0e0;
  border-radius: 8px;
  
  width: 100%;
  background: #fafafa;
  color: #333;
  transition: border 0.2s;
}

input:focus {
  outline: none;
  border-color: #1abc9c;
  background: white;
}

.styled-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
  border-radius: 12px;
  overflow: hidden;
}

.styled-table th {
  color: white;
  padding: 13px 16px;
  text-align: left;
  font-size: 14px;
  letter-spacing: 0.5px;
}

.styled-table td {
  padding: 12px 16px;
  border-bottom: 1px solid #f0f0f0;
  font-size: 14px;
  color: #333;
}

.styled-table tr:last-child td { border-bottom: none; }
.styled-table tbody tr:hover { background: #f9f9f9; }
.styled-table tbody tr:nth-child(even) { background: #fafafa; }
.styled-table tbody tr:nth-child(even):hover { background: #f0f0f0; }

.green-header th { background: linear-gradient(135deg, #1abc9c, #16a085); }
.orange-header th { background: linear-gradient(135deg, #f39c12, #e67e22); }
.red-header th { background: linear-gradient(135deg, #e74c3c, #c0392b); }

.btn-green {
  padding: 11px 28px;
  background: linear-gradient(135deg, #1abc9c, #16a085);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 15px;
  cursor: pointer;
  grid-column: span 2;
  font-weight: 600;
  transition: opacity 0.2s;
}
.btn-green:hover { opacity: 0.88; }

.btn-orange {
  padding: 6px 16px;
  background: #f39c12;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 13px;
  cursor: pointer;
  font-weight: 500;
  transition: background 0.2s;
}
.btn-orange:hover { background: #d68910; }

.btn-red {
  padding: 6px 16px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 13px;
  cursor: pointer;
  font-weight: 500;
  transition: background 0.2s;
}
.btn-red:hover { background: #c0392b; }

.edit-box {
  margin-top: 22px;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 12px;
  border: 1.5px dashed #ddd;
}

.salary-cell {
  font-weight: 600;
  color: #27ae60;
}
</style>