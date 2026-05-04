<template>
  <div class="card">
    <h2>👨‍💼 Employee List</h2>
    <table class="styled-table green-header">
      <thead>
        <tr>
          <th>Name</th>
          <th>Department</th>
          <th>Salary</th>
          <th>Designation</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="e in list" :key="e.id">
          <td>{{ e.name }}</td>
          <td>{{ e.dept }}</td>
          <td class="salary-cell">₹ {{ e.salary }}</td>
          <td>{{ e.designation }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
import axios from "axios";
export default {
  name: "EmployeeList",
  data() {
    return { list: [] };
  },
  mounted() {
    axios.get("https://69f0446f112e1b968e257040.mockapi.io/api/employees")
      .then(res => { this.list = res.data; })
      .catch(err => console.log(err));
  }
};
</script>