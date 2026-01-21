<template>
  <div class="device">
    <!-- ===== EQUALIZER (ON TOP) ===== -->
    <div class="eq">
      <div class="sliders">
        <div class="band" v-for="(b, i) in bands" :key="i">
          <div class="dot"></div>

          <div class="track">
            <div class="line" :style="{ bottom: b.value + '%' }"></div>

            <input
              class="range"
              type="range"
              min="0"
              max="100"
              v-model.number="b.value"
            />
          </div>

          <div class="freq">{{ b.label }}</div>
          <div class="num">{{ b.value }}</div>
        </div>
      </div>
    </div>

    <!-- ===== 4 DESIGNS (UNDER EQ) ===== -->
    <div class="designs">
      <!-- Screen -->
      <div class="box screen">
        <div class="inner">
          <div class="wave"></div>
        </div>
      </div>

      <!-- Cassette -->
      <div class="box cassette">
        <div class="inner purple">
          <div class="cassTop">
            <div class="hole"></div>
            <div class="hole"></div>
          </div>
          <div class="cassMid">
            <div class="smallWindow"></div>
          </div>
          <div class="cassReels">
            <div class="reel"></div>
            <div class="reel"></div>
          </div>
          <div class="cassDots">
            <span v-for="n in 4" :key="n" class="dotS"></span>
          </div>
        </div>
      </div>

      <!-- Speakers -->
      <div class="box speakers">
        <div class="spk"></div>
        <div class="spk"></div>
      </div>

      <!-- Buttons + LEDs + strip + knob -->
      <div class="box controls">
        <div class="ledRow">
          <div class="led" v-for="(l, i) in leds" :key="i" :class="{ on: l.on }"></div>
        </div>

        <div class="strip">
          <span>SOUND</span>
          <span>MASTER DATA</span>
        </div>

        <div class="btnRow">
          <button
            class="cbtn"
            v-for="(btn, i) in buttons"
            :key="i"
            :style="{ background: btn.color }"
            @click="toggleLed(i)"
          ></button>

          <div class="knobWrap">
            <div
              class="knob"
              :style="{ transform: 'rotate(' + (-120 + (knobValue * 240) / 100) + 'deg)' }"
            >
              <div class="mark"></div>
            </div>

            <input
              class="knobRange"
              type="range"
              min="0"
              max="100"
              v-model.number="knobValue"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue' // Reactive variables

// Equalizer sliders (visual only)
const bands = ref([
  { label: '32', value: 8 },
  { label: '64', value: 32 },
  { label: '125', value: 42 },
  { label: '250', value: 62 },
  { label: '500', value: 48 },
  { label: '1k', value: 54 },
  { label: '2k', value: 74 },
  { label: '4k', value: 69 },
  { label: '8k', value: 77 },
  { label: '16k', value: 66 }
])

// LEDs (visual only)
const leds = ref([{ on: true }, { on: true }, { on: true }, { on: false }])

// Colored buttons (visual only)
const buttons = ref([
  { color: '#D9D36A' },
  { color: '#D86A5F' },
  { color: '#5E7CCB' },
  { color: '#4C7B56' }
])

// Knob (visual only)
const knobValue = ref(45)

// Toggle an LED when pressing a button (visual feedback only)
function toggleLed(i) {
  const idx = i % leds.value.length
  leds.value[idx].on = !leds.value[idx].on
}
</script>

<style scoped>
/* Page device */
.device {
  width: min(1100px, 96vw);
  margin: 18px auto;
  padding: 18px;
  background: #efefef;
  border-radius: 18px;
  box-shadow: 0 14px 30px rgba(0, 0, 0, 0.18);
}

/* ===== EQ ===== */
.eq {
  padding: 16px 12px 10px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.4);
  box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.08);
}

.sliders {
  display: flex;
  justify-content: space-between;
  gap: 14px;
}

.band {
  width: 70px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.dot {
  width: 10px;
  height: 10px;
  background: #2a2a2a;
  border-radius: 50%;
  margin-bottom: 10px;
}

.track {
  position: relative;
  width: 18px;
  height: 300px;
  border-radius: 14px;
  background: #0f0f0f;
  overflow: hidden;
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.09);
}

.line {
  position: absolute;
  left: 0;
  width: 100%;
  height: 4px;
  background: #efefef;
}

.range {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 300px;
  height: 18px;
  transform: translate(-50%, -50%) rotate(-90deg);
  background: transparent;
  -webkit-appearance: none;
  appearance: none;
}

.range::-webkit-slider-runnable-track {
  height: 18px;
  background: transparent;
}

