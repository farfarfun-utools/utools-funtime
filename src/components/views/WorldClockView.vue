<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import AppIcon from '../AppIcon.vue'
import { t } from '../../lib/i18n'
import type { Locale } from '../../lib/storage'
import {
  buildMeetingPlannerRows,
  commonWorkSlots,
  dateTimeOptions,
  formatUtcOffset,
  getUtcOffsetMinutes,
  getZonedDateParts,
  formatMeetingScheduleText,
  getCityClockSnapshot,
  getLocalTimeZone,
  resolveTimeZone,
  WORLD_CITIES,
} from '../../lib/worldclock'
import { pad2 } from '../../lib/time'

const props = defineProps<{
  pinnedZones: string[]
  nowMs: number
  locale: Locale
}>()

const emit = defineEmits<{
  'add-zone': [timeZone: string]
  'remove-zone': [timeZone: string]
  copy: [text: string, label?: string]
}>()

const planning = defineModel<boolean>('planning', { default: false })
const searchQuery = ref('')
const searchHint = ref('')
const meetingTime = ref('10:00')
const chosenInstant = ref('')
const refZone = ref(props.pinnedZones[0] || 'Asia/Shanghai')
const localTz = getLocalTimeZone()

const nowDate = computed(() => new Date(props.nowMs))

const effectiveRefZone = computed(() =>
  props.pinnedZones.includes(refZone.value) ? refZone.value : (props.pinnedZones[0] ?? 'Asia/Shanghai'),
)

const citySnapshots = computed(() =>
  props.pinnedZones.map((tz) => ({
    ...getCityClockSnapshot(tz, nowDate.value, props.locale, localTz),
    isLocal: tz.toLowerCase() === localTz.toLowerCase(),
  })),
)

const searchResults = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  if (!q) return []
  const matches = WORLD_CITIES.filter(
    (c) =>
      !props.pinnedZones.includes(c.timeZone) &&
      (c.nameZh.toLowerCase().includes(q) ||
        c.nameEn.toLowerCase().includes(q) ||
        c.timeZone.toLowerCase().includes(q) ||
        c.regionZh.toLowerCase().includes(q) ||
        c.aliases.some((a) => a.toLowerCase().includes(q))),
  ).slice(0, 6)
  if (matches.length > 0) return matches
  const resolved = resolveTimeZone(searchQuery.value)
  if (resolved && !props.pinnedZones.includes(resolved.timeZone)) {
    const short = resolved.timeZone.includes('/')
      ? resolved.timeZone.split('/').pop()!.replace(/_/g, ' ')
      : resolved.timeZone
    return [
      resolved.city ?? {
        timeZone: resolved.timeZone,
        nameZh: short,
        nameEn: short,
        regionZh: 'IANA',
        regionEn: 'IANA',
        code: 'TZ',
        aliases: [],
      },
    ]
  }
  return []
})

const today = computed(() => getZonedDateParts(nowDate.value, effectiveRefZone.value).dateStr)
const selectedDate = ref<string | null>(null)
const meetingDate = computed({
  get: () => selectedDate.value ?? today.value,
  set: (date: string) => { selectedDate.value = date },
})
watch(effectiveRefZone, zone => { refZone.value = zone })
watch([meetingDate, meetingTime, effectiveRefZone], () => { chosenInstant.value = '' })
const sliderMinutes = computed({
  get: () => {
    const [h, m] = meetingTime.value.split(':').map(Number)
    return h * 60 + m || 0
  },
  set: (minutes: number) => { meetingTime.value = `${pad2(Math.floor(minutes / 60))}:${pad2(minutes % 60)}` },
})
const options = computed(() => dateTimeOptions(`${meetingDate.value}T${meetingTime.value}`, effectiveRefZone.value))
const plannerRows = computed(() => {
  const times = options.value
  const instant = times?.length === 1 ? times[0] : times?.find(time => time.toISOString() === chosenInstant.value)
  return instant ? buildMeetingPlannerRows(props.pinnedZones, instant, effectiveRefZone.value, props.locale) : []
})
const excluded = ref(new Set<string>())
const participants = computed(() => props.pinnedZones.filter(zone => zone === effectiveRefZone.value || !excluded.value.has(zone)))
const slots = computed(() => commonWorkSlots(meetingDate.value, effectiveRefZone.value, participants.value))

