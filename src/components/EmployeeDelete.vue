<template>
  <div class="card">
    <h2>🗑️ Delete Employee</h2>
    <table class="styled-table red-header">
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
          <td><button class="btn-red" @click="deleteEmp(e.id)">Delete</button></td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
import axios from "axios";
export default {
  data() { return { list: [] }; },
  mounted() { this.load(); },
  methods: {
    load() {
      axios.get("https://69f0446f112e1b968e257040.mockapi.io/api/employees")
        .then(res => this.list = res.data);
    },
    deleteEmp(id) {
      if (confirm("Are you sure you want to delete?")) {
        axios.delete(`https://69f0446f112e1b968e257040.mockapi.io/api/employees/${id}`)
          .then(() => this.load());
      }
    }
  }
};
</script>