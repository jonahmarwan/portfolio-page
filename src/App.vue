<script setup lang="ts">
  import { ref, watch } from 'vue'
  import ShitComponent from './components/shitcomponent.vue'
  import TheWelcome from './components/TheWelcome.vue';
  import ThingComponent from './components/thingcomponent.vue';
// The project currently has no TypeScript declaration for this Vue SFC.
// @ts-expect-error: skillz.vue is a Vue component without a generated declaration.
  import Skillz from './components/skillz.vue';
  import Footer from './components/footer.vue';
  import Projects from './components/projectcomponent.vue';
  import Contact from './components/contactcomponent.vue';
// The project currently has no TypeScript declaration for this Vue SFC.
// @ts-expect-error: navbar.vue is a Vue component without a generated declaration.
  import Navbar from './components/navbar.vue';
  const green_shade = "#408f41"
  const counter = ref(0)
  const transitionName = ref('slide-left') // Default animation
  const gopherFalling = ref(false)
  
  function changeGopher(value: boolean){
    gopherFalling.value = value
  }
  
  function changeCounter(value: number){
    counter.value = value
  }

// Watch counter to determine navigation direction
  watch(counter, (newVal, oldVal) => {
    if (newVal > oldVal) {
      transitionName.value = 'slide-left'   // Forward button clicked
    } else {
      transitionName.value = 'slide-right'  // Back button clicked
    }
  })



  document.title = "My Portfolio"
</script>


<template>
<!--  
g̶e̶t̶ a̶ g̶r̶a̶d̶i̶e̶n̶t̶ u̶p̶ i̶n̶ t̶h̶e̶ b̶a̶c̶k̶g̶r̶o̶u̶n̶d̶
n̶a̶v̶b̶a̶r̶
c̶l̶o̶u̶d̶ o̶n̶ t̶h̶e̶ b̶o̶t̶t̶o̶m̶
f̶o̶o̶t̶e̶r̶
s̶l̶i̶d̶e̶r̶ f̶o̶r̶ s̶e̶c̶t̶i̶o̶n̶s̶

animations for skillz 
resizable divider  
-->
<header style="position: fixed; top: 0; left: 0%; width: 100%; height:10%">
  <Navbar @change-counter="changeCounter"></Navbar>
</header>
<div id="app" style="margin-right: 3rem; border-right: 3px dashed #3a7d3c; height: 260px" >
    <img v-if="gopherFalling == true" src="./assets/gopherfalling.png" alt="Falling Graphic" class="falling-image">
    <TheWelcome />
    <br>
    <ThingComponent/>
</div>
<div style="height: 100%;">
  <transition :name="transitionName" mode="out-in">
      <div v-if="counter == 0" key="about" class="fill-all">
        <h1>About Me✨</h1>
        <br>
        <ShitComponent></ShitComponent>
      </div>
      <div v-else-if="counter == 1" key="skills" class="fill-all">
        <h1>My Skills💻</h1>
        <br>
        <Skillz @change-gopher="changeGopher"></Skillz>
      </div>
      <div v-else-if="counter == 2" key="projects" class="fill-all">
        <h1>My Projects💻</h1>
        <br>
        <Projects></Projects>
      </div>
      <div v-else-if="counter == 3" key="contact" class="fill-all">
        <h1>Contact Me📧</h1>
        <br>
        <Contact></Contact>
      </div>
  </transition>
  <div id="slider-button-container" style="position: fixed; bottom: 20%">
  
    <button v-if="counter>0" @click="counter--" style="margin-right: 4rem;">Back</button>
    <button v-if="counter<3" @click="counter++">Next</button>
  </div>
</div>
<div style="position: fixed; bottom: 0; left: 0%; width: 100%; height: 1px; box-shadow: 10px 10px 10px 100px rgba(128,128,128,0.02); border-radius: 50%; ">
</div>
<Footer></Footer>
</template>

