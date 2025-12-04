<template>
  <div class="view-container">
    <h2>PRUEBA</h2>
      <Directivas/>
  </div>

</template>

<script>
import Directivas from "@/components/Directivas.vue"
export default {
    components:{
        Directivas,
    },

};
</script>

<style scoped>
.view-container{
  display: flex;
  justify-content: center;
  align-items: center;
}
h2{
  font-size: 10x;
}
</style>