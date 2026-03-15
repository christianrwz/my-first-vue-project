<!-- <script>
import TheWelcome from '@/components/TheWelcome.vue';
import { ref } from 'vue';

export default {
  components: { TheWelcome },

  setup() {
    let message = ref("hello");

    setTimeout(() => {
      message.value = 'updated'
    }, 2000);

    return {
      message,
    }
  },
}
</script> -->

<!-- <script>
import { useFlash } from '@/composables/useFlash';

export default {
  setup() {
    let { flash } = useFlash();

    return { flash }
  }
}
</script> -->

<!-- <script setup>
import { useFlash } from '@/composables/useFlash';

let { flash } = useFlash();

</script> -->

<script setup>
// import { ref, watch } from 'vue';
// import { useStorage } from '@/composables/useStorage';

// let food = useStorage('food', 'salad');
// let age = useStorage('age');

// let obj = useStorage('obj', { one: 'one' });

// setTimeout(() => {
//   obj.value.one = 'changed';
//   // obj.value = { 'changed': 'entirely' };
// }, 2000);

// let food = ref(localStorage.getItem('food'));
// let age = ref(localStorage.getItem('age'));

// watch(food, (value) => {
//   write('food', value)
// })

// function write(key, value) {
//   localStorage.setItem(key, value);
// }

import InputText from '@/components/InputText.vue';
import TabbableTextarea from '@/components/TabbableTextarea.vue';
import { ref } from 'vue';

let comment = ref('Hello there...');
let subject = ref('hello..');

</script>

<template>
  <main>
    <!-- <button @click="flash('HomeView', 'It works')">Click Me</button> -->

    <!-- <p>What is you favorite food? <input type="text" v-model="food"></p>
    <p>What is your age? <input type="text" v-model="age"></p> -->

    <!-- <p>
      What is your age?
      <input type="text" v-model="age">
    </p> -->

    <form action="">
      <TabbableTextarea v-model="comment" style="width: 100%; height: 300px;" />
      <InputText v-model="subject" />
    </form>

  </main>
</template>
