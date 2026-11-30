<template>
  <div class="grid grid-cols-4 p-10 gap-4 bg-purple-950">
    <p>buenas</p>
    <p>Tardes</p>
  </div>
  <div>
    <Array/>
  </div>
</template>

<script>
import Array from './Array.vue';

export default {
  name: "Grid",
  components: "Array",
data () {
    return {

    }
},
props: {
    items: Array
  },
};
</script>