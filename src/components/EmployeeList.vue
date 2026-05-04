<template>
  <div class="card p-3 shadow">
    <h4>Employee List</h4>

    <table class="table table-striped mt-3">
      <thead class="table-success">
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
          <td>₹ {{ e.salary }}</td>
          <td>{{ e.designation }}</td>
        </tr>
      </tbody>
    </table>

  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return { list: [] };
  },
  mounted() {
    axios.get("https://69f0446f112e1b968e257040.mockapi.io/api/employees")
      .then(res => this.list = res.data);
  }
};
</script>