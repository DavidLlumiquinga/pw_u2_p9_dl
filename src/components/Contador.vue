<template>
  <div class="container">
    <h1>Contador</h1>
    <p>{{ numero }} <sup>2</sup> = {{ calCuadrado }}</p>
    <p>{{ numero }} <sup>2</sup> = {{ calCuadrado }}</p>
    <p>{{ numero }} <sup>2</sup> = {{ calCuadrado }}</p>
    <p>{{ numero }} <sup>2</sup> = {{ calCuadrado }}</p>
    <p>{{ numero }} <sup>2</sup> = {{ calCuadrado }}</p>
    <div>
      <button v-on:click="incrementar()">+1</button>
      <button v-on:click="decrementar()">-1</button>
    </div>
    <!-- <p>{{ texto }}</p>
    <p>{{ activo }}</p>
    <p> {{ usuario.edad }}</p>
    <p>{{ arreglo }}</p>
    1+1
    {{ 1 + 1 }}
    {{ true ? "es verdadaero" : "es falso" }}-->
  </div>
</template>

<script>
export default {
  data() {
    return {
      numero: 5,
      texto: "Erick Enriquez",
      activo: true,
      usuario: {
        nombre: "Carlos",
        apellido: "Benavides",
        edad: 35,
        genero: "Masculino",
      },
      arreglo: ["azul", "amarrilo"],
    };
  },
  methods: {
    calcularCuadrado() {
      console.log("entro al metodo");
      return this.numero * this.numero;
    },
    incrementar() {
      this.numero++;
    },
    decrementar() {
      this.numero--;
    },
  },
  computed: {
    calCuadrado() {
      console.log("entro a la propiedad computada");
      return this.numero * this.numero;
    },
  },
};
</script>

<style></style>
