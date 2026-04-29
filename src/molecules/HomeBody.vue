<template>
  <div class="homebody-grid-container">
    <div class="homebody-image1">  
      <div class="homebody-overlay-text1">
        <div class="belief-title">
          <p>Our Mission</p>
        </div>

        <div class="mission-text">
          <p>Carmel Fellowship is a church community of believers whose purpose is to worship the living God who sent Jesus Christ to save us and to have fellowship with us, and to share the gospel from our neighborhoods to the ends of the earth.</p>
        </div>
      </div>
    </div>

    <div class="homebody-image2">  
      <div class="homebody-overlay-text2">
        <div class="belief-title">
          <p>Our Beliefs</p>
        </div>

        <div class="Belief-text">
          <p><span style="color: orange;">God:</span> We believe in one God eternally existing in three persons: Father, Son, and Holy Spirit.</p>  
        </div>

        <div class="Belief-text">
          <p><span style="color: orange;">Christ:</span> In the virgin birth of Christ, and that he is true God and true man. That the Lord Jesus Christ died for our sins, and that with his shed blood, he obtained  for us an eternal redemption. In the resurection of the crucified body of our Lord, in his ascension into heaven, and in his present life as our high priest and advocate.</p>
        </div> 

        <div class="Belief-text">
          <p><span style="color: orange;">The Holy Spirit:</span> That the Holy Spirit is a divine person and that he indwells all believers.</p>
        </div>    

        <div class="Belief-text">
          <p><span style="color: orange;">Salvation:</span> Salvation is the free gift of God, entirely apart from works, and is possessed by all who by faith received the Lord Jesus Christ as their personal Savior.</p>
        </div>

        <div class="Belief-text">
          <p><span style="color: orange;">Scriptures:</span> In the verbal inspiration of all the Scriptures, both the Old and New Testaments, and that they are the final authority in faith and life.</p>
        </div> 

     </div>
    </div> 
  </div>
</template>
    
<script>
  export default {
    name: 'HomeBody'
  }
</script>
        
<style scoped>
  
.homebody-grid-container {
  display: grid;
  grid-template-columns: 1fr 2fr;

}

.homebody-image1 {
  background-image: url('../assets/sky.jpg');
  background-size: cover; 
  background-position: center; 
  min-height: 50vw; 
  display: flex;
  margin-bottom: 1vw;
  margin-top: 0.5vw;
  margin-left: 0.5vw;
  justify-content: center;
}

.homebody-overlay-text1 {
  text-align: left;
  color: darkblue;
  font-style: italic;
  font-size: 1.5vw;
  line-height: 2vw;
  justify-content: top left;
  padding: 1vw;
  margin-top: 1vw;
  margin-left: 1.5vw;
  margin-right: 1vw;
}

.homebody-image2 {
  background-image: url('../assets/sky.jpg');
  background-size: cover; 
  background-position: center; 
  min-height: 50vw; 
  display: flex;
  margin-bottom: 1vw;
  margin-top: 0.5vw;
  margin-left: 0.5vw;
  justify-content: center;
}

.homebody-overlay-text2 {
  text-align: left;
  color: darkblue;
  font-style: italic;
  font-size: 1.5vw;
  line-height: 2vw;
  justify-content: top left;
  padding: 1vw;
  margin-top: 1vw;
  margin-left: 1.5vw;
  margin-right: 1vw;
}

.belief-title {
  text-align: left;
  font-style: italic;
  font-weight: bold;
  color: darkblue;
  font-size: 2vw;
  line-height: 2vw;
  justify-content: top left;
  margin-right: 3vw;
  margin-bottom: 2vw;
}

.mission-text {
  text-align: left;
  color: darkblue;
  font-style: italic;
  font-size: 1.5vw;
  line-height: 2vw;
  justify-content: left;
  margin-left: 0.4vw;
  margin-right: 2vw;
}
</style>
