<template>
  <div class="bg-red-950 text-white font-bold text-center p-10 m-10 rounded-xl">
    <h1>Examen</h1>
    <Grid/>
  </div>
</template>

<script>
import Array from "./components/Array.vue";
import Grid from "./components/Grid.vue";

export default {
  name: "App",
  components: { Array, Grid,},

  data() {
    return {
      items: [],
    };
  },

  methods: {

    
  },
};
</script>

