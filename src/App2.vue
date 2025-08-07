<!--
  App.vue

  Main Vue component for the application.

  Created using the Options API.

  This component demonstrates:
  - Use of the Vue 2 Options API (data, methods, template).
  - Reactive state management with `data()`.
  - Handling user status (active, inactive, pending) with a toggle method.
  - Rendering a dynamic list of tasks using `v-for`.
  - Conditional content based on user status using `v-if`, `v-else-if`, and `v-else`.
  - Attribute binding with `v-bind` and shorthand `:`.
  - Scoped CSS for component-specific styling.

  Data Properties:
  - `name` (String): User's name.
  - `status` (Boolean | String): User's status (true for active, false for inactive, "pending" for pending).
  - `tasks` (Array): List of user tasks.
  - `links` (String): Example URL for demonstration.

  Methods:
  - `toggleStatus()`: Cycles the user's status between active, inactive, and pending.

  Usage:
  - Displays user information and tasks.
  - Allows toggling user status via a button.
  - Demonstrates basic Vue.js directives and data binding.

  This component is structured using the Options API, which allows developers to define component options (data, methods, lifecycle hooks) in a clear and organized way.
-->
<!-- 
  Created using Options API 

<script>
export default {
  // Using the Options API for component definition
  data() {
    return {
      name: " John DOe", // User's name
      status: false, // User's status (active/inactive/pending)
      tasks: ["Task 1", "Task 2", "Task 3"], // List of tasks
      links: "https://example.com" // Example link
    }
  },
  methods: {
    // Toggles the user's status between true, false, and "pending"
    toggleStatus() {
      if (this.status === true) {
        this.status = false;
      } else if (this.status === false) {
        this.status = true;
      } else {
        this.status = "pending";
      }
    }
  }
}
</script> -->
<!-- 
  Created using composition API  -->
import { ref } from 'vue';
<!--
<script>
import { ref } from 'vue';
//ref and .value are used to create reactive references in Vue 3's Composition API. and to access their values.
export default {
  setup() {
    const name = ref("John Doe");
    const status = ref("active");
    const tasks = ref(["Task 1", "Task 2", "Task 3"]);
    const links = ref("https://example.com");
    const toggleStatus = () => {
      if (status.value === "active") {
        status.value = "inactive";
      } else if (status.value === "inactive") {
        status.value = "pending";
      } else {
        status.value = "active";
      }
    };

    return {
      name,
      status,
      tasks,
      links,
      toggleStatus
    };
  }
}
</script>
Instead of using the Options API, we can use the Composition API for a more modern approach.
Instead of using setup inside <script>, we can use it directly in the <template>-->

<script setup>
import { onMounted, ref } from 'vue';
//setup is a special function in the Composition API that allows you to define reactive state and methods.
// ref is used to create reactive references in Vue 3's Composition API.
// Avoid using reserved names like 'name' and 'status'
const userName = ref("John Doe");
const userStatus = ref("active");
const tasks = ref(["Task 1", "Task 2", "Task 3"]);
const links = ref("https://example.com");
const newTask = ref("");

const toggleStatus = () => {
  if (userStatus.value === "active") {
    userStatus.value = "inactive";
  } else if (userStatus.value === "inactive") {
    userStatus.value = "pending";
  } else {
    userStatus.value = "active";
  }
};


/**
 * Adds a new task to the tasks list if the input is not empty.
 * - Checks if `newTask.value` is not an empty string.
 * - If valid, pushes the new task into the `tasks` array.
 * - Resets `newTask.value` to an empty string after adding.
 */
const addTask = () => {
  if (newTask.value !== "") {
    tasks.value.push(newTask.value);
    newTask.value = "";
  }
}

const deleteTask =(index)=>
{tasks.value.splice(index,1)}

onMounted(async () => {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/todos?_limit=3');
    const data = await response.json();
    tasks.value = data.map((task) => task.title);
  } catch (error) {
    console.error("Error fetching data:", error);
  }
});


</script>
<template>
  <!-- Main heading -->
  <h1>Vue Jobs</h1>
  <!-- Display user's name -->
  <h1>{{ userName }}</h1>
  <!-- Conditional rendering based on user status -->
  <!-- Important: Show user status using Composition API variable -->
  <p v-if="userStatus === 'active'">User status: Active</p>
  <p v-else-if="userStatus === 'pending'">User Status: Pending</p>
  <p v-else>User status: Inactive</p>
  <!-- Render list of tasks -->
  <!-- submit is for adding a new task and .prevent is to stop the form from submitting before the page reloads. In Vanilla JS, prevent is equal to event.preventDefault() -->
  <form @submit.prevent="addTask">
    <label for="task">Add Task:</label>
    <!-- v-model is equal to input.value in Vanilla JS -->
    <input type="text" v-model="newTask" placeholder="Add a new task" id="newTask" />
    <button type="submit">Add Task</button>
  </form>
  <h3>Tasks: </h3>
  <ul>
    <li v-for="(task, index) in tasks" :key="task">
      <span>{{ task }}</span>
      <button @click="deleteTask(index)">X</button>
    </li>
  </ul>
  <!-- Button to change user status -->
  <button @click="toggleStatus">Change Status</button>
</template>

<!-- Scoped styles apply only to this component -->
<style scoped>
h1 {
  color: #42b983;
  text-align: center;
  margin-top: 20px;
}
</style>
<!--
  Mount => which means to insert the component into the DOM and make it visible on the page.
  Unmount => which means to remove the component from the DOM and make it invisible.-->
/*
 Vue 3 Composition API Lifecycle Hooks with Descriptions:
 * Lifecycle hooks allow you to run code at specific stages of a component's existence.
 * Common Vue 3 hooks (import from 'vue'):
 * - onBeforeMount: Runs right before the component is mounted to the DOM.
 * - onMounted: Runs after the component is mounted to the DOM.
 * - onBeforeUpdate: Runs right before the component updates (reactive data changes).
 * - onUpdated: Runs after the component updates.
 * - onBeforeUnmount: Runs right before the component is unmounted from the DOM.
 * - onUnmounted: Runs after the component is unmounted.
 * - onActivated: Runs when a kept-alive component is activated.
 * - onDeactivated: Runs when a kept-alive component is deactivated.
 * - onErrorCaptured: Runs when an error is captured from a child component.
 * - onRenderTracked: Runs when a reactive property is accessed during render.
 * - onRenderTriggered: Runs when a reactive property is updated during render.
 * - onBeforeRouteLeave: Runs when the component is about to be navigated away from.
 * - onBeforeRouteEnter: Runs when the component is about to be entered via a route.
 * - onUpdated: Runs when the component is updated.
 * - onBeforeRouteLeave: Runs when the component is about to be navigated away from.
 */