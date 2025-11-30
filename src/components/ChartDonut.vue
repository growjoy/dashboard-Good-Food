<template>
  <div class="card">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3>Order Time</h3>
      <button class="btn">View Report</button>
    </div>
    <p class="text-muted">From 1–6 Dec, 2020</p>
    <div style="display:flex; justify-content:center; align-items:center; margin-top:8px;">
      <canvas ref="canvas" style="width:220px; height:220px;"></canvas>
    </div>

    <div style="display:flex; justify-content:center; gap:18px; margin-top:16px;">
      <div><span class="dot" style="background:#6366f1"></span>Afternoon 40%</div>
      <div><span class="dot" style="background:#818cf8"></span>Evening 32%</div>
      <div><span class="dot" style="background:#c7d2fe"></span>Morning 28%</div>
    </div>
  </div>
</template>

<script>
import { Chart } from 'chart.js/auto'
export default {
  mounted(){
    new Chart(this.$refs.canvas, {
      type: 'doughnut',
      data: {
        labels: ['Afternoon','Evening','Morning'],
        datasets: [{ data:[40,32,28], backgroundColor:['#6366f1','#818cf8','#c7d2fe'], cutout:'70%' }]
      },
      options:{ plugins:{legend:{display:false}} }
    })
  }
}
</script>
