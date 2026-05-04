<template>
  <div class="container-fluid bg-light min-vh-100 p-4">

    <h1 class="text-center mb-4">
      Employee CRUD using MockAPI + Vue + Axios
    </h1>

    <div class="row">

      <div class="col-md-4 mb-4">
        <EmployeeCreate />
      </div>

      <div class="col-md-8">
        <div class="row">

          <div class="col-md-12 mb-4">
            <EmployeeList />
          </div>

          <div class="col-md-6 mb-4">
            <EmployeeUpdate />
          </div>

          <div class="col-md-6 mb-4">
            <EmployeeDelete />
          </div>

        </div>
      </div>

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