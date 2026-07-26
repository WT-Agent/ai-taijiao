<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  {
    "text": "用户 139****8811 生成了 24 周准爸爸讲《小熊摘月亮》胎教故事"
  },
  {
    "text": "用户 186****3322 获得了莫扎特与莫扎特孕期抚慰音乐清单"
  },
  {
    "text": "用户 131****5544 完成了孕晚期 34 周胎动轻柔抚摸互动 SOP"
  },
  {
    "text": "用户 158****9911 生成了《声律启蒙》云对雨雪对风韵律朗诵"
  },
  {
    "text": "用户 173****2200 取得了孕妇焦虑情绪自我疏导与睡眠建议"
  }
]);
</script>