<style>
body {
background: #141414;
background: linear-gradient(90deg, rgba(20, 20, 20, 1) 0%, rgba(24, 24, 24, 1) 42%, rgba(36, 36, 36, 1) 100%);}
  button {
  background-color: v-bind(green_shade); /* Green */
  border: none;
  color: white;
  padding: 15px 32px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
  font-size: 16px;
}
#corner-p {
  padding: 1rem;
  white-space: nowrap;
  text-align: center;
}
#nav-slider {
  position: fixed;
  top: 0;
  right: 0;
  height: 6%;
  width: 20px; 
  background-color: v-bind(green_shade);
  border: none;
  color: white;
  text-align: center;
  text-decoration: none;
  display: inline-block;
  font-size: 16px;
  display: flex;
  justify-content: center;
  align-items: center;
}
button:hover {
  background-color: #3a7d3c;
  
}
button:active {
  background-color: #2f6731;
  
}
#nav-slider:hover {
  background-color: #3a7d3c;
  cursor: alias;
}
/* --- Shared Active Transition Styles --- */
.slide-left-enter-active,
.slide-left-leave-active,
.slide-right-enter-active,
.slide-right-leave-active {
  transition: all 0.4s ease-in-out;
}

/* --- Slide Left (Moving Forward) --- */
/* Enters from the right, leaves to the left */
.slide-left-enter-from {
  opacity: 0;
  transform: translateX(50px);
}
.slide-left-leave-to {
  opacity: 0;
  transform: translateX(-50px);
}

/* --- Slide Right (Moving Backward) --- */
/* Enters from the left, leaves to the right */
.slide-right-enter-from {
  opacity: 0;
  transform: translateX(-50px);
}
.slide-right-leave-to {
  opacity: 0;
  transform: translateX(50px);
}

.fill-all {
  height: 100%;
}

        .falling-image {
            position: absolute;
            top: 0;
            right: 0;
            width: 150px; /* Adjust size as needed */
            height: auto;
            
            /* Links the animation: name, duration, timing, and repetition */
            animation: fallAndFade 0.5s ease-in-out forwards;
        }

        /* Defines the animation steps */
        @keyframes fallAndFade {
            0% {
                top: 0;
                right: 0;
                opacity: 1;
                transform: translate(0, 0);
            }
            100% {
                /* Moves the image to the bottom-left of its starting position */
                top: 100vh;
                right: 100vw;
                opacity: 0;
                /* Adjusts alignment so the image fully clears the screen */
                transform: translate(100%, -100%);
            }
        }

@media (max-width: 1024px) {
  body {
    overflow-x: hidden;
  }

  #app {
    min-height: auto;
    height: auto !important;
    margin-right: 0 !important;
    padding: 1.5rem 1.25rem 1.25rem;
    border-right: 0 !important;
    border-bottom: 1px solid rgba(64, 143, 65, 0.45);
  }

  #app + div {
    padding: 1.5rem 1.25rem 12rem;
  }

  #app + div h1,
  #title_header {
    line-height: 1.2;
  }

  #corner-p {
    margin-top: 0.75rem;
  }

  #skillz_container {
    grid-template-columns: 1fr !important;
  }

  #skillz_card {
    justify-content: space-between;
  }

  #skillz_card span {
    margin-left: 0 !important;
  }

  #skillz_card p {
    white-space: normal;
  }

  #slider-button-container {
    right: 1.25rem !important;
    bottom: 112px !important;
    z-index: 30;
    display: flex;
    gap: 0.75rem;
  }

  #slider-button-container button {
    min-width: 80px;
    margin-right: 0 !important;
    padding: 10px 18px;
  }
  #corner-p {
    display: none;
  }
  #welcome-message {
    display: none !important;
  }
  #brbr {
    display: flex !important;
  }
  #sof_title {
    z-index: -10;
  }
  .projects_card p {
    white-space: nowrap !important; 
  }
}

@media (min-width:481px) and (max-width: 1024px) {
  #sof_title {
    left: 0 !important;
    width: 0;
    white-space: nowrap; 
  }
  footer {
    height: 10%;
  }
}

@media (max-width: 480px) {
  #app {
    padding-inline: 1rem;
    text-align: center;
  }
  #app + div {
    padding-inline: 1rem;
  }

  #slider-button-container {
    right: 1rem !important;
    left: 1rem;
    justify-content: space-between;
  }

  #slider-button-container button {
    flex: 1;
  }

  #title_header {
    font-size: 1.5rem !important;
  }

  footer {
    display: none;
  }
}
</style>