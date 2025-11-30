<template>
  <div class="content">
    <h1 class="page-title">Dashboard</h1>

    <div class="grid-2">
      <!-- Revenue Card -->
      <div class="card revenue-card">
        <div class="card-header">
          <div>
            <div class="text-muted">Revenue</div>
            <div class="revenue-amount">IDR 7.852.000</div>
            <div class="growth-badge">
              <svg width="12" height="12" viewBox="0 0 12 12" fill="currentColor">
                <path d="M6 3L2 7h8L6 3z"/>
              </svg>
              21% vs last week
            </div>
            <div class="text-muted sales-date">Sales from 1-12 Dec, 2020</div>
          </div>
          <a href="#" class="view-report">View Report</a>
        </div>

        <div class="chart-container">
          <canvas ref="revenueChart"></canvas>
        </div>
        
        <div class="chart-legend">
          <div class="legend-item">
            <span class="legend-dot" style="background: #4f46e5;"></span>
            <span>Last 8 days</span>
          </div>
          <div class="legend-item">
            <span class="legend-dot" style="background: #c7d2fe;"></span>
            <span>Last Week</span>
          </div>
        </div>
      </div>

      <!-- Order Time Card -->
      <div class="card order-time-card">
        <div class="card-header">
          <div>
            <div class="text-muted">Order Time</div>
            <div class="text-muted sales-date">From 1-12 Dec, 2020</div>
          </div>
          <a href="#" class="view-report">View Report</a>
        </div>

        <div class="donut-chart">
          <canvas ref="donutChart"></canvas>
          <div class="donut-center">
            <div class="donut-label">Total<br>Orders</div>
            <div class="donut-value">1,590 orders</div>
          </div>
        </div>

        <div class="chart-legend horizontal">
          <div class="legend-item">
            <span class="legend-dot" style="background: #6366f1;"></span>
            <div>
              <div class="legend-label">Afternoon</div>
              <div class="legend-value">40%</div>
            </div>
          </div>
          <div class="legend-item">
            <span class="legend-dot" style="background: #3b82f6;"></span>
            <div>
              <div class="legend-label">Evening</div>
              <div class="legend-value">32%</div>
            </div>
          </div>
          <div class="legend-item">
            <span class="legend-dot" style="background: #e0e7ff;"></span>
            <div>
              <div class="legend-label">Morning</div>
              <div class="legend-value">28%</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="grid-3">
      <!-- Your Rating Card -->
      <div class="card">
        <div class="card-title">Your Rating</div>
        <div class="text-muted rating-subtitle">Lorem ipsum dolor sit amet, consectetur</div>
        
        <div class="rating-circles">
          <div class="rating-circle" style="--percentage: 85; --color: #6366f1;">
            <svg viewBox="0 0 100 100">
              <circle cx="50" cy="50" r="45" />
              <circle cx="50" cy="50" r="45" stroke-dasharray="282.7" stroke-dashoffset="42.4" />
            </svg>
            <div class="rating-text">
              <span class="rating-percent">85%</span>
              <span class="rating-label">Hygiene</span>
            </div>
          </div>

          <div class="rating-circle large" style="--percentage: 85; --color: #fb923c;">
            <svg viewBox="0 0 100 100">
              <circle cx="50" cy="50" r="45" />
              <circle cx="50" cy="50" r="45" stroke-dasharray="282.7" stroke-dashoffset="42.4" />
            </svg>
            <div class="rating-text">
              <span class="rating-percent">85%</span>
              <span class="rating-label">Overall Rating</span>
            </div>
          </div>

          <div class="rating-circle" style="--percentage: 92; --color: #22d3ee;">
            <svg viewBox="0 0 100 100">
              <circle cx="50" cy="50" r="45" />
              <circle cx="50" cy="50" r="45" stroke-dasharray="282.7" stroke-dashoffset="22.6" />
            </svg>
            <div class="rating-text">
              <span class="rating-percent">92%</span>
              <span class="rating-label">Packaging</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Most Ordered Food Card -->
      <div class="card">
        <div class="card-title">Most Ordered Food</div>
        <div class="text-muted rating-subtitle">Adipiscing elit, sed do eiusmod tempor</div>

        <div class="food-list">
          <div class="food-item">
            <img src="https://i.pravatar.cc/40?img=1" alt="Fresh Salad Bowl" />
            <div class="food-info">
              <div class="food-name">Fresh Salad Bowl</div>
            </div>
            <div class="food-price">IDR 45.000</div>
          </div>

          <div class="food-item">
            <img src="https://i.pravatar.cc/40?img=2" alt="Chicken Noodles" />
            <div class="food-info">
              <div class="food-name">Chicken Noodles</div>
            </div>
            <div class="food-price">IDR 75.000</div>
          </div>

          <div class="food-item">
            <img src="https://i.pravatar.cc/40?img=3" alt="Smoothie Fruits" />
            <div class="food-info">
              <div class="food-name">Smoothie Fruits</div>
            </div>
            <div class="food-price">IDR 45.000</div>
          </div>

          <div class="food-item">
            <img src="https://i.pravatar.cc/40?img=4" alt="Hot Chicken Wings" />
            <div class="food-info">
              <div class="food-name">Hot Chicken Wings</div>
            </div>
            <div class="food-price">IDR 45.000</div>
          </div>
        </div>
      </div>

      <!-- Order Card -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="text-muted">Order</div>
            <div class="order-amount">2,568</div>
            <div class="growth-badge">
              <svg width="12" height="12" viewBox="0 0 12 12" fill="currentColor">
                <path d="M6 3L2 7h8L6 3z"/>
              </svg>
              21% vs last week
            </div>
            <div class="text-muted sales-date">Sales from 1-12 Dec, 2020</div>
          </div>
          <a href="#" class="view-report">View Report</a>
        </div>

        <div class="line-chart">
          <canvas ref="lineChart"></canvas>
        </div>

        <div class="chart-legend">
          <div class="legend-item">
            <span class="legend-dot" style="background: #6366f1;"></span>
            <span>Last 8 days</span>
          </div>
          <div class="legend-item">
            <span class="legend-dot" style="background: #c7d2fe;"></span>
            <span>Last Week</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { Chart } from 'chart.js/auto';

