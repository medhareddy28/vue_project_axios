<template>
  <div class="card">
    <h2>➕ Create Employee</h2>
    <form @submit="addEmp" class="form-grid">
      <input v-model="emp.name" placeholder="Full Name" />
      <input v-model="emp.salary" type="number" placeholder="Salary (₹)" />
      <input v-model="emp.dept" placeholder="Department" />
      <input v-model="emp.designation" placeholder="Designation" />
      <button type="submit" class="btn-green">Add Employee</button>
    </form>
  </div>
</template>

<script>
import axios from "axios";
export default {
  data() {
    return {
      emp: { name: "", salary: 0, dept: "", designation: "" }
    };
  },
  methods: {
    addEmp(e) {
      e.preventDefault();
      axios.post("https://69f0446f112e1b968e257040.mockapi.io/api/employees", this.emp)
        .then(() => {
          alert("Employee added successfully!");
          this.emp = { name: "", salary: 0, dept: "", designation: "" };
        })
        .catch(err => console.log(err));
    }
  }
};
</script>