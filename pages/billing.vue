<template>
  <UCard
    v-if="isLoggedIn || isPublicPage"
    class="billing-card"
  >
    <div class="billing-header">
      <div>
        <h1>{{ $t('_billing.title') }}</h1>
        <p>{{ months.length }} {{ $t('_billing.month').toLowerCase() }}</p>
      </div>
      <div class="header-actions no-print">
        <UButton
          v-if="!isPublicPage"
          icon="i-heroicons-arrow-up-tray"
          :label="$t('_billing.publicCsvPage')"
          variant="soft"
          to="/billing?public=1"
        />
        <UButton
          v-if="!isPublicPage"
          icon="i-heroicons-plus"
          :label="$t('_billing.addMonth')"
          variant="soft"
          class="no-print"
          :disabled="!canAddMonth"
          @click="addMonth"
        />
      </div>
    </div>

    <section
      v-if="isPublicPage"
      class="csv-upload no-print"
    >
      <h2>{{ $t('_billing.csvUploadTitle') }}</h2>
      <p>{{ $t('_billing.csvUploadHelp') }}</p>
      <input
        id="billing-csv"
        type="file"
        accept=".csv,text/csv"
        :disabled="isImporting || isCalculating"
        @change="handleCsvUpload"
      >
      <p
        v-if="csvStatus"
        role="status"
      >
        {{ csvStatus }}
      </p>
      <p
        v-if="csvError"
        class="csv-error"
        role="alert"
      >
        {{ csvError }}
      </p>
      <div
        v-if="csvData"
        class="csv-summary"
      >
        <strong>{{ csvData.filename }}</strong>
        <span>{{ $t('_billing.csvPriceRows', { count: csvData.prices.length }) }}</span>
        <span>{{ $t('_billing.csvMeterRows', { count: csvData.meterRows }) }}</span>
        <span>{{ $t('_billing.csvRange', {
          start: formatDate(new Date(csvData.start)),
          end: formatDate(new Date(csvData.end)),
        }) }}</span>
        <span>{{ $t('_billing.csvMeterRange', {
          start: formatDate(new Date(csvData.meterStart)),
          end: formatDate(new Date(csvData.meterEnd)),
        }) }}</span>
      </div>
    </section>

    <div v-if="isPublicPage" class="month-actions no-print">
      <UButton
        icon="i-heroicons-plus"
        :label="$t('_billing.addMonth')"
        variant="soft"
        :disabled="!canAddMonth"
        @click="addMonth"
      />
    </div>

    <div v-if="!months.length" class="empty-state">
      {{ $t('_billing.noMonths') }}
    </div>

    <div class="month-controls">
      <div v-for="(month, monthIndex) in months" :key="month.id" class="month-heading">
        <div class="month-picker">
          <input :id="`month-${month.id}`" v-model="month.month" type="month" @change="updateMonthDates(month)">
        </div>
        <div class="date-range">
          <span>{{ $t('_billing.start') }} {{ formatDate(month.start) }}</span>
          <span>{{ $t('_billing.end') }} {{ formatEndDate(month.end) }}</span>
        </div>
        <label
          v-if="isPublicPage"
          class="price-margin"
          :for="`price-margin-${month.id}`"
        >
          {{ $t('_billing.spotPriceMargin') }}
          <span>
            <input
              :id="`price-margin-${month.id}`"
              v-model.number="month.spotPriceMargin"
              type="number"
              min="0"
              step="0.01"
            >
          </span>
        </label>
        <div class="month-export-slot">
          <UButton
            v-if="month.exportRows.length"
            icon="i-heroicons-arrow-down-tray"
            variant="soft"
            :label="$t('_billing.exportCsv')"
            class="no-print"
            @click="exportCsv(month)"
          />
        </div>
        <UButton
          v-if="months.length > 1"
          icon="i-heroicons-trash"
          color="red"
          variant="ghost"
          :aria-label="$t('_billing.removeMonth')"
          class="no-print"
          @click="removeMonth(monthIndex)"
        />
      </div>
    </div>

    <section
      v-if="isPublicPage && monthsNeedingOpeningReadings.length"
      class="starting-readings no-print"
    >
      <h2>{{ $t('_billing.openingReadingsTitle') }}</h2>
      <p>{{ $t('_billing.openingReadingsHelp') }}</p>
      <div
        v-for="month in monthsNeedingOpeningReadings"
        :key="`opening-${month.id}`"
        class="opening-month"
      >
        <h3>{{ month.month }}</h3>
        <div class="opening-meter-grid">
          <div
            v-for="meter in meterOptions"
            :key="meter.id"
            class="opening-meter-field"
          >
            <label :for="`opening-${month.id}-${meter.id}`">
              {{ $t('_billing.counterLabel', { number: meter.counter, meter: meterLabel(meter.id) }) }}
            </label>
            <input
              :id="`opening-${month.id}-${meter.id}`"
              v-model="month.openingCounters[meter.id].value"
              type="number"
              min="0"
              step="any"
              :aria-label="$t('_billing.openingReadingLabel', {
                number: meter.counter,
                meter: meterLabel(meter.id),
              })"
            >
            <label class="reading-type">
              <input
                v-model="month.openingCounters[meter.id].isTrueReading"
                type="checkbox"
              >
              {{ $t('_billing.trueMeterReading') }}
            </label>
          </div>
        </div>
      </div>
    </section>

    <section
      v-if="isPublicPage && (monthsWithOpeningReadings.length || meterOptions.length)"
      class="print-only print-recalculation-data"
    >
      <div v-if="monthsWithOpeningReadings.length">
        <h2>{{ $t('_billing.openingReadingsTitle') }}</h2>
        <div
          v-for="month in monthsWithOpeningReadings"
          :key="`print-opening-${month.id}`"
          class="print-opening-month"
        >
          <h3>{{ month.month }}</h3>
          <div class="print-summary-grid">
            <template
              v-for="meter in meterOptions"
              :key="meter.id"
            >
              <div
                v-if="hasOpeningReading(month, meter.id)"
                class="print-summary-value"
              >
                <span>{{ $t('_billing.counterLabel', { number: meter.counter, meter: meterLabel(meter.id) }) }}</span>
                <strong>
                  {{ month.openingCounters[meter.id].value }}{{ month.openingCounters[meter.id].isTrueReading ? ' kWh' : '' }}
                </strong>
                <small>
                  {{ $t(month.openingCounters[meter.id].isTrueReading ? '_billing.trueMeterReading' : '_billing.rawCounterReading') }}
                </small>
              </div>
            </template>
          </div>
        </div>
      </div>
      <div>
        <h2>{{ $t('_billing.calculatedOffset') }}</h2>
        <div class="print-summary-grid">
          <div
            v-for="meter in meterOptions"
            :key="`print-offset-${meter.id}`"
            class="print-summary-value"
          >
            <span>{{ $t('_billing.counterLabel', { number: meter.counter, meter: meterLabel(meter.id) }) }}</span>
            <strong>{{ meterOffsets[meter.id] }} {{ $t('_billing.pulses') }}</strong>
          </div>
        </div>
      </div>
    </section>

    <details
      v-if="isPublicPage && csvData"
      class="meter-config no-print"
    >
      <summary>{{ $t('_billing.meterConfigTitle') }}</summary>
      <p>{{ $t('_billing.meterConfigHelp') }}</p>
      <div class="calibration-grid">
        <label
          v-for="meter in meterOptions"
          :key="meter.id"
          class="calibration-row"
        >
          <span class="calibration-meter">
            {{ $t('_billing.counterLabel', { number: meter.counter, meter: meterLabel(meter.id) }) }}
            <small>{{ $t('_billing.calibrationRealReading', { value: formatNumber(meterReferenceReadings[meter.id]) }) }}</small>
          </span>
          <span class="calibration-measured">
            {{ $t('_billing.calibrationMeasuredReading') }}
            <small v-if="calibrationMeasurements[meter.id]">
              {{ formatNumber(calibrationMeasurements[meter.id].total_kwh) }} kWh · {{ formatDateTime(calibrationMeasurements[meter.id].timestamp) }}
            </small>
            <small v-else>{{ $t('_billing.calibrationNoMeasuredReading') }}</small>
          </span>
          <span class="calibration-offset">
            {{ $t('_billing.calculatedOffset') }}
            <input
              v-model.number="meterOffsets[meter.id]"
              type="number"
              step="1"
              :aria-label="$t('_billing.meterOffsetLabel', {
                number: meter.counter,
                meter: meterLabel(meter.id),
              })"
            >
            {{ $t('_billing.pulses') }}
          </span>
        </label>
      </div>
    </details>

    <section class="charge-section">
      <h2>{{ $t('_billing.sales') }}</h2>
      <div class="charge-table sales-charge-table">
        <div class="charge-table-row charge-table-header">
          <span>{{ $t('_billing.month') }}</span>
          <span>{{ $t('_billing.measuredConsumption') }}</span>
          <span>{{ $t('_billing.billedConsumption') }}</span>
          <span>{{ $t('_billing.unitPrice') }}</span>
          <span>{{ $t('_billing.monthlyFee') }}</span>
          <span>{{ $t('_billing.sum') }}</span>
        </div>
        <div v-for="month in months" :key="`sales-${month.id}`" class="charge-table-row">
          <strong>{{ month.month }}</strong>
          <input :value="formatNumber(measuredConsumption(month))" type="text" readonly>
          <input
            v-model.number="month.sales.consumption"
            class="user-input"
            type="number"
            min="0"
            step="0.001"
            :aria-label="$t('_billing.billedConsumption')"
          >
          <input :value="formatNumber(unitPrice(month.sales, month), 5)" type="text" readonly>
          <input v-model.number="month.sales.monthlyFee" type="number" min="0" step="0.01">
          <input v-model.number="month.sales.cost" class="user-input" type="number" step="0.01">
        </div>
        <div class="section-total">{{ $t('_billing.salesTotal') }} <strong>{{ formatMoney(totalFor('sales')) }} €</strong></div>
      </div>
    </section>

    <section class="charge-section">
      <h2>{{ $t('_billing.transfer') }}</h2>
      <div class="charge-table">
        <div class="charge-table-row charge-table-header">
          <span>{{ $t('_billing.month') }}</span>
          <span>{{ $t('_billing.consumption') }}</span>
          <span>{{ $t('_billing.unitPrice') }}</span>
          <span>{{ $t('_billing.monthlyFee') }}</span>
          <span>{{ $t('_billing.sum') }}</span>
        </div>
        <div v-for="month in months" :key="`transfer-${month.id}`" class="charge-table-row">
          <strong>{{ month.month }}</strong>
          <input :value="formatNumber(monthConsumption(month))" type="text" readonly>
          <input :value="formatNumber(unitPrice(month.transfer, month), 5)" type="text" readonly>
          <input v-model.number="month.transfer.monthlyFee" type="number" min="0" step="0.01">
          <input v-model.number="month.transfer.cost" class="user-input" type="number" min="0" step="0.01">
        </div>
        <div class="section-total">{{ $t('_billing.transferTotal') }} <strong>{{ formatMoney(totalFor('transfer')) }} €</strong></div>
      </div>
    </section>

    <section class="charge-section">
      <h2>{{ $t('_billing.tax') }}</h2>
      <div class="charge-table">
        <div class="charge-table-row charge-table-header">
          <span>{{ $t('_billing.month') }}</span>
          <span>{{ $t('_billing.consumption') }}</span>
          <span>{{ $t('_billing.unitPrice') }}</span>
          <span>{{ $t('_billing.monthlyFee') }}</span>
          <span>{{ $t('_billing.sum') }}</span>
        </div>
        <div v-for="month in months" :key="`tax-${month.id}`" class="charge-table-row">
          <strong>{{ month.month }}</strong>
          <input :value="formatNumber(monthConsumption(month))" type="text" readonly>
          <input :value="formatNumber(unitPrice(month.tax, month), 5)" type="text" readonly>
          <input class="invisible-input" type="text" readonly>
          <input v-model.number="month.tax.cost" class="user-input" type="number" min="0" step="0.01">
        </div>
        <div class="section-total">{{ $t('_billing.taxTotal') }} <strong>{{ formatMoney(totalFor('tax')) }} €</strong></div>
      </div>
    </section>

    <template v-for="month in months" :key="`meters-${month.id}`">
      <section v-if="month.meters.length" class="meter-breakdown">
        <div class="meter-breakdown-heading">
          <h2>{{ month.month }} · {{ $t('_billing.meterBreakdown') }}</h2>
          <UButton
            v-if="isPublicPage"
            icon="i-heroicons-chart-bar"
            :label="$t('_billing.showConsumptionChart')"
            variant="soft"
            class="no-print"
            @click="openMeterChart(month)"
          />
        </div>
        <div class="resident-cards">
          <article v-for="resident in month.residents" :key="resident.number" class="resident-card">
            <div class="resident-card-header">
              <strong>{{ $t('_billing.apartment', { letter: apartmentLetter(resident.number) }) }}</strong>
            </div>
            <div class="meter-grid">
              <div v-for="meter in resident.meters" :key="meter.id" class="meter-item">
                <span>{{ meterLabel(meter.id) }}</span>
                <strong>{{ formatNumber(meter.consumption) }} kWh</strong>
                <small>{{ formatNumber(meter.averagePrice, 3) }} c/kWh</small>
              </div>
            </div>
            <div class="resident-stats">
              <div><span>{{ $t('_billing.residentConsumption') }}</span><strong>{{ formatNumber(resident.meterConsumption) }} kWh</strong></div>
              <div><span>{{ $t('_billing.commonConsumption') }}</span><strong>{{ formatNumber(resident.commonConsumption) }} kWh</strong></div>
              <div><span>{{ $t('_billing.totalResidentConsumption') }}</span><strong>{{ formatNumber(resident.totalConsumption) }} kWh</strong></div>
              <div><span>{{ $t('_billing.spotEnergyCostShare') }}</span><strong>{{ formatMoney(resident.spotEnergyCostShare) }} €</strong></div>
              <div><span>{{ $t('_billing.averagePrice') }}</span><strong>{{ formatNumber(resident.averagePrice, 3) }} c/kWh</strong></div>
              <div>
                <span>{{ $t('_billing.commonAveragePrice') }}</span>
                <strong v-if="resident.commonAveragePrice !== null">{{ formatNumber(resident.commonAveragePrice, 3) }} c/kWh</strong>
                <strong v-else>–</strong>
              </div>
              <div class="resident-month-bill">
                <span>{{ $t('_billing.monthBillShare') }}</span>
                <div>
                  <span>{{ $t('_billing.salesIncludingMargin') }}</span>
                  <strong>{{ formatMoney(resident.spotEnergyCostShare) }} €</strong>
                </div>
                <div>
                  <span>{{ $t('_billing.monthlyFees') }}</span>
                  <strong>{{ formatMoney(resident.monthlyFeesShare) }} €</strong>
                </div>
                <div>
                  <span>{{ $t('_billing.transferCharge') }}</span>
                  <strong>{{ formatMoney(resident.transferChargeShare) }} €</strong>
                </div>
                <div>
                  <span>{{ $t('_billing.taxCharge') }}</span>
                  <strong>{{ formatMoney(resident.taxShare) }} €</strong>
                </div>
                <div class="resident-month-bill-total">
                  <span>{{ $t('_billing.total') }}</span>
                  <strong>{{ formatMoney(resident.billShare) }} €</strong>
                </div>
              </div>
            </div>
          </article>
        </div>
        <div class="common-summary">
          <span>{{ $t('_billing.realEstateConsumption') }}</span>
          <strong>{{ formatNumber(month.commonConsumption) }} kWh</strong>
          <small>{{ $t('_billing.realEstateConsumptionBreakdown', {
            measured: formatNumber(month.meters.reduce((total, meter) => total + meter.consumption, 0)),
            common: formatNumber(month.commonConsumption),
          }) }}</small>
          <small>{{ $t('_billing.splitEqually') }}</small>
          <small>{{ $t('_billing.spotCostAllocationHelp') }}</small>
          <small v-if="month.usedBilledAveragePriceEstimate">
            {{ $t('_billing.missingSpotPricesEstimated', {
              price: formatNumber(month.estimatedPriceCents, 3),
            }) }}
          </small>
        </div>
        <div
          v-if="isPublicPage && month.exportRows.length"
          class="print-only print-month-chart"
        >
          <h3>{{ $t('_billing.consumptionChart') }}</h3>
          <p class="chart-estimate-key">
            <span class="chart-estimate-swatch" />
            {{ $t('_billing.chartEstimatedDelta') }}
          </p>
          <MeterConsumptionChart
            :rows="month.exportRows"
            :meters="chartMeters"
            mode="delta"
            :price-label="$t('_billing.chartSpotPrice')"
            :consumption-axis-label="$t('_billing.chartConsumptionAxis')"
            :price-axis-label="$t('_billing.chartPriceAxis')"
          />
        </div>
      </section>
    </template>

    <UModal
      v-model="isChartOpen"
      fullscreen
      :ui="{
        container: 'flex min-h-full items-center justify-center text-center',
        fullscreen: 'w-screen h-[100dvh] max-w-none rounded-none',
      }"
    >
      <UCard
        class="chart-modal-card"
        :ui="{
          base: 'flex h-full flex-col',
          body: { base: 'flex min-h-0 flex-1 flex-col' },
        }"
      >
        <template #header>
          <div class="chart-modal-header">
            <strong>{{ chartMonth?.month }} · {{ $t('_billing.consumptionChart') }}</strong>
            <UButton
              icon="i-heroicons-x-mark"
              color="gray"
              variant="ghost"
              :aria-label="$t('_billing.closeChart')"
              @click="isChartOpen = false"
            />
          </div>
        </template>
        <div v-if="chartMonth" class="consumption-chart-scroll">
          <div class="chart-toolbar">
            <p class="chart-estimate-key">
              <span class="chart-estimate-swatch" />
              {{ $t(chartMode === 'delta' ? '_billing.chartEstimatedDelta' : '_billing.chartEstimatedCumulative') }}
            </p>
            <div
              class="chart-mode-toggle"
              role="group"
              :aria-label="$t('_billing.chartModeLabel')"
            >
              <UButton
                :label="$t('_billing.chartDeltaMode')"
                :variant="chartMode === 'delta' ? 'solid' : 'soft'"
                @click="chartMode = 'delta'"
              />
              <UButton
                :label="$t('_billing.chartCumulativeMode')"
                :variant="chartMode === 'cumulative' ? 'solid' : 'soft'"
                @click="chartMode = 'cumulative'"
              />
            </div>
          </div>
          <div class="chart-month-navigation">
            <div class="chart-month-navigation-side">
              <UButton
                v-if="previousChartMonth"
                icon="i-heroicons-chevron-left"
                color="gray"
                variant="ghost"
                :aria-label="$t('_billing.previousChartMonth')"
                @click="openMeterChart(previousChartMonth)"
              />
            </div>
            <MeterConsumptionChart
              :rows="chartMonth.exportRows"
              :meters="chartMeters"
              :mode="chartMode"
              :price-label="$t('_billing.chartSpotPrice')"
              :consumption-axis-label="$t(chartMode === 'delta' ? '_billing.chartConsumptionAxis' : '_billing.chartCumulativeAxis')"
              :price-axis-label="$t('_billing.chartPriceAxis')"
            />
            <div class="chart-month-navigation-side">
              <UButton
                v-if="nextChartMonth"
                icon="i-heroicons-chevron-right"
                color="gray"
                variant="ghost"
                :aria-label="$t('_billing.nextChartMonth')"
                @click="openMeterChart(nextChartMonth)"
              />
            </div>
          </div>
        </div>
      </UCard>
    </UModal>

    <div v-if="residentBillTotals.length" class="resident-bill-summary-section">
      <h2>{{ $t('_billing.allMonthsBillShare') }}</h2>
      <div class="resident-bill-summary">
        <div v-for="resident in residentBillTotals" :key="resident.number">
          <span>{{ $t('_billing.apartment', { letter: apartmentLetter(resident.number) }) }}</span>
          <div class="resident-bill-components">
            <div>
              <span>{{ $t('_billing.salesIncludingMargin') }}</span>
              <strong>{{ formatMoney(resident.salesShare) }} €</strong>
            </div>
            <div>
              <span>{{ $t('_billing.monthlyFees') }}</span>
              <strong>{{ formatMoney(resident.monthlyFeesShare) }} €</strong>
            </div>
            <div>
              <span>{{ $t('_billing.transferCharge') }}</span>
              <strong>{{ formatMoney(resident.transferShare) }} €</strong>
            </div>
            <div>
              <span>{{ $t('_billing.taxCharge') }}</span>
              <strong>{{ formatMoney(resident.taxShare) }} €</strong>
            </div>
          </div>
          <strong class="resident-bill-total">{{ formatMoney(resident.billShare) }} €</strong>
        </div>
      </div>
    </div>

    <div class="billing-footer">
      <div class="totals">
        <span class="grand-total">{{ $t('_billing.grandTotal') }} <strong>{{ formatMoney(grandTotal) }} €</strong></span>
      </div>
      <div class="calculate-action no-print">
        <UButton
          icon="i-heroicons-calculator"
          :label="isCalculating ? $t('_billing.calculating') : $t('_billing.calculate')"
          :loading="isCalculating"
          :disabled="isCalculating || (isPublicPage && (!csvData || isImporting))"
          @click="calculate"
        />
      </div>
      <div class="export-actions no-print">
        <UButton
          icon="i-heroicons-document-arrow-down"
          :label="$t('_billing.exportPdf')"
          variant="soft"
          @click="exportPdf"
        />
        <UButton
          icon="i-heroicons-link"
          :label="linkCopied ? $t('_billing.linkCopied') : $t('_billing.copyLink')"
          variant="soft"
          @click="copyLink"
        />
      </div>
    </div>
  </UCard>