export default {
  mounted() {
    this.initRevenueChart();
    this.initDonutChart();
    this.initLineChart();
  },
  methods: {
    initRevenueChart() {
      const ctx = this.$refs.revenueChart.getContext('2d');
      new Chart(ctx, {
        type: 'bar',
        data: {
          labels: ['01', '02', '03', '04', '05', '06', '07', '08', '09', '10', '11', '12'],
          datasets: [
            { 
              data: [8, 9, 10, 7, 12, 14, 11, 13, 12, 10, 9, 12], 
              backgroundColor: '#4f46e5',
              borderRadius: 4
            }
          ]
        },
        options: { 
          plugins: { legend: { display: false } }, 
          scales: { 
            y: { display: false, beginAtZero: true }, 
            x: { grid: { display: false }, ticks: { color: '#9ca3af', font: { size: 11 } } } 
          }, 
          responsive: true, 
          maintainAspectRatio: false 
        }
      });
    },
    initDonutChart() {
      const ctx = this.$refs.donutChart.getContext('2d');
      new Chart(ctx, {
        type: 'doughnut',
        data: {
          labels: ['Afternoon', 'Evening', 'Morning'],
          datasets: [{
            data: [40, 32, 28],
            backgroundColor: ['#6366f1', '#3b82f6', '#e0e7ff'],
            borderWidth: 0
          }]
        },
        options: {
          plugins: { legend: { display: false } },
          cutout: '75%',
          responsive: true,
          maintainAspectRatio: false
        }
      });
    },
    initLineChart() {
      const ctx = this.$refs.lineChart.getContext('2d');
      new Chart(ctx, {
        type: 'line',
        data: {
          labels: ['01', '02', '03', '04', '05', '06', '07', '08'],
          datasets: [{
            data: [20, 35, 25, 45, 30, 50, 60, 55],
            borderColor: '#6366f1',
            backgroundColor: 'transparent',
            tension: 0.4,
            borderWidth: 2,
            pointRadius: 0
          }]
        },
        options: {
          plugins: { legend: { display: false } },
          scales: {
            y: { display: false },
            x: { grid: { display: false }, ticks: { color: '#9ca3af', font: { size: 11 } } }
          },
          responsive: true,
          maintainAspectRatio: false
        }
      });
    }
  }
};
</script>

