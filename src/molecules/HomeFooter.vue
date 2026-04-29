<template>
    <div class="homefooter-grid-container">
      <div class="homefooter-grid-text1">
        <h3>Join us each Sunday!</h3>
        <p>10:00 am</p>
      </div>
      <div class="homefooter-grid-text2">
        <p>56 Burda Ave.</p>
        <p>New City, NY 10956</p>
        <p>(646) 398-0348</p>
        <p>carmelfellowshipnj@gmail.com</p>
      </div>
    </div>
   
</template>
    
<script>
    export default {
      name: 'HomeFooter'
    }
</script>
    
    
<style scoped>
  
.homefooter-grid-container {
      display: grid;
      grid-template-columns: 1fr 1.2fr;
      border: 1px solid gray;
      padding: 0.5vw;
      margin-left: 0.5vw;
    }
  
.homefooter-grid-text1 {
      text-align: left;
      color: darkblue;
      font-size: 1.5vw;
      font-weight: bold;
      line-height: 1.5vw;
      justify-content: top left;
      margin-top: 0.1vw;
      margin-left: 7vw;
    }

.homefooter-grid-text2 {
      text-align: left;
      color: darkblue;
      font-size: 1.5vw;
      font-weight: bold;
      line-height: 0.5vw;
      justify-content: top left;
      padding: 1vw;
      margin-top: 0.1vw;
      margin-left: 7vw;
    }
   
</style>