</template>

<script>
import { mapState } from 'pinia'
import { fetchMeasurements } from '~/stores/measurements'

const quarterHour = 15 * 60 * 1000
const pulsesPerKwh = 1000
const calibrationLookback = 5 * 60 * 1000
const meterIds = ['resident-1a', 'resident-1b', 'resident-2a', 'resident-2b', 'resident-3a', 'resident-3b']
const counterByMeter = {
  'resident-1a': 1,
  'resident-1b': 4,
  'resident-2a': 2,
  'resident-2b': 5,
  'resident-3a': 3,
  'resident-3b': 6,
}
const meterByCounter = Object.entries(counterByMeter).reduce((meters, [id, counter]) => {
  meters[counter] = id
  return meters
}, {})
const requiredCsvColumns = [
  '_time',
  '_value',
  '_field',
  '_measurement',
]
const defaultMeterReferenceReadings = {
  'resident-1a': 2175.11,
  'resident-1b': 8415.50,
  'resident-2a': 429.85,
  'resident-2b': 10921.21,
  'resident-3a': 2160.60,
  'resident-3b': 3613.36,
}
const meterCalibrationHistory = [
  {
    // 18:00 in Helsinki on this date is 15:00 UTC.
    timestamp: Date.parse('2026-10-07T15:00:00.000Z'),
    referenceReadings: defaultMeterReferenceReadings,
  },
  {
    // 13:20 in Helsinki on this date is 11:20 UTC.
    timestamp: Date.parse('2026-12-02T11:20:00.000Z'),
    referenceReadings: {
      'resident-1a': 2290.86,
      'resident-1b': 8901.31,
      'resident-2a': 431.26,
      'resident-2b': 11715.00,
      'resident-3a': 2256.09,
      'resident-3b': 3884.05,
    },
  },
]
const activeMeterCalibration = meterCalibrationHistory[meterCalibrationHistory.length - 1]
const fallbackMeterOffsets = {
  'resident-1a': 2175116,
  'resident-1b': 8475516,
  'resident-2a': 429849,
  'resident-2b': 10921210,
  'resident-3a': 2160604,
  'resident-3b': 3613352,
}
const createOpeningCounters = () => meterIds.reduce((counters, id) => {
  counters[id] = { value: '', isTrueReading: true }
  return counters
}, {})
const localMonthValue = (date) => `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}`

