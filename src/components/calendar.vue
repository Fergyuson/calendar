<script>
export default {
  name: 'Calendar',
  props: {
    initialDate: {
      type: String,
      default: ''
    },
    locale: {
      type: String,
      default: 'ru'
    }
  },
  data() {
    let date = this.initialDate ? new Date(this.initialDate) : new Date();
    if (isNaN(date.getTime())) date = new Date();
    return {
      currentMonth: date.getMonth(),
      currentYear: date.getFullYear(),
      selectedDate: date,
      today: new Date(),
      lang: this.locale,
      weekDaysData: {
        ru: ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'],
        en: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
      },
      monthNamesData: {
        ru: [
          'Январь', 'Февраль', 'Март', 'Апрель',
          'Май', 'Июнь', 'Июль', 'Август',
          'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'
        ],
        en: [
          'January', 'February', 'March', 'April',
          'May', 'June', 'July', 'August',
          'September', 'October', 'November', 'December'
        ]
      }
    }
  },
  computed: {
    weekDays() {
      return this.weekDaysData[this.lang]
    },
    monthNames() {
      return this.monthNamesData[this.lang]
    },
    calendarDays() {
      return this.generateCalendar()
    },
    formattedSelectedDate() {
      if (!this.selectedDate) return '';
      const y = this.selectedDate.getFullYear();
      const m = (this.selectedDate.getMonth() + 1).toString().padStart(2, '0');
      const d = this.selectedDate.getDate().toString().padStart(2, '0');
      return `${y}-${m}-${d}`;
    }
  },
  methods: {
    generateCalendar() {
      const firstDayOfMonth = new Date(this.currentYear, this.currentMonth, 1)
      const lastDayOfMonth = new Date(this.currentYear, this.currentMonth + 1, 0)
      let startDay = firstDayOfMonth.getDay()
      startDay = (startDay + 6) % 7

      const days = []

      for (let i = 0; i < startDay; i++) {
        const date = new Date(
            this.currentYear,
            this.currentMonth,
            -(startDay - i - 1)
        )
        days.push({
          date,
          currentMonth: false,
          isToday: this.isToday(date),
          isSelected: this.isSelected(date)
        })
      }

      for (let d = 1; d <= lastDayOfMonth.getDate(); d++) {
        const date = new Date(this.currentYear, this.currentMonth, d)
        days.push({
          date,
          currentMonth: true,
          isToday: this.isToday(date),
          isSelected: this.isSelected(date)
        })
      }

      while (days.length % 7 !== 0) {
        const date = new Date(this.currentYear, this.currentMonth + 1, days.length - lastDayOfMonth.getDate() - startDay + 1)
        days.push({
          date,
          currentMonth: false,
          isToday: this.isToday(date),
          isSelected: this.isSelected(date)
        })
      }

      return days
    },
    isToday(date) {
      return (
          date.getDate() === this.today.getDate() &&
          date.getMonth() === this.today.getMonth() &&
          date.getFullYear() === this.today.getFullYear()
      )
    },
    isSelected(date) {
      if (!this.selectedDate) return false
      return (
          date.getDate() === this.selectedDate.getDate() &&
          date.getMonth() === this.selectedDate.getMonth() &&
          date.getFullYear() === this.selectedDate.getFullYear()
      )
    },
    prevMonth() {
      if (this.currentMonth === 0) {
        this.currentMonth = 11
        this.currentYear -= 1
      } else {
        this.currentMonth -= 1
      }
    },
    nextMonth() {
      if (this.currentMonth === 11) {
        this.currentMonth = 0
        this.currentYear += 1
      } else {
        this.currentMonth += 1
      }
    },
    selectDate(day) {
      if (!day.currentMonth) {
        const date = day.date
        this.currentMonth = date.getMonth()
        this.currentYear = date.getFullYear()
      }
      this.selectedDate = day.date
    }
  }
}
</script>


<template>
<div class="calendar-wrapper">

  <div class="calendar-container">
    <div>
      <select v-model="lang" style=" border: none;">
        <option value="ru">Ru</option>
        <option value="en">En</option>
      </select>
    </div>
    <div class="calendar-header">
      <button @click="prevMonth">&#9664;</button>
      <span>{{ monthNames[currentMonth] }} {{ currentYear }}</span>
      <button @click="nextMonth">&#9654;</button>
    </div>
    <div class="calendar-grid">
      <div class="calendar-weekdays">
        <div v-for="wday in weekDays" :key="wday">{{ wday }}</div>
      </div>
      <div class="calendar-days">
        <div
            v-for="(day, idx) in calendarDays"
            :key="idx"
            :class="{
          'not-current-month': !day.currentMonth,
          'today': day.isToday,
          'selected': day.isSelected
        }"
            @click="selectDate(day)"
        >
          {{ day.date.getDate() }}
        </div>
      </div>
    </div>

  </div>
  <input
      class="input"
      type="text"
      :value="formattedSelectedDate"
      readonly
  >
</div>

</template>

<style scoped>
.calendar-wrapper {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  padding-bottom: 10px;
  border-bottom: #bbbbbb solid 1px;
}
.calendar-container {
  border: #bbbbbb solid 1px;
  max-width: 25em;
  display: grid;
  padding: 1rem;
}
.calendar-days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
}
.calendar-days > div {
  width: 32px;
  height: 32px;
  line-height: 32px;
  text-align: center;
  cursor: pointer;

  margin: 2px;
  display: inline-block;
}
.calendar-days > div.today {
  border: #20d0ef solid 1px;
}
.calendar-days > div.selected {
  background: #3867d6;
  color: #fff;
}
.calendar-days > div.not-current-month {
  color: #bbb;
  opacity: 0.6;
}
.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 8px 0;
}
.calendar-weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
}
.calendar-days > div,
.calendar-weekdays > div {
  width: 32px;
  height: 32px;
  line-height: 32px;
  text-align: center;
  margin: 2px auto;
  font-size: 14px;
}
.calendar-days > div.not-current-month {
  color: #bbb;
  opacity: 0.6;
}
.calendar-header button {
  background: none;
  border: none;
  font-size: 18px;
  cursor: pointer;
  padding: 0 10px;
  transition: color 0.2s;
}
.calendar-header button:hover {
  color: #3867d6;
}
.input {
  padding: 4px 8px;
  font-size: 15px;
}
</style>