<template>
  <div
    ref="container"
    class="meter-chart"
  >
    <div class="meter-chart-legend">
      <span
        v-for="(meter, index) in meters"
        :key="meter.id"
        class="meter-chart-legend-item"
      >
        <span
          class="meter-chart-legend-swatch"
          :style="{ backgroundColor: colors[index], borderColor: colors[index] }"
        />
        {{ meter.label }}
      </span>
      <span class="meter-chart-legend-item">
        <span class="meter-chart-price-swatch" />
        {{ priceLabel }}
      </span>
    </div>
    <canvas
      ref="canvas"
      class="meter-chart-canvas"
      :aria-label="`${consumptionAxisLabel}; ${priceAxisLabel}`"
      role="img"
      @pointermove="showTooltip"
      @pointerleave="tooltip = null"
    />
    <div
      v-if="tooltip"
      class="meter-chart-tooltip"
      :style="{ left: `${tooltip.left}px`, top: `${tooltip.top}px` }"
    >
      <strong>{{ tooltip.timestamp }}</strong>
      <span
        v-for="(meter, index) in meters"
        :key="meter.id"
      >
        <i :style="{ backgroundColor: tooltip.row.meters[meter.id]?.isEstimated ? estimatedColor : colors[index] }" />
        {{ meter.label }}: {{ formatMeterValue(tooltip.row, meter.id) }} kWh
      </span>
      <span>
        <i :style="{ backgroundColor: colors[6] }" />
        {{ priceLabel }}: {{ formatNumber(tooltip.row.spotPrice) }} c/kWh
      </span>
    </div>
  </div>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'

const props = defineProps({
  rows: {
    type: Array,
    default: () => [],
  },
  meters: {
    type: Array,
    required: true,
  },
  mode: {
    type: String,
    default: 'delta',
  },
  priceLabel: {
    type: String,
    required: true,
  },
  consumptionAxisLabel: {
    type: String,
    required: true,
  },
  priceAxisLabel: {
    type: String,
    required: true,
  },
})

const colors = [
  '#2563eb',
  '#16a34a',
  '#ca8a04',
  '#9333ea',
  '#0891b2',
  '#ea580c',
  '#dc2626',
]
const estimatedColor = '#9ca3af'
const intervalMs = 15 * 60 * 1000
const container = ref(null)
const canvas = ref(null)
const tooltip = ref(null)
let resizeObserver
let plot = null
let printMedia

const formatNumber = (value) => Number(value || 0).toLocaleString('fi-FI', {
  minimumFractionDigits: 2,
  maximumFractionDigits: 2,
})

const formatDate = (timestamp, options) => new Intl.DateTimeFormat(
  'fi-FI',
  {
    ...options,
    timeZone: 'Europe/Helsinki',
  }
).format(new Date(timestamp))

