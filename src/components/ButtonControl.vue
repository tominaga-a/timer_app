親にクリックの通知を送ることに専念したファイル

<template>
  <div class="controls">
    <button @click="setTime" :disabled="isSetDisabled">セット</button>
    <button @click="startTimer" :disabled="isStartDisabled">スタート</button>
    <button @click="stopTimer" :disabled="isStopDisabled">ストップ</button>
    <button @click="resetTimer">リセット</button>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

defineProps({
  isSetDisabled: Boolean,
  isStartDisabled: Boolean,
  isStopDisabled: Boolean
});

const emit = defineEmits(['setTime', 'startTimer', 'stopTimer', 'resetTimer']);
/*親コンポに関数渡している。親は@setTimeという形で受け取る*/
const setTime = () => {
  emit('setTime');
};
/*親にSetTimeが押されたよ！と通知*/
const startTimer = () => {
  emit('startTimer');
};

const stopTimer = () => {
  emit('stopTimer');
};

const resetTimer = () => {
  emit('resetTimer');
};
</script>