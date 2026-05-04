<template>
  <div class="card">
    <h2>✏️ Update Employee</h2>
    <table class="styled-table orange-header">
      <thead>
        <tr>
          <th>Name</th>
          <th>Department</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="e in list" :key="e.id">
          <td>{{ e.name }}</td>
          <td>{{ e.dept }}</td>
          <td><button class="btn-orange" @click="edit(e)">Edit</button></td>
        </tr>
      </tbody>
    </table>

    <div v-if="editEmp.id" class="edit-box">
      <h3>Edit Details</h3>
      <div class="form-grid">
        <input v-model="editEmp.name" placeholder="Name" />
        <input v-model="editEmp.salary" placeholder="Salary" />
        <input v-model="editEmp.dept" placeholder="Department" />
        <input v-model="editEmp.designation" placeholder="Designation" />
        <button class="btn-green" @click="updateEmp">Update Employee</button>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";
export default {
  data() {
    return { list: [], editEmp: {} };
  },
  mounted() { this.load(); },
  methods: {
    load() {
      axios.get("https://69f0446f112e1b968e257040.mockapi.io/api/employees")
        .then(res => this.list = res.data);
    },
    edit(e) { this.editEmp = { ...e }; },
    updateEmp() {
      axios.put(
        `https://69f0446f112e1b968e257040.mockapi.io/api/employees/${this.editEmp.id}`,
        this.editEmp
      ).then(() => {
        alert("Employee updated!");
        this.load();
        this.editEmp = {};
      });
    }
  }
};
</script>