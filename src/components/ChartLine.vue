<template>
  <div class="card">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3>Order</h3>
      <button class="btn">View Report</button>
    </div>
    <div style="display:flex; align-items:center; gap:16px; margin-top:6px;">
      <div style="font-size:26px; font-weight:800;">2.568</div>
      <div style="color:#ef4444;">↓ 2.1% vs last week</div>
    </div>
    <canvas ref="canvas"></canvas>
  </div>
</template>

<script>
import { Chart } from 'chart.js/auto'
export default {
  mounted(){
    new Chart(this.$refs.canvas, {
      type: 'line',
      data: {
        labels: ['01','02','03','04','05','06'],
        datasets: [{ data:[20,18,22,25,23,28], borderColor:'#4f46e5', tension:0.4, fill:false }]
      },
      options:{ plugins:{legend:{display:false}}, scales:{y:{beginAtZero:true}} }
    })
  }
}
</script>
