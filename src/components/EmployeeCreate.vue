<template>
  <div class="card p-3 shadow">
    <h4>Create Employee</h4>

    <form @submit="addEmp">

      <input v-model="emp.name" class="form-control mb-2" placeholder="Name" />
      <input v-model="emp.salary" type="number" class="form-control mb-2" placeholder="Salary" />
      <input v-model="emp.dept" class="form-control mb-2" placeholder="Department" />
      <input v-model="emp.designation" class="form-control mb-2" placeholder="Designation" />

      <button class="btn btn-success w-100">Add Employee</button>

    </form>
  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      emp: { name: "", salary: "", dept: "", designation: "" }
    };
  },
  methods: {
    addEmp(e) {
      e.preventDefault();

      axios.post("https://69f0446f112e1b968e257040.mockapi.io/api/employees", this.emp)
        .then(() => alert("Added"))
        .catch(() => alert("Error"));
    }
  }
};
</script>