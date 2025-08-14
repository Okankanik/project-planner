<template>
  <div class="project" :class="{ complete: project.complete }">
    <div class="actions">
      <h3 @click="this.show = !this.show">{{ project.title }}</h3>
      <div class="icons">
        <span><i @click="toggleComplate" class="fa-solid fa-check"></i></span>
        <router-link :to="{ name: 'EditProject', params:{id: project.id}}">
          <span><i class="fa-solid fa-pen"></i></span>
        </router-link>
        <span @click="deleteProject"><i class="fas fa-trash-alt"></i></span>
      </div>
    </div>
    <div class="body" v-if="show">
      <p>{{ project.details }}</p>
    </div>
  </div>
</template>

<script>
export default {
  props: ["project"],
  data() {
    return {
      show: false,
      url: "http://localhost:3000/projects/" + this.project.id,
    };
  },
  methods: {
    deleteProject() {
      fetch(this.url, { method: "DELETE" })
        .then(() => this.$emit("delete", this.project.id))
        .catch((err) => console.log(err.message));
    },
    toggleComplate() {
      fetch(this.url, {
        method: "PATCH",
        headers: { "Content-type": "application/json" },
        body: JSON.stringify({ complete: !this.project.complete }),
      })
        .then(() => {
          this.$emit("complete", this.project.id);
        })
        .catch((err) => console.log(err));
    },
  },
};
</script>
<style>
.project {
  margin: 20px auto;
  background: white;
  padding: 10px 20px;
  border-radius: 4px;
  box-shadow: 1px 2px 3px black;
  border-left: 4px solid red;
}
h3 {
  cursor: pointer;
}
.actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.actions i {
  padding: 5px;
  color: grey;
}
.actions i:hover {
  color: black;
}
.project.complete {
  border-left: 4px solid #00ce88;
}
</style>
