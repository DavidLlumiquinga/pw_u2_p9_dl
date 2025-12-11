<template>
  <div class="view-container">
    <img
      src="https://yesno.wtf/assets/yes/4-c53643ecec77153eefb461e053fb4947.gif"
      alt="No puede visualizar"
    />
    <div class="pregunta-container">
      <input type="text" placeholder="Hazme una pregunta" />
      <p>Recuerda terminar con el signo de interogación (?)</p>

      <h2>Sere millonario?</h2>
      <h1>Yes, No</h1>
    </div>
  </div>
</template>

<script>
export default {};
</script>

<style>
img {
  height: 100vh;
  width: 100vw;
  max-height: 100%;
  max-width: 100%;
  left: 0px;
  position: fixed;
  top: 0px;
}
.pregunta-container {
  position: relative;
  min-height: 100vh; /* altura de toda la pantalla */
  display: flex;
  flex-direction: column; /* elementos uno debajo del otro */
  justify-content: center; /* centrado vertical */
  align-items: center; /* centrado horizontal */
}
input {
  width: 250px;
  padding: 10px 15px;
  border-radius: 5px;
  border: none;
}
input:focus {
  outline: none;
}

p{
    font-size: 50px;
}
h2{
    margin-top: 150px;
}
</style>


