<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import * as echarts from 'echarts'
import { parseResult } from '@/utils/parseResult'

type ChartSeries = {
  name: string
  data: number[]
}

type ChartArtifact = {
  type: 'chart'
  chart_type: 'line' | 'bar' | 'pie'
  title: string
  categories: string[]
  series: ChartSeries[]
  x_axis_name: string | null
  y_axis_name: string | null
  unit: string | null
}

const COLORS = ['#1768e8', '#35bd80', '#f0a202', '#e85d4c', '#7b61ff', '#42a5ff']

const props = defineProps<{
  status: 'inProgress' | 'executing' | 'complete'
  result?: string
}>()

const chartEl = ref<HTMLDivElement | null>(null)
const chart = computed(() => parseResult<ChartArtifact>(props.result))
let instance: echarts.ECharts | null = null
let observer: ResizeObserver | null = null

function optionFor(data: ChartArtifact): echarts.EChartsOption {
  if (data.chart_type === 'pie') {
    const values = data.series[0]?.data ?? []
    return {
      color: COLORS,
      tooltip: { trigger: 'item' },
      legend: { bottom: 0 },
      series: [
        {
          type: 'pie',
          radius: ['36%', '62%'],
          data: data.categories.map((name, index) => ({
            name,
            value: values[index] ?? 0,
          })),
        },
      ],
    }
  }

  return {
    color: COLORS,
    tooltip: { trigger: 'axis' },
    legend: { top: 0 },
    grid: { left: 12, right: 16, top: 36, bottom: 28, containLabel: true },
    xAxis: {
      type: 'category',
      data: data.categories,
      name: data.x_axis_name ?? undefined,
      axisLabel: { hideOverlap: true },
    },
    yAxis: {
      type: 'value',
      name: data.unit ? `${data.y_axis_name ?? ''}（${data.unit}）` : (data.y_axis_name ?? undefined),
    },
    series: data.series.map((item) => ({
      name: item.name,
      type: data.chart_type,
      data: item.data,
      smooth: data.chart_type === 'line',
    })),
  }
}

function renderChart() {
  if (!chartEl.value || !chart.value) {
    return
  }
  instance ??= echarts.init(chartEl.value)
  instance.setOption(optionFor(chart.value), true)
}

async function bindChart() {
  await nextTick()
  if (!chartEl.value) {
    return
  }
  renderChart()
  observer?.disconnect()
  observer = new ResizeObserver(() => instance?.resize())
  observer.observe(chartEl.value)
}

onMounted(() => {
  void bindChart()
})

watch([chart, () => props.status], () => {
  void bindChart()
})

onBeforeUnmount(() => {
  observer?.disconnect()
  instance?.dispose()
})
</script>

<template>
  <section class="card">
    <p v-if="status !== 'complete'" class="pending">正在生成图表…</p>
    <template v-else-if="chart">
      <h3>{{ chart.title }}</h3>
      <div ref="chartEl" class="chart" role="img" :aria-label="chart.title"></div>
    </template>
    <p v-else class="pending">图表数据无法显示</p>
  </section>
</template>

<style scoped>
.card {
  margin: 8px 0 4px;
  border: 1px solid #e4e9f1;
  border-radius: 12px;
  background: #f8fafc;
  overflow: hidden;
}

h3 {
  margin: 0;
  padding: 12px 14px 0;
  font-size: 14px;
  font-weight: 650;
  color: #172033;
}

.chart {
  width: 100%;
  height: 280px;
}

.pending {
  margin: 0;
  padding: 14px;
  color: #536176;
  font-size: 13px;
}
</style>
