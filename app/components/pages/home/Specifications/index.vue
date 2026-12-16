<template>
  <Container class="spec-section">
    <div class="section-header">
      <div class="badge-spec">
        <span class="status-dot" />
        Hardware Architecture & Anatomy
      </div>
      <div class="title-row">
        <h2 class="main-title">硬體規格與構造剖析</h2>
        <h3 class="sub-title">Technical Specifications — LUPA Pro Max</h3>
      </div>
      <p class="section-desc">
        採用高規格西伯利亞狼族流線型骨架，搭載選擇性聲學過濾雷達與高扭力四足驅動系統
      </p>
    </div>

    <!-- 構造剖析圖 (Callout Diagram) -->
    <div class="diagram-wrapper">
      <!-- 左側標註欄 (01 ~ 03) -->
      <div class="callout-col left-col">
        <div
          v-for="item in leftSpecs"
          :key="item.id"
          class="callout-box"
          :class="{ 'is-active': activeId === item.id }"
          @mouseenter="activeId = item.id"
          @mouseleave="activeId = null"
        >
          <div class="callout-header">
            <span class="spec-code">PART {{ item.id }}</span>
            <h4 class="spec-title">{{ item.title }}</h4>
          </div>
          <p class="spec-desc">{{ item.desc }}</p>
          <span class="spec-metric">{{ item.metric }}</span>
        </div>
      </div>

      <!-- Lupa 側面圖與標註引線 -->
      <div class="blueprint-stage">
        <svg
          viewBox="0 0 800 620"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
          class="husky-svg"
          role="img"
          aria-label="哈士奇 Lupa 側面構造與六個部位標註"
        >
          <defs>
            <!-- 科技藍圖背景格線 -->
            <pattern
              id="blueprint-grid"
              width="40"
              height="40"
              patternUnits="userSpaceOnUse"
            >
              <path
                d="M 40 0 L 0 0 0 40"
                fill="none"
                stroke="currentColor"
                stroke-width="0.7"
                class="grid-line"
              />
            </pattern>
          </defs>

          <!-- 背景座標網格與測量尺規 -->
          <rect
            x="40"
            y="40"
            width="720"
            height="540"
            rx="16"
            fill="url(#blueprint-grid)"
            class="grid-bg"
          />
          <line x1="90" y1="530" x2="710" y2="530" class="ground-axis" />
          <text x="95" y="550" class="blueprint-label">AXIS: LATERAL PROFILE // SCALE 1:10</text>
          <text x="585" y="550" class="blueprint-label">MODEL: HUSKY-2025-LUPA</text>

          <g class="hud">
            <path d="M42 78V42H78 M722 42H758V78 M42 542V578H78 M722 578H758V542" />
            <circle cx="400" cy="310" r="238" stroke-dasharray="2 12" opacity=".4" />
            <circle class="scan" cx="400" cy="310" r="246" stroke-dasharray="126 646.83" />
            <path d="M400 51v23 M400 546v23 M144 310h22 M634 310h22" />
          </g>
          <g class="husky-figure">
            <g opacity=".65">
              <path d="M170 151Q159 119 170 83Q176 72 207 128" />
              <path d="M230 366Q226 423 202 486Q199 497 186 501C167 505 165 524 177 525H212Q224 525 227 506L253 435L255 428 M180 524Q179 517 185 513" />
              <path d="M468 351Q476 384 505 416Q510 427 482 492L467 500Q449 505 454 524H496Q507 519 509 500L537 429L539 421 M466 524Q464 515 471 512" />
            </g>

            <!-- 鐮刀尾 -->
            <path d="M592 232C643 202 638 140 586 146L601 136Q577 133 550 152C570 98 642 81 683 131L681 116Q709 144 707 187L716 170Q720 209 697 238L710 231Q680 287 620 290" />
            <path class="detail" d="M602 136Q645 121 665 164L665 146Q690 197 643 238L661 231Q642 252 610 258 M660 124Q681 132 688 160 M590 122Q608 111 628 113" />
            <path d="M108 191Q121 184 155 175C168 170 158 142 209 127Q209 95 232 71C245 59 268 113 264 140Q293 154 317 188L316 176Q339 205 383 210C468 218 547 180 598 238Q634 277 613 345L610 333Q603 364 591 382L590 369Q576 396 609 425Q617 433 612 447L598 495Q598 528 581 528H538C525 526 531 505 550 503Q566 502 570 443C527 407 493 405 472 350C425 356 363 399 302 382Q291 422 292 480Q302 525 282 528H239C225 523 234 503 251 501Q266 499 249 380Q209 355 196 309L193 322Q177 292 184 263L176 271L184 240Q172 242 156 242 M133 236Q125 233 121 223Q106 217 108 191" />
            <g class="detail">
              <path d="M578 388Q533 378 516 343L521 360Q495 332 495 294 M459 315Q429 329 386 328L399 322Q333 333 301 292L303 306Q268 277 258 238L257 258Q243 227 253 202L242 213L250 186Q224 201 196 191" />
              <path d="M268 164L292 193L288 180L310 209 M323 230Q355 247 397 239 M521 269Q555 278 562 318 M201 277Q203 297 217 309L214 296Q232 321 251 326 M188 240Q209 232 229 211Q218 243 193 256" />
              <path d="M220 133Q221 111 235 88Q250 109 253 144L243 134L245 146 M175 163Q176 147 193 138 M144 204h1 M155 208h1 M158 200h1 M146 231L145 239" />
            </g>
            <path d="M181 160Q193 147 208 157 M180 179Q191 157 213 168Q203 188 180 179 M189 169Q186 184 198 180Q204 177 201 166 M111 206Q129 201 128 184 M115 195L120 194 M117 210Q124 225 162 222Q189 218 205 204 M135 223C128 256 157 261 163 222" />
            <circle cx="193" cy="173" r="2" />
            <path d="M249 380L248 359 M302 382Q313 345 302 323 M472 350Q463 325 478 297 M246 527Q244 519 251 515 M260 527Q259 520 265 516 M544 527Q544 519 550 516 M557 527Q558 519 563 517" />
          </g>

          <!-- ==================== 標註引線 (Leader Lines) 與定位錨點 ==================== -->
          <g class="callouts-layer">
            <template v-for="item in allSpecs" :key="item.id">
              <!-- 折線路徑 -->
              <polyline
                :points="item.points"
                class="leader-line"
                :class="{ 'is-active': activeId === item.id }"
              />
              <!-- 終點端點小圓點 -->
              <circle
                :cx="item.endX"
                :cy="item.endY"
                r="3.5"
                class="leader-end-dot"
                :class="{ 'is-active': activeId === item.id }"
              />
              <!-- 狗狗部位上的呼吸外圈與核心錨點 -->
              <g
                class="hotspot-group"
                :class="{ 'is-active': activeId === item.id }"
                @mouseenter="activeId = item.id"
                @mouseleave="activeId = null"
              >
                <circle :cx="item.targetX" :cy="item.targetY" r="12" class="hotspot-pulse" />
                <circle :cx="item.targetX" :cy="item.targetY" r="5" class="hotspot-core" />
              </g>
            </template>
          </g>
        </svg>
      </div>

      <!-- 右側標註欄 (04 ~ 06) -->
      <div class="callout-col right-col">
        <div
          v-for="item in rightSpecs"
          :key="item.id"
          class="callout-box"
          :class="{ 'is-active': activeId === item.id }"
          @mouseenter="activeId = item.id"
          @mouseleave="activeId = null"
        >
          <div class="callout-header">
            <span class="spec-code">PART {{ item.id }}</span>
            <h4 class="spec-title">{{ item.title }}</h4>
          </div>
          <p class="spec-desc">{{ item.desc }}</p>
          <span class="spec-metric">{{ item.metric }}</span>
        </div>
      </div>
    </div>
  </Container>