function toggleZone(zone: string) {
  if (excluded.value.has(zone)) excluded.value.delete(zone)
  else excluded.value.add(zone)
}

function handleSelectCity(tz: string) {
  if (props.pinnedZones.includes(tz)) {
    searchHint.value = props.locale === 'en' ? 'Timezone already pinned' : '该时区已在看板中'
    return
  }
  if (props.pinnedZones.length >= 10) {
    searchHint.value = props.locale === 'en' ? 'Pin up to 10 cities' : '看板最多保存 10 座城市'
    return
  }
  excluded.value.delete(tz)
  emit('add-zone', tz)
  searchQuery.value = ''
  searchHint.value = ''
}

function clearSearch() {
  searchQuery.value = ''
  searchHint.value = ''
}

function handleSearchEnter() {
  const q = searchQuery.value.trim()
  if (!q) return
  if (searchResults.value.length > 0) {
    handleSelectCity(searchResults.value[0].timeZone)
    return
  }
  const resolved = resolveTimeZone(q)
  if (resolved && props.pinnedZones.includes(resolved.timeZone)) {
    searchHint.value = props.locale === 'en' ? 'Timezone already pinned' : '该时区已在看板中'
  } else {
    searchHint.value = props.locale === 'en' ? 'No matching city or IANA timezone' : '未匹配到城市或 IANA 时区'
  }
}

function handleCopySchedule() {
  if (!plannerRows.value.length) return
  const text = formatMeetingScheduleText(plannerRows.value.filter(row => participants.value.includes(row.timeZone)), props.locale)
  emit('copy', text, props.locale === 'en' ? 'Schedule' : '跨时区日程')
}
</script>

