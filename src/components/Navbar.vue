<template>
  <nav class="main-nav">
    <router-link :to="{ name: 'home' }">Projects</router-link>
    <router-link :to="{ name: 'AddProject' }">Add a new Project</router-link>
  </nav>
</template>

<script>
export default {

}
</script>

<style>
.main-nav {
  background-color: #00ce88;
  padding: 12px 24px;
  display: flex;
  justify-content: center; /* Ortala */
  gap: 30px; /* Linkler arası boşluk */
  border-radius: 8px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}

.main-nav a {
  color: white;
  text-decoration: none;
  font-weight: 600;
  font-size: 18px;
  padding: 8px 15px;
  border-radius: 6px;
  transition: background-color 0.3s ease, color 0.3s ease;
}

.main-nav a:hover {
  background-color: #00b373;
  color: #f0f0f0;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

</style>