</template>

<script setup lang="ts">
type SpecCallout = {
  id: string;
  title: string;
  desc: string;
  metric: string;
  targetX: number;
  targetY: number;
  endX: number;
  endY: number;
  points: string;
};

const activeId = ref<string | null>(null);

const leftSpecs: SpecCallout[] = [
  {
    id: "01",
    title: "選擇性聲學過濾立耳",
    desc: "對「洗澡、不准動」具備 100% 物理降噪屏蔽；但對 50 公尺外撕開肉乾包裝袋之高頻聲波擁有毫秒級鎖定能力。",
    metric: "靈敏度：肉乾袋 99.9% / 訓話 0%",
    targetX: 234,
    targetY: 96,
    endX: 20,
    endY: 96,
    points: "234,96 110,96 20,96",
  },
  {
    id: "02",
    title: "高戲劇張力假眉毛與雙眸",
    desc: "自幼長出的招牌雙弧線假眉毛（亦稱黑眼圈），搭配無辜眼神可在闖禍後瞬間瓦解人類 80% 的怒氣值。",
    metric: "公關防禦力：MAX 級豁免光環",
    targetX: 196,
    targetY: 150,
    endX: 20,
    endY: 295,
    points: "196,150 104,150 65,295 20,295",
  },
  {
    id: "03",
    title: "液壓級精密粉碎咬合顎",
    desc: "專為拆解拖鞋、書籍、浴廁掛鏡與羽毛球而生，同時內建挑食雷達，遇普通乾飼料會自動拒絕開啟。",
    metric: "最大咬合對象：全新未拆封監視器",
    targetX: 173,
    targetY: 229,
    endX: 20,
    endY: 480,
    points: "173,229 95,480 20,480",
  },
];