<template>
  <div class="world-layout" :class="{ planning }">
    <div class="world-tabs">
      <button type="button" class="btn btn-sm" :aria-pressed="!planning" @click="planning = false">{{ t(locale, 'nav.worldclock') }}</button>
      <button type="button" class="btn btn-sm meeting-toggle" :aria-pressed="planning" @click="planning = true">{{ locale === 'en' ? 'Plan meeting' : '安排会议' }}</button>
    </div>
    <!-- Top Search & Add City Bar -->
    <div class="search-bar-wrap">
      <div class="search-box">
        <AppIcon name="search" :size="14" class="search-icon" />
        <input
          v-model="searchQuery"
          type="text"
          class="input search-input"
          data-testid="world-search-input"
          :placeholder="t(locale, 'world.searchPlaceholder')"
          @input="searchHint = ''"
          @keydown.enter.prevent="handleSearchEnter"
          @keydown.escape="clearSearch"
        />
        <button
          v-if="searchQuery"
          type="button"
          class="clear-btn"
          data-testid="world-search-clear"
          :aria-label="locale === 'en' ? 'Clear search' : '清空搜索'"
          :title="locale === 'en' ? 'Clear' : '清空'"
          @click="clearSearch"
        >
          <AppIcon name="x" :size="13" />
        </button>
      </div>
      <div v-if="searchHint" class="search-hint">{{ searchHint }}</div>

      <div v-if="searchResults.length > 0" class="search-dropdown card">
        <button
          v-for="city in searchResults"
          :key="city.timeZone"
          type="button"
          class="dropdown-item"
          @click="handleSelectCity(city.timeZone)"
        >
          <div>
            <span class="drop-name">{{ locale === 'en' ? city.nameEn : city.nameZh }}</span>
            <span class="drop-region">· {{ locale === 'en' ? city.regionEn : city.regionZh }}</span>
          </div>
          <span class="drop-tz mono">{{ city.timeZone }}</span>
        </button>
      </div>
    </div>

    <!-- Pinned Live World Clock Cards -->
    <section class="clock-grid">
      <article
        v-for="snap in citySnapshots"
        :key="snap.timeZone"
        class="card clock-card"
        :class="{ 'is-local': snap.isLocal }"
      >
        <div class="clock-head">
          <div class="city-info">
            <span class="day-icon" :title="snap.parts.isDaytime ? 'Daytime' : 'Night'">
              {{ snap.parts.isDaytime ? '☀️' : '🌙' }}
            </span>
            <div class="city-titles">
              <div class="city-name-row">
                <span class="city-name">{{ locale === 'en' ? snap.nameEn : snap.nameZh }}</span>
                <span v-if="snap.isLocal" class="local-tag">
                  {{ locale === 'en' ? 'Local' : '本地' }}
                </span>
              </div>
              <div class="city-zone mono">{{ snap.utcOffsetStr }}</div>
            </div>
          </div>

          <div class="card-badges">
            <span class="pill pill-accent mono">{{ snap.relativeOffsetStr }}</span>
            <button
              v-if="pinnedZones.length > 1"
              type="button"
              class="remove-zone-btn"
              :title="locale === 'en' ? 'Unpin' : '移除'"
              @click="emit('remove-zone', snap.timeZone)"
            >
              <AppIcon name="x" :size="12" />
            </button>
          </div>
        </div>

        <div class="clock-time mono">{{ snap.parts.timeStr }}</div>

        <div class="clock-foot">
          <span class="mono">{{ snap.parts.dateStr }} · {{ snap.parts.weekday }}</span>
          <span
            class="pill"
            :class="
              snap.parts.workStatus === 'work'
                ? 'pill-ok'
                : snap.parts.workStatus === 'edge'
                  ? 'pill-warn'
                  : 'pill-neutral'
            "
          >
            {{
              snap.parts.workStatus === 'work'
                ? locale === 'en' ? 'Work' : '工作'
                : snap.parts.workStatus === 'edge'
                  ? locale === 'en' ? 'Flex' : '弹性'
                  : locale === 'en' ? 'Night' : '夜间'
            }}
          </span>
        </div>
      </article>
    </section>

    <!-- Cross-Timezone Interactive Meeting Planner Slider -->
    <section class="card planner-card">
      <div class="planner-head">
        <div class="planner-title-wrap">
          <h3 class="section-title">{{ t(locale, 'world.meetingPlanner') }}</h3>
          <div class="legend-pills">
            <span class="legend-item"><i class="lg-dot ok" />{{ t(locale, 'world.workHours') }}</span>
            <span class="legend-item"><i class="lg-dot warn" />{{ t(locale, 'world.edgeHours') }}</span>
            <span class="legend-item"><i class="lg-dot night" />{{ t(locale, 'world.nightHours') }}</span>
          </div>
        </div>

        <button
          type="button"
          class="btn btn-sm btn-primary"
          data-testid="copy-schedule-btn"
          :disabled="!plannerRows.length"
          @click="handleCopySchedule"
        >
          <AppIcon name="copy" :size="12" />
          {{ t(locale, 'world.copySchedule') }} ({{ participants.length }})
        </button>
      </div>

      <div class="slider-bar">
        <select v-model="refZone" class="select ref-select" :aria-label="locale === 'en' ? 'Reference city' : '参考城市'">
          <option v-for="snap in citySnapshots" :key="snap.timeZone" :value="snap.timeZone">
            {{ locale === 'en' ? snap.nameEn : snap.nameZh }}
          </option>
        </select>
        <input v-model="meetingDate" class="input meeting-date" type="date" min="0001-01-01" max="9999-12-31" :aria-label="locale === 'en' ? 'Meeting date' : '会议日期'">
        <input v-model="meetingTime" class="input meeting-time" type="time" :aria-label="locale === 'en' ? 'Local meeting time' : '当地会议时间'">
        <input
          v-model.number="sliderMinutes"
          type="range"
          min="0"
          max="1439"
          step="1"
          class="meeting-slider"
          data-testid="meeting-slider"
          :aria-label="locale === 'en' ? 'Meeting time' : '调整会议时间'"
          :aria-valuetext="meetingTime"
        >
      </div>
      <p v-if="!options" class="time-status" role="alert">{{ locale === 'en' ? 'Enter a valid date and time.' : '请填写有效的日期和时间。' }}</p>
      <p v-else-if="!options.length" class="time-status" role="alert">{{ locale === 'en' ? 'This time does not exist in the reference city. Pick another time.' : '参考城市跳过了这个时刻，请重新选择。' }}</p>
      <div v-else-if="options.length > 1" class="time-status" role="group" :aria-label="locale === 'en' ? 'UTC offset' : 'UTC 偏移'">
        {{ locale === 'en' ? 'Time occurs twice. Choose an offset' : '该时间出现两次，请选择偏移' }}
        <button
          v-for="time in options" :key="time.toISOString()" type="button" class="btn btn-sm"
          :aria-pressed="chosenInstant === time.toISOString()" @click="chosenInstant = time.toISOString()"
        >
          {{ formatUtcOffset(getUtcOffsetMinutes(time, effectiveRefZone)) }}
        </button>
      </div>
      <div v-if="meetingDate" class="common-slots">
        <span>{{ locale === 'en' ? 'Shared hours · 30 min' : '共同工作时段 · 30 分钟' }}</span>
        <span v-if="!slots.length">{{ locale === 'en' ? 'No overlap' : '无交集' }}</span>
        <button
          v-for="slot in slots" :key="slot" type="button" class="btn btn-sm mono"
          :aria-pressed="meetingTime === slot" @click="meetingTime = slot"
        >
          {{ slot }}
        </button>
      </div>

      <div class="planner-rows">
        <div
          v-for="row in plannerRows"
          :key="row.timeZone"
          class="planner-row"
        >
          <input
            type="checkbox"
            class="participate"
            :aria-label="(locale === 'en' ? 'Include ' + row.nameEn : '参会城市 ' + row.nameZh)"
            :checked="participants.includes(row.timeZone)"
            :disabled="row.timeZone === effectiveRefZone"
            @change="toggleZone(row.timeZone)"
          >
          <div class="planner-city">
            <span class="p-name">{{ locale === 'en' ? row.nameEn : row.nameZh }}</span>
            <span class="p-tz mono">{{ row.utcOffsetStr }}</span>
          </div>

          <div class="hour-track">
            <div
              class="hour-marker"
              :class="`status-${row.workStatus}`"
              :style="{ left: `${((row.hour * 60 + row.minute) / 1440) * 100}%` }"
            />
          </div>

          <div class="planner-result">
            <span
              class="pill mono"
              :class="
                row.workStatus === 'work'
                  ? 'pill-ok'
                  : row.workStatus === 'edge'
                    ? 'pill-warn'
                    : 'pill-neutral'
              "
            >
              {{ row.hmStr }}
              <template v-if="row.dayDelta"> {{ row.dayDelta > 0 ? '+' : '' }}{{ row.dayDelta }}d</template>
            </span>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.world-layout {
  display: flex;
  flex-direction: column;
  gap: 10px;
  height: 100%;
  min-height: 0;
  overflow-y: auto;
}

