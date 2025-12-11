<template>
  <div>
    <!--<ContadorView />-->
    <!--<DIrectivasView />-->
    <PreguntaView/>
  </div>
</template>

<script>
import ContadorView from "@/views/ContadorView.vue";
import DIrectivasView from "@/views/DIrectivasView.vue";
import PreguntaView from "./views/PreguntaView.vue";

export default {
  components: {
    ContadorView,
    DIrectivasView,
    PreguntaView,
  },
};
</script>

<style></style>
