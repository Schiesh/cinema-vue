<template>
  <div>
    <PlayWeekChart
      v-if="selectedWeek"
      :play-week="selectedWeek"
      @back="selectedWeek = null"
      @message="$emit('message', $event)"
    />
    <PlayWeekList
      v-else
      @select="selectedWeek = $event"
      @message="$emit('message', $event)"
    />
  </div>
</template>

<script>
import PlayWeekList from "./booking/PlayWeekList.vue"
import PlayWeekChart from "./booking/PlayWeekChart.vue"

export default {
  name: "BookingTab",
  components: { PlayWeekList, PlayWeekChart },
  emits: ["message"],

  data() {
    return {
      selectedWeek: null,
    }
  },
}
</script>
