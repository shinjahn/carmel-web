<template>
    <div class="headerbackground-image">
      <div class="headertext-overlay">
        <h1>Carmel Fellowship</h1>
        <h3>New York and New Jersey</h3>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    name: 'HomeHeader'
  }
  </script>
  
  <style scoped>
  .headerbackground-image {
    background-image: url('../assets/cross.webp');
    background-size: cover; 
    background-position: center;
    min-height: 60%; 
    display: flex;
    align-items: center;
    padding: 1vw;
    justify-content: center;
    margin-bottom: 0.5vw;
    margin-left: 0.3vw;
  }

  .headertext-overlay {
  text-align: left;
  color: blue;
  font-family: calligraphy;
  font-style: italic;
  font-size: 2.5vw;
  line-height: 3vw;
  text-align: center;
  margin-top: 4vw;
  margin-bottom: 1vw;
  }

  </style>