const monthBounds = (month) => {
  const [year, monthNumber] = month.split('-').map(Number)
  const start = new Date(year, monthNumber - 1, 1)
  const end = new Date(year, monthNumber, 1)
  return { start, end }
}

const createMonth = (month = localMonthValue(new Date())) => ({
  id: month,
  month,
  ...monthBounds(month),
  spotPriceMargin: 0.59,
  sales: { consumption: 0, unitPrice: 0, cost: 0, monthlyFee: 5.99 },
  transfer: { consumption: 0, unitPrice: 5.26, cost: 0, monthlyFee: 51.68 },
  tax: { consumption: 0, unitPrice: 2.82752, cost: 0 },
  meters: [],
  residents: [],
  commonConsumption: 0,
  exportRows: [],
  usedBilledAveragePriceEstimate: false,
  estimatedPriceCents: null,
  openingCounters: createOpeningCounters(),
})

const mockBillingMeasurements = (start, end) => {
  const values = Object.fromEntries(meterIds.map(id => [id, 0]))
  const data = []
  for (let timestamp = start.getTime(); timestamp <= end.getTime(); timestamp += quarterHour) {
    const date = new Date(timestamp)
    const hour = date.getHours() + date.getMinutes() / 60
    meterIds.forEach((id, index) => {
      const active = hour >= 6 + (index % 2) && hour < 23
      const base = active ? 0.04 + index * 0.008 : 0.008 + index * 0.001
      values[id] += base + Math.max(0, Math.sin((hour / 24) * Math.PI * 2)) * 0.015
      data.push({ id, timestamp: date.toISOString(), total_kwh: values[id].toFixed(3) })
    })
  }
  return data
}