.search-bar-wrap {
  position: relative;
  flex-shrink: 0;
}

.search-box {
  position: relative;
  display: flex;
  align-items: center;
}

.search-icon {
  position: absolute;
  left: 10px;
  color: var(--text-muted);
  pointer-events: none;
}

.search-input {
  width: 100%;
  padding-left: 32px;
  padding-right: 30px;
}

.clear-btn {
  position: absolute;
  right: 6px;
  color: var(--text-muted);
  width: 20px;
  height: 20px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background 0.14s, color 0.14s;
}

.clear-btn:hover {
  background: var(--bg-hover);
  color: var(--text-primary);
}

.search-hint {
  margin-top: 4px;
  font-size: 11px;
  color: var(--warn-text);
}

.search-dropdown {
  position: absolute;
  top: 34px;
  left: 0;
  right: 0;
  z-index: 20;
  padding: 4px;
  box-shadow: var(--shadow-md);
}

.dropdown-item {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 7px 9px;
  border-radius: 6px;
  font-size: 12px;
  text-align: left;
}

.dropdown-item:hover {
  background: var(--bg-hover);
}

.drop-name {
  font-weight: 600;
}

.drop-region {
  color: var(--text-muted);
  margin-left: 4px;
}

.drop-tz {
  font-size: 11px;
  color: var(--text-muted);
}

.clock-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 8px;
  flex-shrink: 0;
}

.clock-card {
  padding: 8px 10px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.clock-card.is-local {
  border-color: var(--accent);
  box-shadow: 0 0 0 1px var(--accent-soft), var(--shadow-sm);
}

.city-name-row {
  display: flex;
  align-items: center;
  gap: 5px;
  min-width: 0;
}

.local-tag {
  padding: 0 5px;
  border-radius: 4px;
  background: var(--accent-soft);
  color: var(--accent);
  font-size: 9.5px;
  font-weight: 700;
  flex-shrink: 0;
}

.clock-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 6px;
}

.city-info {
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
}

.day-icon {
  font-size: 14px;
  line-height: 1;
}

.city-titles {
  min-width: 0;
}

