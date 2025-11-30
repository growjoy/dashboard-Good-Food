<template>
  <div class="card">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3>Sales (Last 6 days)</h3>
      <button class="btn">View Report</button>
    </div>
    <p class="text-muted">Last 6 days vs Last Week</p>
    <canvas ref="canvas"></canvas>
  </div>
</template>

<script>
import { Chart } from 'chart.js/auto'
export default {
  mounted(){
    new Chart(this.$refs.canvas, {
      type: 'bar',
      data: {
        labels: ['01','02','03','04','05','06','07','08','09','10','11','12'],
        datasets: [{ data:[10,12,8,11,14,9,13,15,12,14,10,12], backgroundColor:'#4f46e5' }]
      },
      options: { responsive:true, plugins:{legend:{display:false}} }
    })
  }
}
</script>
