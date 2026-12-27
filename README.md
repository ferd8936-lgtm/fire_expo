<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#FFFFFF" />
  <title>이니가족 홈트레이닝</title>

  <!-- 예쁜 타이틀 폰트 (Jua) & 보조 폰트 -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Jua&family=Noto+Sans+KR:wght@400;500;700&display=swap" rel="stylesheet" />

  <!-- Chart.js & QRCode.js CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

  <!-- Firebase Realtime Database (실시간 가족 동기화용) -->
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>

  <style>
    @font-face {
      font-family: 'NEXON Lv2 Gothic';
      src: url('https://fastly.jsdelivr.net/gh/projectnoonnu/noonfonts_20-04@2.1/NEXON Lv2 Gothic OTF.woff') format('woff');
      font-weight: 400;
      font-style: normal;
      font-display: swap;
    }
    @font-face {
      font-family: 'NEXON Lv2 Gothic';
      src: url('https://fastly.jsdelivr.net/gh/projectnoonnu/noonfonts_20-04@2.1/NEXON Lv2 Gothic OTF Bold.woff') format('woff');
      font-weight: 700;
      font-style: normal;
      font-display: swap;
    }

    :root {
      --bg: #F4F6FA;
      --card: #FFFFFF;
      --text: #191F28;
      --sub: #6B7684;
      --border: #E5E8EB;
      --primary: #3182F6;
      --primary-soft: #EBF3FE;
      --success: #00B074;
      --success-soft: #E6F8F1;
      --danger: #F04452;
      --danger-soft: #FFEBEE;
      --warn: #FF9F1C;
      --warn-soft: #FFF4E5;
      --dad: #2563EB;
      --dad-soft: #EFF6FF;
      --mom: #E11D48;
      --mom-soft: #FFF1F2;
      --kid: #059669;
      --kid-soft: #ECFDF5;
      --radius: 20px;
      --shadow: 0 4px 20px rgba(15, 23, 42, 0.05);
      --font-title: 'Jua', 'NEXON Lv2 Gothic', sans-serif;
      --font-body: 'NEXON Lv2 Gothic', 'Noto Sans KR', -apple-system, sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: var(--font-body);
      background: var(--bg);
      color: var(--text);
      line-height: 1.45;
      min-height: 100dvh;
      overflow-x: hidden;
    }

    button, input, select, textarea {
      font-family: var(--font-body);
      outline: none;
    }

    button {
      cursor: pointer;
      border: none;
      background: none;
    }

    /* ================= 잠금 화면 (비밀번호 7102) ================= */
    #lockScreen {
      position: fixed;
      inset: 0;
      z-index: 9999;
      background: linear-gradient(160deg, #FFFFFF 0%, #EEF4FF 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px;
      transition: opacity 0.3s ease;
    }
    #lockScreen.hidden {
      display: none;
    }
    .lock-badge {
      width: 68px;
      height: 68px;
      border-radius: 22px;
      background: linear-gradient(135deg, #3182F6, #00B074);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 32px;
      box-shadow: 0 10px 25px rgba(49, 130, 246, 0.25);
      margin-bottom: 18px;
    }
    .lock-title {
      font-family: var(--font-title);
      font-size: 30px;
      color: var(--text);
      letter-spacing: 0.5px;
      margin-bottom: 6px;
    }
    .lock-desc {
      font-size: 14px;
      color: var(--sub);
      margin-bottom: 28px;
      text-align: center;
    }
    .pin-dots {
      display: flex;
      gap: 16px;
      margin-bottom: 12px;
    }
    .pin-dot {
      width: 16px;
      height: 16px;
      border-radius: 50%;
      border: 2px solid #CBD5E1;
      background: transparent;
      transition: all 0.15s ease;
    }
    .pin-dot.filled {
      background: var(--primary);
      border-color: var(--primary);
      transform: scale(1.1);
    }
    .pin-dots.shake {
      animation: shake 0.35s ease;
    }
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20%, 60% { transform: translateX(-8px); }
      40%, 80% { transform: translateX(8px); }
    }
    .lock-msg {
      height: 20px;
      font-size: 13px;
      color: var(--danger);
      margin-bottom: 18px;
    }
    .keypad {
      display: grid;
      grid-template-columns: repeat(3, 76px);
      gap: 14px;
    }
    .key-btn {
      width: 76px;
      height: 64px;
      border-radius: 18px;
      background: #FFFFFF;
      box-shadow: 0 4px 12px rgba(15, 23, 42, 0.06);
      font-size: 24px;
      font-weight: 700;
      color: var(--text);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.08s ease, background 0.12s;
    }
    .key-btn:active {
      transform: scale(0.94);
      background: #EBF3FE;
    }
    .key-btn.sub-key {
      font-size: 15px;
      color: var(--sub);
      background: #F1F5F9;
      box-shadow: none;
    }

    /* ================= 앱 메인 컨테이너 ================= */
    .app-shell {
      max-width: 500px;
      margin: 0 auto;
      min-height: 100dvh;
      padding-bottom: calc(86px + env(safe-area-inset-bottom));
      position: relative;
    }

    /* 상단 헤더 */
    .top-header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(229, 232, 235, 0.7);
      padding: 14px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .brand-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .brand-icon {
      width: 36px;
      height: 36px;
      border-radius: 12px;
      background: linear-gradient(135deg, #3182F6, #00B074);
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 19px;
      box-shadow: 0 4px 10px rgba(49, 130, 246, 0.25);
    }
    .brand-title {
      font-family: var(--font-title);
      font-size: 22px;
      background: linear-gradient(90deg, #1E3A8A 0%, #2563EB 55%, #059669 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      letter-spacing: 0.3px;
      line-height: 1.1;
    }
    .brand-sub {
      font-size: 11px;
      color: var(--sub);
      margin-top: 2px;
    }
    .sync-pill {
      font-size: 11px;
      font-weight: 700;
      padding: 5px 10px;
      border-radius: 999px;
      background: var(--primary-soft);
      color: var(--primary);
      display: flex;
      align-items: center;
      gap: 5px;
    }
    .sync-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--success);
    }
    .sync-pill.local {
      background: #F1F5F9;
      color: var(--sub);
    }
    .sync-pill.local .sync-dot {
      background: #94A3B8;
    }

    /* 탭 뷰 */
    .tab-view {
      display: none;
      padding: 18px 16px 24px;
      animation: fadeUp 0.22s ease;
    }
    .tab-view.active {
      display: block;
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* 공통 카드 */
    .card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
      margin-bottom: 14px;
      border: 1px solid rgba(229, 232, 235, 0.6);
    }
    .card-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }
    .card-title {
      font-size: 16px;
      font-weight: 700;
      color: var(--text);
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .badge {
      font-size: 12px;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
    }
    .badge-blue { background: var(--primary-soft); color: var(--primary); }
    .badge-green { background: var(--success-soft); color: var(--success); }
    .badge-red { background: var(--danger-soft); color: var(--danger); }
    .badge-warn { background: var(--warn-soft); color: #D97706; }

    /* ================= 홈 탭 ================= */
    .reward-hero {
      background: linear-gradient(135deg, #1E293B 0%, #2563EB 65%, #0EA5E9 100%);
      color: #FFFFFF;
      border: none;
      position: relative;
      overflow: hidden;
    }
    .reward-hero::after {
      content: '';
      position: absolute;
      width: 160px;
      height: 160px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.08);
      top: -50px;
      right: -40px;
      pointer-events: none;
    }
    .reward-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
      margin-bottom: 14px;
    }
    .reward-label {
      font-size: 12px;
      opacity: 0.85;
      margin-bottom: 4px;
    }
    .reward-name {
      font-family: var(--font-title);
      font-size: 24px;
      letter-spacing: 0.3px;
      line-height: 1.25;
    }
    .reward-status-pill {
      background: rgba(255, 255, 255, 0.18);
      backdrop-filter: blur(6px);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
      white-space: nowrap;
    }
    .reward-status-pill.achieved {
      background: #00D084;
      color: #064E3B;
    }
    .progress-meta {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      margin-bottom: 8px;
      font-size: 13px;
    }
    .progress-big-pct {
      font-size: 28px;
      font-weight: 700;
      line-height: 1;
    }
    .progress-track {
      height: 12px;
      background: rgba(255, 255, 255, 0.22);
      border-radius: 999px;
      overflow: hidden;
      position: relative;
      margin-bottom: 10px;
    }
    .progress-fill {
      height: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, #34D399, #A7F3D0);
      transition: width 0.5s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .progress-target-marker {
      position: absolute;
      top: 0;
      bottom: 0;
      width: 2px;
      background: #FDE047;
    }
    .reward-foot {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      opacity: 0.88;
    }

    /* 액션 버튼 그룹 */
    .hero-actions {
      display: grid;
      grid-template-columns: 1.55fr 1fr;
      gap: 10px;
      margin-bottom: 14px;
    }
    .btn-primary-lg {
      background: linear-gradient(135deg, #3182F6, #1D4ED8);
      color: #FFFFFF;
      border-radius: 18px;
      padding: 16px 14px;
      font-size: 16px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      box-shadow: 0 8px 20px rgba(49, 130, 246, 0.28);
      transition: transform 0.1s;
    }
    .btn-primary-lg:active { transform: scale(0.97); }
    .btn-secondary-lg {
      background: #FFFFFF;
      color: var(--text);
      border: 1.5px solid var(--border);
      border-radius: 18px;
      padding: 16px 12px;
      font-size: 15px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      box-shadow: var(--shadow);
      transition: transform 0.1s;
    }
    .btn-secondary-lg:active { transform: scale(0.97); }

    /* 가족 오늘 현황 카드 */
    .family-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .member-card {
      border: 1.5px solid var(--border);
      border-radius: 16px;
      padding: 14px;
      transition: border-color 0.2s;
    }
    .member-card.done {
      border-color: rgba(0, 176, 116, 0.45);
      background: #FAFFFD;
    }
    .member-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 10px;
    }
    .member-info {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .avatar {
      width: 42px;
      height: 42px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 22px;
    }
    .member-name {
      font-size: 16px;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .streak-chip {
      font-size: 11px;
      font-weight: 700;
      padding: 2px 7px;
      border-radius: 999px;
      background: #FFF4E5;
      color: #EA580C;
    }
    .member-sub {
      font-size: 12px;
      color: var(--sub);
      margin-top: 2px;
    }
    .member-ex-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 10px;
    }
    .ex-chip {
      font-size: 12px;
      padding: 5px 9px;
      border-radius: 10px;
      background: #F4F6FA;
      color: var(--sub);
      font-weight: 500;
    }
    .ex-chip.done {
      background: var(--success-soft);
      color: #047857;
      font-weight: 700;
    }
    .ex-chip.miss {
      background: var(--danger-soft);
      color: var(--danger);
      font-weight: 700;
    }
    .praise-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-top: 10px;
      border-top: 1px dashed var(--border);
      gap: 6px;
    }
    .praise-btns {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }
    .praise-btn {
      font-size: 12px;
      padding: 5px 10px;
      border-radius: 999px;
      background: #F8FAFC;
      border: 1px solid var(--border);
      color: var(--text);
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 4px;
      transition: transform 0.1s, background 0.15s;
    }
    .praise-btn:active {
      transform: scale(0.92);
      background: var(--warn-soft);
      border-color: var(--warn);
    }
    .quick-rec-btn {
      font-size: 12px;
      font-weight: 700;
      color: var(--primary);
      padding: 6px 10px;
      border-radius: 10px;
      background: var(--primary-soft);
      white-space: nowrap;
    }

    /* ================= 30분 카운트다운 타이머 오버레이 ================= */
    #timerOverlay {
      position: fixed;
      inset: 0;
      z-index: 5000;
      background: linear-gradient(165deg, #0F172A 0%, #1E293B 55%, #0F2942 100%);
      color: #FFFFFF;
      display: none;
      flex-direction: column;
      padding: 18px 20px calc(24px + env(safe-area-inset-bottom));
      overflow-y: auto;
    }
    #timerOverlay.open {
      display: flex;
    }
    .timer-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      max-width: 500px;
      width: 100%;
      margin: 0 auto 14px;
    }
    .timer-brand {
      font-family: var(--font-title);
      font-size: 20px;
      color: #93C5FD;
    }
    .timer-close {
      color: #CBD5E1;
      font-size: 14px;
      font-weight: 700;
      padding: 8px 14px;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.1);
    }
    .timer-main {
      max-width: 500px;
      width: 100%;
      margin: auto;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .timer-ring-wrap {
      position: relative;
      width: 268px;
      height: 268px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 10px 0 22px;
    }
    .timer-svg {
      position: absolute;
      inset: 0;
      transform: rotate(-90deg);
    }
    .timer-track {
      fill: none;
      stroke: rgba(255, 255, 255, 0.12);
      stroke-width: 12;
    }
    .timer-progress {
      fill: none;
      stroke: #38BDF8;
      stroke-width: 12;
      stroke-linecap: round;
      transition: stroke-dashoffset 0.35s linear, stroke 0.3s;
    }
    .timer-center {
      text-align: center;
      z-index: 2;
    }
    .timer-status-text {
      font-size: 13px;
      font-weight: 700;
      color: #93C5FD;
      margin-bottom: 4px;
      letter-spacing: 0.5px;
    }
    .timer-digits {
      font-size: 62px;
      font-weight: 700;
      letter-spacing: 2px;
      font-variant-numeric: tabular-nums;
      line-height: 1.05;
    }
    .timer-sub-info {
      font-size: 12px;
      color: #94A3B8;
      margin-top: 6px;
    }
    .timer-controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      width: 100%;
      margin-bottom: 12px;
    }
    .t-btn {
      padding: 16px;
      border-radius: 16px;
      font-size: 17px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform 0.1s;
    }
    .t-btn:active { transform: scale(0.96); }
    .t-btn-start {
      background: linear-gradient(135deg, #10B981, #059669);
      color: #FFFFFF;
      box-shadow: 0 8px 20px rgba(16, 185, 129, 0.35);
    }
    .t-btn-pause {
      background: linear-gradient(135deg, #F59E0B, #D97706);
      color: #FFFFFF;
      box-shadow: 0 8px 20px rgba(245, 158, 11, 0.35);
    }
    .t-btn-reset {
      background: rgba(255, 255, 255, 0.12);
      color: #E2E8F0;
    }
    .t-btn-finish {
      width: 100%;
      background: linear-gradient(135deg, #3B82F6, #2563EB);
      color: #FFFFFF;
      padding: 16px;
      border-radius: 16px;
      font-size: 16px;
      font-weight: 700;
      margin-bottom: 20px;
      box-shadow: 0 8px 20px rgba(37, 99, 235, 0.35);
    }
    .timer-targets-box {
      width: 100%;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 18px;
      padding: 14px 16px;
    }
    .timer-targets-title {
      font-size: 13px;
      font-weight: 700;
      color: #CBD5E1;
      margin-bottom: 10px;
    }
    .timer-target-row {
      display: flex;
      align-items: flex-start;
      gap: 8px;
      font-size: 13px;
      padding: 6px 0;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }
    .timer-target-row:last-child { border-bottom: none; }
    .timer-target-who {
      font-weight: 700;
      min-width: 54px;
      color: #F8FAFC;
    }
    .timer-target-list {
      color: #CBD5E1;
      line-height: 1.5;
    }

    /* ================= 기록 탭 ================= */
    .date-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 14px;
    }
    .date-nav-btn {
      width: 38px;
      height: 38px;
      border-radius: 12px;
      background: #F4F6FA;
      font-size: 16px;
      font-weight: 700;
      color: var(--text);
    }
    .date-input {
      flex: 1;
      text-align: center;
      font-size: 16px;
      font-weight: 700;
      border: 1.5px solid var(--border);
      border-radius: 12px;
      padding: 8px 12px;
      background: #FFFFFF;
      color: var(--text);
    }
    .member-tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 16px;
    }
    .m-tab {
      padding: 11px 8px;
      border-radius: 14px;
      background: #F4F6FA;
      color: var(--sub);
      font-size: 14px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
      border: 2px solid transparent;
      transition: all 0.15s;
    }
    .m-tab.active-dad { background: var(--dad-soft); color: var(--dad); border-color: var(--dad); }
    .m-tab.active-mom { background: var(--mom-soft); color: var(--mom); border-color: var(--mom); }
    .m-tab.active-kid { background: var(--kid-soft); color: var(--kid); border-color: var(--kid); }

    .ex-check-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 13px 12px;
      border-radius: 14px;
      background: #F8FAFC;
      border: 1px solid var(--border);
      margin-bottom: 10px;
      gap: 10px;
    }
    .ex-check-name {
      font-size: 15px;
      font-weight: 700;
    }
    .ex-check-target {
      font-size: 12px;
      color: var(--sub);
      margin-top: 2px;
    }
    .ox-group {
      display: flex;
      gap: 6px;
    }
    .ox-btn {
      padding: 8px 14px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 700;
      border: 1.5px solid var(--border);
      background: #FFFFFF;
      color: var(--sub);
      transition: all 0.12s;
    }
    .ox-btn.sel-done {
      background: var(--success);
      border-color: var(--success);
      color: #FFFFFF;
    }
    .ox-btn.sel-miss {
      background: var(--danger);
      border-color: var(--danger);
      color: #FFFFFF;
    }

    .quick-all-row {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
    }
    .quick-all-btn {
      flex: 1;
      padding: 9px;
      border-radius: 12px;
      font-size: 13px;
      font-weight: 700;
    }

    .reason-box {
      background: #FFF8F8;
      border: 1.5px solid #FECDD3;
      border-radius: 16px;
      padding: 14px;
      margin: 14px 0;
    }
    .reason-title {
      font-size: 14px;
      font-weight: 700;
      color: var(--danger);
      margin-bottom: 10px;
    }
    .reason-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
      margin-bottom: 10px;
    }
    .reason-tag {
      padding: 7px 12px;
      border-radius: 999px;
      background: #FFFFFF;
      border: 1.5px solid #FDA4AF;
      color: #9F1239;
      font-size: 13px;
      font-weight: 500;
    }
    .reason-tag.selected {
      background: var(--danger);
      border-color: var(--danger);
      color: #FFFFFF;
      font-weight: 700;
    }
    .text-input {
      width: 100%;
      padding: 11px 13px;
      border-radius: 12px;
      border: 1.5px solid var(--border);
      font-size: 14px;
      background: #FFFFFF;
      color: var(--text);
    }
    .text-input:focus {
      border-color: var(--primary);
    }

    .btn-save-full {
      width: 100%;
      padding: 15px;
      border-radius: 16px;
      background: var(--primary);
      color: #FFFFFF;
      font-size: 16px;
      font-weight: 700;
      box-shadow: 0 6px 16px rgba(49, 130, 246, 0.25);
      margin-top: 6px;
    }
    .btn-save-full:active { transform: scale(0.98); }

    /* ================= 주간 계획 탭 ================= */
    .form-group {
      margin-bottom: 14px;
    }
    .form-label {
      display: block;
      font-size: 13px;
      font-weight: 700;
      color: var(--sub);
      margin-bottom: 6px;
    }
    .plan-ex-item {
      display: grid;
      grid-template-columns: 1.5fr 72px 58px 34px;
      gap: 6px;
      align-items: center;
      margin-bottom: 8px;
    }
    .plan-ex-item input {
      padding: 9px 10px;
      border-radius: 10px;
      border: 1.5px solid var(--border);
      font-size: 14px;
      width: 100%;
    }
    .btn-del-ex {
      width: 34px;
      height: 36px;
      border-radius: 10px;
      background: var(--danger-soft);
      color: var(--danger);
      font-size: 16px;
      font-weight: 700;
    }
    .btn-add-ex {
      width: 100%;
      padding: 10px;
      border-radius: 12px;
      border: 1.5px dashed #93C5FD;
      background: #F8FBFF;
      color: var(--primary);
      font-size: 14px;
      font-weight: 700;
      margin-top: 4px;
    }

    /* ================= 통계 대시보드 탭 ================= */
    .period-pills {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 5px;
      background: #EEF2F7;
      padding: 4px;
      border-radius: 14px;
      margin-bottom: 12px;
    }
    .period-pill {
      padding: 9px 4px;
      border-radius: 11px;
      font-size: 13px;
      font-weight: 700;
      color: var(--sub);
      text-align: center;
      transition: all 0.15s;
    }
    .period-pill.active {
      background: #FFFFFF;
      color: var(--primary);
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.08);
    }
    .filter-row {
      display: flex;
      gap: 6px;
      margin-bottom: 12px;
      overflow-x: auto;
    }
    .filter-chip {
      padding: 7px 13px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      background: #FFFFFF;
      border: 1.5px solid var(--border);
      color: var(--sub);
      white-space: nowrap;
    }
    .filter-chip.active {
      background: var(--text);
      border-color: var(--text);
      color: #FFFFFF;
    }
    .period-nav-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
      background: #FFFFFF;
      padding: 10px 12px;
      border-radius: 14px;
      border: 1px solid var(--border);
    }
    .period-range-label {
      font-size: 15px;
      font-weight: 700;
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-bottom: 14px;
    }
    .kpi-card {
      background: #FFFFFF;
      border-radius: 16px;
      padding: 14px;
      border: 1px solid rgba(229, 232, 235, 0.7);
      box-shadow: var(--shadow);
    }
    .kpi-label {
      font-size: 12px;
      color: var(--sub);
      margin-bottom: 4px;
    }
    .kpi-val {
      font-size: 22px;
      font-weight: 700;
      color: var(--text);
    }
    .kpi-sub {
      font-size: 11px;
      color: var(--sub);
      margin-top: 3px;
    }

    .chart-wrap {
      position: relative;
      height: 230px;
      width: 100%;
    }

    /* 연간 잔디 히트맵 */
    .heatmap-scroll {
      overflow-x: auto;
      padding-bottom: 6px;
    }
    .heatmap-grid {
      display: grid;
      grid-template-rows: repeat(7, 11px);
      grid-auto-flow: column;
      grid-auto-columns: 11px;
      gap: 3px;
      width: max-content;
    }
    .hm-cell {
      width: 11px;
      height: 11px;
      border-radius: 3px;
      background: #EBEDF0;
    }
    .hm-1 { background: #C6F6D5; }
    .hm-2 { background: #68D391; }
    .hm-3 { background: #2F855A; }
    .hm-miss { background: #FECACA; }
    .hm-legend {
      display: flex;
      align-items: center;
      justify-content: flex-end;
      gap: 6px;
      font-size: 11px;
      color: var(--sub);
      margin-top: 8px;
    }

    /* 미달성 사유 막대 */
    .reason-stat-row {
      margin-bottom: 10px;
    }
    .reason-stat-top {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
      margin-bottom: 4px;
    }
    .reason-bar-bg {
      height: 8px;
      background: #F1F5F9;
      border-radius: 999px;
      overflow: hidden;
    }
    .reason-bar-fill {
      height: 100%;
      background: #FB7185;
      border-radius: 999px;
    }

    /* ================= 설정 & QR 탭 ================= */
    .qr-preview-card {
      text-align: center;
      background: linear-gradient(180deg, #F8FAFF 0%, #FFFFFF 100%);
      border: 2px dashed #BFDBFE;
      border-radius: 20px;
      padding: 20px;
      margin-bottom: 14px;
    }
    #qrCanvasWrap {
      display: inline-flex;
      padding: 14px;
      background: #FFFFFF;
      border-radius: 16px;
      box-shadow: 0 6px 20px rgba(37, 99, 235, 0.1);
      margin: 12px 0;
    }
    .setting-row {
      display: flex;
      gap: 8px;
      align-items: center;
    }
    .btn-outline {
      padding: 11px 14px;
      border-radius: 12px;
      border: 1.5px solid var(--border);
      background: #FFFFFF;
      color: var(--text);
      font-size: 13px;
      font-weight: 700;
      white-space: nowrap;
    }
    .btn-danger-outline {
      border-color: #FECACA;
      color: var(--danger);
      background: #FFF5F5;
    }

    /* ================= 하단 네비게이션 ================= */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      max-width: 500px;
      background: rgba(255, 255, 255, 0.95);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      padding: 8px 4px calc(8px + env(safe-area-inset-bottom));
      z-index: 100;
    }
    .nav-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      color: #8B95A1;
      font-size: 11px;
      font-weight: 700;
      padding: 4px 0;
    }
    .nav-icon {
      font-size: 20px;
      line-height: 1.1;
    }
    .nav-item.active {
      color: var(--primary);
    }

    /* 토스트 알림 */
    #toast {
      position: fixed;
      bottom: 92px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: rgba(25, 31, 40, 0.92);
      color: #FFFFFF;
      padding: 11px 18px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      z-index: 9999;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      white-space: nowrap;
    }
    #toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body>

  <!-- ================= 최초 비밀번호 잠금 화면 (기본: 7102) ================= -->
  <div id="lockScreen">
    <div class="lock-badge">🏃‍♂️</div>
    <div class="lock-title">이니가족 홈트레이닝</div>
    <div class="lock-desc">최초 1회 비밀번호를 입력하면<br>다음부터는 자동으로 접속됩니다.</div>
    <div class="pin-dots" id="pinDots">
      <div class="pin-dot"></div>
      <div class="pin-dot"></div>
      <div class="pin-dot"></div>
      <div class="pin-dot"></div>
    </div>
    <div class="lock-msg" id="lockMsg"></div>
    <div class="keypad">
      <button class="key-btn" onclick="pressPin('1')">1</button>
      <button class="key-btn" onclick="pressPin('2')">2</button>
      <button class="key-btn" onclick="pressPin('3')">3</button>
      <button class="key-btn" onclick="pressPin('4')">4</button>
      <button class="key-btn" onclick="pressPin('5')">5</button>
      <button class="key-btn" onclick="pressPin('6')">6</button>
      <button class="key-btn" onclick="pressPin('7')">7</button>
      <button class="key-btn" onclick="pressPin('8')">8</button>
      <button class="key-btn" onclick="pressPin('9')">9</button>
      <button class="key-btn sub-key" onclick="clearPin()">지우기</button>
      <button class="key-btn" onclick="pressPin('0')">0</button>
      <button class="key-btn sub-key" onclick="backPin()">⌫</button>
    </div>
  </div>

  <!-- ================= 30분 카운트다운 홈트 타이머 화면 ================= -->
  <div id="timerOverlay">
    <div class="timer-header">
      <div class="timer-brand">🔥 이니가족 30분 홈트</div>
      <button class="timer-close" onclick="closeTimer()">닫기</button>
    </div>

    <div class="timer-main">
      <div class="timer-ring-wrap">
        <svg class="timer-svg" viewBox="0 0 268 268">
          <circle class="timer-track" cx="134" cy="134" r="120"></circle>
          <circle class="timer-progress" id="timerCircle" cx="134" cy="134" r="120"
                  stroke-dasharray="753.98" stroke-dashoffset="0"></circle>
        </svg>
        <div class="timer-center">
          <div class="timer-status-text" id="timerStatusText">준비 완료</div>
          <div class="timer-digits" id="timerDigits">30:00</div>
          <div class="timer-sub-info" id="timerSubInfo">오늘도 가족과 함께 파이팅!</div>
        </div>
      </div>

      <div class="timer-controls">
        <button class="t-btn t-btn-start" id="timerToggleBtn" onclick="toggleTimer()">▶ 시작하기</button>
        <button class="t-btn t-btn-reset" onclick="resetTimer()">↺ 30분 초기화</button>
      </div>

      <button class="t-btn-finish" onclick="finishTimerAndRecord()">✅ 운동 종료 · 오늘 기록하기</button>

      <div class="timer-targets-box">
        <div class="timer-targets-title">📋 오늘 우리 가족 운동 목표</div>
        <div id="timerTargetsList"></div>
      </div>
    </div>
  </div>

  <!-- ================= 메인 앱 ================= -->
  <div class="app-shell">
    <header class="top-header">
      <div class="brand-wrap">
        <div class="brand-icon">💪</div>
        <div>
          <div class="brand-title">이니가족 홈트레이닝</div>
          <div class="brand-sub" id="headerDateLabel">매일 저녁 30분, 건강한 약속</div>
        </div>
      </div>
      <div class="sync-pill local" id="syncStatusPill">
        <span class="sync-dot"></span>
        <span id="syncStatusText">로컬 저장</span>
      </div>
    </header>

    <!-- 1. 홈 탭 -->
    <section id="tabHome" class="tab-view active">
      <!-- 이번 주 보상 카드 -->
      <div class="card reward-hero">
        <div class="reward-top">
          <div>
            <div class="reward-label" id="homeWeekRange">이번 주 가족 목표 보상</div>
            <div class="reward-name" id="homeRewardTitle">주말 가족 외식 🍖</div>
          </div>
          <div class="reward-status-pill" id="homeRewardStatus">도전 중</div>
        </div>

        <div class="progress-meta">
          <div>
            <span class="progress-big-pct" id="homeWeekPct">0%</span>
            <span style="font-size:12px; opacity:0.85;" id="homeWeekDetail"> (0 / 0 종목)</span>
          </div>
          <div style="font-size:12px; opacity:0.9;">목표 기준 <strong id="homeTargetRate">80%</strong></div>
        </div>

        <div class="progress-track">
          <div class="progress-fill" id="homeWeekFill" style="width:0%"></div>
          <div class="progress-target-marker" id="homeTargetMarker" style="left:80%"></div>
        </div>

        <div class="reward-foot">
          <span id="homeTodayRateText">오늘까지 달성률: 0%</span>
          <span id="homeDaysLeftText">이번 주 마감까지 0일</span>
        </div>
      </div>

      <!-- 시작 & 바로 기록 버튼 -->
      <div class="hero-actions">
        <button class="btn-primary-lg" onclick="openTimer()">⏱ 30분 홈트 시작</button>
        <button class="btn-secondary-lg" onclick="goRecordToday()">📝 바로 기록</button>
      </div>

      <!-- 오늘 가족 현황 -->
      <div class="card">
        <div class="card-head">
          <div class="card-title">👨‍👩‍👧 오늘 우리 가족 현황</div>
          <span class="badge badge-blue" id="homeTodayBadge">오늘</span>
        </div>
        <div class="family-list" id="homeFamilyList"></div>
      </div>
    </section>

    <!-- 2. 일일 기록 탭 -->
    <section id="tabRecord" class="tab-view">
      <div class="card">
        <div class="card-head">
          <div class="card-title">📝 매일 운동 기록</div>
          <button class="badge badge-blue" onclick="setRecordDateToday()">오늘로 이동</button>
        </div>

        <div class="date-bar">
          <button class="date-nav-btn" onclick="shiftRecordDate(-1)">◀</button>
          <input type="date" class="date-input" id="recordDateInput" onchange="renderRecordForm()" />
          <button class="date-nav-btn" onclick="shiftRecordDate(1)">▶</button>
        </div>

        <div class="member-tabs" id="recordMemberTabs"></div>

        <div class="quick-all-row">
          <button class="quick-all-btn" style="background:var(--success-soft); color:#047857;" onclick="markAllExercises('done')">⭕ 전체 달성</button>
          <button class="quick-all-btn" style="background:var(--danger-soft); color:var(--danger);" onclick="markAllExercises('miss')">❌ 전체 미달성</button>
        </div>

        <div id="recordExerciseList"></div>

        <!-- 미달성 사유 입력 영역 -->
        <div class="reason-box" id="missReasonBox" style="display:none;">
          <div class="reason-title">📌 미달성 사유를 선택해 주세요</div>
          <div class="reason-tags" id="reasonTagsWrap"></div>
          <input type="text" class="text-input" id="recordMemoInput" placeholder="간단한 메모 (예: 야근으로 늦게 귀가, 다음엔 꼭 성공!)" />
        </div>

        <div class="form-group" id="doneMemoBox" style="margin-top:12px;">
          <label class="form-label">오늘의 한 줄 소감 (선택)</label>
          <input type="text" class="text-input" id="recordDoneMemoInput" placeholder="예: 온 가족이 땀 흘리고 상쾌했다!" />
        </div>

        <button class="btn-save-full" onclick="saveDailyRecord()">💾 오늘 기록 저장하기</button>
      </div>
    </section>

    <!-- 3. 주간 계획 탭 -->
    <section id="tabPlan" class="tab-view">
      <div class="card">
        <div class="card-head">
          <div class="card-title">🎁 주간 보상 & 목표 기준</div>
          <span class="badge badge-warn" id="planWeekLabel">이번 주</span>
        </div>

        <div class="period-nav-bar" style="margin-bottom:14px;">
          <button class="date-nav-btn" onclick="shiftPlanWeek(-7)">◀</button>
          <span class="period-range-label" id="planWeekRangeText"></span>
          <button class="date-nav-btn" onclick="shiftPlanWeek(7)">▶</button>
        </div>

        <div class="form-group">
          <label class="form-label">이번 주 달성 시 가족 선물 / 보상</label>
          <input type="text" class="text-input" id="planRewardInput" placeholder="예: 주말 가족 외식, 근교 가족 여행, 치킨 파티" />
        </div>

        <div class="form-group">
          <label class="form-label">주간 보상 성공 기준 (가족 합산 달성률 %)</label>
          <div style="display:flex; align-items:center; gap:10px;">
            <input type="range" id="planTargetRange" min="50" max="100" step="5" value="80" style="flex:1;"
                   oninput="document.getElementById('planTargetVal').textContent=this.value+'%'" />
            <strong id="planTargetVal" style="min-width:46px; text-align:right; color:var(--primary); font-size:17px;">80%</strong>
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-head">
          <div class="card-title">🏋️ 가족별 일일 목표 운동</div>
        </div>
        <div class="member-tabs" id="planMemberTabs"></div>
        <div style="display:grid; grid-template-columns:1.5fr 72px 58px 34px; gap:6px; font-size:11px; color:var(--sub); margin-bottom:6px; padding:0 4px;">
          <span>운동 종목</span>
          <span>일일 목표</span>
          <span>단위</span>
          <span></span>
        </div>
        <div id="planExerciseRows"></div>
        <button class="btn-add-ex" onclick="addPlanExerciseRow()">+ 운동 종목 추가</button>

        <button class="btn-save-full" style="margin-top:16px;" onclick="saveWeeklyPlan()">✅ 이번 주 계획 저장하기</button>
      </div>
    </section>

    <!-- 4. 기간별 실적 통계 탭 -->
    <section id="tabStats" class="tab-view">
      <div class="period-pills" id="statsPeriodPills">
        <button class="period-pill active" data-period="week" onclick="setStatsPeriod('week')">주간</button>
        <button class="period-pill" data-period="month" onclick="setStatsPeriod('month')">월간</button>
        <button class="period-pill" data-period="quarter" onclick="setStatsPeriod('quarter')">분기</button>
        <button class="period-pill" data-period="half" onclick="setStatsPeriod('half')">반기</button>
        <button class="period-pill" data-period="year" onclick="setStatsPeriod('year')">연간</button>
      </div>

      <div class="filter-row" id="statsMemberFilters"></div>

      <div class="period-nav-bar">
        <button class="date-nav-btn" onclick="shiftStatsPeriod(-1)">◀</button>
        <span class="period-range-label" id="statsPeriodTitle">2026년 12월</span>
        <button class="date-nav-btn" onclick="shiftStatsPeriod(1)">▶</button>
      </div>

      <!-- 핵심 실적 KPI -->
      <div class="kpi-grid">
        <div class="kpi-card">
          <div class="kpi-label">기간 평균 달성률</div>
          <div class="kpi-val" id="kpiRate">0%</div>
          <div class="kpi-sub" id="kpiRateSub">기록 0건 기준</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">목표 달성 여부</div>
          <div class="kpi-val" id="kpiGoalStatus">-</div>
          <div class="kpi-sub" id="kpiGoalSub">기준 80% 이상</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">달성 / 미달성 종목</div>
          <div class="kpi-val" id="kpiItemCount">0 / 0</div>
          <div class="kpi-sub">성공 종목 / 전체 기록</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">누적 운동량 합계</div>
          <div class="kpi-val" id="kpiTotalReps">0</div>
          <div class="kpi-sub">달성한 목표량 누적</div>
        </div>
      </div>

      <!-- 달성률 그래프 -->
      <div class="card">
        <div class="card-head">
          <div class="card-title">📊 기간별 목표 달성률 그래프</div>
          <span class="badge badge-blue" id="chartTargetBadge">목표 80%</span>
        </div>
        <div class="chart-wrap">
          <canvas id="statsChart"></canvas>
        </div>
      </div>

      <!-- 연간 운동 잔디 -->
      <div class="card">
        <div class="card-head">
          <div class="card-title">🟩 연간 운동 잔디 (<span id="heatmapYearLabel">2026</span>년)</div>
        </div>
        <div class="heatmap-scroll">
          <div class="heatmap-grid" id="heatmapGrid"></div>
        </div>
        <div class="hm-legend">
          <span>미기록</span>
          <span class="hm-cell"></span>
          <span>미달성</span>
          <span class="hm-cell hm-miss"></span>
          <span>달성도</span>
          <span class="hm-cell hm-1"></span>
          <span class="hm-cell hm-2"></span>
          <span class="hm-cell hm-3"></span>
        </div>
      </div>

      <!-- 미달성 사유 통계 -->
      <div class="card">
        <div class="card-head">
          <div class="card-title">🔍 주요 미달성 사유 분석</div>
        </div>
        <div id="reasonStatsWrap"></div>
      </div>
    </section>

    <!-- 5. 설정 및 거실 QR 탭 -->
    <section id="tabSettings" class="tab-view">
      <!-- 거실 벽면 부착용 QR코드 -->
      <div class="card">
        <div class="card-head">
          <div class="card-title">📱 거실 벽면 부착용 QR코드</div>
        </div>
        <div class="qr-preview-card">
          <div style="font-family:var(--font-title); font-size:21px; color:var(--primary);">이니가족 홈트레이닝</div>
          <div style="font-size:12px; color:var(--sub); margin-top:2px;">저녁 30분 홈트 · 카메라로 스캔해 기록하세요!</div>
          <div id="qrCanvasWrap"></div>
          <div style="font-size:11px; color:var(--sub); word-break:break-all;" id="qrUrlPreview"></div>
        </div>
        <div class="form-group">
          <label class="form-label">QR 연결 주소 (GitHub Pages 주소 자동 반영)</label>
          <div class="setting-row">
            <input type="text" class="text-input" id="qrUrlInput" placeholder="https://아이디.github.io/저장소명/" />
            <button class="btn-outline" onclick="generateQR()">갱신</button>
          </div>
        </div>
        <button class="btn-save-full" onclick="downloadQRCard()">🖼 거실 부착용 QR 이미지 저장 (PNG)</button>
      </div>

      <!-- 가족 이름 설정 -->
      <div class="card">
        <div class="card-head">
          <div class="card-title">👨‍👩‍👧 가족 이름 설정</div>
        </div>
        <div style="display:grid; grid-template-columns:repeat(3,1fr); gap:8px; margin-bottom:10px;">
          <div>
            <label class="form-label">구성원 1</label>
            <input type="text" class="text-input" id="nameDad" />
          </div>
          <div>
            <label class="form-label">구성원 2</label>
            <input type="text" class="text-input" id="nameMom" />
          </div>
          <div>
            <label class="form-label">구성원 3</label>
            <input type="text" class="text-input" id="nameKid" />
          </div>
        </div>
        <button class="btn-outline" style="width:100%;" onclick="saveMemberNames()">이름 변경 저장</button>
      </div>

      <!-- 비밀번호 & 백업 관리 -->
      <div class="card">
        <div class="card-head">
          <div class="card-title">🔐 비밀번호 및 데이터 관리</div>
        </div>
        <div class="form-group">
          <label class="form-label">접속 비밀번호 변경 (숫자 4자리 · 최초 7102)</label>
          <div class="setting-row">
            <input type="password" inputmode="numeric" maxlength="4" class="text-input" id="newPasswordInput" placeholder="새 숫자 4자리" />
            <button class="btn-outline" onclick="changePassword()">변경</button>
          </div>
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-top:14px;">
          <button class="btn-outline" onclick="exportBackup()">📤 백업 파일 저장</button>
          <button class="btn-outline" onclick="document.getElementById('importFileInput').click()">📥 백업 불러오기</button>
          <input type="file" id="importFileInput" accept=".json" style="display:none;" onchange="importBackup(event)" />
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-top:8px;">
          <button class="btn-outline" onclick="logoutAutoLogin()">🔒 이 기기 잠금</button>
          <button class="btn-outline btn-danger-outline" onclick="resetAllData()">🗑 전체 초기화</button>
        </div>
      </div>
    </section>

    <!-- 하단 네비게이션 -->
    <nav class="bottom-nav">
      <button class="nav-item active" data-tab="tabHome" onclick="switchTab('tabHome')">
        <span class="nav-icon">🏠</span>
        <span>홈</span>
      </button>
      <button class="nav-item" data-tab="tabRecord" onclick="switchTab('tabRecord')">
        <span class="nav-icon">📝</span>
        <span>기록</span>
      </button>
      <button class="nav-item" data-tab="tabPlan" onclick="switchTab('tabPlan')">
        <span class="nav-icon">📅</span>
        <span>주간계획</span>
      </button>
      <button class="nav-item" data-tab="tabStats" onclick="switchTab('tabStats')">
        <span class="nav-icon">📊</span>
        <span>실적통계</span>
      </button>
      <button class="nav-item" data-tab="tabSettings" onclick="switchTab('tabSettings')">
        <span class="nav-icon">⚙️</span>
        <span>QR/설정</span>
      </button>
    </nav>
  </div>

  <div id="toast">저장되었습니다.</div>

  <script>
    /* =====================================================================
       [Firebase 실시간 가족 동기화 설정 영역]
       세 가족의 스마트폰 데이터를 실시간으로 공유하려면 아래에 Firebase 설정값을
       입력해 주세요. 비워두면 브라우저 로컬 저장소 모드로 즉시 동작합니다.
    ===================================================================== */
    const FIREBASE_CONFIG = {
      apiKey: "",
      authDomain: "",
      databaseURL: "",
      projectId: "",
      storageBucket: "",
      messagingSenderId: "",
      appId: ""
    };

    const STORAGE_KEY = "ini_family_homet_data_v1";
    const AUTH_KEY = "ini_family_homet_auth_v1";
    const MISS_REASONS = ["야근/회식", "학원/숙제", "컨디션 난조", "가족 외출", "시간 부족", "기타"];

    let dbRef = null;
    let isCloudConnected = false;
    let statsChartInstance = null;

    // 화면 상태 변수
    let pinBuffer = "";
    let currentRecordMember = "dad";
    let currentPlanMember = "dad";
    let currentPlanWeekMonday = getMondayOfDate(getTodayStr());
    let tempRecordStatuses = {};
    let selectedMissReason = "";
    let tempPlanData = null;

    let statsPeriod = "week"; // week, month, quarter, half, year
    let statsMemberFilter = "all"; // all, dad, mom, kid
    let statsAnchorDate = new Date();

    // 타이머 상태 (30분 = 1800초)
    const TIMER_TOTAL_SEC = 30 * 60;
    let timerRemainingMs = TIMER_TOTAL_SEC * 1000;
    let timerState = "idle"; // idle, running, paused
    let timerEndTimestamp = null;
    let timerInterval = null;
    let wakeLockObj = null;

    // 기본 데이터 구조
    function getDefaultState() {
      return {
        password: "7102",
        members: [
          { id: "dad", name: "아빠", color: "#2563EB", light: "#EFF6FF", emoji: "👨" },
          { id: "mom", name: "엄마", color: "#E11D48", light: "#FFF1F2", emoji: "👩" },
          { id: "kid", name: "이니", color: "#059669", light: "#ECFDF5", emoji: "👧" }
        ],
        weeklyPlans: {
          default: {
            reward: "주말 가족 외식 🍖",
            targetRate: 80,
            exercises: {
              dad: [
                { id: "ex1", name: "윗몸일으키기", target: 30, unit: "회" },
                { id: "ex2", name: "팔굽혀펴기", target: 30, unit: "회" },
                { id: "ex3", name: "스쿼트", target: 40, unit: "회" }
              ],
              mom: [
                { id: "ex1", name: "윗몸일으키기", target: 20, unit: "회" },
                { id: "ex2", name: "무릎 팔굽혀펴기", target: 15, unit: "회" },
                { id: "ex3", name: "스쿼트", target: 30, unit: "회" }
              ],
              kid: [
                { id: "ex1", name: "윗몸일으키기", target: 15, unit: "회" },
                { id: "ex2", name: "벽 팔굽혀펴기", target: 15, unit: "회" },
                { id: "ex3", name: "스쿼트", target: 20, unit: "회" }
              ]
            }
          }
        },
        records: {},
        praises: {}
      };
    }

    let appState = loadLocalState();

    /* ================= 날짜 유틸 (한국 로컬 시간 기준) ================= */
    function formatDate(d) {
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, "0");
      const day = String(d.getDate()).padStart(2, "0");
      return `${y}-${m}-${day}`;
    }

    function parseDate(str) {
      const [y, m, d] = str.split("-").map(Number);
      return new Date(y, m - 1, d);
    }

    function getTodayStr() {
      return formatDate(new Date());
    }

    function addDays(dateStr, diff) {
      const d = parseDate(dateStr);
      d.setDate(d.getDate() + diff);
      return formatDate(d);
    }

    function getMondayOfDate(dateStr) {
      const d = parseDate(dateStr);
      const day = d.getDay(); // 0=일, 1=월...
      const diff = day === 0 ? -6 : 1 - day;
      d.setDate(d.getDate() + diff);
      return formatDate(d);
    }

    function getKoreanDayName(dateStr) {
      const names = ["일", "월", "화", "수", "목", "금", "토"];
      return names[parseDate(dateStr).getDay()];
    }

    /* ================= 저장소 & Firebase 연동 ================= */
    function loadLocalState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return getDefaultState();
        const parsed = JSON.parse(raw);
        const def = getDefaultState();
        return {
          password: parsed.password || def.password,
          members: parsed.members && parsed.members.length === 3 ? parsed.members : def.members,
          weeklyPlans: parsed.weeklyPlans && parsed.weeklyPlans.default ? parsed.weeklyPlans : def.weeklyPlans,
          records: parsed.records || {},
          praises: parsed.praises || {}
        };
      } catch (e) {
        return getDefaultState();
      }
    }

    function saveState(silent = false) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      if (isCloudConnected && dbRef) {
        dbRef.set(appState).catch(err => console.error("Firebase 저장 오류:", err));
      }
      if (!silent) showToast("저장되었습니다!");
    }

    function initFirebase() {
      if (!FIREBASE_CONFIG.databaseURL || !window.firebase) {
        updateSyncBadge(false);
        return;
      }
      try {
        if (!firebase.apps.length) {
          firebase.initializeApp(FIREBASE_CONFIG);
        }
        dbRef = firebase.database().ref("ini_family_homet_v1");
        dbRef.on("value", (snap) => {
          const val = snap.val();
          isCloudConnected = true;
          updateSyncBadge(true);
          if (val) {
            const def = getDefaultState();
            appState = {
              password: val.password || def.password,
              members: val.members || def.members,
              weeklyPlans: val.weeklyPlans || def.weeklyPlans,
              records: val.records || {},
              praises: val.praises || {}
            };
            localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
            renderAll();
          } else {
            dbRef.set(appState);
          }
        }, () => {
          updateSyncBadge(false);
        });
      } catch (e) {
        console.error(e);
        updateSyncBadge(false);
      }
    }

    function updateSyncBadge(connected) {
      const pill = document.getElementById("syncStatusPill");
      const text = document.getElementById("syncStatusText");
      if (connected) {
        pill.classList.remove("local");
        text.textContent = "가족 동기화";
      } else {
        pill.classList.add("local");
        text.textContent = "로컬 저장";
      }
    }

    /* ================= 잠금 화면 & 자동 로그인 ================= */
    function checkAutoLogin() {
      const isAuthed = localStorage.getItem(AUTH_KEY) === "authenticated";
      if (isAuthed) {
        document.getElementById("lockScreen").classList.add("hidden");
      } else {
        document.getElementById("lockScreen").classList.remove("hidden");
      }
    }

    function pressPin(num) {
      if (pinBuffer.length >= 4) return;
      pinBuffer += num;
      updatePinDots();
      document.getElementById("lockMsg").textContent = "";

      if (pinBuffer.length === 4) {
        setTimeout(() => {
          if (pinBuffer === String(appState.password || "7102")) {
            localStorage.setItem(AUTH_KEY, "authenticated");
            document.getElementById("lockScreen").classList.add("hidden");
            pinBuffer = "";
            updatePinDots();
            showToast("환영합니다! 다음부터 자동 접속됩니다.");
          } else {
            const dots = document.getElementById("pinDots");
            dots.classList.remove("shake");
            void dots.offsetWidth;
            dots.classList.add("shake");
            document.getElementById("lockMsg").textContent = "비밀번호가 올바르지 않습니다.";
            pinBuffer = "";
            updatePinDots();
          }
        }, 120);
      }
    }

    function backPin() {
      pinBuffer = pinBuffer.slice(0, -1);
      updatePinDots();
    }

    function clearPin() {
      pinBuffer = "";
      updatePinDots();
      document.getElementById("lockMsg").textContent = "";
    }

    function updatePinDots() {
      const dots = document.querySelectorAll("#pinDots .pin-dot");
      dots.forEach((d, idx) => {
        d.classList.toggle("filled", idx < pinBuffer.length);
      });
    }

    /* ================= 주간 계획 조회 헬퍼 ================= */
    function getPlanForWeek(weekMonday) {
      if (appState.weeklyPlans[weekMonday]) {
        return JSON.parse(JSON.stringify(appState.weeklyPlans[weekMonday]));
      }
      // 해당 주보다 이전 주 계획 중 가장 최근 것 상속
      const keys = Object.keys(appState.weeklyPlans)
        .filter(k => k !== "default" && k <= weekMonday)
        .sort();
      if (keys.length > 0) {
        return JSON.parse(JSON.stringify(appState.weeklyPlans[keys[keys.length - 1]]));
      }
      return JSON.parse(JSON.stringify(appState.weeklyPlans.default));
    }

    function getPlanForDate(dateStr) {
      return getPlanForWeek(getMondayOfDate(dateStr));
    }

    /* ================= 탭 전환 ================= */
    function switchTab(tabId) {
      document.querySelectorAll(".tab-view").forEach(v => v.classList.remove("active"));
      document.getElementById(tabId).classList.add("active");
      document.querySelectorAll(".nav-item").forEach(b => {
        b.classList.toggle("active", b.dataset.tab === tabId);
      });

      if (tabId === "tabHome") renderHome();
      if (tabId === "tabRecord") renderRecordForm();
      if (tabId === "tabPlan") loadPlanIntoEditor();
      if (tabId === "tabStats") renderStats();
      if (tabId === "tabSettings") renderSettings();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function goRecordToday(memberId) {
      document.getElementById("recordDateInput").value = getTodayStr();
      if (memberId) currentRecordMember = memberId;
      switchTab("tabRecord");
    }

    /* ================= 홈 화면 렌더링 ================= */
    function calcMemberStreak(memberId) {
      let streak = 0;
      let cursor = getTodayStr();
      // 오늘 아직 기록 안 했으면 어제부터 체크
      const todayRec = appState.records[cursor]?.[memberId];
      if (!todayRec) {
        cursor = addDays(cursor, -1);
      }
      for (let i = 0; i < 365; i++) {
        const rec = appState.records[cursor]?.[memberId];
        if (!rec || !rec.snapshot || rec.snapshot.length === 0) break;
        const doneCount = rec.snapshot.filter(x => x.status === "done").length;
        if (doneCount === rec.snapshot.length) {
          streak++;
          cursor = addDays(cursor, -1);
        } else {
          break;
        }
      }
      return streak;
    }

    function renderHome() {
      const today = getTodayStr();
      const monday = getMondayOfDate(today);
      const sunday = addDays(monday, 6);
      const plan = getPlanForWeek(monday);
      const targetRate = Number(plan.targetRate || 80);

      document.getElementById("headerDateLabel").textContent =
        `${today.replace(/-/g, ".")} (${getKoreanDayName(today)}) · 저녁 30분 홈트`;
      document.getElementById("homeTodayBadge").textContent = `${today.slice(5).replace("-", "/")} (${getKoreanDayName(today)})`;

      // 이번 주 전체 목표 대비 달성률 & 오늘까지 달성률 계산
      let weekTotalItems = 0;
      let weekDoneItems = 0;
      let untilTodayTotal = 0;
      let untilTodayDone = 0;

      for (let i = 0; i < 7; i++) {
        const dStr = addDays(monday, i);
        const isPassedOrToday = dStr <= today;
        appState.members.forEach(m => {
          const rec = appState.records[dStr]?.[m.id];
          const dayExList = rec?.snapshot || plan.exercises[m.id] || [];
          const count = dayExList.length;
          const done = rec?.snapshot ? rec.snapshot.filter(x => x.status === "done").length : 0;

          weekTotalItems += count;
          weekDoneItems += done;
          if (isPassedOrToday) {
            untilTodayTotal += count;
            untilTodayDone += done;
          }
        });
      }

      const weekPct = weekTotalItems > 0 ? Math.round((weekDoneItems / weekTotalItems) * 100) : 0;
      const untilTodayPct = untilTodayTotal > 0 ? Math.round((untilTodayDone / untilTodayTotal) * 100) : 0;
      const daysLeft = Math.max(0, Math.round((parseDate(sunday) - parseDate(today)) / 86400000));

      document.getElementById("homeWeekRange").textContent =
        `이번 주 보상 (${monday.slice(5).replace("-", "/")} ~ ${sunday.slice(5).replace("-", "/")})`;
      document.getElementById("homeRewardTitle").textContent = plan.reward || "주말 가족 외식 🍖";
      document.getElementById("homeWeekPct").textContent = `${weekPct}%`;
      document.getElementById("homeWeekDetail").textContent = ` (${weekDoneItems} / ${weekTotalItems} 종목 완료)`;
      document.getElementById("homeTargetRate").textContent = `${targetRate}%`;
      document.getElementById("homeWeekFill").style.width = `${Math.min(100, weekPct)}%`;
      document.getElementById("homeTargetMarker").style.left = `${Math.min(98, targetRate)}%`;
      document.getElementById("homeTodayRateText").textContent = `오늘까지 달성률: ${untilTodayPct}%`;
      document.getElementById("homeDaysLeftText").textContent =
        daysLeft === 0 ? "오늘이 이번 주 마지막 날!" : `주간 마감까지 ${daysLeft}일 남음`;

      const statusPill = document.getElementById("homeRewardStatus");
      if (weekPct >= targetRate) {
        statusPill.textContent = "🎉 보상 달성!";
        statusPill.classList.add("achieved");
      } else {
        statusPill.textContent = `목표까지 ${targetRate - weekPct}%`;
        statusPill.classList.remove("achieved");
      }

      // 오늘 가족별 카드
      const listEl = document.getElementById("homeFamilyList");
      listEl.innerHTML = appState.members.map(m => {
        const rec = appState.records[today]?.[m.id];
        const exercises = rec?.snapshot || plan.exercises[m.id] || [];
        const doneCount = rec?.snapshot ? rec.snapshot.filter(x => x.status === "done").length : 0;
        const allDone = rec && exercises.length > 0 && doneCount === exercises.length;
        const streak = calcMemberStreak(m.id);
        const praiseObj = appState.praises[today]?.[m.id] || { best: 0, cool: 0, fight: 0 };

        let statusText = "아직 기록 전";
        if (rec) {
          if (allDone) statusText = "오늘 목표 100% 완료!";
          else statusText = `${doneCount}/${exercises.length} 달성` + (rec.reason ? ` · 사유: ${rec.reason}` : "");
        }

        const chipsHtml = exercises.map(ex => {
          const st = rec ? ex.status : "";
          const cls = st === "done" ? "done" : st === "miss" ? "miss" : "";
          const mark = st === "done" ? "✓ " : st === "miss" ? "✕ " : "";
          return `<span class="ex-chip ${cls}">${mark}${escapeHtml(ex.name)} ${ex.target}${escapeHtml(ex.unit || "회")}</span>`;
        }).join("");

        return `
          <div class="member-card ${allDone ? "done" : ""}">
            <div class="member-top">
              <div class="member-info">
                <div class="avatar" style="background:${m.light};">${m.emoji}</div>
                <div>
                  <div class="member-name">
                    <span>${escapeHtml(m.name)}</span>
                    ${streak > 0 ? `<span class="streak-chip">🔥 ${streak}일 연속</span>` : ""}
                  </div>
                  <div class="member-sub">${escapeHtml(statusText)}</div>
                </div>
              </div>
              <button class="quick-rec-btn" onclick="goRecordToday('${m.id}')">${rec ? "수정" : "기록하기"}</button>
            </div>
            <div class="member-ex-chips">${chipsHtml}</div>
            <div class="praise-bar">
              <div class="praise-btns">
                <button class="praise-btn" onclick="addPraise('${m.id}','best')">👍 최고야 <strong>${praiseObj.best || 0}</strong></button>
                <button class="praise-btn" onclick="addPraise('${m.id}','cool')">🌟 멋져 <strong>${praiseObj.cool || 0}</strong></button>
                <button class="praise-btn" onclick="addPraise('${m.id}','fight')">🔥 파이팅 <strong>${praiseObj.fight || 0}</strong></button>
              </div>
            </div>
          </div>
        `;
      }).join("");
    }

    function addPraise(memberId, type) {
      const today = getTodayStr();
      if (!appState.praises[today]) appState.praises[today] = {};
      if (!appState.praises[today][memberId]) appState.praises[today][memberId] = { best: 0, cool: 0, fight: 0 };
      appState.praises[today][memberId][type] = (appState.praises[today][memberId][type] || 0) + 1;
      saveState(true);
      playBeep(880, 0.08);
      renderHome();
    }

    /* ================= 30분 카운트다운 타이머 ================= */
    function openTimer() {
      renderTimerTargets();
      updateTimerDisplay();
      document.getElementById("timerOverlay").classList.add("open");
    }

    function closeTimer() {
      if (timerState === "running") {
        if (!confirm("타이머가 실행 중입니다. 일시정지하고 닫을까요?")) return;
        pauseTimer();
      }
      document.getElementById("timerOverlay").classList.remove("open");
    }

    function renderTimerTargets() {
      const plan = getPlanForDate(getTodayStr());
      const wrap = document.getElementById("timerTargetsList");
      wrap.innerHTML = appState.members.map(m => {
        const list = (plan.exercises[m.id] || [])
          .map(e => `${escapeHtml(e.name)} ${e.target}${escapeHtml(e.unit || "회")}`)
          .join(" · ");
        return `
          <div class="timer-target-row">
            <span class="timer-target-who">${m.emoji} ${escapeHtml(m.name)}</span>
            <span class="timer-target-list">${list || "등록된 운동 없음"}</span>
          </div>
        `;
      }).join("");
    }

    function toggleTimer() {
      if (timerState === "running") {
        pauseTimer();
      } else {
        startTimer();
      }
    }

    function startTimer() {
      if (timerRemainingMs <= 0) {
        timerRemainingMs = TIMER_TOTAL_SEC * 1000;
      }
      timerState = "running";
      timerEndTimestamp = Date.now() + timerRemainingMs;
      requestWakeLock();
      playBeep(660, 0.12);

      clearInterval(timerInterval);
      timerInterval = setInterval(() => {
        timerRemainingMs = Math.max(0, timerEndTimestamp - Date.now());
        updateTimerDisplay();
        if (timerRemainingMs <= 0) {
          clearInterval(timerInterval);
          timerState = "idle";
          releaseWakeLock();
          playFinishFanfare();
          updateTimerButtons();
          document.getElementById("timerStatusText").textContent = "🎉 30분 홈트 완료!";
          showToast("30분 홈트 완료! 오늘 기록을 남겨보세요.");
        }
      }, 200);

      updateTimerButtons();
      updateTimerDisplay();
    }

    function pauseTimer() {
      if (timerState !== "running") return;
      timerRemainingMs = Math.max(0, timerEndTimestamp - Date.now());
      clearInterval(timerInterval);
      timerState = "paused";
      releaseWakeLock();
      playBeep(440, 0.08);
      updateTimerButtons();
      updateTimerDisplay();
    }

    function resetTimer() {
      clearInterval(timerInterval);
      timerState = "idle";
      timerRemainingMs = TIMER_TOTAL_SEC * 1000;
      releaseWakeLock();
      updateTimerButtons();
      updateTimerDisplay();
    }

    function finishTimerAndRecord() {
      clearInterval(timerInterval);
      timerState = "idle";
      releaseWakeLock();
      document.getElementById("timerOverlay").classList.remove("open");
      resetTimer();
      goRecordToday();
      showToast("수고하셨습니다! 가족별 달성 여부를 체크해 주세요.");
    }

    function updateTimerButtons() {
      const btn = document.getElementById("timerToggleBtn");
      const status = document.getElementById("timerStatusText");
      const circle = document.getElementById("timerCircle");

      if (timerState === "running") {
        btn.textContent = "⏸ 일시정지";
        btn.className = "t-btn t-btn-pause";
        status.textContent = "🔥 열심히 운동 중!";
        circle.style.stroke = "#34D399";
      } else if (timerState === "paused") {
        btn.textContent = "▶ 다시 시작";
        btn.className = "t-btn t-btn-start";
        status.textContent = "⏸ 잠시 쉬는 중";
        circle.style.stroke = "#FBBF24";
      } else {
        btn.textContent = "▶ 시작하기";
        btn.className = "t-btn t-btn-start";
        status.textContent = "준비 완료";
        circle.style.stroke = "#38BDF8";
      }
    }

    function updateTimerDisplay() {
      const totalSec = Math.ceil(timerRemainingMs / 1000);
      const min = String(Math.floor(totalSec / 60)).padStart(2, "0");
      const sec = String(totalSec % 60).padStart(2, "0");
      document.getElementById("timerDigits").textContent = `${min}:${sec}`;

      const circumference = 2 * Math.PI * 120; // 753.98
      const ratio = timerRemainingMs / (TIMER_TOTAL_SEC * 1000);
      const offset = circumference * (1 - ratio);
      document.getElementById("timerCircle").style.strokeDashoffset = offset;

      const elapsedMin = Math.floor((TIMER_TOTAL_SEC * 1000 - timerRemainingMs) / 60000);
      document.getElementById("timerSubInfo").textContent =
        elapsedMin > 0 ? `${elapsedMin}분 운동 진행 중 · 화면 꺼짐 방지 작동` : "오늘도 가족과 함께 파이팅!";
    }

    async function requestWakeLock() {
      try {
        if ("wakeLock" in navigator) {
          wakeLockObj = await navigator.wakeLock.request("screen");
        }
      } catch (e) {}
    }

    function releaseWakeLock() {
      try {
        if (wakeLockObj) {
          wakeLockObj.release();
          wakeLockObj = null;
        }
      } catch (e) {}
    }

    document.addEventListener("visibilitychange", () => {
      if (document.visibilityState === "visible" && timerState === "running") {
        requestWakeLock();
      }
    });

    function playBeep(freq = 660, duration = 0.12) {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        const ctx = new AudioCtx();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "sine";
        osc.frequency.value = freq;
        gain.gain.setValueAtTime(0.15, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + duration);
      } catch (e) {}
    }

    function playFinishFanfare() {
      [523.25, 659.25, 783.99, 1046.5].forEach((f, idx) => {
        setTimeout(() => playBeep(f, 0.2), idx * 150);
      });
    }

    /* ================= 일일 운동 기록 탭 ================= */
    function setRecordDateToday() {
      document.getElementById("recordDateInput").value = getTodayStr();
      renderRecordForm();
    }

    function shiftRecordDate(diff) {
      const input = document.getElementById("recordDateInput");
      input.value = addDays(input.value || getTodayStr(), diff);
      renderRecordForm();
    }

    function renderRecordMemberTabs() {
      const wrap = document.getElementById("recordMemberTabs");
      const dateStr = document.getElementById("recordDateInput").value || getTodayStr();
      wrap.innerHTML = appState.members.map(m => {
        const activeCls = currentRecordMember === m.id ? `active-${m.id}` : "";
        const hasRec = Boolean(appState.records[dateStr]?.[m.id]);
        return `
          <button class="m-tab ${activeCls}" onclick="selectRecordMember('${m.id}')">
            <span>${m.emoji} ${escapeHtml(m.name)}</span>
            ${hasRec ? `<span style="font-size:11px;">●</span>` : ""}
          </button>
        `;
      }).join("");
    }

    function selectRecordMember(id) {
      currentRecordMember = id;
      renderRecordForm();
    }

    function renderRecordForm() {
      const dateInput = document.getElementById("recordDateInput");
      if (!dateInput.value) dateInput.value = getTodayStr();
      const dateStr = dateInput.value;

      renderRecordMemberTabs();

      const plan = getPlanForDate(dateStr);
      const existing = appState.records[dateStr]?.[currentRecordMember];
      const exercises = existing?.snapshot || plan.exercises[currentRecordMember] || [];

      tempRecordStatuses = {};
      exercises.forEach(ex => {
        tempRecordStatuses[ex.id] = existing ? (ex.status || "done") : "done";
      });
      selectedMissReason = existing?.reason || "";

      const listEl = document.getElementById("recordExerciseList");
      if (exercises.length === 0) {
        listEl.innerHTML = `<div style="text-align:center; padding:24px; color:var(--sub); font-size:14px;">등록된 운동이 없습니다. [주간계획] 탭에서 운동을 추가해 주세요.</div>`;
      } else {
        listEl.innerHTML = exercises.map(ex => {
          const st = tempRecordStatuses[ex.id];
          return `
            <div class="ex-check-row" data-ex-id="${ex.id}">
              <div>
                <div class="ex-check-name">${escapeHtml(ex.name)}</div>
                <div class="ex-check-target">목표: ${ex.target}${escapeHtml(ex.unit || "회")}</div>
              </div>
              <div class="ox-group">
                <button class="ox-btn ${st === "done" ? "sel-done" : ""}" onclick="setExerciseStatus('${ex.id}','done')">달성 O</button>
                <button class="ox-btn ${st === "miss" ? "sel-miss" : ""}" onclick="setExerciseStatus('${ex.id}','miss')">미달성 X</button>
              </div>
            </div>
          `;
        }).join("");
      }

      document.getElementById("recordMemoInput").value = existing?.memo || "";
      document.getElementById("recordDoneMemoInput").value = existing?.memo || "";
      renderMissReasonUI();
    }

    function setExerciseStatus(exId, status) {
      tempRecordStatuses[exId] = status;
      const row = document.querySelector(`.ex-check-row[data-ex-id="${exId}"]`);
      if (row) {
        const btns = row.querySelectorAll(".ox-btn");
        btns[0].classList.toggle("sel-done", status === "done");
        btns[1].classList.toggle("sel-miss", status === "miss");
      }
      renderMissReasonUI();
    }

    function markAllExercises(status) {
      Object.keys(tempRecordStatuses).forEach(id => {
        setExerciseStatus(id, status);
      });
    }

    function renderMissReasonUI() {
      const hasMiss = Object.values(tempRecordStatuses).includes("miss");
      document.getElementById("missReasonBox").style.display = hasMiss ? "block" : "none";
      document.getElementById("doneMemoBox").style.display = hasMiss ? "none" : "block";

      if (hasMiss) {
        const wrap = document.getElementById("reasonTagsWrap");
        wrap.innerHTML = MISS_REASONS.map(r => `
          <button class="reason-tag ${selectedMissReason === r ? "selected" : ""}" onclick="selectMissReason('${r}')">${r}</button>
        `).join("");
      }
    }

    function selectMissReason(reason) {
      selectedMissReason = selectedMissReason === reason ? "" : reason;
      renderMissReasonUI();
    }

    function saveDailyRecord() {
      const dateStr = document.getElementById("recordDateInput").value || getTodayStr();
      const plan = getPlanForDate(dateStr);
      const existing = appState.records[dateStr]?.[currentRecordMember];
      const baseExercises = existing?.snapshot || plan.exercises[currentRecordMember] || [];

      const snapshot = baseExercises.map(ex => ({
        id: ex.id,
        name: ex.name,
        target: Number(ex.target) || 0,
        unit: ex.unit || "회",
        status: tempRecordStatuses[ex.id] || "done"
      }));

      const hasMiss = snapshot.some(x => x.status === "miss");
      if (hasMiss && !selectedMissReason && !document.getElementById("recordMemoInput").value.trim()) {
        showToast("미달성 사유를 선택하거나 메모를 입력해 주세요.");
        return;
      }

      if (!appState.records[dateStr]) appState.records[dateStr] = {};
      appState.records[dateStr][currentRecordMember] = {
        snapshot,
        reason: hasMiss ? (selectedMissReason || "기타") : "",
        memo: hasMiss
          ? document.getElementById("recordMemoInput").value.trim()
          : document.getElementById("recordDoneMemoInput").value.trim(),
        updatedAt: Date.now()
      };

      saveState();
      renderRecordMemberTabs();
      renderHome();
    }

    /* ================= 주간 계획 설정 탭 ================= */
    function shiftPlanWeek(diffDays) {
      currentPlanWeekMonday = addDays(currentPlanWeekMonday, diffDays);
      loadPlanIntoEditor();
    }

    function loadPlanIntoEditor() {
      tempPlanData = getPlanForWeek(currentPlanWeekMonday);
      const sunday = addDays(currentPlanWeekMonday, 6);
      const thisMon = getMondayOfDate(getTodayStr());

      document.getElementById("planWeekLabel").textContent =
        currentPlanWeekMonday === thisMon ? "이번 주" : currentPlanWeekMonday > thisMon ? "다가올 주" : "지난 주";
      document.getElementById("planWeekRangeText").textContent =
        `${currentPlanWeekMonday.slice(5).replace("-", "/")} (월) ~ ${sunday.slice(5).replace("-", "/")} (일)`;

      document.getElementById("planRewardInput").value = tempPlanData.reward || "";
      document.getElementById("planTargetRange").value = tempPlanData.targetRate || 80;
      document.getElementById("planTargetVal").textContent = `${tempPlanData.targetRate || 80}%`;

      renderPlanMemberTabs();
      renderPlanExerciseRows();
    }

    function renderPlanMemberTabs() {
      const wrap = document.getElementById("planMemberTabs");
      wrap.innerHTML = appState.members.map(m => `
        <button class="m-tab ${currentPlanMember === m.id ? `active-${m.id}` : ""}" onclick="switchPlanMember('${m.id}')">
          ${m.emoji} ${escapeHtml(m.name)}
        </button>
      `).join("");
    }

    function syncCurrentPlanInputsToTemp() {
      if (!tempPlanData) return;
      tempPlanData.reward = document.getElementById("planRewardInput").value.trim() || "주말 가족 외식 🍖";
      tempPlanData.targetRate = Number(document.getElementById("planTargetRange").value) || 80;

      const rows = document.querySelectorAll("#planExerciseRows .plan-ex-item");
      const list = [];
      rows.forEach((row, idx) => {
        const name = row.querySelector(".p-name").value.trim();
        const target = Number(row.querySelector(".p-target").value) || 0;
        const unit = row.querySelector(".p-unit").value.trim() || "회";
        const exId = row.dataset.exId || `ex_${Date.now()}_${idx}`;
        if (name) {
          list.push({ id: exId, name, target, unit });
        }
      });
      tempPlanData.exercises[currentPlanMember] = list;
    }

    function switchPlanMember(id) {
      syncCurrentPlanInputsToTemp();
      currentPlanMember = id;
      renderPlanMemberTabs();
      renderPlanExerciseRows();
    }

    function renderPlanExerciseRows() {
      const wrap = document.getElementById("planExerciseRows");
      const list = tempPlanData.exercises[currentPlanMember] || [];
      wrap.innerHTML = list.map((ex, idx) => `
        <div class="plan-ex-item" data-ex-id="${ex.id}">
          <input type="text" class="p-name" value="${escapeHtml(ex.name)}" placeholder="운동명" />
          <input type="number" class="p-target" value="${ex.target}" min="1" placeholder="목표" />
          <input type="text" class="p-unit" value="${escapeHtml(ex.unit || "회")}" placeholder="회/초" />
          <button class="btn-del-ex" onclick="removePlanExerciseRow(${idx})">×</button>
        </div>
      `).join("");
    }

    function addPlanExerciseRow() {
      syncCurrentPlanInputsToTemp();
      tempPlanData.exercises[currentPlanMember].push({
        id: "ex_" + Date.now(),
        name: "",
        target: 20,
        unit: "회"
      });
      renderPlanExerciseRows();
    }

    function removePlanExerciseRow(idx) {
      syncCurrentPlanInputsToTemp();
      tempPlanData.exercises[currentPlanMember].splice(idx, 1);
      renderPlanExerciseRows();
    }

    function saveWeeklyPlan() {
      syncCurrentPlanInputsToTemp();
      appState.weeklyPlans[currentPlanWeekMonday] = JSON.parse(JSON.stringify(tempPlanData));
      saveState();
      renderHome();
    }

    /* ================= 기간별 실적 통계 대시보드 ================= */
    function setStatsPeriod(p) {
      statsPeriod = p;
      document.querySelectorAll("#statsPeriodPills .period-pill").forEach(el => {
        el.classList.toggle("active", el.dataset.period === p);
      });
      renderStats();
    }

    function setStatsMemberFilter(m) {
      statsMemberFilter = m;
      renderStats();
    }

    function shiftStatsPeriod(dir) {
      const d = new Date(statsAnchorDate);
      if (statsPeriod === "week") d.setDate(d.getDate() + dir * 7);
      else if (statsPeriod === "month") d.setMonth(d.getMonth() + dir);
      else if (statsPeriod === "quarter") d.setMonth(d.getMonth() + dir * 3);
      else if (statsPeriod === "half") d.setMonth(d.getMonth() + dir * 6);
      else if (statsPeriod === "year") d.setFullYear(d.getFullYear() + dir);
      statsAnchorDate = d;
      renderStats();
    }

    function getMemberIdsForFilter() {
      return statsMemberFilter === "all" ? appState.members.map(m => m.id) : [statsMemberFilter];
    }

    function aggregateDates(dateList, memberIds) {
      let totalItems = 0;
      let doneItems = 0;
      let totalReps = 0;
      let recordedEntries = 0;
      const reasons = {};

      dateList.forEach(dStr => {
        const dayRec = appState.records[dStr];
        if (!dayRec) return;
        memberIds.forEach(mId => {
          const rec = dayRec[mId];
          if (!rec || !rec.snapshot) return;
          recordedEntries++;
          rec.snapshot.forEach(ex => {
            totalItems++;
            if (ex.status === "done") {
              doneItems++;
              totalReps += Number(ex.target) || 0;
            }
          });
          if (rec.reason) {
            reasons[rec.reason] = (reasons[rec.reason] || 0) + 1;
          }
        });
      });

      const rate = totalItems > 0 ? Math.round((doneItems / totalItems) * 100) : null;
      return { totalItems, doneItems, totalReps, recordedEntries, rate, reasons };
    }

    function getDatesInRange(startStr, endStr) {
      const out = [];
      let cur = startStr;
      while (cur <= endStr) {
        out.push(cur);
        cur = addDays(cur, 1);
      }
      return out;
    }

    function renderStats() {
      // 멤버 필터 버튼
      const filterWrap = document.getElementById("statsMemberFilters");
      const filters = [{ id: "all", label: "👨‍👩‍👧 가족 전체" }].concat(
        appState.members.map(m => ({ id: m.id, label: `${m.emoji} ${m.name}` }))
      );
      filterWrap.innerHTML = filters.map(f => `
        <button class="filter-chip ${statsMemberFilter === f.id ? "active" : ""}" onclick="setStatsMemberFilter('${f.id}')">
          ${escapeHtml(f.label)}
        </button>
      `).join("");

      const memberIds = getMemberIdsForFilter();
      const y = statsAnchorDate.getFullYear();
      const m = statsAnchorDate.getMonth(); // 0~11

      let title = "";
      let buckets = []; // { label, dates }
      let allPeriodDates = [];

      if (statsPeriod === "week") {
        const mon = getMondayOfDate(formatDate(statsAnchorDate));
        const sun = addDays(mon, 6);
        title = `${mon.replace(/-/g, ".")} ~ ${sun.slice(5).replace("-", ".")}`;
        const dayNames = ["월", "화", "수", "목", "금", "토", "일"];
        for (let i = 0; i < 7; i++) {
          const dStr = addDays(mon, i);
          buckets.push({ label: dayNames[i], dates: [dStr] });
          allPeriodDates.push(dStr);
        }
      } else if (statsPeriod === "month") {
        title = `${y}년 ${m + 1}월`;
        const firstDay = formatDate(new Date(y, m, 1));
        const lastDay = formatDate(new Date(y, m + 1, 0));
        allPeriodDates = getDatesInRange(firstDay, lastDay);
        // 1주차 ~ 5주차 분할
        for (let w = 0; w < 5; w++) {
          const slice = allPeriodDates.slice(w * 7, (w + 1) * 7);
          if (slice.length > 0) {
            buckets.push({ label: `${w + 1}주차`, dates: slice });
          }
        }
      } else if (statsPeriod === "quarter") {
        const q = Math.floor(m / 3) + 1;
        const startM = (q - 1) * 3;
        title = `${y}년 ${q}분기 (${startM + 1}~${startM + 3}월)`;
        for (let i = 0; i < 3; i++) {
          const dates = getDatesInRange(formatDate(new Date(y, startM + i, 1)), formatDate(new Date(y, startM + i + 1, 0)));
          buckets.push({ label: `${startM + i + 1}월`, dates });
          allPeriodDates.push(...dates);
        }
      } else if (statsPeriod === "half") {
        const isFirstHalf = m < 6;
        const startM = isFirstHalf ? 0 : 6;
        title = `${y}년 ${isFirstHalf ? "상반기 (1~6월)" : "하반기 (7~12월)"}`;
        for (let i = 0; i < 6; i++) {
          const dates = getDatesInRange(formatDate(new Date(y, startM + i, 1)), formatDate(new Date(y, startM + i + 1, 0)));
          buckets.push({ label: `${startM + i + 1}월`, dates });
          allPeriodDates.push(...dates);
        }
      } else if (statsPeriod === "year") {
        title = `${y}년 연간 실적`;
        for (let i = 0; i < 12; i++) {
          const dates = getDatesInRange(formatDate(new Date(y, i, 1)), formatDate(new Date(y, i + 1, 0)));
          buckets.push({ label: `${i + 1}월`, dates });
          allPeriodDates.push(...dates);
        }
      }

      document.getElementById("statsPeriodTitle").textContent = title;

      // 목표 기준 (현재 주간 계획의 기준율)
      const refPlan = getPlanForDate(formatDate(statsAnchorDate));
      const targetRate = Number(refPlan.targetRate || 80);
      document.getElementById("chartTargetBadge").textContent = `목표 ${targetRate}%`;

      const summary = aggregateDates(allPeriodDates, memberIds);
      const displayRate = summary.rate === null ? 0 : summary.rate;

      document.getElementById("kpiRate").textContent = `${displayRate}%`;
      document.getElementById("kpiRateSub").textContent = `기록 ${summary.recordedEntries}건 기준`;
      document.getElementById("kpiItemCount").textContent = `${summary.doneItems} / ${summary.totalItems}`;
      document.getElementById("kpiTotalReps").textContent = summary.totalReps.toLocaleString();
      document.getElementById("kpiGoalSub").textContent = `기준 ${targetRate}% 이상`;

      const goalEl = document.getElementById("kpiGoalStatus");
      if (summary.recordedEntries === 0) {
        goalEl.textContent = "기록 없음";
        goalEl.style.color = "var(--sub)";
      } else if (displayRate >= targetRate) {
        goalEl.textContent = "🎉 목표 달성";
        goalEl.style.color = "var(--success)";
      } else {
        goalEl.textContent = "🔥 노력 필요";
        goalEl.style.color = "var(--danger)";
      }

      // 차트 그리기
      const labels = buckets.map(b => b.label);
      const values = buckets.map(b => {
        const agg = aggregateDates(b.dates, memberIds);
        return agg.rate === null ? 0 : agg.rate;
      });
      const barColors = values.map(v => v >= targetRate ? "#00B074" : v > 0 ? "#3182F6" : "#E2E8F0");

      renderStatsChart(labels, values, barColors, targetRate);
      renderHeatmap(y, memberIds);
      renderReasonStats(summary.reasons);
    }

    function renderStatsChart(labels, values, colors, targetRate) {
      const ctx = document.getElementById("statsChart").getContext("2d");
      if (statsChartInstance) {
        statsChartInstance.destroy();
      }

      const targetLinePlugin = {
        id: "targetLine",
        afterDatasetsDraw(chart) {
          const { ctx, chartArea: { left, right }, scales: { y } } = chart;
          const yPos = y.getPixelForValue(targetRate);
          ctx.save();
          ctx.beginPath();
          ctx.setLineDash([6, 4]);
          ctx.strokeStyle = "#F59E0B";
          ctx.lineWidth = 2;
          ctx.moveTo(left, yPos);
          ctx.lineTo(right, yPos);
          ctx.stroke();
          ctx.fillStyle = "#D97706";
          ctx.font = "bold 11px 'NEXON Lv2 Gothic', sans-serif";
          ctx.fillText(`목표 ${targetRate}%`, right - 54, yPos - 6);
          ctx.restore();
        }
      };

      statsChartInstance = new Chart(ctx, {
        type: "bar",
        data: {
          labels,
          datasets: [{
            label: "달성률 (%)",
            data: values,
            backgroundColor: colors,
            borderRadius: 8,
            maxBarThickness: 32
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              callbacks: {
                label: (c) => ` 달성률: ${c.raw}%`
              }
            }
          },
          scales: {
            y: {
              beginAtZero: true,
              max: 100,
              ticks: { callback: v => v + "%", stepSize: 20, font: { size: 11 } },
              grid: { color: "#F1F5F9" }
            },
            x: {
              grid: { display: false },
              ticks: { font: { size: 11 } }
            }
          }
        },
        plugins: [targetLinePlugin]
      });
    }

    function renderHeatmap(year, memberIds) {
      document.getElementById("heatmapYearLabel").textContent = year;
      const grid = document.getElementById("heatmapGrid");
      const start = new Date(year, 0, 1);
      const end = new Date(year, 11, 31);
      const padStart = start.getDay(); // 일요일=0 기준 정렬

      let html = "";
      for (let i = 0; i < padStart; i++) {
        html += `<div class="hm-cell" style="background:transparent;"></div>`;
      }

      let cur = new Date(start);
      while (cur <= end) {
        const dStr = formatDate(cur);
        const agg = aggregateDates([dStr], memberIds);
        let cls = "hm-cell";
        let tip = `${dStr}: 미기록`;
        if (agg.recordedEntries > 0) {
          tip = `${dStr}: 달성률 ${agg.rate}%`;
          if (agg.rate === 0) cls += " hm-miss";
          else if (agg.rate < 50) cls += " hm-1";
          else if (agg.rate < 90) cls += " hm-2";
          else cls += " hm-3";
        }
        html += `<div class="${cls}" title="${tip}"></div>`;
        cur.setDate(cur.getDate() + 1);
      }
      grid.innerHTML = html;
    }

    function renderReasonStats(reasonsMap) {
      const wrap = document.getElementById("reasonStatsWrap");
      const entries = Object.entries(reasonsMap).sort((a, b) => b[1] - a[1]);
      if (entries.length === 0) {
        wrap.innerHTML = `<div style="text-align:center; padding:16px 0; color:var(--sub); font-size:13px;">해당 기간에 기록된 미달성 사유가 없습니다. 👍</div>`;
        return;
      }
      const total = entries.reduce((sum, [, cnt]) => sum + cnt, 0);
      wrap.innerHTML = entries.map(([reason, cnt]) => {
        const pct = Math.round((cnt / total) * 100);
        return `
          <div class="reason-stat-row">
            <div class="reason-stat-top">
              <strong>${escapeHtml(reason)}</strong>
              <span style="color:var(--sub);">${cnt}회 (${pct}%)</span>
            </div>
            <div class="reason-bar-bg">
              <div class="reason-bar-fill" style="width:${pct}%"></div>
            </div>
          </div>
        `;
      }).join("");
    }

    /* ================= 설정 & 거실 벽면용 QR코드 ================= */
    function renderSettings() {
      const urlInput = document.getElementById("qrUrlInput");
      if (!urlInput.value) {
        urlInput.value = window.location.href.split("#")[0];
      }
      generateQR();

      document.getElementById("nameDad").value = appState.members[0].name;
      document.getElementById("nameMom").value = appState.members[1].name;
      document.getElementById("nameKid").value = appState.members[2].name;
    }

    function generateQR() {
      const url = document.getElementById("qrUrlInput").value.trim() || window.location.href;
      const wrap = document.getElementById("qrCanvasWrap");
      wrap.innerHTML = "";
      document.getElementById("qrUrlPreview").textContent = url;
      new QRCode(wrap, {
        text: url,
        width: 180,
        height: 180,
        colorDark: "#191F28",
        colorLight: "#FFFFFF",
        correctLevel: QRCode.CorrectLevel.H
      });
    }

    function downloadQRCard() {
      const qrCanvas = document.querySelector("#qrCanvasWrap canvas");
      const qrImg = document.querySelector("#qrCanvasWrap img");
      const source = qrCanvas || qrImg;
      if (!source) {
        showToast("QR코드를 먼저 생성해 주세요.");
        return;
      }

      const canvas = document.createElement("canvas");
      canvas.width = 640;
      canvas.height = 820;
      const ctx = canvas.getContext("2d");

      // 배경 카드
      ctx.fillStyle = "#FFFFFF";
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      // 테두리
      ctx.strokeStyle = "#3182F6";
      ctx.lineWidth = 14;
      ctx.strokeRect(24, 24, canvas.width - 48, canvas.height - 48);

      // 제목
      ctx.fillStyle = "#191F28";
      ctx.textAlign = "center";
      ctx.font = "bold 46px 'Jua', sans-serif";
      ctx.fillText("이니가족 홈트레이닝", canvas.width / 2, 122);

      ctx.fillStyle = "#3182F6";
      ctx.font = "bold 24px 'NEXON Lv2 Gothic', sans-serif";
      ctx.fillText("매일 저녁 30분 · 가족 건강 챌린지", canvas.width / 2, 172);

      // QR 코드 중앙 배치
      ctx.drawImage(source, (canvas.width - 380) / 2, 225, 380, 380);

      // 하단 안내
      ctx.fillStyle = "#475569";
      ctx.font = "bold 24px 'NEXON Lv2 Gothic', sans-serif";
      ctx.fillText("스마트폰 카메라로 스캔해 바로 시작하세요!", canvas.width / 2, 685);

      ctx.fillStyle = "#94A3B8";
      ctx.font = "18px 'NEXON Lv2 Gothic', sans-serif";
      ctx.fillText("최초 접속 비밀번호: " + appState.password, canvas.width / 2, 732);

      const link = document.createElement("a");
      link.download = "이니가족_홈트레이닝_거실QR.png";
      link.href = canvas.toDataURL("image/png");
      link.click();
      showToast("거실 부착용 QR 이미지가 저장되었습니다!");
    }

    function saveMemberNames() {
      appState.members[0].name = document.getElementById("nameDad").value.trim() || "아빠";
      appState.members[1].name = document.getElementById("nameMom").value.trim() || "엄마";
      appState.members[2].name = document.getElementById("nameKid").value.trim() || "이니";
      saveState();
      renderAll();
    }

    function changePassword() {
      const val = document.getElementById("newPasswordInput").value.trim();
      if (!/^\d{4}$/.test(val)) {
        showToast("비밀번호는 숫자 4자리로 입력해 주세요.");
        return;
      }
      appState.password = val;
      document.getElementById("newPasswordInput").value = "";
      saveState();
      showToast(`비밀번호가 ${val}로 변경되었습니다.`);
    }

    function exportBackup() {
      const blob = new Blob([JSON.stringify(appState, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = `이니가족_홈트_백업_${getTodayStr()}.json`;
      a.click();
      showToast("백업 파일이 다운로드되었습니다.");
    }

    function importBackup(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          if (!parsed.weeklyPlans || !parsed.members) throw new Error();
          appState = parsed;
          saveState();
          renderAll();
          showToast("백업 데이터를 성공적으로 복원했습니다!");
        } catch {
          showToast("올바른 백업 파일이 아닙니다.");
        }
      };
      reader.readAsText(file);
      event.target.value = "";
    }

    function logoutAutoLogin() {
      localStorage.removeItem(AUTH_KEY);
      checkAutoLogin();
      showToast("잠금 상태로 전환되었습니다.");
    }

    function resetAllData() {
      if (!confirm("모든 운동 기록과 주간 계획을 초기화할까요? (복구 불가)")) return;
      appState = getDefaultState();
      saveState();
      renderAll();
      showToast("모든 데이터가 초기화되었습니다.");
    }

    /* ================= 공통 유틸 ================= */
    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.remove("show"), 2400);
    }

    function renderAll() {
      renderHome();
      const activeTab = document.querySelector(".tab-view.active")?.id;
      if (activeTab === "tabRecord") renderRecordForm();
      if (activeTab === "tabPlan") loadPlanIntoEditor();
      if (activeTab === "tabStats") renderStats();
      if (activeTab === "tabSettings") renderSettings();
    }

    /* ================= 초기화 ================= */
    window.addEventListener("DOMContentLoaded", () => {
      checkAutoLogin();
      document.getElementById("recordDateInput").value = getTodayStr();
      renderHome();
      initFirebase();
    });
  </script>
</body>
</html>