.city-name {
  font-size: 12.5px;
  font-weight: 700;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.city-zone {
  font-size: 10.5px;
  color: var(--text-muted);
}

.card-badges {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  flex-shrink: 0;
}

.remove-zone-btn {
  width: 18px;
  height: 18px;
  border-radius: 4px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
}

.remove-zone-btn:hover {
  background: var(--bg-hover);
  color: var(--err-text);
}

.clock-time {
  font-size: 20px;
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.1;
}

.clock-foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 4px;
  font-size: 10.5px;
  color: var(--text-muted);
}

.planner-card {
  flex: 1 0 auto;
  min-height: 170px;
  padding: 10px 13px;
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.planner-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.planner-title-wrap {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.legend-pills {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 10.5px;
  color: var(--text-muted);
}

.legend-item {
  display: inline-flex;
  align-items: center;
  gap: 4px;
}

.lg-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  display: inline-block;
}

.lg-dot.ok {
  background: #10b981;
}

.lg-dot.warn {
  background: #f59e0b;
}

.lg-dot.night {
  background: #64748b;
}

.slider-bar {
  display: grid;
  grid-template-columns: minmax(80px, 1fr) 140px 104px minmax(100px, 2fr);
  align-items: center;
  gap: 8px;
  padding: 6px 8px;
  border-radius: 8px;
  background: var(--bg-subtle);
  border: 1px solid var(--border);
}

.slider-bar > * { min-width: 0; width: 100%; font-size: 12px; }
.slider-bar .input, .slider-bar .select { height: 30px; padding: 3px 5px; }
.meeting-slider { accent-color: var(--accent); margin: 0; }
.common-slots, .time-status { display: flex; align-items: center; gap: 6px; font-size: 12px; line-height: 1.5; }
.common-slots { flex-wrap: wrap; flex-shrink: 0; white-space: nowrap; color: var(--text-secondary); }
.common-slots > * { flex: none; }
.time-status { flex-wrap: wrap; color: var(--text-primary); margin: 0; }
.world-layout button[aria-pressed="true"] { background: var(--accent); color: var(--accent-text); }

.planner-rows {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.planner-row {
  display: grid;
  grid-template-columns: 16px 140px minmax(0, 1fr) 82px;
  align-items: center;
  gap: 10px;
  padding: 2px 2px;
}

.planner-city {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.p-name {
  font-size: 12px;
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.p-tz {
  font-size: 10px;
  color: var(--text-muted);
}

.hour-track {
  position: relative;
  height: 8px;
  border-radius: 999px;
  background: linear-gradient(
    90deg,
    rgba(100, 116, 139, 0.25) 0%,
    rgba(100, 116, 139, 0.25) 29%,
    rgba(245, 158, 11, 0.35) 29%,
    rgba(245, 158, 11, 0.35) 37.5%,
    rgba(16, 185, 129, 0.4) 37.5%,
    rgba(16, 185, 129, 0.4) 75%,
    rgba(245, 158, 11, 0.35) 75%,
    rgba(245, 158, 11, 0.35) 91.5%,
    rgba(100, 116, 139, 0.25) 91.5%,
    rgba(100, 116, 139, 0.25) 100%
  );
}

.hour-marker {
  position: absolute;
  top: 50%;
  width: 11px;
  height: 11px;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  border: 2px solid var(--bg-panel);
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.25);
}

.hour-marker.status-work {
  background: #10b981;
}

.hour-marker.status-edge {
  background: #f59e0b;
}

.hour-marker.status-night {
  background: #64748b;
}

.planner-result {
  display: flex;
  justify-content: flex-end;
}

.participate { margin: 0; width: 15px; height: 15px; accent-color: var(--accent); }
.world-tabs { display: none; }
@media (max-width: 700px) {
  .world-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .planning .clock-grid, .planning .search-bar-wrap, .world-layout:not(.planning) .planner-card { display: none; }
  .clock-grid {
    grid-template-columns: 1fr;
  }
  .slider-bar { grid-template-columns: minmax(0, 1fr) 132px 90px; gap: 6px; }
  .meeting-slider { grid-column: 1 / -1; height: 26px; }
  .planner-card { padding: 9px; }
  .planner-head { flex-wrap: wrap; }
  .planner-row {
    grid-template-columns: 16px 98px minmax(0, 1fr) 74px;
    gap: 6px;
  }
  .legend-pills {
    display: none;
  }
}
@media (max-width: 440px) {
  .slider-bar { grid-template-columns: 1fr 1fr; }
  .meeting-date { grid-column: 1 / -1; grid-row: 1; }
}
</style>