const rawMeterValue = (row, meterId) => {
  const value = props.mode === 'cumulative'
    ? row.meters[meterId]?.total
    : row.meters[meterId]?.delta
  if (value === '' || value === null || value === undefined) {
    return props.mode === 'delta' ? 0 : null
  }
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

const formatMeterValue = (row, meterId) => {
  const value = rawMeterValue(row, meterId)
  return value === null ? '–' : formatNumber(value)
}

const niceMaximum = (maximum) => {
  if (!Number.isFinite(maximum) || maximum <= 0) return 1
  const magnitude = 10 ** Math.floor(Math.log10(maximum))
  const fraction = maximum / magnitude
  const step = fraction <= 1 ? 1 : fraction <= 2 ? 2 : fraction <= 5 ? 5 : 10
  return step * magnitude
}

const draw = () => {
  const element = canvas.value
  const bounds = container.value?.getBoundingClientRect()
  if (!element || !bounds?.width) return

  const width = bounds.width
  const height = element.getBoundingClientRect().height || 390
  const ratio = window.devicePixelRatio || 1
  element.width = Math.round(width * ratio)
  element.height = Math.round(height * ratio)

  const context = element.getContext('2d')
  if (!context) return
  context.setTransform(ratio, 0, 0, ratio, 0, 0)
  context.clearRect(0, 0, width, height)
  context.font = '12px system-ui, sans-serif'
  context.fillStyle = '#374151'
  context.strokeStyle = '#e5e7eb'
  context.lineWidth = 1

  const margin = {
    top: 24,
    right: 74,
    bottom: 52,
    left: 76,
  }
  const chart = {
    left: margin.left,
    right: width - margin.right,
    top: margin.top,
    bottom: height - margin.bottom,
  }
  chart.width = chart.right - chart.left
  chart.height = chart.bottom - chart.top

  if (!props.rows.length || chart.width <= 0 || chart.height <= 0) {
    plot = null
    return
  }

  const rows = props.rows
  const cumulativeBaselines = new Map(props.meters.map(meter => {
    const firstRow = rows.find((row) => {
      const value = row.meters[meter.id]?.total
      return value !== '' && value !== null && value !== undefined && Number.isFinite(Number(value))
    })
    return [
      meter.id,
      firstRow ? Number(firstRow.meters[meter.id].total) : null,
    ]
  }))
  const meterValue = (row, meterId) => {
    const value = rawMeterValue(row, meterId)
    if (props.mode !== 'cumulative' || value === null) return value
    return value - (cumulativeBaselines.get(meterId) ?? value)
  }
  const firstTime = Date.parse(rows[0].timestamp)
  const lastTime = Date.parse(rows[rows.length - 1].timestamp) + intervalMs
  const timeRange = Math.max(intervalMs, lastTime - firstTime)
  const x = timestamp => chart.left + (timestamp - firstTime) / timeRange * chart.width
  const meterMaximum = rows.reduce((maximum, row) => props.meters.reduce((rowMaximum, meter) => (
    Math.max(rowMaximum, meterValue(row, meter.id) || 0)
  ), maximum), 0)
  const consumptionMax = niceMaximum(meterMaximum)
  const priceValues = rows.map(row => Number(row.spotPrice) || 0)
  const priceMin = Math.min(0, ...priceValues)
  const priceMax = niceMaximum(Math.max(0, ...priceValues))
  const yConsumption = value => chart.bottom - value / consumptionMax * chart.height
  const yPrice = value => chart.bottom - (value - priceMin) / (priceMax - priceMin || 1) * chart.height
  plot = {
    ...chart,
    firstTime,
    lastTime,
    timeRange,
    rows,
  }

  for (let tick = 0; tick <= 4; tick += 1) {
    const position = chart.bottom - chart.height * tick / 4
    const consumptionValue = consumptionMax * tick / 4
    const priceValue = priceMin + (priceMax - priceMin) * tick / 4
    context.beginPath()
    context.moveTo(chart.left, position)
    context.lineTo(chart.right, position)
    context.stroke()
    context.textAlign = 'right'
    context.textBaseline = 'middle'
    context.fillStyle = '#4b5563'
    context.fillText(formatNumber(consumptionValue), chart.left - 10, position)
    context.textAlign = 'left'
    context.fillText(formatNumber(priceValue), chart.right + 10, position)
  }

  context.save()
  context.translate(18, chart.top + chart.height / 2)
  context.rotate(-Math.PI / 2)
  context.textAlign = 'center'
  context.textBaseline = 'middle'
  context.fillStyle = '#374151'
  context.fillText(props.consumptionAxisLabel, 0, 0)
  context.restore()

  context.save()
  context.translate(width - 13, chart.top + chart.height / 2)
  context.rotate(Math.PI / 2)
  context.textAlign = 'center'
  context.textBaseline = 'middle'
  context.fillStyle = '#374151'
  context.fillText(props.priceAxisLabel, 0, 0)
  context.restore()

  const tickCount = Math.min(8, Math.max(2, Math.floor(chart.width / 110)))
  context.textAlign = 'center'
  context.textBaseline = 'top'
  context.fillStyle = '#4b5563'
  for (let tick = 0; tick <= tickCount; tick += 1) {
    const timestamp = firstTime + timeRange * tick / tickCount
    const position = x(timestamp)
    context.beginPath()
    context.moveTo(position, chart.bottom)
    context.lineTo(position, chart.bottom + 5)
    context.stroke()
    context.fillText(
      formatDate(timestamp, {
        day: 'numeric',
        month: 'short',
      }),
      position,
      chart.bottom + 10
    )
  }

  if (props.mode === 'delta') {
    const barWidth = Math.max(1, Math.min(8, chart.width / rows.length * 0.8))
    rows.forEach((row) => {
      const position = x(Date.parse(row.timestamp))
      props.meters.forEach((meter, index) => {
        const value = meterValue(row, meter.id)
        if (value === null || value <= 0) return
        context.fillStyle = row.meters[meter.id]?.isEstimated ? estimatedColor : colors[index]
        const valueY = yConsumption(value)
        context.fillRect(position - barWidth / 2, valueY, barWidth, chart.bottom - valueY)
      })
    })
  } else {
    props.meters.forEach((meter, meterIndex) => {
      let activeColor = null
      let hasPath = false
      rows.forEach((row, rowIndex) => {
        const value = meterValue(row, meter.id)
        if (value === null) {
          if (hasPath) context.stroke()
          activeColor = null
          hasPath = false
          return
        }

        const currentX = x(Date.parse(row.timestamp))
        const currentY = yConsumption(value)
        const nextRow = rows[rowIndex + 1]
        const nextValue = nextRow ? meterValue(nextRow, meter.id) : value
        if (nextValue === null) return

        const color = row.meters[meter.id]?.isEstimated ? estimatedColor : colors[meterIndex]
        if (color !== activeColor) {
          if (hasPath) context.stroke()
          context.beginPath()
          context.moveTo(currentX, currentY)
          context.strokeStyle = color
          context.lineWidth = 1.5
          activeColor = color
          hasPath = true
        }
        const nextX = nextRow ? x(Date.parse(nextRow.timestamp)) : x(Date.parse(row.timestamp) + intervalMs)
        context.lineTo(nextX, currentY)
        context.lineTo(nextX, yConsumption(nextValue))
      })
      if (hasPath) context.stroke()
    })
  }

  context.beginPath()
  context.lineWidth = 2
  context.strokeStyle = colors[6]
  rows.forEach((row, index) => {
    const timestamp = Date.parse(row.timestamp)
    const currentX = x(timestamp)
    const currentY = yPrice(Number(row.spotPrice) || 0)
    if (index === 0) context.moveTo(currentX, currentY)
    else context.lineTo(currentX, currentY)
    context.lineTo(x(timestamp + intervalMs), currentY)
    const next = rows[index + 1]
    if (next) context.lineTo(x(timestamp + intervalMs), yPrice(Number(next.spotPrice) || 0))
  })
  context.stroke()
}

const showTooltip = (event) => {
  if (!plot) return
  const bounds = canvas.value.getBoundingClientRect()
  const containerBounds = container.value.getBoundingClientRect()
  const position = event.clientX - bounds.left
  const ratio = Math.min(1, Math.max(0, (position - plot.left) / (plot.right - plot.left)))
  const targetTime = plot.firstTime + ratio * plot.timeRange
  let low = 0
  let high = plot.rows.length - 1
  while (low < high) {
    const middle = Math.floor((low + high) / 2)
    if (Date.parse(plot.rows[middle].timestamp) < targetTime) low = middle + 1
    else high = middle
  }
  const before = Math.max(0, low - 1)
  const index = Math.abs(Date.parse(plot.rows[before].timestamp) - targetTime) <
    Math.abs(Date.parse(plot.rows[low].timestamp) - targetTime) ? before : low
  const row = plot.rows[index]
  const tooltipWidth = 280
  const left = Math.max(8, Math.min(bounds.width - tooltipWidth - 8, position + 12))
  const top = Math.max(8, event.clientY - containerBounds.top - 24)
  tooltip.value = {
    left,
    top,
    row,
    timestamp: formatDate(Date.parse(row.timestamp), {
      day: 'numeric',
      month: 'short',
      hour: '2-digit',
      minute: '2-digit',
    }),
  }
}

onMounted(() => {
  draw()
  window.addEventListener('resize', draw)
  window.addEventListener('beforeprint', draw)
  window.addEventListener('afterprint', draw)
  printMedia = window.matchMedia('print')
  printMedia.addEventListener('change', draw)
  resizeObserver = new ResizeObserver(draw)
  resizeObserver.observe(container.value)
})

watch(
  () => [
    props.rows,
    props.meters,
    props.mode,
    props.priceLabel,
    props.consumptionAxisLabel,
    props.priceAxisLabel,
  ],
  draw
)

onBeforeUnmount(() => {
  resizeObserver?.disconnect()
  window.removeEventListener('resize', draw)
  window.removeEventListener('beforeprint', draw)
  window.removeEventListener('afterprint', draw)
  printMedia?.removeEventListener('change', draw)
})
</script>

<style scoped>
.meter-chart { position: relative; display: flex; width: 100%; height: 100%; min-width: 0; min-height: 0; flex-direction: column; }
.meter-chart-legend { display: flex; flex-wrap: wrap; justify-content: center; gap: .4rem 1rem; padding: .5rem 1rem 0; color: #374151; font-size: .75rem; }
.meter-chart-legend-item { display: inline-flex; align-items: center; gap: .3rem; }
.meter-chart-legend-swatch, .meter-chart-price-swatch { box-sizing: border-box; display: inline-block; flex: 0 0 .75rem; width: .75rem; height: .75rem; border: 1px solid transparent; border-radius: 50%; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
.meter-chart-price-swatch { border-color: #dc2626; background: #dc2626; }
.meter-chart-canvas { display: block; width: 100%; height: 0; min-height: 0; flex: 1 1 0; }
.meter-chart-tooltip { position: absolute; z-index: 1; display: grid; gap: .3rem; width: max-content; max-width: min(280px, calc(100% - 1rem)); padding: .6rem .75rem; border: 1px solid #d1d5db; border-radius: .4rem; background: rgb(255 255 255 / 96%); box-shadow: 0 2px 8px rgb(0 0 0 / 12%); color: #374151; font-size: .75rem; pointer-events: none; }
.meter-chart-tooltip strong { padding-bottom: .2rem; }
.meter-chart-tooltip span { display: flex; align-items: baseline; gap: .4rem; }
.meter-chart-tooltip i { flex: 0 0 .55rem; width: .55rem; height: .55rem; border-radius: 50%; }
</style>
