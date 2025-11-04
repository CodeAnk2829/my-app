<template>
  <div :style="{ backgroundColor: '#212B4F', padding: '20px', borderRadius: '8px' }">
    <Radar :chart-options="chartOptions" :chart-data="chartData" :chart-id="chartId" :dataset-id-key="datasetIdKey"
      :plugins="plugins" :css-classes="cssClasses" :styles="styles" :width="width" :height="height" />
  </div>
</template>

<script>
import { Radar } from 'vue-chartjs/legacy'

import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  PointElement,
  LineElement,
  RadialLinearScale
} from 'chart.js'

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  PointElement,
  RadialLinearScale,
  LineElement
)

export default {
  name: 'RadarChart',
  components: {
    Radar
  },
  props: {
    chartId: {
      type: String,
      default: 'radar-chart'
    },
    datasetIdKey: {
      type: String,
      default: 'label'
    },
    width: {
      type: Number,
      default: 700 // Increased width
    },
    height: {
      type: Number,
      default: 700 // Increased height
    },
    cssClasses: {
      default: '',
      type: String
    },
    styles: {
      type: Object,
      default: () => { }
    },
    plugins: {
      type: Array,
      default: () => []
    }
  },
  data() {
    return {
      chartData: {
        labels: [
          'Eating',
          'Drinking',
          'Sleeping',
          'Designing',
          'Coding',
          'Cycling',
          'Running'
        ],
        datasets: [
          {
            label: 'My First dataset',
            // Re-adding the background color with opacity for the fill area
            backgroundColor: 'rgba(128, 203, 196, 0.4)', // Teal-like fill with opacity
            borderColor: 'rgb(128, 203, 196)', // Teal-like border
            pointBackgroundColor: 'rgb(128, 203, 196)', // Teal points
            pointBorderColor: '#fff',
            pointHoverBackgroundColor: '#fff',
            pointHoverBorderColor: 'rgb(128, 203, 196)',
            pointRadius: 6,
            pointHoverRadius: 8,
            data: [65, 59, 90, 81, 56, 55, 40],
            borderWidth: 2,
          },
          {
            label: 'My Second dataset',
            // Re-adding the background color with opacity for the fill area
            backgroundColor: 'rgba(255, 206, 86, 0.4)', // Yellow-like fill with opacity
            borderColor: 'rgb(255, 206, 86)', // Yellow-like border
            pointBackgroundColor: 'rgb(255, 206, 86)', // Yellow points
            pointBorderColor: '#fff',
            pointHoverBackgroundColor: '#fff',
            pointHoverBorderColor: 'rgb(255, 206, 86)',
            pointRadius: 6,
            pointHoverRadius: 8,
            data: [28, 48, 40, 19, 96, 27, 100],
            borderWidth: 2,
          }
        ]
      },
      chartOptions: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          title: {
            display: true,
            text: 'Category Performance',
            color: '#fff',
            font: {
              size: 24,
              weight: 'bold'
            },
            padding: {
              top: 10,
              bottom: 30
            }
          },
          legend: {
            display: true,
            position: 'top',
            labels: {
              color: '#fff',
              font: {
                size: 14
              },
              usePointStyle: true,
              boxWidth: 10,
              padding: 20
            }
          },
          tooltip: {
            enabled: true,
            backgroundColor: 'rgba(0, 0, 0, 0.7)',
            titleColor: '#fff',
            bodyColor: '#fff',
            borderColor: '#fff',
            borderWidth: 1
          }
        },
        scales: {
          r: {
            angleLines: {
              color: 'rgba(255, 255, 255, 0.2)'
            },
            grid: {
              circular: true,
              color: 'rgba(255, 255, 255, 0.2)'
            },
            pointLabels: {
              color: '#fff',
              font: {
                size: 14
              }
            },
            ticks: {
              stepSize: 25,
              display: true,
              color: '#fff',
              backdropColor: 'rgba(33, 43, 79, 0.8)',
              backdropPadding: 2,
              font: {
                size: 12
              }
            },
            min: 0,
            max: 100
          }
        }
      }
    }
  }
}
</script>

<style scoped>
/* You can add specific styles here if needed */
</style>