.range::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 26px;
  height: 26px;
  background: #ececec;
  border-radius: 50%;
  border: 1px solid rgba(0, 0, 0, 0.12);
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.35);
  cursor: pointer;
}

.freq {
  margin-top: 10px;
  font-size: 16px;
  color: #6f6f6f;
}

.num {
  margin-top: 4px;
  font-size: 14px;
  color: #3e3e3e;
}

/* ===== DESIGNS GRID ===== */
.designs {
  margin-top: 14px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
}

.box {
  background: rgba(255, 255, 255, 0.4);
  border-radius: 16px;
  padding: 12px;
  box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.08);
}

.inner {
  border-radius: 16px;
  background: #f7f7f7;
  padding: 12px;
  box-shadow: inset 0 0 0 2px rgba(0, 0, 0, 0.07);
}

/* Screen */
.screen .inner {
  height: 190px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.wave {
  width: 95%;
  height: 140px;
  border-radius: 16px;
  background: #0b0b0b;
  position: relative;
  overflow: hidden;
}

.wave::after {
  content: '';
  position: absolute;
  left: 0;
  right: 0;
  top: 55%;
  height: 3px;
  background: #63d39a;
  transform: translateY(-50%);
  box-shadow: 0 0 14px rgba(99, 211, 154, 0.6);
  clip-path: polygon(
    0% 60%, 10% 40%, 20% 70%, 30% 45%, 40% 75%,
    50% 50%, 60% 65%, 70% 35%, 80% 70%, 90% 45%, 100% 60%
  );
}

/* Cassette */
.purple {
  height: 190px;
  background: #6c5aa6;
  position: relative;
}

.cassTop {
  display: flex;
  justify-content: space-between;
  padding: 4px 8px 0;
}

.hole {
  width: 26px;
  height: 18px;
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.35);
}

.cassMid {
  display: flex;
  justify-content: center;
  margin-top: 18px;
}

.smallWindow {
  width: 70px;
  height: 26px;
  border-radius: 6px;
  background: rgba(0, 0, 0, 0.35);
}

.cassReels {
  margin-top: 22px;
  display: flex;
  justify-content: space-evenly;
}

.reel {
  width: 58px;
  height: 58px;
  border-radius: 50%;
  background: rgba(0, 0, 0, 0.25);
  box-shadow: inset 0 0 0 6px rgba(255, 255, 255, 0.08);
}

.cassDots {
  position: absolute;
  bottom: 12px;
  left: 16px;
  display: flex;
  gap: 10px;
}

.dotS {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(0, 0, 0, 0.25);
}

/* Speakers */
.speakers {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 14px;
  height: 214px;
}

.spk {
  width: 170px;
  height: 170px;
  border-radius: 50%;
  background: #f7f7f7;
  box-shadow: inset 0 0 0 2px rgba(0, 0, 0, 0.08);
  background-image: radial-gradient(circle, rgba(0, 0, 0, 0.78) 3px, transparent 3px);
  background-size: 16px 16px;
  background-position: 8px 8px;
}

/* Controls */
.controls .inner {
  height: 190px;
}

.ledRow {
  display: flex;
  gap: 8px;
  padding-left: 6px;
}

.led {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(120, 0, 0, 0.35);
  box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.2);
}

.led.on {
  background: rgba(180, 20, 20, 0.85);
}

.strip {
  margin-top: 10px;
  height: 26px;
  border-radius: 10px;
  background: #f1f1f1;
  box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.16);
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 12px;
  letter-spacing: 1px;
  font-size: 12px;
  color: rgba(0, 0, 0, 0.6);
}

.btnRow {
  margin-top: 14px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}

.cbtn {
  width: 46px;
  height: 38px;
  border: none;
  border-radius: 8px;
  box-shadow: 0 8px 14px rgba(0, 0, 0, 0.16), inset 0 0 0 1px rgba(0, 0, 0, 0.15);
  cursor: pointer;
}

.knobWrap {
  position: relative;
  width: 64px;
  height: 64px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.knob {
  width: 58px;
  height: 58px;
  border-radius: 50%;
  background: #202020;
  box-shadow: inset 0 0 0 2px rgba(255, 255, 255, 0.08), 0 10px 18px rgba(0, 0, 0, 0.2);
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

.mark {
  margin-top: 7px;
  width: 8px;
  height: 14px;
  border-radius: 6px;
  background: #f1f1f1;
}

.knobRange {
  position: absolute;
  inset: 0;
  opacity: 0;
  cursor: pointer;
}
</style>
