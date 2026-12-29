<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>PRISM Touch Wheel Overlay</title>
  <style>
    :root {
      --bg-panel: rgba(15, 18, 28, 0.86);
      --border: rgba(255, 255, 255, 0.16);
      --accent: #00e5ff;
      --accent-2: #ff3d81;
      --text: #f7f9fc;
      --muted: #a5b0c5;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      -webkit-touch-callout: none;
      user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      background: transparent;
      overflow: hidden;
      touch-action: none;
      font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Noto Sans KR", sans-serif;
      color: var(--text);
    }

    .stage {
      position: relative;
      width: 100vw;
      height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 14px;
      padding: 16px;
      pointer-events: auto;
    }

    .result-banner {
      min-height: 48px;
      padding: 10px 22px;
      border-radius: 999px;
      background: var(--bg-panel);
      border: 1px solid var(--border);
      backdrop-filter: blur(10px);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: clamp(18px, 4.6vw, 28px);
      font-weight: 800;
      letter-spacing: -0.02em;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .result-banner.pop {
      transform: scale(1.06);
      border-color: var(--accent);
      color: #fff;
    }

    .wheel-wrap {
      position: relative;
      width: min(76vw, 420px);
      aspect-ratio: 1 / 1;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
      cursor: pointer;
      z-index: 5;
    }

    .pointer {
      position: absolute;
      top: -12px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 10;
      width: 0;
      height: 0;
      border-left: 18px solid transparent;
      border-right: 18px solid transparent;
      border-top: 38px solid #ffd400;
      filter: drop-shadow(0 6px 10px rgba(0, 0, 0, 0.55));
      pointer-events: none;
    }

    canvas#wheel {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      box-shadow: 0 0 0 6px rgba(255, 255, 255, 0.14), 0 18px 45px rgba(0, 0, 0, 0.6);
      pointer-events: none;
    }

    .center-btn {
      position: absolute;
      width: 24%;
      aspect-ratio: 1 / 1;
      border-radius: 50%;
      border: 3px solid rgba(255, 255, 255, 0.85);
      background: radial-gradient(circle at 30% 30%, #ff5c93, #c81d60);
      color: #fff;
      font-weight: 900;
      font-size: clamp(14px, 3.6vw, 20px);
      box-shadow: 0 8px 22px rgba(0, 0, 0, 0.55);
      cursor: pointer;
      z-index: 9;
      touch-action: none;
    }

    .center-btn:active {
      transform: scale(0.94);
    }

    .controls {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
      z-index: 20;
    }

    .btn {
      padding: 10px 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--bg-panel);
      color: var(--text);
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      backdrop-filter: blur(8px);
      touch-action: manipulation;
    }

    .btn:active {
      transform: scale(0.96);
    }

    .drawer {
      position: fixed;
      inset: auto 0 0 0;
      max-height: 72vh;
      background: rgba(14, 17, 26, 0.96);
      border-top: 1px solid var(--border);
      border-radius: 20px 20px 0 0;
      padding: 18px 16px 26px;
      transform: translateY(105%);
      transition: transform 0.25s ease;
      z-index: 50;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .drawer.open {
      transform: translateY(0);
    }

    .drawer-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-weight: 800;
      font-size: 16px;
    }

    textarea {
      width: 100%;
      min-height: 150px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.06);
      color: var(--text);
      padding: 12px;
      font-size: 14px;
      line-height: 1.5;
      resize: vertical;
      user-select: text;
      -webkit-user-select: text;
      touch-action: auto;
    }

    .drawer-actions {
      display: flex;
      gap: 8px;
      justify-content: flex-end;
    }

    .btn.primary {
      background: linear-gradient(135deg, var(--accent), #0099ff);
      color: #061018;
      border: none;
    }

    .hint {
      font-size: 12px;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <div class="stage" id="stage">
    <div class="result-banner" id="resultBanner">돌림판을 터치하세요!</div>

    <div class="wheel-wrap" id="wheelWrap" role="button" aria-label="돌림판 돌리기">
      <div class="pointer"></div>
      <canvas id="wheel" width="800" height="800"></canvas>
      <button class="center-btn" id="centerBtn" type="button">SPIN</button>
    </div>

    <div class="controls" id="controls">
      <button class="btn" id="editBtn" type="button">항목 편집</button>
      <button class="btn" id="resetBtn" type="button">기본값 복원</button>
      <button class="btn" id="hideUiBtn" type="button">버튼 숨김</button>
    </div>
  </div>

  <div class="drawer" id="drawer">
    <div class="drawer-head">
      <span>돌림판 항목 편집 (한 줄에 하나씩)</span>
      <button class="btn" id="closeDrawerBtn" type="button">닫기</button>
    </div>
    <textarea id="itemsInput" placeholder="항목을 한 줄에 하나씩 입력하세요"></textarea>
    <div class="hint">팁: 항목 뒤에 *2처럼 적으면 가중치도 반영 가능 (예: 꽝*3)</div>
    <div class="drawer-actions">
      <button class="btn primary" id="saveItemsBtn" type="button">적용 및 저장</button>
    </div>
  </div>

  <script>
    const DEFAULT_ITEMS = [
      { label: "미션 성공", weight: 1 },
      { label: "꽝", weight: 2 },
      { label: "100보 걷기", weight: 1 },
      { label: "노래 한 소절", weight: 1 },
      { label: "시청자 선택", weight: 1 },
      { label: "벌칙 스킵", weight: 1 }
    ];

    const COLORS = [
      "#FF3D81", "#7B2CBF", "#00BBF9", "#00F5D4",
      "#FFB703", "#FB5607", "#3A86FF", "#8338EC"
    ];

    const STORAGE_KEY = "prism_touch_wheel_items_v1";

    const canvas = document.getElementById("wheel");
    const ctx = canvas.getContext("2d");
    const wheelWrap = document.getElementById("wheelWrap");
    const centerBtn = document.getElementById("centerBtn");
    const resultBanner = document.getElementById("resultBanner");
    const controls = document.getElementById("controls");
    const drawer = document.getElementById("drawer");
    const itemsInput = document.getElementById("itemsInput");
    const editBtn = document.getElementById("editBtn");
    const closeDrawerBtn = document.getElementById("closeDrawerBtn");
    const saveItemsBtn = document.getElementById("saveItemsBtn");
    const resetBtn = document.getElementById("resetBtn");
    const hideUiBtn = document.getElementById("hideUiBtn");

    let items = loadItems();
    let currentAngle = 0;
    let isSpinning = false;
    let uiHidden = false;

    function loadItems() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return [...DEFAULT_ITEMS];
        const parsed = JSON.parse(raw);
        if (Array.isArray(parsed) && parsed.length >= 2) return parsed;
      } catch (_) {}
      return [...DEFAULT_ITEMS];
    }

    function saveItems(list) {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
      } catch (_) {}
    }

    function parseLines(text) {
      const lines = text.split("\n").map((s) => s.trim()).filter(Boolean);
      const parsed = lines.map((line) => {
        const match = line.match(/^(.*?)\*(\d+(?:\.\d+)?)$/);
        if (match) {
          const label = match[1].trim() || line;
          const weight = Math.max(0.1, parseFloat(match[2]) || 1);
          return { label, weight };
        }
        return { label: line, weight: 1 };
      });
      return parsed.length >= 2 ? parsed : [...DEFAULT_ITEMS];
    }

    function formatLines(list) {
      return list
        .map((it) => (it.weight && it.weight !== 1 ? `${it.label}*${it.weight}` : it.label))
        .join("\n");
    }

    function getTotalWeight() {
      return items.reduce((sum, it) => sum + (it.weight || 1), 0);
    }

    function drawWheel() {
      const size = canvas.width;
      const cx = size / 2;
      const cy = size / 2;
      const radius = size / 2 - 8;
      const total = getTotalWeight();

      ctx.clearRect(0, 0, size, size);

      let startAngle = currentAngle;
      items.forEach((item, idx) => {
        const sliceAngle = ((item.weight || 1) / total) * Math.PI * 2;
        const endAngle = startAngle + sliceAngle;

        ctx.beginPath();
        ctx.moveTo(cx, cy);
        ctx.arc(cx, cy, radius, startAngle, endAngle);
        ctx.closePath();
        ctx.fillStyle = COLORS[idx % COLORS.length];
        ctx.fill();
        ctx.lineWidth = 4;
        ctx.strokeStyle = "rgba(12, 15, 24, 0.55)";
        ctx.stroke();

        ctx.save();
        ctx.translate(cx, cy);
        ctx.rotate(startAngle + sliceAngle / 2);
        ctx.textAlign = "right";
        ctx.fillStyle = "#ffffff";
        ctx.font = "800 34px 'Pretendard', 'Noto Sans KR', sans-serif";
        ctx.shadowColor = "rgba(0,0,0,0.55)";
        ctx.shadowBlur = 8;
        ctx.fillText(item.label.slice(0, 12), radius - 34, 12);
        ctx.restore();

        startAngle = endAngle;
      });
    }

    function getWinnerAtAngle(angle) {
      const total = getTotalWeight();
      const pointerAngle = (Math.PI * 1.5 - angle) % (Math.PI * 2);
      const normalized = (pointerAngle + Math.PI * 2) % (Math.PI * 2);

      let acc = 0;
      for (const item of items) {
        const slice = ((item.weight || 1) / total) * Math.PI * 2;
        if (normalized >= acc && normalized < acc + slice) {
          return item;
        }
        acc += slice;
      }
      return items[items.length - 1];
    }

    function spin() {
      if (isSpinning || items.length < 2) return;
      isSpinning = true;
      resultBanner.classList.remove("pop");
      resultBanner.textContent = "추첨 중...";

      const startAngle = currentAngle;
      const extraSpins = (5 + Math.random() * 4) * Math.PI * 2;
      const targetAngle = startAngle + extraSpins;
      const duration = 3600 + Math.random() * 900;
      const startTime = performance.now();

      function easeOutCubic(t) {
        return 1 - Math.pow(1 - t, 3);
      }

      function frame(now) {
        const progress = Math.min(1, (now - startTime) / duration);
        currentAngle = startAngle + (targetAngle - startAngle) * easeOutCubic(progress);
        drawWheel();

        if (progress < 1) {
          requestAnimationFrame(frame);
        } else {
          currentAngle %= Math.PI * 2;
          const winner = getWinnerAtAngle(currentAngle);
          resultBanner.textContent = `결과: ${winner.label}`;
          resultBanner.classList.add("pop");
          isSpinning = false;
        }
      }

      requestAnimationFrame(frame);
    }

    // 모바일 웹뷰(PRISM 등)에서 click이 무시될 수 있어 pointerdown + touchstart + click 통합 바인딩
    function bindTap(el, handler) {
      let lastFire = 0;
      const trigger = (e) => {
        const now = Date.now();
        if (now - lastFire < 250) return; // 중복 실행 방지
        lastFire = now;
        e.stopPropagation();
        if (e.cancelable && e.type !== "pointerdown") {
          e.preventDefault();
        }
        handler(e);
      };
      el.addEventListener("pointerdown", trigger);
      el.addEventListener("touchstart", trigger, { passive: false });
      el.addEventListener("click", trigger);
    }

    bindTap(wheelWrap, spin);
    bindTap(centerBtn, spin);

    bindTap(editBtn, () => {
      itemsInput.value = formatLines(items);
      drawer.classList.add("open");
    });

    bindTap(closeDrawerBtn, () => {
      drawer.classList.remove("open");
    });

    bindTap(saveItemsBtn, () => {
      items = parseLines(itemsInput.value);
      saveItems(items);
      drawWheel();
      drawer.classList.remove("open");
      resultBanner.textContent = "항목 적용 완료!";
    });

    bindTap(resetBtn, () => {
      items = [...DEFAULT_ITEMS];
      saveItems(items);
      drawWheel();
      resultBanner.textContent = "기본값으로 복원됨";
    });

    bindTap(hideUiBtn, () => {
      uiHidden = !uiHidden;
      controls.style.display = uiHidden ? "none" : "flex";
    });

    // 버튼 숨김 상태에서 화면 어디든 빠르게 2번 터치 시 하단 버튼 복구
    let lastTap = 0;
    document.addEventListener("pointerdown", (e) => {
      if (drawer.contains(e.target)) return;
      const now = Date.now();
      if (now - lastTap < 320 && uiHidden) {
        uiHidden = false;
        controls.style.display = "flex";
      }
      lastTap = now;
    });

    drawWheel();
  </script>
</body>
</html>
