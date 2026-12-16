<template>
  <Container class="partners-section">
    <div class="header-group">
      <div class="badge-profile">
        <span class="status-dot" />
        Strategic Alliance
      </div>
      <div class="title-row">
        <h2 class="main-title">戰略合作夥伴</h2>
        <h3 class="sub-title">Strategic Partners</h3>
      </div>
    </div>

    <div class="partner-grid">
      <!-- 標準貴賓：全身跑步 -->
      <div class="partner-card">
        <div class="stage">
          <svg
            class="poodle"
            viewBox="0 0 320 220"
            role="img"
            aria-label="奔跑中的標準貴賓犬"
          >
            <defs>
              <g id="partner-hud">
                <path d="M8 36V10H34 M286 10H312V36 M8 184V210H34 M286 210H312V184" />
                <path opacity=".5" d="M67 72A100 100 0 0 1 160 10 M253 148A100 100 0 0 1 160 210 M4 110H18 M302 110H316" />
                <circle cx="160" cy="110" r="97" stroke-dasharray="1 7" opacity=".32" />
              </g>
              <g id="poodle-front">
                <path d="M200 140L210 158 M214 137L221 157 M215 179L219 189Q239 194 238 184Q238 179 227 177 M231 190Q232 186 229 184" />
                <path d="M205 167Q201 158 211 158Q218 151 224 160Q233 160 230 169Q234 177 225 177Q217 183 212 177Q203 177 205 167Z" />
              </g>
              <g id="poodle-back">
                <path d="M111 132Q114 136 109 141L96 158 M132 129Q132 140 109 158 M98 178L100 190Q120 196 120 186Q119 181 110 180L110 178 M113 191Q115 188 111 185" />
                <path d="M92 168Q88 160 97 158Q103 152 109 158Q119 158 116 167Q121 175 112 177Q106 183 100 178Q89 179 92 168Z" />
              </g>
            </defs>
            <use href="#partner-hud" class="hud" />
            <circle class="hud scan" cx="160" cy="110" r="101" stroke-dasharray="54 263.3" />
            <g class="speed-lines">
              <line x1="20" y1="95" x2="60" y2="95" />
              <line x1="35" y1="120" x2="70" y2="120" />
              <line x1="15" y1="145" x2="50" y2="145" />
            </g>

            <g class="ground">
              <line x1="10" y1="196" x2="310" y2="196" />
            </g>

            <g class="poodle-body">
              <use href="#poodle-back" class="leg leg-back leg-far" />
              <use href="#poodle-front" class="leg leg-front leg-far" />
              <g class="tail">
                <path d="M106 96Q91 89 87 78 M80 79Q84 94 99 102" />
                <path d="M65 66Q56 54 68 48Q71 38 82 43Q94 39 96 51Q106 60 96 68Q97 79 83 78Q70 84 65 66Z" />
                <path class="detail" d="M69 58Q68 51 75 51Q79 45 85 50 M86 68Q92 69 92 62" />
              </g>
              <path d="M133 92Q149 95 167 89 M143 119Q151 118 166 125" />
              <use href="#poodle-front" class="leg leg-front leg-near" />
              <use href="#poodle-back" class="leg leg-back leg-near" />
              <g>
                <path d="M94 114Q88 101 102 97Q107 85 120 90Q132 85 138 98Q150 102 144 114Q150 124 137 127Q134 137 119 132Q108 139 101 128Q86 126 94 114Z" />
                <path d="M183 75Q164 76 166 94Q150 105 164 119Q162 133 179 134Q184 147 200 140Q215 148 222 133Q239 132 236 116Q250 109 241 94Q249 88 244 78" />
                <path d="M265 47Q268 52 277 52L291 53 M298 62Q297 70 283 71 M265 78Q253 82 238 74" />
                <path d="M217 58Q202 57 206 43Q199 31 213 27Q214 14 228 17Q237 6 248 15Q262 10 266 23Q282 25 276 39Q278 50 262 46Q251 54 243 45Q234 55 226 50Z" />
              </g>
              <path d="M292 61Q284 51 299 52Q307 55 297 62Z M253 66Q266 74 286 69L281 73 M265 71C263 92 285 88 280 71" />
              <path d="M249 54Q257 48 263 55Q257 62 249 54Z M255 52Q253 60 260 56" />
              <path class="detail" d="M216 38Q214 31 223 31Q223 22 233 24Q238 18 244 23 M101 111Q102 102 110 103Q113 95 121 99 M181 110Q176 102 186 98 M216 114Q226 114 225 105 M195 126Q199 131 205 125 M121 121Q132 122 133 112 M273 72L273 78" />
              <g class="ear">
                <path d="M241 49Q226 45 214 56Q187 56 185 67Q168 73 180 85Q178 98 193 96Q204 108 214 96Q229 101 231 86Q246 82 241 49Z" />
                <path class="detail" d="M231 54Q219 49 216 61Q202 59 200 70Q191 69 190 79 M213 82Q222 83 222 74" />
              </g>
            </g>
          </svg>
        </div>
        <div class="card-info">
          <div class="info-head">
            <span class="partner-name">標準貴賓</span>
            <span class="partner-tag">Standard Poodle</span>
          </div>
          <span class="partner-role">首席速度顧問 · 遊藝場保全亭駐點</span>
          <p class="partner-desc">
            擁有專業級造型蓬毛與極致敏捷的步伐，負責協助 Lupa 進行晚間巡邏的速度測試與路線規劃。
          </p>
        </div>
      </div>

      <!-- 黃金獵犬：抬頭看肉乾 -->
      <div class="partner-card">
        <div class="stage">
          <svg
            class="golden"
            viewBox="0 0 320 220"
            role="img"
            aria-label="微笑吐舌、抬眼看肉乾的黃金獵犬"
          >
            <use href="#partner-hud" class="hud" />
            <circle class="hud scan" cx="160" cy="110" r="101" stroke-dasharray="54 263.3" />
            <g class="retriever" transform="translate(15 -4) rotate(-12 147 103)">
              <!-- 頭頂、遠側耳與鼻樑 -->
              <path d="M78 55C94 30 121 24 144 28C172 27 188 43 193 61Q201 69 198 82L218 100 M185 47Q213 53 211 92" />
              <path class="detail" d="M99 46Q112 36 132 35 M143 35Q156 35 164 41 M201 64Q205 70 205 81 M157 57Q163 64 161 73" />
              <!-- 近側垂耳 -->
              <path d="M104 60C89 40 67 51 61 73C55 94 37 110 48 138Q48 129 52 126C52 151 72 163 88 146C102 133 94 103 103 79Q107 68 114 65" />
              <path class="detail" d="M90 57Q76 55 69 76C65 90 53 100 54 115 M82 75C80 96 60 109 65 132 M89 99C86 114 92 131 77 141 M74 115Q69 123 72 131" />
              <!-- 眉弓與眼瞼 -->
              <path d="M116 71Q127 59 142 67 M172 65Q181 57 190 65" />
              <g class="eye">
                <path d="M118 84Q131 69 144 86Q133 95 118 84Z M127 79A6.5 6.5 0 1 0 139 80" />
                <circle cx="136" cy="81.5" r="1.6" />
              </g>
              <g class="eye">
                <path d="M174 81Q182 67 192 78Q184 89 174 81Z M180 75A5.3 5.3 0 1 0 190 77" />
                <circle cx="187" cy="77" r="1.3" />
              </g>
              <path class="detail" d="M120 91Q128 97 137 94 M109 86L115 83 M151 103Q160 91 177 91 M174 86L178 90" />
              <!-- 寬口吻與笑線 -->
              <path d="M190 105C190 96 219 95 223 103Q226 113 210 121Q194 119 190 105Z M210 121L210 128C192 147 158 145 132 123Q127 119 123 124 M210 128Q222 124 220 113" />
              <path class="detail" d="M196 107Q202 105 205 112Q200 108 197 110 M220 105Q216 105 215 111 M198 102Q204 100 211 101 M167 118h.5 M176 114h.5 M180 123h.5 M188 119h.5 M147 132Q151 122 158 119" />
              <path d="M130 122Q145 155 173 161 M201 150Q209 142 210 128 M106 116Q114 134 134 142Q146 165 169 167" />
              <g class="tongue">
                <path d="M163 139Q169 144 171 154C176 178 207 172 201 145L198 136" />
                <path class="detail" d="M182 143Q186 149 186 157" />
              </g>
              <!-- 頸胸飾毛 -->
              <path d="M63 152Q58 167 38 177Q51 177 58 173Q51 185 39 190 M87 147Q78 164 67 167Q76 167 83 163Q79 182 61 192 M199 163Q195 178 201 191Q190 185 187 180Q186 199 169 208 M161 181Q160 200 142 212Q145 204 144 198Q132 209 119 209Q123 205 126 198Q106 201 94 186" />
              <path class="detail" d="M101 138C105 150 99 168 89 177 M112 148Q114 173 138 186Q131 187 125 184Q130 193 140 195 M99 164Q100 175 109 181 M146 169Q152 177 156 177 M175 177Q175 188 168 194" />
            </g>

            <!-- 嚮往的肉乾 -->
            <g class="thought">
              <g transform="translate(30 23) rotate(-24 235 17)">
                <path d="M219 11Q232 13 248 9L253 21Q235 25 220 23Z M225 15H236M232 19L246 17 M212 7L208 2 M219 4V-2 M257 14L262 12" />
              </g>
            </g>
          </svg>
        </div>
        <div class="card-info">
          <div class="info-head">
            <span class="partner-name">黃金獵犬</span>
            <span class="partner-tag">Golden Retriever</span>
          </div>
          <span class="partner-role">首席美食評鑑顧問 · 遊藝場保全亭駐點</span>
          <p class="partner-desc">
            嗅覺靈敏、情感豐沛，對肉乾與起司條具備高度熱忱，常於保全大哥開啟零食袋前三秒即進入分泌模式。
          </p>
        </div>
      </div>
    </div>
  </Container>
