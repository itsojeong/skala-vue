<script setup>
import { computed, ref, watch, watchEffect } from 'vue'

/* =========================================================
  1. 배열 렌더링 (v-for)
  - 기본 제공 3개 도시 + 5. 본인만의 데이터 2개(제주, 인천) 추가
========================================================= */
const weatherList = ref([
  { id: 'city_01', name: '서울', temp: 28, status: '맑음' },
  { id: 'city_02', name: '수원', temp: 24, status: '비' },
  { id: 'city_03', name: '부산', temp: 26, status: '구름' },
  // ↓ 5. 본인만의 데이터 추가
  { id: 'city_04', name: '제주', temp: 30, status: '맑음' },
  { id: 'city_05', name: '인천', temp: 22, status: '흐림' },
])

const searchQuery = ref('')
const selectedCityInfo = ref('카드를 클릭하거나 검색해 보세요.')

const filteredWeatherList = computed(() => {
  const query = searchQuery.value.trim().toLowerCase()

  if (!query) return weatherList.value

  return weatherList.value.filter((city) => city.name.toLowerCase().includes(query))
})

/* =========================================================
  4. 이벤트 및 수식어
  - 카드 클릭 → 상태바에 "{도시}이 선택되었습니다." 표기
========================================================= */
function selectCity(cityName) {
  selectedCityInfo.value = `${cityName}이 선택되었습니다.`
}

// 상세보기 버튼 클릭 → 버블링 없이(@click.stop) alert만 표시
function showDetail(cityName, status) {
  window.alert(`${cityName}의 현재 날씨는 [${status}] 상태입니다.`)
}

watch(selectedCityInfo, (newInfo) => {
  console.log(`[watch 감지] 상태 바 문구가 업데이트되었습니다 -> ${newInfo}`)
})

watchEffect(() => {
  console.log(
    `[watchEffect 자동 호출] 현재 검색어 '${searchQuery.value}'에 매칭되는 날씨 데이터를 필터링합니다.`,
  )

  if (searchQuery.value.trim() && filteredWeatherList.value.length === 0) {
    console.log(`[watchEffect 자동 호출] '${searchQuery.value}' 검색 결과가 없습니다.`)
  }
})
</script>

<template>
  <div class="dashboard-wrapper">
    <h1>🌤️ 과제 1: 날씨 (Mockup)</h1>

    <section class="search-box">
      <h2>🔍 도시 검색</h2>
      <input type="text" :value="searchQuery" placeholder="검색할 도시 이름 입력" @input="searchQuery = $event.target.value" />
      <p>검색 중인 도시: <strong>{{ searchQuery }}</strong></p>
    </section>

    <section class="list-box">
      <h2>📍 지역별 날씨 현황</h2>
      <article v-for="item in filteredWeatherList" :key="item.id" class="weather-card" @click="selectCity(item.name)">
        <div class="weather-card__header">
          <h3>{{ item.name }} ({{ item.status }})</h3>
          <button class="detail-btn" @click.stop="showDetail(item.name, item.status)">상세보기</button>
        </div>
        <p>현재 기온: {{ item.temp }}℃</p>
        <span v-if="item.temp >= 25" class="badge badge--hot">🔥 더움 (25도 이상)</span>
        <span v-else class="badge badge--cool">❄️ 선선함 (25도 미만)</span>
      </article>ls
      <p v-if="searchQuery && filteredWeatherList.length === 0" class="empty-result">
        검색어와 일치하는 도시가 없습니다.
      </p>
    </section>

    <p class="status-bar">{{ selectedCityInfo }}</p>
  </div>
</template>

<style scoped>
.dashboard-wrapper {
  width: min(100%, 540px);
  margin: 0 auto;
  padding: 26px 36px 48px;
  background: #ffffff;
  box-shadow: 0 0 0 1px rgba(32, 52, 66, 0.04), 0 18px 40px rgba(32, 52, 66, 0.08);
}

.dashboard-wrapper > h1 { margin-bottom: 24px; padding-bottom: 20px; border-bottom: 1px solid #dce4e8; color: #21384b; font-size: 21px; font-weight: 800; }
.dashboard-wrapper section { margin-bottom: 14px; padding: 14px; border: 1px solid #dbe4e8; border-radius: 7px; background: #f6f8f9; }
.dashboard-wrapper h2 { margin-bottom: 8px; color: #294960; font-size: 15px; font-weight: 700; }
.search-box input { width: 100%; padding: 5px 9px; border: 1px solid #9baab4; border-radius: 0; outline: 0; background: #fff; color: #294960; font-size: 12px; }
.search-box input:focus { border-color: #d66f4a; box-shadow: 0 0 0 2px rgba(214, 111, 74, 0.14); }
.search-box p { margin-top: 2px; color: #496172; font-size: 12px; }
.search-box strong { color: #d66f4a; }
.weather-card { margin: 8px 0; padding: 10px; border: 1px solid #d4dfe4; border-radius: 6px; background: #fff; cursor: pointer; }
.weather-card:hover { border-color: #c48368; box-shadow: 0 3px 10px rgba(32, 52, 66, 0.08); }
.weather-card__header { display: flex; justify-content: space-between; align-items: center; }
.weather-card h3, .weather-card p { color: #405d70; font-size: 12px; }
.detail-btn { padding: 6px 9px; border: 1px solid #8999a3; border-radius: 0; background: #f8fafb; color: #304b5c; cursor: pointer; font-size: 11px; }
.detail-btn:hover { border-color: #d66f4a; color: #d66f4a; }
.badge { display: inline-block; margin-top: 4px; padding: 4px 9px; border-radius: 4px; color: #fff; font-size: 11px; font-weight: 700; }
.badge--hot { background: #e87568; }
.badge--cool { background: #55a9d8; }
.status-bar { padding: 10px; border-radius: 6px; background: #e3f4e9; color: #238553; text-align: center; font-size: 12px; font-weight: 700; }

</style>
