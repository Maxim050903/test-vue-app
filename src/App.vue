<template>
  <TestComponent/>
  <UserCardComponent/>
</template>

<script lang="ts">
import { Options, Vue } from 'vue-class-component';
import TestComponent from './components/TestComponent.vue';
import UserCardComponent from './components/UserCardComponent.vue'

@Options({
  components: {
    TestComponent,
    UserCardComponent
  },
})
export default class App extends Vue {}
</script>

<style lang="scss">
#app {
  max-width: 1920px;       
  width: 90%;             
  min-width: 800px;
  margin: 60px auto 0;   
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  box-sizing: border-box; 
  padding: 0 15px; 
}
</style>
