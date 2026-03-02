<template>
  <div id="app">
    <div>
      <label for="timeInput">カウントダウン時間（分）:</label>
      <input id="timeInput" type="number" v-model.number="inputMinutes" step="1" />
    </div>
    <div class="timer">{{ formatTime }}</div>
      <ButtonControl
      :isSetDisabled="timerId !== null"
      :isStartDisabled="timerId !== null || !timeSet"
      :isStopDisabled="timerId === null"
      @setTime="setTime"
      @startTimer="startTimer"
      @stopTimer="stopTimer"
      @resetTimer="resetTimer"
    />
 </div>
</template>


<script setup>
import { ref, computed, onMounted } from 'vue'; 
import ButtonControl from './components/ButtonControl.vue';

const inputMinutes = ref(0);
const startingTime = ref(0);
const time = ref(0);
let timerId = ref(null);
const timeSet = ref(false);

function setTime() {
startingTime.value = inputMinutes.value * 60;
  time.value = startingTime.value;
  timeSet.value = true; 
}
/*タイマーを開始し、毎秒カウントダウンしながら
  現在の残り時間とその記録時刻をlocalStrageに保存する*/
function startTimer() {/*関数宣言*/
  localStorage.setItem('timerRunning', 'true'); /*これによりtimerRunningがtrueになりonMount内のif内のRunningもtrueになる*/
  if (timerId.value === null && timeSet.value) { /*未起動かつtimeSetに設定済み*/
    timerId.value = setInterval(() => { /*setInterval:タイマーAPI*/
    if (time.value > 0) {/*残りの秒数が0以上なら1減らす*/
      time.value -= 1;
      localStorage.setItem('savedTime', time.value);/*localsotrage:WebStorageAPIの永続キー*/
      localStorage.setItem('savedTimestamp', Date.now());/*setItem:保存メソッド（値は文字列で保存）*/
                                            /*Date.now():現在時刻　いつ保存したかも合わせて記録。*/
    if (time.value === 0) {/*0になった瞬間のみ実行*/
      setTimeout(() => { /*一度だけ遅延実行＝アラートをわずかに遅らせて後続処理との競合を避ける*/
        alert("時間になりました！");
      }, 10);
      resetTimer();/*下にある関数呼び出し*/
    }  
  } else {
      resetTimer();
    }
  },1000);/*1000ミリ秒＝1秒間隔*/
 }

}

function stopTimer() {
  clearInterval(timerId.value);
  timerId.value = null;
  localStorage.setItem('timerRunning','false');/*timerRunningキーで値falseをlocalStorage内に設定。*/

  }

function resetTimer() {
  clearInterval(timerId.value);
  timerId.value = null;
  time.value = startingTime.value;
  localStorage.removeItem('savedTime');/*localStorageに保存したものをremoveItemで削除*/
  localStorage.removeItem('savedTimestamp');
  localStorage.removeItem('timerRunning');
}
  
const formatTime = computed(() => {
  const minutes = Math.floor(time.value / 60);
  const seconds = ((time.value / 60) % 1) * 60;
  return `${minutes}.${seconds.toFixed(0).padStart(2, '0')}`;
});

onMounted(() => {/*復元して再開(保存時間と前回の残り時間を取り出し、差を算出し、本来の残り時間として表示。*/
  const savedTime = localStorage.getItem("savedTime");/*getItem：取得メソッド。前回の残り秒取得*/
  const savedTimestamp = localStorage.getItem("savedTimestamp");/*前回の保存時刻を取得*/
  const timerRunning = localStorage.getItem("timerRunning") ==="true";

  if(savedTime !== null && savedTimestamp !== null) {/*どっちもnullじゃない場合のみ=localstorageに存在する場合のみ*/
    const currentTime = Date.now(); /*今の時刻(復元時最新時刻）*/
    const elapsedSeconds = Math.floor((currentTime - Number(savedTimestamp)) / 1000);/*number：数値化 保存から今まで何秒経ったか*/
    let calculatedTime = Number(savedTime) - elapsedSeconds;/*前回の残りの秒数ー上で出した「経過秒」＝残りの秒*/
  
    if(calculatedTime > 0 && timerRunning) { /*0以下かつtimerRunningがtrue（タイマーがアクティブ）の場合はタイマーを自動再開しない*/
    time.value = calculatedTime; /*timeに「残りの秒数」を再代入*/
    timeSet.value = true ; /*「セット済み」状態に戻す*/
    startTimer(); /*自動再開*/
    } else if (!timerRunning) {
        calculatedTime = Number(savedTime); 
        time.value = calculatedTime > 0 ? calculatedTime : 0;
        timeSet.value = true;
      } else {
        time.value = 0;
        startingTime.value = 0;
        timeSet.value = false;
    }
  }
});

</script>

<style>

html, body {
  margin: 0;
}

#app {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f5f5f5;
  color: #333;
}

.timer {
  font-size: 2.5em;
  margin: 20px 0;
  padding: 10px 20px;
  background-color: #fff;
  border-radius: 5px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  color: #4caf50;
}

div > div {
  margin-bottom: 15px;
}

label {
  margin-right: 10px;
}

input[type="number"] {
  font-size: 1em;
  padding: 5px;
  border: 1px solid #ccc;
  border-radius: 3px;
  width: 80px; 
  box-sizing: border-box;
}

.controls {
  display: flex;
  gap: 10px;
}

button {
  cursor: pointer;
  font-size: 1em;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  background-color: #2196f3;
  color: white;
  transition: background-color 0.3s;
}

button:hover {
  background-color: #1976d2;
}

button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}
</style>