const csvEscape = (value) => {
  const stringValue = String(value ?? '')
  return /[;"\n]/.test(stringValue) ? `"${stringValue.replaceAll('"', '""')}"` : stringValue
}

const finnishIsoString = (value) => {
  const date = new Date(value)
  const parts = Object.fromEntries(new Intl.DateTimeFormat('en-CA', {
    timeZone: 'Europe/Helsinki',
    hourCycle: 'h23',
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
  }).formatToParts(date).filter(part => part.type !== 'literal').map(part => [part.type, part.value]))
  const localTimestamp = Date.UTC(parts.year, parts.month - 1, parts.day, parts.hour, parts.minute, parts.second)
  const offsetMinutes = Math.round((localTimestamp - date.getTime()) / 60000)
  const sign = offsetMinutes >= 0 ? '+' : '-'
  const absoluteOffset = Math.abs(offsetMinutes)
  const offset = `${sign}${String(Math.floor(absoluteOffset / 60)).padStart(2, '0')}:${String(absoluteOffset % 60).padStart(2, '0')}`
  return `${parts.year}-${parts.month}-${parts.day}T${parts.hour}:${parts.minute}:${parts.second}${offset}`
}

const encodeBase64Url = (value) => {
  const bytes = new TextEncoder().encode(JSON.stringify(value))
  let binary = ''
  bytes.forEach(byte => { binary += String.fromCharCode(byte) })
  return btoa(binary).replaceAll('+', '-').replaceAll('/', '_').replaceAll('=', '')
}

const decodeBase64Url = (value) => {
  const base64 = value.replaceAll('-', '+').replaceAll('_', '/')
  const padded = base64.padEnd(Math.ceil(base64.length / 4) * 4, '=')
  const binary = atob(padded)
  const bytes = Uint8Array.from(binary, character => character.charCodeAt(0))
  return JSON.parse(new TextDecoder().decode(bytes))
}

export default {
  name: 'Billing',
  data() {
    return {
      months: [createMonth()],
      isCalculating: false,
      isImporting: false,
      linkCopied: false,
      csvData: null,
      csvStatus: '',
      csvError: '',
      meterOffsets: { ...fallbackMeterOffsets },
      meterReferenceReadings: { ...activeMeterCalibration.referenceReadings },
      calibrationMeasurements: {},
      isChartOpen: false,
      chartMonthId: null,
      chartMode: 'delta',
    }
  },
  mounted() {
    this.loadFromUrl()
  },
  computed: {
    ...mapState(useMain, {
      isLoggedIn: (store) => store.isLoggedIn,
      mockData: (store) => store.mockData,
    }),
    isPublicPage() {
      return this.$route.path.replace(/\/+$/, '') === '/billing' && this.$route.query.public === '1'
    },
    meterOptions() {
      return meterIds
        .map(id => ({
          id,
          counter: counterByMeter[id],
        }))
        .sort((first, second) => first.counter - second.counter)
    },
    monthsNeedingOpeningReadings() {
      if (!this.csvData) return []
      return this.months.filter(month => !this.csvData.meterMonths.includes(month.month))
    },
    monthsWithOpeningReadings() {
      return this.months.filter(month => meterIds.some(id => this.hasOpeningReading(month, id)))
    },
    nextMonthToAdd() {
      if (!this.isPublicPage || !this.csvData) return null
      const firstMeterMonth = new Date(this.csvData.meterStart)
      firstMeterMonth.setDate(1)
      firstMeterMonth.setMonth(firstMeterMonth.getMonth() - 1)
      const monthWithoutMeterData = localMonthValue(firstMeterMonth)
      if (!this.months.some(month => month.month === monthWithoutMeterData)) {
        return monthWithoutMeterData
      }
      return [...new Set(this.csvData.prices.map(price => localMonthValue(new Date(price.start))))]
        .sort()
        .find(month => !this.months.some(item => item.month === month)) || null
    },
    canAddMonth() {
      if (!this.isPublicPage || !this.csvData) return true
      return Boolean(this.nextMonthToAdd)
    },
    chartMonth() {
      return this.months.find(month => month.id === this.chartMonthId) || null
    },
    previousChartMonth() {
      if (!this.chartMonth) return null
      return this.months
        .filter(month => month.exportRows.length && month.month < this.chartMonth.month)
        .sort((first, second) => second.month.localeCompare(first.month))[0] || null
    },
    nextChartMonth() {
      if (!this.chartMonth) return null
      return this.months
        .filter(month => month.exportRows.length && month.month > this.chartMonth.month)
        .sort((first, second) => first.month.localeCompare(second.month))[0] || null
    },
    chartMeters() {
      return this.meterOptions.map(meter => ({
        id: meter.id,
        label: this.$t('_billing.counterLabel', {
          number: meter.counter,
          meter: this.meterLabel(meter.id),
        }),
      }))
    },
    grandTotal() {
      return this.totalFor('sales') + this.totalFor('transfer') + this.totalFor('tax')
    },
    residentBillTotals() {
      return [1, 2, 3].map(number => ({
        number,
        salesShare: this.months.reduce((total, month) => total + (month.residents.find(resident => resident.number === number)?.spotEnergyCostShare || 0), 0),
        monthlyFeesShare: this.months.reduce((total, month) => total + (month.residents.find(resident => resident.number === number)?.monthlyFeesShare || 0), 0),
        transferShare: this.months.reduce((total, month) => total + (month.residents.find(resident => resident.number === number)?.transferChargeShare || 0), 0),
        taxShare: this.months.reduce((total, month) => total + (month.residents.find(resident => resident.number === number)?.taxShare || 0), 0),
        billShare: this.months.reduce((total, month) => total + (month.residents.find(resident => resident.number === number)?.billShare || 0), 0),
      })).filter(resident => resident.billShare !== 0)
    },
  },
  methods: {
    hasOpeningReading(month, meterId) {
      const value = month.openingCounters[meterId].value
      return value !== '' && value !== null
    },
    parseCsvLine(line) {
      const fields = []
      let field = ''
      let quoted = false
      for (let index = 0; index < line.length; index += 1) {
        const character = line[index]
        if (character === '"') {
          if (quoted && line[index + 1] === '"') {
            field += '"'
            index += 1
          } else {
            quoted = !quoted
          }
        } else if (character === ',' && !quoted) {
          fields.push(field)
          field = ''
        } else {
          field += character
        }
      }
      fields.push(field)
      return fields
    },
    async handleCsvUpload(event) {
      const [file] = event.target.files || []
      if (!file) return

      this.csvError = ''
      this.csvStatus = this.$t('_billing.csvImporting')
      this.isImporting = true
      try {
        const reader = file.stream().getReader()
        const decoder = new TextDecoder()
        const pricesByTimestamp = new Map()
        const readingsByMeter = meterIds.reduce((readings, id) => {
          readings[id] = new Map()
          return readings
        }, {})
        const meterMonths = new Set()
        let headerIndexes = null
        let buffer = ''
        let meterRows = 0
        let start = Infinity
        let end = -Infinity
        let firstMeterTimestamp = Infinity
        let lastMeterTimestamp = -Infinity

        const processLine = (line) => {
          if (!line) return
          const columns = this.parseCsvLine(line)
          if (!headerIndexes) {
            if (columns[0]?.startsWith('\uFEFF')) columns[0] = columns[0].slice(1)
            headerIndexes = columns.reduce((indexes, column, index) => {
              indexes[column] = index
              return indexes
            }, {})
            if (!requiredCsvColumns.every(name => headerIndexes[name] !== undefined)) {
              throw new Error(this.$t('_billing.csvMissingColumns'))
            }
            return
          }

          const timestamp = Date.parse(columns[headerIndexes._time])
          if (!Number.isFinite(timestamp)) return
          const rawValue = columns[headerIndexes._value]
          if (!rawValue?.trim()) return
          const value = Number(rawValue)
          const field = columns[headerIndexes._field]
          const measurement = columns[headerIndexes._measurement]

          if (measurement === 'electricity_price' && field === 'price' && Number.isFinite(value)) {
            const priceTimestamp = Math.floor(timestamp / quarterHour) * quarterHour
            pricesByTimestamp.set(priceTimestamp, value)
            start = Math.min(start, timestamp)
            end = Math.max(end, timestamp)
            return
          }

          const counterMatch = typeof measurement === 'string'
            ? measurement.match(/WB_Input([1-6])_Counter\.value_0$/)
            : null
          if (counterMatch && field === 'value' && Number.isFinite(value)) {
            const meterId = meterByCounter[counterMatch[1]]
            const readings = readingsByMeter[meterId]
            readings.set(timestamp, value / 1000)
            meterRows += 1
            meterMonths.add(localMonthValue(new Date(timestamp)))
            firstMeterTimestamp = Math.min(firstMeterTimestamp, timestamp)
            lastMeterTimestamp = Math.max(lastMeterTimestamp, timestamp)
            start = Math.min(start, timestamp)
            end = Math.max(end, timestamp)
          }
        }

        let done = false
        while (!done) {
          const chunk = await reader.read()
          done = chunk.done
          buffer += decoder.decode(chunk.value, { stream: !done })
          let lineStart = 0
          let newline = buffer.indexOf('\n', lineStart)
          while (newline !== -1) {
            processLine(buffer.slice(lineStart, newline).replace(/\r$/, ''))
            lineStart = newline + 1
            newline = buffer.indexOf('\n', lineStart)
          }
          buffer = buffer.slice(lineStart)
        }
        if (buffer) processLine(buffer.replace(/\r$/, ''))

        if (!headerIndexes) throw new Error(this.$t('_billing.csvMissingColumns'))
        if (!meterRows) throw new Error(this.$t('_billing.csvNoMeters'))

        const sortedPrices = [...pricesByTimestamp.entries()]
          .sort(([timestampA], [timestampB]) => timestampA - timestampB)
          .map(([timestamp, priceCents]) => ({
            start: new Date(timestamp).toISOString(),
            priceCents,
          }))
        const sortedReadings = Object.fromEntries(Object.entries(readingsByMeter).map(([id, rows]) => [
          id,
          [...rows.entries()]
            .sort(([timestampA], [timestampB]) => timestampA - timestampB)
            .map(([timestamp, total]) => ({
              timestamp,
              total_kwh: total,
            })),
        ]))
        const calibrationMeasurements = Object.fromEntries(meterIds.map((id) => {
          const readings = sortedReadings[id]
          const referenceReading = readings
            .filter(reading => (
              reading.timestamp <= activeMeterCalibration.timestamp &&
              activeMeterCalibration.timestamp - reading.timestamp <= calibrationLookback
            ))
            .at(-1) || null
          return [
            id,
            referenceReading || null,
          ]
        }))
        const meterOffsets = Object.fromEntries(meterIds.map(id => [
          id,
          calibrationMeasurements[id]
            ? Math.round((
              Number(this.meterReferenceReadings[id]) - calibrationMeasurements[id].total_kwh
            ) * pulsesPerKwh)
            : fallbackMeterOffsets[id],
        ]))
        const firstMonth = new Date(firstMeterTimestamp)
        const lastMonth = new Date(lastMeterTimestamp)
        const months = []
        const monthCursor = new Date(firstMonth.getFullYear(), firstMonth.getMonth(), 1)
        const lastMonthStart = new Date(lastMonth.getFullYear(), lastMonth.getMonth(), 1)
        while (monthCursor <= lastMonthStart) {
          months.push(createMonth(localMonthValue(monthCursor)))
          monthCursor.setMonth(monthCursor.getMonth() + 1)
        }

        this.csvData = {
          filename: file.name,
          prices: sortedPrices,
          readingsByMeter: sortedReadings,
          meterMonths: [...meterMonths],
          meterRows,
          start,
          end,
          meterStart: firstMeterTimestamp,
          meterEnd: lastMeterTimestamp,
        }
        this.calibrationMeasurements = calibrationMeasurements
        this.meterOffsets = meterOffsets
        this.months = months
        this.csvStatus = this.$t('_billing.csvLoaded')
      } catch (error) {
        this.csvError = error instanceof Error ? error.message : String(error)
        this.csvStatus = ''
      } finally {
        this.isImporting = false
      }
    },
    csvMeasurementsForMonth(month) {
      const measurements = []
      const start = month.start.getTime()
      const end = month.end.getTime()
      const getOpeningValue = (openingReading, meterOffset) => {
        if (openingReading.value === '' || openingReading.value === null) return null
        return openingReading.isTrueReading
          ? Number(openingReading.value)
          : Number(openingReading.value) / pulsesPerKwh + meterOffset
      }
      for (const id of meterIds) {
        const readings = this.csvData.readingsByMeter[id]
        const meterOffset = Number(this.meterOffsets[id]) / pulsesPerKwh
        const openingReading = month.openingCounters[id]
        const manualValue = getOpeningValue(openingReading, meterOffset)
        let startingValue = manualValue
        if (manualValue === null) {
          const previous = readings.filter(reading => reading.timestamp <= start).at(-1)
          if (previous) startingValue = previous.total_kwh + meterOffset
        }

        const firstReadingAfterStart = readings.find(reading => reading.timestamp > start)
        if (startingValue === null && firstReadingAfterStart) {
          const previousOpeningMonth = this.months
            .filter(candidate => (
              candidate.start.getTime() < start &&
              getOpeningValue(candidate.openingCounters[id], meterOffset) !== null
            ))
            .at(-1)
          if (previousOpeningMonth) {
            const previousStart = previousOpeningMonth.start.getTime()
            const previousValue = getOpeningValue(previousOpeningMonth.openingCounters[id], meterOffset)
            const elapsed = firstReadingAfterStart.timestamp - previousStart
            if (elapsed > 0) {
              const firstMeasuredValue = firstReadingAfterStart.total_kwh + meterOffset
              startingValue = previousValue +
                (firstMeasuredValue - previousValue) * (start - previousStart) / elapsed
            }
          }
        }

        const interpolationStartValue = startingValue
        const firstMeasuredValue = firstReadingAfterStart
          ? firstReadingAfterStart.total_kwh + meterOffset
          : null
        let readingIndex = 0
        while (readingIndex < readings.length && readings[readingIndex].timestamp <= start) readingIndex += 1
        for (let timestamp = start; timestamp <= end; timestamp += quarterHour) {
          while (readingIndex < readings.length && readings[readingIndex].timestamp <= timestamp) {
            startingValue = readings[readingIndex].total_kwh + meterOffset
            readingIndex += 1
          }
          if (startingValue === null) continue
          const canInterpolate = interpolationStartValue !== null &&
            firstReadingAfterStart &&
            timestamp < firstReadingAfterStart.timestamp
          const totalValue = canInterpolate
            ? interpolationStartValue +
              (firstMeasuredValue - interpolationStartValue) *
              (timestamp - start) /
              (firstReadingAfterStart.timestamp - start)
            : startingValue
          measurements.push({
            id,
            timestamp: new Date(timestamp).toISOString(),
            total_kwh: totalValue,
            isEstimated: Boolean(canInterpolate),
          })
        }
      }
      return measurements
    },
    addMonth() {
      if (this.isPublicPage && this.csvData) {
        if (this.nextMonthToAdd) {
          this.months.push(createMonth(this.nextMonthToAdd))
          this.months.sort((a, b) => a.month.localeCompare(b.month))
          return
        }
        return
      }
      const last = this.months[this.months.length - 1]
      const next = new Date(last ? last.start : new Date())
      next.setMonth(next.getMonth() + 1)
      this.months.push(createMonth(localMonthValue(next)))
    },
    removeMonth(index) {
      this.months.splice(index, 1)
    },
    loadFromUrl() {
      const encodedState = new URLSearchParams(window.location.search).get('q')
      if (!encodedState) return
      try {
        const state = decodeBase64Url(encodedState)
        if (!Array.isArray(state.months) || !state.months.length) return
        const loadedMonths = state.months
          .filter(item => /^\d{4}-\d{2}$/.test(item?.month))
          .map(item => {
            const month = createMonth(item.month)
            month.sales.consumption = this.urlNumber(item.sales?.consumption, month.sales.consumption)
            month.sales.monthlyFee = this.urlNumber(item.sales?.monthlyFee, month.sales.monthlyFee)
            month.sales.cost = this.urlSignedNumber(item.sales?.cost, month.sales.cost)
            month.transfer.monthlyFee = this.urlNumber(item.transfer?.monthlyFee, month.transfer.monthlyFee)
            month.transfer.cost = this.urlNumber(item.transfer?.cost, month.transfer.cost)
            month.tax.cost = this.urlNumber(item.tax?.cost, month.tax.cost)
            month.spotPriceMargin = this.urlNumber(item.spotPriceMargin, month.spotPriceMargin)
            return month
          })
        if (loadedMonths.length) this.months = loadedMonths
      } catch {}
    },
    urlNumber(value, fallback) {
      const number = Number(value)
      return Number.isFinite(number) && number >= 0 ? number : fallback
    },
    urlSignedNumber(value, fallback) {
      const number = Number(value)
      return Number.isFinite(number) ? number : fallback
    },
    linkState() {
      return {
        version: 1,
        months: this.months.map(month => ({
          month: month.month,
          sales: {
            consumption: Number(month.sales.consumption) || 0,
            monthlyFee: Number(month.sales.monthlyFee) || 0,
            cost: Number(month.sales.cost) || 0,
          },
          transfer: {
            monthlyFee: Number(month.transfer.monthlyFee) || 0,
            cost: Number(month.transfer.cost) || 0,
          },
          tax: { cost: Number(month.tax.cost) || 0 },
          spotPriceMargin: Number(month.spotPriceMargin) || 0,
        })),
      }
    },
    async copyLink() {
      const url = new URL(window.location.href)
      url.search = ''
      if (this.isPublicPage) url.searchParams.set('public', '1')
      url.searchParams.set('q', encodeBase64Url(this.linkState()))
      await navigator.clipboard.writeText(url.toString())
      this.linkCopied = true
      window.setTimeout(() => { this.linkCopied = false }, 2000)
    },
    updateMonthDates(month) {
      Object.assign(month, monthBounds(month.month), {
        meters: [],
        residents: [],
        exportRows: [],
        usedBilledAveragePriceEstimate: false,
        estimatedPriceCents: null,
        openingCounters: createOpeningCounters(),
      })
    },
    salesCost(month) {
      return Number(month.sales.cost || 0) + Number(month.sales.monthlyFee || 0)
    },
    transferCost(month) {
      return Number(month.transfer.cost || 0) + Number(month.transfer.monthlyFee || 0)
    },
    taxCost(month) {
      return Number(month.tax.cost || 0)
    },
    unitPrice(charge, month) {
      const consumption = this.monthConsumption(month)
      return consumption ? Number(charge.cost || 0) / consumption * 100 : 0
    },
    monthConsumption(month) {
      return Number(month.sales.consumption) || 0
    },
    measuredConsumption(month) {
      return month.meters.reduce((total, meter) => total + meter.consumption, 0)
    },
    totalFor(type) {
      return this.months.reduce((total, month) => total + this[`${type}Cost`](month), 0)
    },
    formatNumber(value, digits = 2) {
      return Number(value || 0).toLocaleString('fi-FI', { minimumFractionDigits: digits, maximumFractionDigits: digits })
    },
    formatMoney(value) {
      return this.formatNumber(value, 2)
    },
    apartmentLetter(number) {
      return String.fromCharCode(64 + number)
    },
    meterLabel(id) {
      const labels = {
        'resident-1a': 'varasto A',
        'resident-1b': 'autonlataus A',
        'resident-2a': 'varasto B',
        'resident-2b': 'autonlataus B',
        'resident-3a': 'varasto C',
        'resident-3b': 'autonlataus C',
      }
      return labels[id] || id
    },
    formatDate(value) {
      return new Intl.DateTimeFormat('fi-FI', { dateStyle: 'short' }).format(value)
    },
    formatDateTime(value) {
      return new Intl.DateTimeFormat('fi-FI', {
        dateStyle: 'short',
        timeStyle: 'short',
        timeZone: 'Europe/Helsinki',
      }).format(new Date(value))
    },
    formatEndDate(value) {
      return this.formatDate(new Date(value.getTime() - 1))
    },
    openMeterChart(month) {
      this.chartMonthId = month.id
      this.isChartOpen = true
    },
    exportCsv(month) {
      const headers = ['timestamp', 'effectivePrice_c_per_kWh', ...meterIds.flatMap((id, index) => [
        `meterId${index + 1}_total_kWh`,
        `meterId${index + 1}_delta_kWh`,
      ])]
      const rows = month.exportRows.map(row => [
        row.timestamp,
        row.spotPrice,
        ...meterIds.flatMap(id => [row.meters[id]?.total ?? '', row.meters[id]?.delta ?? '']),
      ])
      const csv = [headers, ...rows].map(row => row.map(csvEscape).join(';')).join('\r\n')
      const blob = new Blob([`\uFEFF${csv}`], { type: 'text/csv;charset=utf-8' })
      const url = URL.createObjectURL(blob)
      const link = document.createElement('a')
      link.href = url
      link.download = `billing-${month.month}.csv`
      link.click()
      URL.revokeObjectURL(url)
    },
    exportPdf() {
      window.print()
    },
    async calculate() {
      if (!this.months.length) return
      if (this.isPublicPage) {
        this.csvError = ''
        if (!this.csvData) {
          this.csvError = this.$t('_billing.csvNoData')
          return
        }
        const hasInvalidOpeningReading = this.months.some(month => meterIds.some((id) => {
          const value = month.openingCounters[id].value
          return value !== '' && value !== null && (!Number.isFinite(Number(value)) || Number(value) < 0)
        }))
        const hasInvalidOffset = meterIds.some(id => (
          this.meterOffsets[id] === '' ||
          this.meterOffsets[id] === null ||
          !Number.isInteger(Number(this.meterOffsets[id]))
        ))
        const hasInvalidPriceMargin = this.months.some(month => (
          month.spotPriceMargin === '' ||
          !Number.isFinite(Number(month.spotPriceMargin)) ||
          Number(month.spotPriceMargin) < 0
        ))
        if (hasInvalidOpeningReading) {
          this.csvError = this.$t('_billing.invalidOpeningReading')
          return
        }
        if (hasInvalidOffset) {
          this.csvError = this.$t('_billing.invalidMeterOffset')
          return
        }
        if (hasInvalidPriceMargin) {
          this.csvError = this.$t('_billing.invalidSpotPriceMargin')
          return
        }
      }
      this.isCalculating = true
      try {
        const prices = this.isPublicPage ? null : useElectricityPrices()
        for (const month of this.months) {
          const monthIndex = this.months.indexOf(month)
          const measurements = this.isPublicPage
            ? this.csvMeasurementsForMonth(month)
            : this.mockData === '1'
              ? mockBillingMeasurements(month.start, month.end)
              : await fetchMeasurements(month.start, month.end, 'electricity')
          await new Promise(resolve => setTimeout(resolve, 0))
          const spotPrices = this.isPublicPage
            ? this.csvData.prices
            : await prices.load(month.start, month.end)
          const priceByTimestamp = new Map(spotPrices.map(price => [
            new Date(price.start).getTime(),
            this.isPublicPage
              ? Number(price.priceCents) + Number(month.spotPriceMargin)
              : Number(price.priceCents),
          ]))
          const meterTotals = {}
          const readingsByMeter = Object.fromEntries(meterIds.map(id => [id, new Map()]))
          measurements.forEach((reading) => {
            const current = Number(reading.total_kwh)
            const previous = meterTotals[reading.id]
            const timestamp = new Date(reading.timestamp).getTime()
            if (readingsByMeter[reading.id]) {
              readingsByMeter[reading.id].set(timestamp, {
                total: current,
                isEstimated: Boolean(reading.isEstimated),
              })
            }
            if (previous) {
              const delta = Math.max(0, current - previous.value)
              const priceTimestamp = new Date(previous.timestamp).getTime()
              const price = priceByTimestamp.get(priceTimestamp)
              previous.consumption += delta
              if (price === undefined) {
                if (this.isPublicPage) {
                  previous.unpricedConsumption += delta
                }
              } else {
                previous.costCents += delta * price
              }
            } else {
              meterTotals[reading.id] = {
                value: current,
                timestamp: reading.timestamp,
                consumption: 0,
                costCents: 0,
                unpricedConsumption: 0,
              }
              return
            }
            previous.value = current
            previous.timestamp = reading.timestamp
          })
          const measuredConsumption = meterIds.reduce((total, id) => (
            total + (meterTotals[id]?.consumption || 0)
          ), 0)
          if (!month.sales.consumption) {
            month.sales.consumption = measuredConsumption
          }
          const billedConsumption = this.monthConsumption(month)
          const estimatedPriceCents = billedConsumption
            ? Number(month.sales.cost || 0) / billedConsumption * 100
            : 0
          const hasUnpricedConsumption = meterIds.some(id => meterTotals[id]?.unpricedConsumption > 0)
          meterIds.forEach((id) => {
            const meter = meterTotals[id]
            if (meter) {
              meter.costCents += meter.unpricedConsumption * estimatedPriceCents
            }
          })
          month.usedBilledAveragePriceEstimate = hasUnpricedConsumption
          month.estimatedPriceCents = hasUnpricedConsumption ? estimatedPriceCents : null
          const exportTimestamps = [...new Set(measurements
            .map(reading => new Date(reading.timestamp).getTime())
            .filter(timestamp => timestamp >= month.start.getTime() && timestamp < month.end.getTime()))].sort((a, b) => a - b)
          month.exportRows = exportTimestamps.map(timestamp => ({
            timestamp: finnishIsoString(timestamp),
            spotPrice: priceByTimestamp.has(timestamp)
              ? priceByTimestamp.get(timestamp)
              : estimatedPriceCents,
            meters: Object.fromEntries(meterIds.map(id => {
              const readings = readingsByMeter[id]
              const current = readings.get(timestamp)
              const next = readings.get(timestamp + quarterHour)
              const total = current?.total
              return [id, {
                total: total ?? '',
                delta: total === undefined || next === undefined ? 0 : Math.max(0, next.total - total),
                isEstimated: Boolean(
                  total !== undefined &&
                  next !== undefined &&
                  (current.isEstimated || next.isEstimated)
                ),
              }]
            })),
          }))
          const meterResults = meterIds.map((id) => {
            const meter = meterTotals[id] || { consumption: 0, costCents: 0 }
            return {
              id,
              consumption: meter.consumption,
              costCents: meter.costCents,
              averagePrice: meter.consumption ? meter.costCents / meter.consumption : 0,
            }
          })
          const totalConsumption = meterResults.reduce((sum, meter) => sum + meter.consumption, 0)
          const billConsumption = this.monthConsumption(month)
          const commonConsumption = Math.max(0, billConsumption - totalConsumption)
          const commonPerResident = commonConsumption / 3
          const residents = [1, 2, 3].map(number => {
            const residentMeters = meterResults.slice((number - 1) * 2, number * 2)
            const meterConsumption = residentMeters.reduce((sum, meter) => sum + meter.consumption, 0)
            const meterCostCents = residentMeters.reduce((sum, meter) => sum + meter.costCents, 0)
            return {
              number,
              meters: residentMeters,
              meterConsumption,
              meterSpotCost: meterCostCents / 100,
              commonConsumption: commonPerResident,
              totalConsumption: meterConsumption + commonPerResident,
              averagePrice: meterConsumption ? meterCostCents / meterConsumption : 0,
              commonAveragePrice: null,
              spotEnergyCostShare: 0,
              monthlyFeesShare: 0,
              transferChargeShare: 0,
              taxShare: 0,
              billShare: 0,
            }
          })
          const residentConsumptionTotal = residents.reduce((sum, resident) => sum + resident.totalConsumption, 0)
          const consumptionShares = residents.map(resident => residentConsumptionTotal
            ? resident.totalConsumption / residentConsumptionTotal
            : 1 / residents.length)
          const salesCost = Number(month.sales.cost || 0)
          const measuredSalesCost = residents.reduce((sum, resident) => sum + resident.meterSpotCost, 0)
          const commonSalesCost = salesCost - measuredSalesCost
          const commonCostPerKwh = commonConsumption > 0
            ? commonSalesCost / commonConsumption
            : 0
          const salesCostSharesCents = residents.map((resident, index) => Math.round((
            resident.meterSpotCost +
            (commonConsumption > 0
              ? resident.commonConsumption * commonCostPerKwh
              : commonSalesCost * consumptionShares[index])
          ) * 100))
          let spotCostRemainderCents = Math.round(Number(month.sales.cost || 0) * 100) -
            salesCostSharesCents.reduce((total, cost) => total + cost, 0)
          let remainderIndex = 0
          while (spotCostRemainderCents !== 0) {
            const adjustment = Math.sign(spotCostRemainderCents)
            const residentIndex = (monthIndex + remainderIndex) % residents.length
            salesCostSharesCents[residentIndex] += adjustment
            spotCostRemainderCents -= adjustment
            remainderIndex += 1
          }
          residents.forEach((resident, index) => {
            resident.commonAveragePrice = commonConsumption > 0 ? commonCostPerKwh * 100 : null
            resident.spotEnergyCostShare = salesCostSharesCents[index] / 100
          })
          const salesMonthlyFee = Number(month.sales.monthlyFee || 0)
          const transferMonthlyFee = Number(month.transfer.monthlyFee || 0)
          const transferCharge = Number(month.transfer.cost || 0)
          const taxCharge = Number(month.tax.cost || 0)
          const splitMonthlyFee = (fee, rotation) => {
            const cents = Math.round(fee * 100)
            const baseShareCents = Math.floor(cents / residents.length)
            const remainderCents = cents - baseShareCents * residents.length
            return residents.map((_, index) => {
              const rotatedIndex = (index - rotation + residents.length) % residents.length
              return baseShareCents + (rotatedIndex < remainderCents ? 1 : 0)
            })
          }
          const salesFeeSharesCents = splitMonthlyFee(salesMonthlyFee, monthIndex % residents.length)
          const transferFeeSharesCents = splitMonthlyFee(transferMonthlyFee, (monthIndex + 1) % residents.length)
          const allocateChargeByConsumption = (charge, rotation) => {
            const sharesCents = consumptionShares.map(share => Math.round(charge * share * 100))
            let remainderCents = Math.round(charge * 100) -
              sharesCents.reduce((total, cents) => total + cents, 0)
            let remainderIndex = 0
            while (remainderCents !== 0) {
              const adjustment = Math.sign(remainderCents)
              const residentIndex = (rotation + remainderIndex) % residents.length
              sharesCents[residentIndex] += adjustment
              remainderCents -= adjustment
              remainderIndex += 1
            }
            return sharesCents.map(cents => cents / 100)
          }
          const transferChargeShares = allocateChargeByConsumption(transferCharge, (monthIndex + 2) % residents.length)
          const taxShares = allocateChargeByConsumption(taxCharge, monthIndex % residents.length)
          residents.forEach((resident, index) => {
            const salesFeeShare = salesFeeSharesCents[index] / 100
            const transferFeeShare = transferFeeSharesCents[index] / 100
            resident.transferChargeShare = transferChargeShares[index]
            resident.taxShare = taxShares[index]
            resident.monthlyFeesShare = salesFeeShare + transferFeeShare
            resident.billShare = Number((
              resident.spotEnergyCostShare +
              resident.monthlyFeesShare +
              resident.transferChargeShare +
              resident.taxShare
            ).toFixed(2))
          })
          month.meters = meterResults
          month.commonConsumption = commonConsumption
          month.residents = residents
        }
      } finally {
        this.isCalculating = false
      }
    },
  },
}
</script>

<style scoped>
.billing-card { width: min(100%, 1100px); max-height: 100%; overflow: auto; }
.billing-header, .month-heading, .billing-footer { display: flex; align-items: center; justify-content: space-between; gap: 1rem; }
.header-actions { display: flex; flex-wrap: wrap; justify-content: end; gap: .5rem; }
.billing-header { margin-bottom: 1.5rem; }
h1, h2, p { margin: 0; }
h1 { font-size: 1.35rem; }
.billing-header p { color: #6b7280; font-size: .85rem; }
.csv-upload { display: grid; gap: .65rem; margin-bottom: 1rem; padding: 1rem; background: #f8fafc; border: 1px solid #e5e7eb; border-radius: .5rem; }
.csv-upload h2 { font-size: 1rem; }
.csv-upload p, .csv-summary { color: #4b5563; font-size: .85rem; }
.csv-summary { display: flex; flex-wrap: wrap; gap: .5rem 1rem; }
.csv-error { color: #b91c1c !important; }
.month-actions { margin-bottom: .5rem; }
.month-actions :deep(button), .month-picker input { width: 10rem; }
.month-controls { border-bottom: 1px solid #e5e7eb; margin-bottom: 1rem; padding-bottom: 0.6rem; }
.month-heading { display: grid; grid-template-columns: 10rem minmax(12rem, 1fr) 10rem 7.5rem 2rem; gap: .75rem; align-items: center; justify-content: stretch; margin-bottom: 0; padding: .25rem 0; }
.month-export-slot { display: flex; justify-content: flex-end; min-width: 7.5rem; }
.price-margin { min-width: 10rem; color: #6b7280; }
.price-margin span { display: flex; align-items: center; gap: .35rem; }
.price-margin input { width: 7rem; }
.calibration-grid { display: grid; gap: .6rem; }
.calibration-row { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); align-items: center; gap: .75rem; border-top: 1px solid #e5e7eb; padding-top: .55rem; }
.calibration-row small { display: block; margin-top: .2rem; color: #6b7280; font-size: .75rem; }
.calibration-offset { display: flex; align-items: center; gap: .35rem; }
.calibration-offset input { width: 7rem; }
.starting-readings { margin-bottom: 1rem; padding: 1rem; background: #f8fafc; border: 1px solid #e5e7eb; border-radius: .5rem; }
.starting-readings h2 { font-size: 1rem; }
.starting-readings > p { margin: .35rem 0 .75rem; color: #6b7280; font-size: .82rem; }
.opening-month + .opening-month { border-top: 1px solid #e5e7eb; margin-top: .75rem; padding-top: .75rem; }
.opening-month h3 { margin-bottom: .5rem; font-size: .9rem; }
.opening-meter-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: .6rem; }
.opening-meter-field { display: flex; flex-direction: column; gap: .35rem; min-width: 0; color: #374151; font-size: .8rem; }
.opening-meter-field > input { width: 100%; }
.opening-meter-field label.reading-type { display: flex; flex-direction: row; align-items: center; gap: .4rem; color: #4b5563; }
.opening-meter-field input[type="checkbox"] { width: auto; }
.meter-config { margin-bottom: 1rem; padding: .8rem 1rem; background: #f8fafc; border: 1px solid #e5e7eb; border-radius: .5rem; }
.meter-config summary { cursor: pointer; font-size: .9rem; font-weight: 600; }
.meter-config p { margin: .5rem 0 .75rem; color: #6b7280; font-size: .8rem; }
.offset-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: .6rem; }
.offset-grid label { color: #374151; }
.offset-grid input { width: 100%; }
.month-picker, label { display: flex; flex-direction: column; gap: .35rem; font-size: .8rem; color: #6b7280; }
input { border: 1px solid #d1d5db; border-radius: .375rem; padding: .45rem .55rem; color: #111827; background: white; min-width: 0; }
input:read-only { background: #f3f4f6; color: #6b7280; cursor: default; }
input.user-input { border: 2px solid #22a06b; box-shadow: 0 0 0 1px rgb(34 160 107 / 15%); }
.date-range { display: flex; gap: 1rem; color: #6b7280; font-size: .8rem; }
.charge-table { overflow-x: auto; }
.charge-table-row { display: grid; grid-template-columns: minmax(7rem, .8fr) repeat(4, minmax(7rem, 1fr)); gap: .65rem; align-items: end; min-width: 42rem; padding: .45rem 0; }
.sales-charge-table .charge-table-row { grid-template-columns: minmax(7rem, .8fr) repeat(5, minmax(7rem, 1fr)); min-width: 49rem; }
.charge-table-header { color: #6b7280; font-size: .75rem; font-weight: 600; align-items: center; }
.charge-table-row strong { color: #374151; }
.charge-table-row input { width: 100%; }
.charge-section { border-bottom: 1px solid #e5e7eb; padding: .75rem 0 1rem; }
.charge-section h2 { font-size: 1rem; margin-bottom: .35rem; }
.section-total { border-top: 1px solid #d1d5db; margin-top: .4rem; padding: .55rem 0 0; text-align: right; font-size: .85rem; }
.invisible-input { visibility: hidden; }
.meter-breakdown { margin-top: 1rem; background: #f8fafc; padding: 1rem; border: 1px solid #e5e7eb; border-radius: .5rem; }
.meter-breakdown-heading, .chart-modal-header { display: flex; align-items: center; justify-content: space-between; gap: .75rem; }
.meter-breakdown h2 { font-size: .95rem; margin-bottom: .75rem; }
.meter-breakdown-heading h2 { margin-bottom: 0; }
.consumption-chart-scroll { max-width: 100%; overflow-x: auto; overflow-y: hidden; }
.chart-month-navigation { display: grid; grid-template-columns: 2.5rem minmax(0, 1fr) 2.5rem; align-items: center; gap: .35rem; }
.chart-month-navigation-side { display: flex; justify-content: center; }
.chart-toolbar { display: flex; align-items: center; justify-content: space-between; gap: .75rem; }
.chart-mode-toggle { display: flex; flex-wrap: wrap; gap: .35rem; }
.chart-estimate-key { display: flex; align-items: center; gap: .4rem; margin-bottom: .5rem; color: #6b7280; font-size: .8rem; }
.chart-estimate-swatch { display: inline-block; width: .8rem; height: .8rem; background: #9ca3af; border-radius: .15rem; }
.chart-modal-card { width: 100%; height: 100%; max-height: 100dvh; overflow: hidden; border-radius: 0; }
.chart-modal-card :deep(> div:last-child) { flex: 1; min-height: 0; }
.chart-modal-card :deep(> div:last-child > div) { display: flex; height: 100%; min-height: 0; flex-direction: column; }
.chart-modal-card :deep(> div:last-child > div > div:last-child) { flex: 1; min-height: 0; }
.consumption-chart-scroll { display: flex; min-height: 0; flex: 1; flex-direction: column; overflow: hidden; }
.chart-month-navigation { min-height: 0; flex: 1; }
.resident-cards { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: .75rem; }
.resident-card { background: white; border: 1px solid #dbe3ea; border-radius: .45rem; padding: .75rem; min-width: 0; }
.resident-card-header { display: flex; justify-content: space-between; align-items: center; gap: .5rem; }
.resident-card-header { border-bottom: 1px solid #e5e7eb; padding-bottom: .55rem; color: #166534; }
.meter-grid { display: grid; gap: .45rem; padding: .65rem 0; }
.meter-item { display: grid; grid-template-columns: 1fr auto; gap: .15rem .5rem; font-size: .78rem; }
.meter-item span { color: #374151; }
.meter-item strong { text-align: right; }
.meter-item small { grid-column: 1 / -1; color: #6b7280; }
.resident-stats { display: grid; grid-template-columns: 1fr 1fr; gap: .45rem; border-top: 1px solid #e5e7eb; padding-top: .65rem; }
.resident-stats div { display: flex; flex-direction: column; gap: .15rem; min-width: 0; }
.resident-stats span, .resident-bill span { color: #6b7280; font-size: .7rem; }
.resident-stats strong { font-size: .78rem; }
.resident-month-bill { grid-column: 1 / -1; border-top: 1px solid #e5e7eb; margin-top: .15rem; padding-top: .45rem; }
.resident-month-bill > div { display: flex; flex-direction: row; justify-content: space-between; gap: .35rem; }
.resident-month-bill > div span { font-size: .65rem; }
.resident-month-bill > div strong { font-size: .7rem; white-space: nowrap; }
.resident-month-bill .resident-month-bill-total { border-top: 1px solid #e5e7eb; margin-top: .15rem; padding-top: .15rem; }
.resident-bill-summary-section { margin-top: .75rem; }
.resident-bill-summary-section h2 { margin-bottom: .5rem; font-size: .95rem; }
.resident-bill-summary { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: .75rem; border-top: 1px solid #d1d5db; padding-top: .75rem; }
.resident-bill-summary > div { display: flex; flex-direction: column; gap: .35rem; background: #fff7ed; border: 2px solid #f97316; border-radius: .25rem; padding: .45rem .65rem; font-size: .78rem; }
.resident-bill-components { display: grid; gap: .15rem; }
.resident-bill-components div { display: flex; justify-content: space-between; gap: .5rem; }
.resident-bill-summary span { color: #6b7280; }
.resident-bill-summary .resident-bill-total { align-self: flex-end; color: #166534; }
.common-summary { display: flex; align-items: baseline; gap: .5rem; border-top: 1px solid #d1d5db; margin-top: 1rem; padding-top: .7rem; font-size: .8rem; }
.common-summary span { color: #374151; }
.common-summary small { color: #6b7280; }
.billing-footer { border-top: 1px solid #e5e7eb; padding-top: 1rem; margin-top: 1rem; align-items: end; display: grid; grid-template-columns: 1fr auto 1fr; }
.calculate-action { justify-self: center; }
.export-actions { display: flex; justify-self: end; gap: .5rem; }
.totals { display: flex; flex-wrap: wrap; gap: .5rem 1.25rem; font-size: .85rem; }
.grand-total { color: #111827; }
.empty-state { padding: 2rem 0; color: #6b7280; }
.print-only { display: none; }
@media (max-width: 700px) {
  .month-heading { grid-template-columns: minmax(0, 1fr) auto; gap: .5rem; }
  .month-picker, .date-range, .price-margin { grid-column: 1 / -1; }
  .month-export-slot { grid-column: 1; justify-content: flex-start; }
  .date-range { flex-direction: column; gap: .2rem; }
  .billing-footer { align-items: stretch; display: flex; flex-direction: column; }
  .calculate-action, .export-actions { width: 100%; justify-content: stretch; }
  .calculate-action > *, .export-actions > * { flex: 1; }
  .resident-cards { grid-template-columns: 1fr; }
  .resident-bill-summary { grid-template-columns: 1fr; }
  .opening-meter-grid { grid-template-columns: 1fr; }
  .offset-grid { grid-template-columns: 1fr; }
  .calibration-row { grid-template-columns: 1fr; }
}
@media print {
  @page { size: A4; margin: 12mm; }
  :global(html), :global(body), :global(#__nuxt) { height: auto; background: white; }
  :global(.layout-container) { min-height: 0; height: auto; }
  :global(.navigation), :global(.user-indicator), :global(.build-date), .no-print { display: none !important; }
  :global(.page-content) { display: block !important; height: auto !important; padding: 0 !important; }
  .print-only { display: block !important; }
  .billing-card { width: 100%; max-height: none; overflow: visible; box-shadow: none; border: 0; font-size: .75rem; }
  .billing-header { margin-bottom: .5rem; }
  .print-recalculation-data { display: grid !important; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: .75rem; margin-bottom: .75rem; }
  .print-recalculation-data h2 { font-size: .85rem; margin-bottom: .3rem; }
  .print-opening-month + .print-opening-month { margin-top: .35rem; }
  .print-opening-month h3 { font-size: .75rem; }
  .print-summary-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: .25rem .5rem; }
  .print-summary-value { display: flex; flex-direction: column; min-width: 0; }
  .print-summary-value small { color: #6b7280; }
  .print-recalculation-data, .print-opening-month { break-inside: avoid; }
  .print-month-chart { margin-top: .5rem; break-inside: avoid; }
  .print-month-chart h3 { margin-bottom: .2rem; font-size: .8rem; }
  .print-month-chart .chart-estimate-key { margin-bottom: .2rem; }
  .print-month-chart :deep(.meter-chart) { height: 260px; min-height: 260px; }
  .print-month-chart :deep(.meter-chart-legend) { gap: .25rem .6rem; padding: .25rem .25rem 0; font-size: .65rem; }
  .print-month-chart :deep(.meter-chart-canvas) { height: 190px !important; min-height: 190px !important; flex: 0 0 190px; }
  .month-controls { margin-bottom: .5rem; padding-bottom: .25rem; }
  .month-heading { gap: .5rem; padding: 0; }
  .date-range { gap: .5rem; }
  .charge-table { overflow: visible; }
  .charge-table-row { grid-template-columns: minmax(5rem, .8fr) repeat(4, minmax(0, 1fr)); min-width: 0; gap: .35rem; padding: .2rem 0; }
  .sales-charge-table .charge-table-row { grid-template-columns: minmax(4.5rem, .8fr) repeat(5, minmax(0, 1fr)); }
  .charge-table-row input { min-width: 0; padding: .25rem; }
  .charge-section { padding: .35rem 0 .5rem; break-inside: auto; }
  .charge-section h2 { margin-bottom: .15rem; }
  .section-total { margin-top: .2rem; padding-top: .3rem; }
  .meter-breakdown, .resident-bill-summary { break-inside: avoid; }
  .meter-breakdown { background: white; }
  input, input:read-only { border: 0; background: transparent; color: #111827; }
}
</style>