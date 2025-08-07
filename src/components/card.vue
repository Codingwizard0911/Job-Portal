<script setup>
import { defineProps } from 'vue';

const props = defineProps({
    bg: {
        type: String,
        default: 'bg-gray-100',
    },
});
</script>

<template>
    <div :class="`${props.bg} shadow-md rounded-lg p-6`">
        <slot></slot>
    </div>
</template>