</template>

<script setup lang="ts"></script>

<style scoped>
.partners-section {
  .header-group {
    display: flex;
    flex-direction: column;
    gap: 12px;
    padding-bottom: 20px;
    margin-bottom: 40px;
    border-bottom: 1px solid var(--ui-border);

    .badge-profile {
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
        font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
        font-size: 16px;
        font-weight: 500;
        color: var(--ui-secondary);
        text-transform: uppercase;
        letter-spacing: 0.05em;
        margin: 0;
      }
    }
  }

  .partner-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 24px;

    @media (min-width: 768px) {
      grid-template-columns: 1fr 1fr;
    }
  }

  .partner-card {
    display: flex;
    flex-direction: column;
    border: 1px solid var(--ui-border);
    border-radius: 16px;
    overflow: hidden;
    background-color: var(--ui-bg);

    .stage {
      display: flex;
      align-items: center;
      justify-content: center;
      height: 260px;
      padding: 16px;
      border-bottom: 1px solid var(--ui-border);
      background-image: radial-gradient(var(--ui-border) 1px, transparent 1px);
      background-size: 16px 16px;

      svg {
        width: 100%;
        max-width: 320px;
        height: 100%;
        overflow: visible;
      }
    }

    .card-info {
      display: flex;
      flex-direction: column;
      gap: 8px;
      padding: 20px 24px 24px;

      .info-head {
        display: flex;
        align-items: baseline;
        justify-content: space-between;
        gap: 12px;

        .partner-name {
          font-size: 18px;
          font-weight: 700;
          color: var(--ui-text-highlighted);
        }

        .partner-tag {
          font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
          font-size: 12px;
          color: var(--ui-text-dimmed);
        }
      }

      .partner-role {
        font-size: 13px;
        font-weight: 500;
        color: var(--ui-primary);
      }

      .partner-desc {
        font-size: 14px;
        line-height: 1.75;
        color: var(--ui-text-muted);
        margin: 0;
      }
    }
  }

  .poodle,
  .golden {
    fill: none;
    stroke: var(--ui-text-highlighted);
    stroke-width: 1.75;
    stroke-linecap: round;
    stroke-linejoin: round;

    .detail {
      stroke-width: 1.1;
      opacity: 0.78;
    }

    .hud {
      stroke: var(--ui-primary);
      stroke-width: 1;
      opacity: 0.65;
    }

    .scan {
      filter: drop-shadow(0 0 3px var(--ui-primary));
      animation: scan-orbit 10s linear infinite;
    }
  }

  .poodle {
    .ground line {
      stroke: var(--ui-border);
      stroke-dasharray: 14 10;
      animation: ground-move 0.5s linear infinite;
    }

    .speed-lines line {
      stroke: var(--ui-primary);
      stroke-width: 1.2;
      animation: speed-line 0.6s linear infinite;

      &:nth-child(2) {
        animation-delay: 0.2s;
      }

      &:nth-child(3) {
        animation-delay: 0.4s;
      }
    }

    .poodle-body {
      animation: body-bob 0.5s ease-in-out infinite;
    }

    .leg {
      transform-box: view-box;
      animation: leg-swing 0.5s ease-in-out infinite;
    }

    .leg-front {
      transform-origin: 207px 139px;
    }

    .leg-back {
      transform-origin: 120px 131px;
    }

    .leg-far {
      opacity: 0.48;
    }

    /* 負延遲讓各腿錯開半個週期，形成交替步伐 */
    .leg-front.leg-far,
    .leg-back.leg-near {
      animation-delay: -0.25s;
    }

    .tail {
      transform-box: view-box;
      transform-origin: 104px 104px;
      animation: tail-wag 0.25s ease-in-out infinite alternate;
    }

    .ear {
      transform-box: fill-box;
      transform-origin: 100% 0;
      animation: ear-flap 0.5s ease-in-out infinite;
    }
  }

  .golden {
    .eye {
      transform-box: fill-box;
      transform-origin: 50% 50%;
      animation: blink 4s ease-in-out infinite;
    }

    .tongue {
      transform-box: fill-box;
      transform-origin: 50% 0;
      animation: pant 0.65s ease-in-out infinite alternate;
    }

    .thought {
      stroke: var(--ui-primary);
      stroke-width: 1.5;
      animation: thought-float 2.4s ease-in-out infinite;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .poodle *,
    .golden * {
      animation: none !important;
    }
  }
}

@keyframes body-bob {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-6px);
  }
}

@keyframes leg-swing {
  0%,
  100% {
    transform: rotate(32deg);
  }
  50% {
    transform: rotate(-32deg);
  }
}

@keyframes tail-wag {
  from {
    transform: rotate(-10deg);
  }
  to {
    transform: rotate(12deg);
  }
}

@keyframes ear-flap {
  0%,
  100% {
    transform: rotate(0deg);
  }
  50% {
    transform: rotate(6deg);
  }
}

@keyframes ground-move {
  to {
    stroke-dashoffset: 24;
  }
}

@keyframes speed-line {
  0% {
    transform: translateX(20px);
    opacity: 0;
  }
  30% {
    opacity: 1;
  }
  100% {
    transform: translateX(-30px);
    opacity: 0;
  }
}

@keyframes scan-orbit {
  to {
    stroke-dashoffset: -317.3;
  }
}

@keyframes blink {
  0%,
  92%,
  100% {
    transform: scaleY(1);
  }
  95% {
    transform: scaleY(0.1);
  }
}

@keyframes pant {
  from {
    transform: scaleY(1);
  }
  to {
    transform: scaleY(1.08);
  }
}

@keyframes thought-float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-4px);
  }
}
</style>
