<template>
  <div class="card p-3 shadow">
    <h4>Delete Employee</h4>

    <table class="table">
      <tr v-for="e in list" :key="e.id">
        <td>{{ e.name }}</td>
        <td>
          <button class="btn btn-danger btn-sm" @click="deleteEmp(e.id)">Delete</button>
        </td>
      </tr>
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
    this.load();
  },
  methods: {
    load() {
      axios.get("https://69f0446f112e1b968e257040.mockapi.io/api/employees")
        .then(res => this.list = res.data);
    },
    deleteEmp(id) {
      axios.delete(`https://69f0446f112e1b968e257040.mockapi.io/api/employees/${id}`)
        .then(() => {
          alert("Deleted");
          this.load();
        });
    }
  }
};
</script>