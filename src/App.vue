<!-- <template>
  <h1 @click="handleClick">{{ test }}</h1>
  <p>Counter: {{ counter.count }}</p>
</template>

<script>
import { ref, reactive } from 'vue';
  export default {
    setup() {
      const test = ref("Hello");
      const counter = reactive({
        count: 0
      });

      const handleClick = () => {
        test.value = "Hi";
        counter.count++;
      };

      return { test, counter, handleClick };
    }
  }
</script> -->

<!-- <template>
  <input type="text" placeholder="Enter something..." v-model="name"/>
  <button @click="debug">submit</button>
</template>

<script>
import { ref } from 'vue';

  export default {
     setup() {
      const name = ref('');

      const debug = () => {
        alert(name.value);
      };
       return { name, debug };
     }
  }
</script> -->

<template>
  <header style="font-family: 'battambang', system-ui;">
    <Header />
  </header>
  <main>
    <div class="row">
      <div class="col-md-12 text-center mt-4" style="font-family: 'battambang', system-ui;">
        <router-view />
      </div>
    </div>
  </main>
</template>

<script>
  import Header from './components/Header.vue';
  import Footer from './components/Footer.vue';
  export default {
    components: { Header, Footer },
    setup() {

      return {};
    }
  }
</script>