const rightSpecs: SpecCallout[] = [
  {
    id: "04",
    title: "高情緒轉速螺旋槳尾翼",
    desc: "採用黑白雙色高蓬鬆毛量設計，進入全家與藥局巡邏時會自動切換至高頻率搖擺模式，創造極佳公關效益。",
    metric: "擺動頻率：見肉乾可達 300 RPM",
    targetX: 675,
    targetY: 175,
    endX: 780,
    endY: 105,
    points: "675,175 725,105 780,105",
  },
  {
    id: "05",
    title: "飽讀詩書大容量儲能胃袋",
    desc: "除了消化手作肉乾、起司條、鴨脖子與小饅頭外，亦曾物理性收納多本實體書籍與奇亞籽，墨水含量極高。",
    metric: "燃料需求：100% 純肉與特約點心",
    targetX: 425,
    targetY: 315,
    endX: 780,
    endY: 300,
    points: "425,315 640,300 780,300",
  },
  {
    id: "06",
    title: "全地形四足暴衝傳動爪",
    desc: "配備高抓地力肉球與精密前爪機構，兼具公園草皮高速巡航、追逐家貓以及反鎖浴廁門之多用途機能。",
    metric: "驅動模式：全時四輪暴衝 AWD",
    targetX: 272,
    targetY: 515,
    endX: 780,
    endY: 495,
    points: "272,515 620,495 780,495",
  },
];

const allSpecs = computed(() => [...leftSpecs, ...rightSpecs]);
</script>