<style scoped>
.content {
  padding: 24px;
  background: #f9fafb;
  min-height: 100vh;
}

.page-title {
  font-size: 20px;
  font-weight: 600;
  color: #1f2937;
  margin-bottom: 20px;
}

.grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 20px;
}

.grid-3 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  border: 1px solid #e5e7eb;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 20px;
}

.card-title {
  font-size: 16px;
  font-weight: 600;
  color: #1f2937;
  margin-bottom: 4px;
}

.text-muted {
  font-size: 13px;
  color: #9ca3af;
}

.rating-subtitle {
  font-size: 12px;
  color: #9ca3af;
  margin-bottom: 24px;
}

.revenue-amount, .order-amount {
  font-size: 28px;
  font-weight: 700;
  color: #1f2937;
  margin: 8px 0;
}

.growth-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 8px;
  background: #dcfce7;
  color: #16a34a;
  border-radius: 6px;
  font-size: 12px;
  font-weight: 500;
  margin: 8px 0;
}

.sales-date {
  font-size: 12px;
  margin-top: 4px;
}

.view-report {
  color: #6366f1;
  font-size: 13px;
  text-decoration: none;
  font-weight: 500;
}

.view-report:hover {
  text-decoration: underline;
}

.chart-container {
  height: 200px;
  margin: 20px 0;
}

.line-chart {
  height: 180px;
  margin: 20px 0;
}

.chart-legend {
  display: flex;
  gap: 20px;
  margin-top: 16px;
}

.chart-legend.horizontal {
  justify-content: space-around;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: #6b7280;
}

.legend-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.legend-label {
  font-size: 12px;
  color: #9ca3af;
}

.legend-value {
  font-size: 14px;
  font-weight: 600;
  color: #1f2937;
}

.donut-chart {
  position: relative;
  height: 220px;
  margin: 20px 0;
}

.donut-center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  pointer-events: none;
}

.donut-label {
  font-size: 11px;
  color: #9ca3af;
  line-height: 1.4;
}

.donut-value {
  font-size: 16px;
  font-weight: 700;
  color: #1f2937;
  margin-top: 4px;
}

.rating-circles {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  margin-top: 20px;
}

.rating-circle {
  position: relative;
  width: 80px;
  height: 80px;
}

.rating-circle.large {
  width: 110px;
  height: 110px;
}

.rating-circle svg {
  width: 100%;
  height: 100%;
  transform: rotate(-90deg);
}

.rating-circle circle {
  fill: none;
  stroke-width: 8;
}

.rating-circle circle:first-child {
  stroke: #f3f4f6;
}

.rating-circle circle:last-child {
  stroke: var(--color);
  stroke-linecap: round;
}

.rating-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
}

.rating-percent {
  display: block;
  font-size: 18px;
  font-weight: 700;
  color: #1f2937;
}

.rating-circle.large .rating-percent {
  font-size: 24px;
}

.rating-label {
  display: block;
  font-size: 10px;
  color: #9ca3af;
  margin-top: 2px;
}

.food-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-top: 16px;
}

.food-item {
  display: flex;
  align-items: center;
  gap: 12px;
}

.food-item img {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  object-fit: cover;
}

.food-info {
  flex: 1;
}

.food-name {
  font-size: 14px;
  color: #1f2937;
  font-weight: 500;
}

.food-price {
  font-size: 14px;
  color: #6b7280;
  font-weight: 500;
}
</style>