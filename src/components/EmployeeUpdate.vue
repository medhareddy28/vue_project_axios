<template>
  <div class="card p-3 shadow">
    <h4>Update Employee</h4>

    <table class="table">
      <tr v-for="e in list" :key="e.id">
        <td>{{ e.name }}</td>
        <td>
          <button class="btn btn-warning btn-sm" @click="edit(e)">Edit</button>
        </td>
      </tr>
    </table>

    <div v-if="editEmp.id">
      <input v-model="editEmp.name" class="form-control mb-2" />
      <input v-model="editEmp.salary" class="form-control mb-2" />
      <input v-model="editEmp.dept" class="form-control mb-2" />
      <input v-model="editEmp.designation" class="form-control mb-2" />

      <button class="btn btn-primary w-100" @click="updateEmp">Update</button>
    </div>

  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return { list: [], editEmp: {} };
  },
  mounted() {
    this.load();
  },
  methods: {
    load() {
      axios.get("https://69f0446f112e1b968e257040.mockapi.io/api/employees")
        .then(res => this.list = res.data);
    },
    edit(e) {
      this.editEmp = { ...e };
    },
    updateEmp() {
      axios.put(
        `https://69f0446f112e1b968e257040.mockapi.io/api/employees/${this.editEmp.id}`,
        this.editEmp
      ).then(() => {
        alert("Updated");
        this.load();
        this.editEmp = {};
      });
    }
  }
};
</script>