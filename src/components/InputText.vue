<script setup>

defineProps({
  modelValue: String
});

let emit = defineEmits([
  'update:modelValue'
]);

</script>

<template>
  <input
    type="text"
    @keyup="emit('update:modelValue', $event.target.value)"
    v-text="modelValue" />
</template>