<style scoped>
.spec-section {
  .section-header {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 40px;

    .badge-spec {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      width: fit-content;
      padding: 4px 12px;
      border-radius: 9999px;
      font-size: 12px;
      font-weight: 500;
      background-color: var(--ui-bg-elevated);
      color: var(--ui-text);
      border: 1px solid var(--ui-border);

      .status-dot {
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background-color: var(--ui-primary);
      }
    }

    .title-row {
      display: flex;
      align-items: baseline;
      gap: 12px;
      flex-wrap: wrap;

      .main-title {
        font-size: 32px;
        font-weight: 700;
        letter-spacing: -0.02em;
        color: var(--ui-text-highlighted);
        margin: 0;
      }

      .sub-title {
        font-family:
          ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
        font-size: 15px;
        font-weight: 500;
        color: var(--ui-secondary);
        text-transform: uppercase;
        letter-spacing: 0.06em;
        margin: 0;
      }
    }

    .section-desc {
      font-size: 15px;
      color: var(--ui-text-muted);
      margin: 0;
    }
  }

  .diagram-wrapper {
    display: grid;
    grid-template-columns: 1fr;
    gap: 24px;
    align-items: center;

    @media (min-width: 1024px) {
      grid-template-columns: 260px 1fr 260px;
      gap: 16px;
    }

    .callout-col {
      display: flex;
      flex-direction: column;
      gap: 20px;

      .callout-box {
        padding: 16px;
        border-radius: 12px;
        background-color: var(--ui-bg);
        border: 1px solid var(--ui-border);
        transition:
          transform 0.25s ease,
          border-color 0.25s ease,
          box-shadow 0.25s ease;
        cursor: pointer;

        &:hover,
        &.is-active {
          transform: translateY(-2px);
          border-color: var(--ui-primary);
          box-shadow: 0 8px 24px -8px color-mix(in srgb, var(--ui-primary) 30%, transparent);

          .spec-code {
            background-color: var(--ui-primary);
            color: var(--ui-bg);
          }
        }

        .callout-header {
          display: flex;
          align-items: center;
          gap: 8px;
          margin-bottom: 8px;

          .spec-code {
            font-family:
              ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
            font-size: 11px;
            font-weight: 700;
            padding: 2px 6px;
            border-radius: 4px;
            color: var(--ui-primary);
            background-color: color-mix(in srgb, var(--ui-primary) 15%, transparent);
            transition: all 0.2s ease;
          }

          .spec-title {
            font-size: 15px;
            font-weight: 700;
            color: var(--ui-text-highlighted);
            margin: 0;
          }
        }

        .spec-desc {
          font-size: 13px;
          line-height: 1.65;
          color: var(--ui-text-muted);
          margin: 0 0 10px 0;
        }

        .spec-metric {
          display: block;
          padding-top: 8px;
          border-top: 1px dashed var(--ui-border);
          font-family:
            ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
          font-size: 11px;
          font-weight: 600;
          color: var(--ui-primary);
        }
      }
    }

    .blueprint-stage {
      width: 100%;
      overflow: hidden;

      .husky-svg {
        width: 100%;
        height: auto;
        display: block;

        .grid-bg {
          color: var(--ui-border);
          opacity: 0.45;
        }

        .ground-axis {
          stroke: var(--ui-border);
          stroke-width: 1.5;
          stroke-dasharray: 6 6;
        }

        .blueprint-label {
          fill: var(--ui-text-dimmed);
          font-family:
            ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
          font-size: 10px;
          letter-spacing: 0.08em;
        }

        .hud {
          stroke: var(--ui-primary);
          stroke-width: 1.6;
          opacity: 0.65;

          .scan {
            filter: drop-shadow(0 0 5px var(--ui-primary));

            @media (prefers-reduced-motion: no-preference) {
              animation: profile-scan 14s linear infinite;
            }
          }
        }

        .husky-figure {
          stroke: var(--ui-text-highlighted);
          stroke-width: 2.8;
          stroke-linejoin: round;
          stroke-linecap: round;

          .detail {
            stroke-width: 1.65;
            opacity: 0.78;
          }
        }

        /* 引線與錨點樣式 */
        .callouts-layer {
          .leader-line {
            fill: none;
            stroke: var(--ui-border-accented, var(--ui-text-dimmed));
            stroke-width: 1.5;
            stroke-dasharray: 4 4;
            transition: all 0.25s ease;

            &.is-active {
              stroke: var(--ui-primary);
              stroke-width: 2.2;
              stroke-dasharray: none;
            }
          }

          .leader-end-dot {
            fill: var(--ui-text-dimmed);
            transition: all 0.25s ease;

            &.is-active {
              fill: var(--ui-primary);
              r: 5;
            }
          }

          .hotspot-group {
            cursor: pointer;
            filter: drop-shadow(0 0 4px var(--ui-primary));

            .hotspot-pulse {
              fill: color-mix(in srgb, var(--ui-primary) 22%, transparent);
              stroke: var(--ui-primary);
              stroke-width: 1;
              opacity: 0.6;
              transition: all 0.25s ease;
            }

            .hotspot-core {
              fill: var(--ui-primary);
              transition: all 0.25s ease;
            }

            &:hover,
            &.is-active {
              .hotspot-pulse {
                r: 16;
                opacity: 1;
                fill: color-mix(in srgb, var(--ui-primary) 35%, transparent);
              }

              .hotspot-core {
                r: 6.5;
              }
            }
          }
        }
      }
    }
  }
}

@keyframes profile-scan {
  to {
    stroke-dashoffset: -772.83;
  }
}
</style>
