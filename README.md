# tmh-nicu-iv-calculation
tmh-nicu-iv-calculation
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TMH Paediatric and NICU IV Medication Calculation</title>
  <style>
    :root {
      --bg-canvas: #f8fafc;
      --bg-card: #ffffff;
      --border-subtle: #e2e8f0;
      --border-strong: #cbd5e1;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;
      --brand-navy: #1e3a8a;
      --brand-navy-hover: #172554;
      --brand-teal: #0f766e;
      --brand-teal-hover: #115e59;
      --ipmoe-pink: #e89eb8;
      --ipmoe-pink-border: #d484a0;
      --ipmoe-brown: #8d5b4c;
      --ipmoe-brown-border: #6d4337;
      --ipmoe-cream: #fffdf0;
      --ipmoe-border: #d4c494;
      --ipmoe-blue: #1d4ed8;
      --ipmoe-red: #c62828;
      --ok-bg: #ecfdf5;
      --ok-border: #10b981;
      --ok-text: #065f46;
      --err-bg: #fef2f2;
      --err-border: #ef4444;
      --err-text: #991b1b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      background-color: var(--bg-canvas);
      color: var(--text-primary);
      line-height: 1.45;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Header Bar */
    .app-header {
      background: linear-gradient(135deg, #1e3a8a 0%, #1e40af 100%);
      color: #ffffff;
      padding: 12px 16px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.14);
      position: sticky;
      top: 0;
      z-index: 30;
    }

    .header-inner {
      max-width: 1140px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .brand-group {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-icon {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.25);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .brand-title {
      font-size: 16.5px;
      font-weight: 800;
      letter-spacing: -0.01em;
      line-height: 1.2;
    }

    .brand-subtitle {
      font-size: 11.5px;
      color: #bfdbfe;
      font-weight: 500;
      margin-top: 2px;
    }

    .header-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    /* Trainee Name Input in Header */
    .trainee-box {
      display: flex;
      align-items: center;
      gap: 6px;
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.3);
      padding: 4px 10px;
      border-radius: 9px;
    }

    .trainee-box label {
      font-size: 11.5px;
      font-weight: 700;
      color: #e0f2fe;
      white-space: nowrap;
    }

    .trainee-input {
      background: #ffffff;
      color: #0f172a;
      border: none;
      border-radius: 6px;
      padding: 4px 8px;
      font-size: 12.5px;
      font-weight: 700;
      width: 155px;
      outline: none;
    }

    .trainee-input::placeholder {
      color: #94a3b8;
      font-weight: 500;
    }

    /* Countdown Timer Badge */
    .timer-badge {
      display: flex;
      align-items: center;
      gap: 5px;
      background: rgba(15, 118, 110, 0.85);
      border: 1px solid #5eead4;
      padding: 6px 11px;
      border-radius: 9px;
      font-size: 12.5px;
      font-weight: 800;
      color: #ffffff;
      font-variant-numeric: tabular-nums;
      transition: all 0.2s ease;
    }

    .timer-badge.warning {
      background: #d97706;
      border-color: #fde68a;
      color: #ffffff;
    }

    .timer-badge.critical {
      background: #dc2626;
      border-color: #fecaca;
      color: #ffffff;
      animation: pulseTimer 1s infinite;
    }

    @keyframes pulseTimer {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.72; }
    }

    .score-badge {
      background: rgba(15, 23, 42, 0.45);
      border: 1px solid rgba(255, 255, 255, 0.22);
      padding: 6px 11px;
      border-radius: 9px;
      font-size: 12px;
      font-weight: 700;
      color: #e2e8f0;
    }

    .score-badge strong {
      color: #5eead4;
      font-weight: 800;
      margin-left: 3px;
    }

    .new-round-btn {
      background: #0f766e;
      border: 1px solid #2dd4bf;
      color: #ffffff;
      padding: 6px 12px;
      border-radius: 9px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      transition: background 0.15s ease;
    }

    .new-round-btn:hover {
      background: #115e59;
    }

    /* Main Container */
    .main-container {
      max-width: 1140px;
      width: 100%;
      margin: 0 auto;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      flex: 1;
    }

    /* 15-Question Navigator Panel */
    .q-nav-card {
      background: #ffffff;
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 10px 14px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .q-nav-legend {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      font-size: 11.5px;
      font-weight: 700;
      color: var(--text-secondary);
    }

    .legend-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 5px;
    }

    .legend-tag {
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 10.5px;
      font-weight: 800;
    }

    .legend-tag.part-a {
      background: #fef3c7;
      color: #92400e;
      border: 1px solid #fde68a;
    }

    .legend-tag.part-b {
      background: #dbeafe;
      color: #1e40af;
      border: 1px solid #bfdbfe;
    }

    .legend-tag.part-c {
      background: #e0e7ff;
      color: #3730a3;
      border: 1px solid #c7d2fe;
    }

    .legend-tag.part-d {
      background: #fee2e2;
      color: #991b1b;
      border: 1px solid #fecaca;
    }

    .q-pills {
      display: grid;
      grid-template-columns: repeat(15, 1fr);
      gap: 5px;
    }

    .q-pill {
      padding: 6px 2px;
      border-radius: 8px;
      border: 1.5px solid var(--border-subtle);
      background: #f8fafc;
      color: var(--text-secondary);
      font-size: 11.5px;
      font-weight: 800;
      cursor: pointer;
      transition: all 0.15s ease;
      text-align: center;
    }

    .q-pill:hover {
      border-color: var(--brand-navy);
      color: var(--brand-navy);
      background: #eff6ff;
    }

    .q-pill.active {
      background: var(--brand-navy);
      color: #ffffff;
      border-color: var(--brand-navy);
      box-shadow: 0 2px 5px rgba(30, 58, 138, 0.28);
    }

    .q-pill.passed {
      background: #10b981;
      color: #ffffff;
      border-color: #059669;
    }

    .q-pill.failed {
      background: #ef4444;
      color: #ffffff;
      border-color: #dc2626;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      box-shadow: 0 1px 4px rgba(15, 23, 42, 0.04);
      overflow: hidden;
    }

    /* Part A: Unit Conversion Card (Q1-Q5) */
    .uc-card {
      background: #ffffff;
      border: 2px solid #f59e0b;
      border-radius: 14px;
      overflow: hidden;
      display: none;
    }

    .uc-header {
      background: linear-gradient(135deg, #b45309 0%, #d97706 100%);
      color: #ffffff;
      padding: 11px 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .uc-body {
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .uc-prompt-box {
      background: #fffbeb;
      border: 1.5px solid #fde68a;
      border-radius: 10px;
      padding: 14px 16px;
      font-size: 15.5px;
      font-weight: 700;
      color: #1e293b;
      line-height: 1.55;
    }

    .uc-ref-strip {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      background: #f0fdfa;
      border: 1.5px solid #99f6e4;
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 12px;
      color: #115e59;
    }

    .uc-ref-item strong {
      display: block;
      font-size: 11px;
      text-transform: uppercase;
      color: #0f766e;
      margin-bottom: 2px;
    }

    .uc-input-row {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-end;
      gap: 12px;
    }

    .uc-input-group {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .uc-unit-badge {
      background: #1e3a8a;
      color: #ffffff;
      font-size: 14px;
      font-weight: 800;
      padding: 8px 14px;
      border-radius: 8px;
    }

    .dp-tag {
      display: inline-block;
      background: #e0e7ff;
      color: #1e3a8a;
      font-size: 10.5px;
      font-weight: 800;
      padding: 1px 6px;
      border-radius: 5px;
      margin-left: 3px;
    }

    .rounding-rule-bar {
      margin-top: 8px;
      padding: 6px 10px;
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: 7px;
      font-size: 11.5px;
      font-weight: 700;
      color: #1e3a8a;
    }

    /* Section 1: Patient Profile + HA IPMOE Order */
    .patient-bar {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      background: #f1f5f9;
      border-bottom: 1px solid var(--border-subtle);
    }

    .patient-cell {
      padding: 10px 14px;
      border-right: 1px solid var(--border-subtle);
    }

    .patient-cell:last-child {
      border-right: none;
    }

    .patient-label {
      font-size: 10.5px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
    }

    .patient-value {
      font-size: 15px;
      font-weight: 800;
      color: var(--text-primary);
      margin-top: 2px;
    }

    .order-wrapper {
      padding: 14px 16px;
    }

    .order-meta-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 8px;
    }

    .order-meta-title {
      font-size: 12px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-secondary);
    }

    /* Authentic HA IPMOE MAR Row */
    .ipmoe-mar {
      border: 1.5px solid var(--ipmoe-border);
      background: var(--ipmoe-cream);
      border-radius: 6px;
      display: flex;
      overflow-x: auto;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.05);
    }

    .ipmoe-pink-strip {
      background: var(--ipmoe-pink);
      border-right: 1px solid var(--ipmoe-pink-border);
      width: 34px;
      min-width: 34px;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 8px 0;
      transition: background-color 0.2s ease, border-color 0.2s ease;
    }

    .ipmoe-pink-strip.is-infusion {
      background: var(--ipmoe-brown);
      border-right-color: var(--ipmoe-brown-border);
    }

    .ipmoe-pink-strip span {
      writing-mode: vertical-rl;
      transform: rotate(180deg);
      color: #ffffff;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.14em;
      user-select: none;
    }

    .ipmoe-date-col {
      min-width: 72px;
      padding: 10px 10px;
      border-right: 1px solid #e5d5a8;
      font-family: Arial, Helvetica, sans-serif;
      font-size: 13px;
      line-height: 1.38;
      color: #1f2937;
      user-select: none;
    }

    .ipmoe-body-col {
      padding: 10px 14px;
      flex: 1;
      min-width: 460px;
      font-family: Arial, Helvetica, sans-serif;
      font-size: 14px;
      line-height: 1.44;
      color: #111827;
    }

    .ipmoe-drug-line {
      font-weight: 700;
      font-size: 15px;
      color: #000000;
    }

    .ipmoe-route {
      color: var(--ipmoe-blue);
      font-weight: 700;
    }

    .ipmoe-cond {
      color: var(--ipmoe-red);
      font-weight: 700;
      font-size: 13px;
    }

    /* Section 2: Inline Single-Drug Reference Card (Immediately Below Order) */
    .ref-card {
      background: #f0fdfa;
      border: 1.5px solid #99f6e4;
      border-radius: 14px;
      overflow: hidden;
    }

    .ref-header {
      background: #ccfbf1;
      border-bottom: 1px solid #99f6e4;
      padding: 8px 14px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
    }

    .ref-header-title {
      font-size: 13px;
      font-weight: 800;
      color: #115e59;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .ref-header-tag {
      font-size: 10.5px;
      font-weight: 800;
      text-transform: uppercase;
      background: #0f766e;
      color: #ffffff;
      padding: 2px 8px;
      border-radius: 999px;
      letter-spacing: 0.04em;
    }

    .ref-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      background: #ffffff;
    }

    .ref-col {
      padding: 11px 13px;
      border-right: 1px solid #e2e8f0;
      font-size: 12.5px;
      line-height: 1.45;
      color: #1e293b;
    }

    .ref-col:last-child {
      border-right: none;
    }

    .ref-col-label {
      font-size: 10.5px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: #0f766e;
      margin-bottom: 5px;
      padding-bottom: 4px;
      border-bottom: 1px dashed #cbd5e1;
    }

    .ref-col ul {
      padding-left: 15px;
      margin-top: 3px;
    }

    .ref-col li {
      margin-bottom: 2px;
    }

    /* Section 3: 3-Step Nursing Verification & Calculation Workspace */
    .workspace-grid {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 14px;
    }

    .workspace-grid.single-col {
      grid-template-columns: 1fr;
    }

    .step-card {
      background: #ffffff;
      border: 2px solid var(--border-subtle);
      border-radius: 14px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      transition: border-color 0.2s ease, opacity 0.2s ease;
    }

    .step-card.locked {
      opacity: 0.55;
      pointer-events: none;
      background: #f8fafc;
    }

    .step-card.hidden {
      display: none;
    }

    .step-card.pass {
      border-color: var(--ok-border);
    }

    .step-card.fail {
      border-color: var(--err-border);
    }

    .step-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding-bottom: 8px;
      border-bottom: 1px solid #f1f5f9;
    }

    .step-title-group {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .step-num {
      width: 24px;
      height: 24px;
      border-radius: 7px;
      background: var(--brand-navy);
      color: #ffffff;
      font-size: 12px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .step-num.teal {
      background: var(--brand-teal);
    }

    .step-num.indigo {
      background: #4338ca;
    }

    .step-title {
      font-size: 13.5px;
      font-weight: 800;
      color: var(--text-primary);
    }

    .step-status {
      font-size: 11px;
      font-weight: 800;
      padding: 2px 8px;
      border-radius: 999px;
      display: none;
    }

    .step-status.pass {
      display: inline-block;
      background: var(--ok-bg);
      color: var(--ok-text);
      border: 1px solid #6ee7b7;
    }

    .step-status.fail {
      display: inline-block;
      background: var(--err-bg);
      color: var(--err-text);
      border: 1px solid #fca5a5;
    }

    .radio-option {
      display: flex;
      align-items: flex-start;
      gap: 9px;
      padding: 9px 10px;
      border: 1.5px solid var(--border-subtle);
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .radio-option:hover {
      background: #f8fafc;
      border-color: var(--border-strong);
    }

    .radio-option input[type="radio"] {
      margin-top: 2px;
      accent-color: var(--brand-navy);
      width: 15px;
      height: 15px;
      cursor: pointer;
    }

    .radio-option.selected-ok {
      border-color: #10b981;
      background: #ecfdf5;
    }

    .radio-option.selected-err {
      border-color: #ef4444;
      background: #fef2f2;
    }

    .radio-option.selected-blue {
      border-color: #3b82f6;
      background: #eff6ff;
    }

    .radio-main {
      font-size: 13px;
      font-weight: 700;
      color: var(--text-primary);
    }

    .radio-sub {
      font-size: 11px;
      color: var(--text-muted);
    }

    .sub-box {
      background: #f8fafc;
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      padding: 10px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .sub-box.err-box {
      background: #fff1f2;
      border-color: #fecdd3;
    }

    .sub-box.blue-box {
      background: #eff6ff;
      border-color: #bfdbfe;
    }

    .sub-box.hidden {
      display: none;
    }

    .check-row {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 12.5px;
      font-weight: 600;
      color: #1e293b;
      cursor: pointer;
    }

    .check-row input[type="checkbox"] {
      accent-color: #dc2626;
      width: 15px;
      height: 15px;
      cursor: pointer;
    }

    .field-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .diluent-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
    }

    .diluent-opt {
      padding: 7px 9px;
      border-radius: 8px;
    }

    .diluent-opt .radio-main {
      font-size: 12px;
    }

    .field-group {
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .field-label {
      font-size: 11px;
      font-weight: 700;
      color: #334155;
    }

    .num-input {
      width: 100%;
      padding: 7px 10px;
      border: 1.5px solid var(--border-strong);
      border-radius: 8px;
      font-size: 14px;
      font-weight: 800;
      color: var(--text-primary);
      background: #ffffff;
      outline: none;
    }

    .num-input:focus {
      border-color: var(--brand-navy);
      box-shadow: 0 0 0 2px rgba(30, 58, 138, 0.14);
    }

    .live-conc-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #ffffff;
      border: 1px solid #bfdbfe;
      border-radius: 7px;
      padding: 5px 9px;
      font-size: 11.5px;
      font-weight: 700;
      color: #1e3a8a;
    }

    .helper-note {
      font-size: 11px;
      color: var(--text-secondary);
      background: #f1f5f9;
      padding: 6px 8px;
      border-radius: 7px;
      line-height: 1.38;
    }

    /* Safety Notice & Corrected IPMOE Card */
    .safety-omit-banner {
      background: #fffbeb;
      border: 1.5px solid #f59e0b;
      border-radius: 12px;
      padding: 11px 14px;
      font-size: 12.5px;
      color: #78350f;
      display: none;
      align-items: flex-start;
      gap: 10px;
    }

    .corrected-order-wrap {
      margin-top: 4px;
      border: 2px solid #10b981;
      border-radius: 12px;
      background: #ecfdf5;
      padding: 12px 14px;
      display: none;
      flex-direction: column;
      gap: 10px;
    }

    .corrected-order-wrap.visible {
      display: flex;
    }

    .corrected-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      font-size: 12.5px;
      font-weight: 800;
      color: #065f46;
    }

    .corrected-summary-box {
      background: #ffffff;
      border: 1px solid #a7f3d0;
      border-radius: 8px;
      padding: 9px 12px;
      font-size: 12.5px;
      color: #064e3b;
      line-height: 1.45;
    }

    /* Action Bar & Feedback */
    .action-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: #ffffff;
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 12px 16px;
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .btn-secondary {
      padding: 9px 14px;
      border-radius: 10px;
      border: 1.5px solid var(--border-strong);
      background: #ffffff;
      color: #334155;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-secondary:hover {
      background: #f1f5f9;
    }

    .btn-primary {
      padding: 9px 18px;
      border-radius: 10px;
      border: none;
      background: var(--brand-navy);
      color: #ffffff;
      font-size: 13.5px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 2px 5px rgba(30, 58, 138, 0.25);
    }

    .btn-primary:hover {
      background: var(--brand-navy-hover);
    }

    .btn-corrected {
      padding: 9px 16px;
      border-radius: 10px;
      border: none;
      background: #059669;
      color: #ffffff;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 2px 5px rgba(5, 150, 105, 0.25);
    }

    .btn-corrected:hover {
      background: #047857;
    }

    .btn-next {
      padding: 9px 16px;
      border-radius: 10px;
      border: none;
      background: var(--brand-teal);
      color: #ffffff;
      font-size: 13.5px;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-next:hover {
      background: var(--brand-teal-hover);
    }

    .btn-print {
      padding: 9px 16px;
      border-radius: 10px;
      border: 1.5px solid #ffffff;
      background: #10b981;
      color: #ffffff;
      font-size: 13.5px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
    }

    .btn-print:hover {
      background: #059669;
    }

    .validation-banner {
      background: #fffbeb;
      border: 1.5px solid #fcd34d;
      color: #92400e;
      padding: 9px 14px;
      border-radius: 10px;
      font-size: 12.5px;
      font-weight: 700;
      display: none;
    }

    .feedback-card {
      background: #ffffff;
      border: 2px solid #94a3b8;
      border-radius: 14px;
      overflow: hidden;
      display: none;
    }

    .feedback-header {
      padding: 11px 16px;
      background: #0f172a;
      color: #ffffff;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .feedback-header.all-ok {
      background: #065f46;
    }

    .feedback-body {
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
      gap: 9px;
      font-size: 13px;
      color: #1e293b;
    }

    .fb-row {
      display: flex;
      align-items: flex-start;
      gap: 9px;
      padding: 8px 10px;
      border-radius: 9px;
      background: #f8fafc;
      border: 1px solid #e2e8f0;
    }

    .fb-row.ok {
      background: #ecfdf5;
      border-color: #a7f3d0;
    }

    .fb-row.err {
      background: #fef2f2;
      border-color: #fecaca;
    }

    .fb-badge {
      font-size: 11px;
      font-weight: 800;
      padding: 2px 7px;
      border-radius: 6px;
      flex-shrink: 0;
      margin-top: 1px;
    }

    .fb-badge.ok {
      background: #10b981;
      color: #ffffff;
    }

    .fb-badge.err {
      background: #ef4444;
      color: #ffffff;
    }

    /* Attempt Counter Badge & 3rd-Attempt Full Logic Box */
    .attempt-pill {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 800;
      background: #e0f2fe;
      color: #0369a1;
      border: 1px solid #7dd3fc;
    }

    .attempt-pill.header-light {
      background: rgba(255, 255, 255, 0.22);
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.45);
    }

    .attempt-pill.warn {
      background: #fef3c7;
      color: #92400e;
      border-color: #fcd34d;
    }

    .attempt-pill.exhausted {
      background: #fee2e2;
      color: #991b1b;
      border-color: #fca5a5;
    }

    .logic-reveal-box {
      background: #eff6ff;
      border: 1.5px solid #93c5fd;
      border-radius: 10px;
      padding: 11px 13px;
      font-size: 12.5px;
      color: #1e3a8a;
      line-height: 1.55;
    }

    .logic-reveal-title {
      font-size: 12px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.03em;
      color: #1d4ed8;
      margin-bottom: 5px;
    }

    /* Cloud Sync Status Banner inside Summary Card */
    .sync-status-bar {
      padding: 10px 18px;
      font-size: 12.5px;
      font-weight: 700;
      border-bottom: 1px solid var(--border-subtle);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: #f0f9ff;
      color: #0369a1;
    }

    .sync-status-bar.synced {
      background: #ecfdf5;
      color: #065f46;
      border-bottom-color: #a7f3d0;
    }

    .sync-status-bar.local-only {
      background: #fffbeb;
      color: #92400e;
      border-bottom-color: #fde68a;
    }

    /* Final 15-Question Round Summary & Printable Certificate Card */
    .summary-card {
      background: #ffffff;
      border: 2px solid var(--brand-navy);
      border-radius: 14px;
      overflow: hidden;
      display: none;
    }

    .summary-header {
      background: linear-gradient(135deg, #1e3a8a 0%, #0f766e 100%);
      color: #ffffff;
      padding: 16px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .report-meta-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      background: #f8fafc;
      border-bottom: 1px solid var(--border-subtle);
    }

    .report-meta-cell {
      padding: 12px 16px;
      border-right: 1px solid var(--border-subtle);
    }

    .report-meta-cell:last-child {
      border-right: none;
    }

    .report-meta-label {
      font-size: 11px;
      font-weight: 800;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 3px;
    }

    .report-meta-val {
      font-size: 15px;
      font-weight: 800;
      color: var(--text-primary);
    }

    .report-name-inline {
      width: 100%;
      padding: 4px 8px;
      border: 1.5px solid #93c5fd;
      border-radius: 6px;
      font-size: 14px;
      font-weight: 800;
      color: #1e3a8a;
      background: #ffffff;
    }

    .domain-breakdown {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
      padding: 14px 18px 4px;
    }

    .domain-box {
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      padding: 10px 12px;
      background: #ffffff;
    }

    .domain-box-title {
      font-size: 11px;
      font-weight: 800;
      color: var(--text-secondary);
      text-transform: uppercase;
    }

    .domain-box-score {
      font-size: 18px;
      font-weight: 800;
      color: var(--brand-navy);
      margin-top: 2px;
    }

    .summary-list {
      padding: 14px 18px 18px;
      display: flex;
      flex-direction: column;
      gap: 7px;
    }

    .summary-item {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 8px 12px;
      border-radius: 9px;
      border: 1px solid #e2e8f0;
      background: #f8fafc;
      font-size: 12.5px;
    }

    /* Print Stylesheet */
    @media print {
      body {
        background: #ffffff !important;
      }
      .app-header,
      .q-nav-card,
      .uc-card,
      #ipmoe-order-section,
      #inline-ref-section,
      #workspace-grid,
      #safety-omit-banner,
      .action-bar,
      .validation-banner,
      .feedback-card,
      .no-print {
        display: none !important;
      }
      .main-container {
        max-width: 100% !important;
        padding: 0 !important;
        margin: 0 !important;
      }
      .summary-card {
        display: block !important;
        border: 2px solid #0f172a !important;
        box-shadow: none !important;
      }
      .summary-header {
        background: #1e3a8a !important;
        color: #ffffff !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }
      .report-name-inline {
        border: none !important;
        padding: 0 !important;
        background: transparent !important;
      }
      .fb-badge.ok,
      .fb-badge.err {
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }
    }

    @media (max-width: 960px) {
      .ref-grid,
      .report-meta-grid,
      .domain-breakdown {
        grid-template-columns: repeat(2, 1fr);
      }
      .workspace-grid {
        grid-template-columns: 1fr;
      }
      .q-pills {
        grid-template-columns: repeat(8, 1fr);
      }
    }

    @media (max-width: 640px) {
      .q-pills {
        grid-template-columns: repeat(5, 1fr);
      }
      .uc-ref-strip,
      .patient-bar,
      .ref-grid,
      .report-meta-grid,
      .domain-breakdown {
        grid-template-columns: 1fr;
      }
    }

    /* Pre-Quiz Instruction & Start Screen Card */
    .intro-card {
      background: #ffffff;
      border: 2px solid var(--brand-navy);
      border-radius: 16px;
      box-shadow: 0 8px 24px rgba(15, 23, 42, 0.08);
      overflow: hidden;
      max-width: 860px;
      width: 100%;
      margin: 12px auto;
    }

    .intro-header {
      background: linear-gradient(135deg, #1e3a8a 0%, #0f766e 100%);
      color: #ffffff;
      padding: 20px 24px;
    }

    .intro-header h2 {
      font-size: 19px;
      font-weight: 800;
      letter-spacing: -0.01em;
    }

    .intro-header p {
      font-size: 13px;
      color: #dbeafe;
      margin-top: 4px;
    }

    .intro-body {
      padding: 20px 24px 24px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .intro-highlights {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    .intro-stat-box {
      background: #f8fafc;
      border: 1.5px solid var(--border-subtle);
      border-radius: 12px;
      padding: 12px 14px;
      text-align: center;
    }

    .intro-stat-box.pass-req {
      background: #fef2f2;
      border-color: #fecaca;
    }

    .intro-stat-label {
      font-size: 11px;
      font-weight: 800;
      text-transform: uppercase;
      color: var(--text-muted);
      letter-spacing: 0.04em;
    }

    .intro-stat-val {
      font-size: 18px;
      font-weight: 800;
      color: var(--brand-navy);
      margin-top: 3px;
    }

    .intro-stat-box.pass-req .intro-stat-val {
      color: #b91c1c;
    }

    .intro-rules-list {
      background: #f0fdfa;
      border: 1.5px solid #99f6e4;
      border-radius: 12px;
      padding: 14px 18px;
      font-size: 13.5px;
      color: #134e4a;
      line-height: 1.6;
    }

    .intro-rules-list ul {
      padding-left: 18px;
      margin-top: 6px;
    }

    .intro-rules-list li {
      margin-bottom: 5px;
    }

    .intro-start-footer {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding-top: 12px;
      border-top: 1px solid var(--border-subtle);
    }

    .btn-start-quiz {
      padding: 12px 26px;
      border-radius: 12px;
      border: none;
      background: linear-gradient(135deg, #0f766e 0%, #1e3a8a 100%);
      color: #ffffff;
      font-size: 15px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(15, 118, 110, 0.28);
      transition: transform 0.12s ease, box-shadow 0.12s ease;
    }

    .btn-start-quiz:hover {
      transform: translateY(-1px);
      box-shadow: 0 6px 16px rgba(15, 118, 110, 0.35);
    }

    @media (max-width: 640px) {
      .intro-highlights {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <!-- Sticky Header Bar -->
  <header class="app-header">
    <div class="header-inner">
      <div class="brand-group">
        <div class="brand-icon" aria-hidden="true">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#5eead4" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
            <path d="M18 2l4 4" />
            <path d="M17 7l3-3" />
            <path d="M19 9L8.7 19.3c-1 1-2.5 1-3.4 0l-.6-.6c-1-1-1-2.5 0-3.4L15 5" />
            <path d="M9 11l4 4" />
            <path d="M5 19l-3 3" />
          </svg>
        </div>
        <div>
          <div class="brand-title">TMH Paediatric and NICU IV Medication Calculation</div>
          <div class="brand-subtitle">15-Question Competency Assessment (30-Min Limit)</div>
        </div>
      </div>

      <div class="header-controls">
        <div class="trainee-box">
          <label for="header-trainee-name">Nurse Name:</label>
          <input type="text" id="header-trainee-name" class="trainee-input" placeholder="Enter Name (輸入姓名)" />
        </div>

        <div class="timer-badge" id="timer-badge" title="30-Minute Time Limit">
          ⏱ <span id="timer-text">30:00</span>
        </div>

        <div class="score-badge">
          Score:<strong id="score-text">0 / 15</strong>
        </div>

        <button type="button" id="new-round-btn" class="new-round-btn">
          ↻ New 15-Q Round
        </button>
      </div>
    </div>
  </header>

  <!-- Main Single-Page Workspace -->
  <main class="main-container">

    <!-- Pre-Quiz Instructions Screen (Shown before clicking Start) -->
    <section class="intro-card" id="start-instruction-card" aria-label="Assessment Instructions">
      <div class="intro-header">
        <h2>Instructions</h2>
      </div>
      <div class="intro-body">
        <div class="intro-highlights">
          <div class="intro-stat-box">
            <div class="intro-stat-label">Questions</div>
            <div class="intro-stat-val">15 Questions</div>
          </div>
          <div class="intro-stat-box">
            <div class="intro-stat-label">Time Limit</div>
            <div class="intro-stat-val">30 Minutes</div>
          </div>
          <div class="intro-stat-box pass-req">
            <div class="intro-stat-label">Passing Rate</div>
            <div class="intro-stat-val">100%</div>
          </div>
        </div>

        <div class="intro-rules-list">
          <ul style="margin-top:0;">
            <li>You have <strong>30 minutes</strong> to complete all <strong>15 questions</strong>.</li>
            <li>You must achieve a <strong>100% passing rate</strong> (all 15 questions correct).</li>
            <li>You are permitted a maximum of <strong>3 attempts</strong> per question.</li>
            <li>Please enter your name below and click <strong>Start</strong> to begin.</li>
          </ul>
        </div>

        <div class="validation-banner" id="intro-validation-banner"></div>

        <div class="intro-start-footer">
          <div class="field-group" style="flex:1; min-width:230px;">
            <label class="field-label" for="intro-trainee-name">Nurse Name (Required for Score Record):</label>
            <input type="text" id="intro-trainee-name" class="num-input" style="font-size:13.5px;" placeholder="Enter Nurse Name / Rank (輸入護士姓名)" />
          </div>
          <button type="button" id="start-quiz-btn" class="btn-start-quiz">
            ▶ Start (30:00)
          </button>
        </div>
      </div>
    </section>

    <!-- 15-Question Navigator Strip (Q1-Q15) -->
    <section class="q-nav-card" id="q-nav-card" aria-label="15-Question Round Navigator">
      <div class="q-nav-legend">
        <span>Question Navigator:</span>
        <div class="legend-tags">
          <span class="legend-tag part-a">Q1–Q4: Unit Conversion</span>
          <span class="legend-tag part-a" style="background:#ccfbf1; color:#115e59; border-color:#5eead4;">Q5: Dextrose Mix</span>
          <span class="legend-tag part-b">Q6–Q11: IV Medication</span>
          <span class="legend-tag part-c">Q12–Q15: Continuous Infusion</span>
        </div>
      </div>
      <div class="q-pills" id="q-pills-container"></div>
    </section>

    <!-- PART A1 (Q1-Q4): Unit Conversion & Solution Strength Card -->
    <section class="uc-card" id="uc-card" aria-label="Unit Conversion and Solution Concentration">
      <div class="uc-header">
        <div>
          <div style="font-size:14.5px; font-weight:800;" id="uc-heading">Question 1 of 15 — Unit Conversion &amp; Solution Strength (g, mg, mcg)</div>
          <div style="font-size:11.5px; color:#fef3c7;" id="uc-subcat">Percentage (% w/v) to Grams (g) Conversion</div>
        </div>
        <div style="display:flex; align-items:center; gap:6px; flex-wrap:wrap;">
          <span class="attempt-pill header-light" id="uc-attempt-badge">Attempts: 0 / 3</span>
          <span style="background:rgba(255,255,255,0.2); padding:3px 10px; border-radius:999px; font-size:11px; font-weight:800;">
            Q1–Q4: Unit Conversion
          </span>
        </div>
      </div>
      <div class="uc-body">
        <div class="uc-prompt-box" id="uc-prompt-text">
          3 mL of 5.85% Sodium Chloride (NaCl) is added into 500 mL IV fluid. How many grams (g) of NaCl are in the 500 mL bag?
        </div>

        <div class="uc-ref-strip">
          <div class="uc-ref-item">
            <strong>Grams ↔ Milligrams</strong>
            1 g = 1,000 mg &nbsp;|&nbsp; mg ÷ 1,000 = g
          </div>
          <div class="uc-ref-item">
            <strong>Milligrams ↔ Micrograms</strong>
            1 mg = 1,000 mcg &nbsp;|&nbsp; mcg ÷ 1,000 = mg
          </div>
          <div class="uc-ref-item">
            <strong>Percentage (% w/v)</strong>
            X% = X g per 100 mL (e.g. 5.85% = 0.0585 g/mL)
          </div>
        </div>

        <div class="uc-input-row">
          <div class="field-group" style="flex:1; min-width:220px;">
            <label class="field-label" id="lbl-uc-answer" for="in-uc-answer">Calculated Answer:</label>
            <div class="uc-input-group">
              <input type="number" step="0.0001" id="in-uc-answer" class="num-input" placeholder="Enter value" />
              <span class="uc-unit-badge" id="uc-target-unit">g</span>
            </div>
          </div>
          <button type="button" id="check-uc-btn" class="btn-primary">✔ Check Answer</button>
        </div>
      </div>
    </section>

    <!-- PART A2 (Q5): Dextrose Solution Preparation / Mixing Card -->
    <section class="uc-card" id="dex-mix-card" style="border-color:#0f766e;" aria-label="Dextrose IV Solution Preparation">
      <div class="uc-header" style="background:linear-gradient(135deg, #0f766e 0%, #0d9488 100%);">
        <div>
          <div style="font-size:14.5px; font-weight:800;" id="dex-heading">Question 5 of 15 — Dextrose IV Solution Preparation (WFI / D5 / D10 / D20 / D50)</div>
          <div style="font-size:11.5px; color:#ccfbf1;" id="dex-subcat">Target Solution Preparation (200–500 mL of D7.5 / D12.5 / D15 / D17.5)</div>
        </div>
        <div style="display:flex; align-items:center; gap:6px; flex-wrap:wrap;">
          <span class="attempt-pill header-light" id="dex-attempt-badge">Attempts: 0 / 3</span>
          <span style="background:rgba(255,255,255,0.2); padding:3px 10px; border-radius:999px; font-size:11px; font-weight:800;">
            Q5: Dextrose Solution Mix
          </span>
        </div>
      </div>
      <div class="uc-body">
        <div class="uc-prompt-box" id="dex-prompt-text" style="background:#f0fdfa; border-color:#99f6e4;">
          Prepare 300 mL of D12.5 (12.5% Dextrose) using D20 (20% Dextrose) and D10 (10% Dextrose).
        </div>

        <div class="uc-ref-strip">
          <div class="uc-ref-item">
            <strong>Stock Dextrose Strengths</strong>
            WFI = 0% | D5 = 5% | D10 = 10% | D20 = 20% | D50 = 50%
          </div>
          <div class="uc-ref-item">
            <strong>Higher Conc. Volume (V_high)</strong>
            V_high = V_total × (C_target − C_low) ÷ (C_high − C_low)
          </div>
          <div class="uc-ref-item">
            <strong>Lower Conc. Volume (V_low)</strong>
            V_low = V_total − V_high
          </div>
        </div>

        <div class="field-row" style="max-width:720px;">
          <div class="field-group">
            <label class="field-label" id="lbl-dex-high" for="in-dex-high-vol">1. Volume of Higher Conc. Solution (mL):</label>
            <div class="uc-input-group">
              <input type="number" step="0.1" id="in-dex-high-vol" class="num-input" placeholder="e.g. 75" />
              <span class="uc-unit-badge" style="background:#0f766e;">mL</span>
            </div>
          </div>
          <div class="field-group">
            <label class="field-label" id="lbl-dex-low" for="in-dex-low-vol">2. Volume of Lower Conc. Solution (mL):</label>
            <div class="uc-input-group">
              <input type="number" step="0.1" id="in-dex-low-vol" class="num-input" placeholder="e.g. 225" />
              <span class="uc-unit-badge" style="background:#1e3a8a;">mL</span>
            </div>
          </div>
        </div>

        <div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:10px;">
          <div class="live-conc-bar" style="min-width:260px;">
            <span>Total Mixed Volume:</span>
            <span id="dex-live-total">— mL</span>
          </div>
          <button type="button" id="check-dex-btn" class="btn-primary">✔ Check Answer</button>
        </div>
      </div>
    </section>

    <!-- Section 1: Patient Profile + HA IPMOE Prescription Card (Q6-Q15) -->
    <section class="card" id="ipmoe-order-section" aria-label="Patient Profile and Doctor Order">
      <div class="patient-bar">
        <div class="patient-cell">
          <div class="patient-label">Body Weight (BW)</div>
          <div class="patient-value" id="pt-bw">3.00 kg</div>
        </div>
        <div class="patient-cell">
          <div class="patient-label">Day of Life (DOL)</div>
          <div class="patient-value" id="pt-dol">Day 3 (&lt; D7)</div>
        </div>
        <div class="patient-cell">
          <div class="patient-label">Postmenstrual Age (PMA)</div>
          <div class="patient-value" id="pt-pma">39 weeks</div>
        </div>
        <div class="patient-cell">
          <div class="patient-label">Clinical Indication</div>
          <div class="patient-value" id="pt-dx">Neonatal Sepsis</div>
        </div>
      </div>

      <div class="order-wrapper">
        <div class="order-meta-bar">
          <div class="order-meta-title" id="question-heading">Question 6 of 15 — HA IPMOE Active Order</div>
        </div>

        <div class="ipmoe-mar">
          <div class="ipmoe-pink-strip" id="ipmoe-strip">
            <span id="ipmoe-strip-text">INJECTION</span>
          </div>
          <div class="ipmoe-date-col">
            <div>25/Apr</div>
            <div>-</div>
            <div>-</div>
          </div>
          <div class="ipmoe-body-col">
            <div class="ipmoe-drug-line" id="ipmoe-line1">Gentamicin Sulphate injection 40mg/ml</div>
            <div id="ipmoe-line2"></div>
            <div id="ipmoe-line3">over 30 Minutes Q24H</div>
            <div class="ipmoe-cond" id="ipmoe-line4">&gt; 2kg</div>
          </div>
        </div>
        <div class="rounding-rule-bar" id="order-rounding-rule">
          Rounding Requirement: WFI Vol = 1 decimal place | Reconstituted Conc = Whole number | Draw-Up &amp; Diluent Vol = 2 decimal places
        </div>
      </div>
    </section>

    <!-- Section 2: Inline Single-Drug TMH IV Guideline Reference Card -->
    <section class="ref-card" id="inline-ref-section" aria-label="Single-Drug TMH Neonatal IV Guideline Reference">
      <div class="ref-header">
        <div class="ref-header-title">
          <span>📋 TMH Neonatal IV Guideline &amp; Drug Set Reference — <strong id="ref-drug-name">Gentamicin</strong></span>
        </div>
        <span class="ref-header-tag">Active Drug Reference Only</span>
      </div>
      <div class="ref-grid">
        <div class="ref-col">
          <div class="ref-col-label">1. Preparation &amp; Strength</div>
          <div id="ref-prep"></div>
        </div>
        <div class="ref-col">
          <div class="ref-col-label">2. Recommended Dosage &amp; Interval</div>
          <div id="ref-dosage"></div>
        </div>
        <div class="ref-col">
          <div class="ref-col-label">3. Reconstitution &amp; Dilution Rule</div>
          <div id="ref-dilution"></div>
        </div>
        <div class="ref-col">
          <div class="ref-col-label">4. Administration Rate &amp; Remarks</div>
          <div id="ref-rate"></div>
        </div>
      </div>
    </section>

    <!-- Safety Notice for Non-Compliant Orders -->
    <div class="safety-omit-banner" id="safety-omit-banner">
      <span style="font-size:18px;">⚠️</span>
      <div>
        <strong>Clinical Safety Workflow (Non-Compliant Order):</strong> 1️⃣ Complete <strong>Step 1</strong> to identify the prescribing discrepancy. 2️⃣ Click <strong>"Show Corrected Order"</strong> to view the doctor's amended prescription and unlock <strong>Step 2 &amp; Step 3</strong> to calculate the drug draw-up volume and dilution based on the corrected order.
      </div>
    </div>

    <!-- Corrected HA IPMOE Order Box -->
    <div class="corrected-order-wrap" id="corrected-order-wrap">
      <div class="corrected-header">
        <span>✅ Verified Safe HA IPMOE Prescription (Corrected Order — Calculate Step 2 &amp; Step 3 Below)</span>
        <span style="background:#059669; color:#ffffff; padding:2px 8px; border-radius:999px; font-size:10.5px;">TMH Guideline Compliant</span>
      </div>
      <div class="ipmoe-mar">
        <div class="ipmoe-pink-strip" id="corr-ipmoe-strip">
          <span id="corr-ipmoe-strip-text">INJECTION</span>
        </div>
        <div class="ipmoe-date-col">
          <div>25/Apr</div>
          <div>-</div>
          <div>-</div>
        </div>
        <div class="ipmoe-body-col">
          <div class="ipmoe-drug-line" id="corr-ipmoe-line1"></div>
          <div id="corr-ipmoe-line2"></div>
          <div id="corr-ipmoe-line3"></div>
          <div class="ipmoe-cond" id="corr-ipmoe-line4"></div>
        </div>
      </div>
      <div class="corrected-summary-box" id="corrected-summary-box"></div>
    </div>

    <!-- Section 3: Interactive Nursing Verification & Calculation Workspace -->
    <section class="workspace-grid" id="workspace-grid" aria-label="Nursing Verification and Calculation">

      <!-- Step 1: Verify Order -->
      <div class="step-card" id="step1-card">
        <div class="step-header">
          <div class="step-title-group">
            <span class="step-num">1</span>
            <h2 class="step-title">Step 1: Verify Order vs. TMH Guideline</h2>
          </div>
          <div style="display:flex; align-items:center; gap:5px;">
            <span class="attempt-pill" id="s1-attempt-badge">Attempts: 0 / 3</span>
            <span class="step-status" id="step1-status"></span>
          </div>
        </div>

        <!-- Continuous Infusion Current Ordered Dose Rate Calculation -->
        <div class="sub-box blue-box hidden" id="s1-infusion-dose-box">
          <div class="field-group">
            <label class="field-label" id="lbl-s1-inf-dose" for="in-s1-inf-dose">1. Calculate Current Ordered Dose Rate (microgram/kg/min):</label>
            <input type="number" step="any" id="in-s1-inf-dose" class="num-input" placeholder="e.g. 4.0, 0.2 or 0.005" />
          </div>
          <div id="s1-inf-formula-note" style="font-size:11px; color:#1e3a8a; line-height:1.38;">
            Formula: <strong>[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]</strong><br>
            Must calculate the ordered dose rate in <strong>microgram/kg/min</strong> to verify if it is within the recommended dosage.
          </div>
        </div>

        <label class="radio-option" id="opt-compliant">
          <input type="radio" name="s1-verdict" value="compliant" />
          <div>
            <div class="radio-main">Order is Compliant (Safe to Prepare)</div>
            <div class="radio-sub">Dose, interval, dilution &amp; rate match guideline</div>
          </div>
        </label>

        <label class="radio-option" id="opt-discrepant">
          <input type="radio" name="s1-verdict" value="discrepant" />
          <div>
            <div class="radio-main">Order has Discrepancy / Error (Clarify with Dr)</div>
            <div class="radio-sub">Hold administration &amp; tick discrepancy below</div>
          </div>
        </label>

        <div class="sub-box err-box hidden" id="discrepancy-box">
          <div style="font-size:11px; font-weight:800; color:#991b1b; text-transform:uppercase;">Select Discrepancy Type(s):</div>
          <label class="check-row"><input type="checkbox" name="s1-error" value="dose" /> Wrong Dose (mg/kg or mcg/kg/min)</label>
          <label class="check-row"><input type="checkbox" name="s1-error" value="frequency" /> Wrong Frequency / Interval</label>
          <label class="check-row"><input type="checkbox" name="s1-error" value="dilution" /> Wrong Dilution / Concentration</label>
          <label class="check-row"><input type="checkbox" name="s1-error" value="rate" /> Wrong Infusion Rate / Duration</label>
        </div>

        <div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:8px; margin-top:auto; padding-top:6px; border-top:1px solid #f1f5f9;">
          <button type="button" id="check-s1-btn" class="btn-primary">✔ Check Step 1</button>
          <button type="button" id="show-corrected-btn" class="btn-corrected" style="display:none;">📋 Show Corrected Order</button>
        </div>
      </div>

      <!-- Step 2: Reconstitution & Drug Draw-Up -->
      <div class="step-card locked" id="step2-card">
        <div class="step-header">
          <div class="step-title-group">
            <span class="step-num teal">2</span>
            <h2 class="step-title" id="step2-title">Step 2: Reconstitution &amp; Draw-Up</h2>
          </div>
          <div style="display:flex; align-items:center; gap:5px;">
            <span class="attempt-pill" id="s23-attempt-badge">Calc: 0 / 3</span>
            <span class="step-status" id="step2-status"></span>
          </div>
        </div>

        <!-- Intermittent Form Selection -->
        <div id="s2-intermittent-wrap" style="display:flex; flex-direction:column; gap:8px;">
          <label class="radio-option" id="opt-powder">
            <input type="radio" name="s2-form" value="powder" />
            <div>
              <div class="radio-main">Powder Vial (Requires WFI Reconstitution)</div>
              <div class="radio-sub">Add WFI first to obtain stock concentration</div>
            </div>
          </label>

          <label class="radio-option" id="opt-liquid">
            <input type="radio" name="s2-form" value="liquid" />
            <div>
              <div class="radio-main">Liquid Ampoule / Vial (Ready to Draw)</div>
              <div class="radio-sub">No WFI reconstitution required</div>
            </div>
          </label>

          <div class="sub-box hidden" id="powder-inputs-box">
            <div class="field-row">
              <div class="field-group">
                <label class="field-label" for="in-wfi">WFI Vol to Add (mL) <span class="dp-tag">1 d.p.</span></label>
                <input type="number" step="0.1" id="in-wfi" class="num-input" placeholder="e.g. 4.8" />
              </div>
              <div class="field-group">
                <label class="field-label" for="in-recon-conc">Reconstituted Conc (mg/mL) <span class="dp-tag">Whole no.</span></label>
                <input type="number" step="1" id="in-recon-conc" class="num-input" placeholder="e.g. 100" />
              </div>
            </div>
          </div>

          <div class="field-group">
            <label class="field-label" for="in-drawup">Drug Volume to Draw Up (mL) <span class="dp-tag">2 d.p.</span></label>
            <input type="number" step="0.01" id="in-drawup" class="num-input" placeholder="e.g. 0.30" />
          </div>
        </div>

        <!-- Continuous Infusion Syringe Prep -->
        <div id="s2-infusion-wrap" style="display:none; flex-direction:column; gap:9px;">
          <div class="helper-note" id="s2-inf-helper-note">
            Prepare standard <strong>25 mL</strong> infusion syringe using the exact diluent solution prescribed in the IPMOE order.
          </div>
          <div class="field-group">
            <label class="field-label">1. Select Diluent Solution (Matching IPMOE Order):</label>
            <div class="diluent-grid" id="inf-diluent-grid">
              <label class="radio-option diluent-opt" id="opt-inf-d5">
                <input type="radio" name="s2-inf-diluent" value="D5" />
                <div class="radio-main">Dextrose 5% (D5)</div>
              </label>
              <label class="radio-option diluent-opt" id="opt-inf-ns">
                <input type="radio" name="s2-inf-diluent" value="NS" />
                <div class="radio-main">Sodium Chloride 0.9% (NS)</div>
              </label>
              <label class="radio-option diluent-opt" id="opt-inf-d10">
                <input type="radio" name="s2-inf-diluent" value="D10" />
                <div class="radio-main">Dextrose 10% (D10)</div>
              </label>
              <label class="radio-option diluent-opt" id="opt-inf-wfi">
                <input type="radio" name="s2-inf-diluent" value="WFI" />
                <div class="radio-main">Water for Injection (WFI)</div>
              </label>
            </div>
          </div>
          <div class="field-row">
            <div class="field-group">
              <label class="field-label" for="in-inf-drug-vol">2. Drug Vol to Draw Up (mL) <span class="dp-tag">2 d.p.</span></label>
              <input type="number" step="0.01" id="in-inf-drug-vol" class="num-input" placeholder="e.g. 1.00" />
            </div>
            <div class="field-group">
              <label class="field-label" for="in-inf-diluent-vol">3. Diluent Vol to Add (mL) <span class="dp-tag">2 d.p.</span></label>
              <input type="number" step="0.01" id="in-inf-diluent-vol" class="num-input" placeholder="e.g. 24.00" />
            </div>
          </div>
        </div>
      </div>

      <!-- Step 3: Further Dilution OR Syringe Concentration -->
      <div class="step-card locked" id="step3-card">
        <div class="step-header">
          <div class="step-title-group">
            <span class="step-num indigo">3</span>
            <h2 class="step-title" id="step3-title">Step 3: Further Dilution (Make Up)</h2>
          </div>
          <span class="step-status" id="step3-status"></span>
        </div>

        <!-- Intermittent Dilution Selection -->
        <div id="s3-intermittent-wrap" style="display:flex; flex-direction:column; gap:8px;">
          <label class="radio-option" id="opt-dilute-yes">
            <input type="radio" name="s3-dilute" value="yes" />
            <div>
              <div class="radio-main">Further Dilution Needed</div>
              <div class="radio-sub">Make up with NS / D5 / WFI to guideline concentration</div>
            </div>
          </label>

          <label class="radio-option" id="opt-dilute-no">
            <input type="radio" name="s3-dilute" value="no" />
            <div>
              <div class="radio-main">No Further Dilution Needed</div>
              <div class="radio-sub">Administer drawn-up volume directly</div>
            </div>
          </label>

          <div class="sub-box blue-box hidden" id="dilution-inputs-box">
            <div class="field-group">
              <label class="field-label">1. Select Diluent Solution (Per TMH Guideline):</label>
              <div class="diluent-grid" id="s3-diluent-grid" style="grid-template-columns: repeat(3, 1fr);">
                <label class="radio-option diluent-opt" id="opt-s3-ns">
                  <input type="radio" name="s3-diluent" value="NS" />
                  <div class="radio-main">NS (0.9%)</div>
                </label>
                <label class="radio-option diluent-opt" id="opt-s3-d5">
                  <input type="radio" name="s3-diluent" value="D5" />
                  <div class="radio-main">D5 (5%)</div>
                </label>
                <label class="radio-option diluent-opt" id="opt-s3-wfi">
                  <input type="radio" name="s3-diluent" value="WFI" />
                  <div class="radio-main">WFI</div>
                </label>
              </div>
            </div>
            <div class="field-row">
              <div class="field-group">
                <label class="field-label" for="in-total-vol">2. Total Make-Up Vol (mL) <span class="dp-tag">2 d.p.</span></label>
                <input type="number" step="0.01" id="in-total-vol" class="num-input" placeholder="e.g. 6.00" />
              </div>
              <div class="field-group">
                <label class="field-label" for="in-ns-vol">3. Diluent Vol to Add (mL) <span class="dp-tag">2 d.p.</span></label>
                <input type="number" step="0.01" id="in-ns-vol" class="num-input" placeholder="e.g. 5.70" />
              </div>
            </div>
            <div class="live-conc-bar">
              <span>Resulting Conc:</span>
              <span id="live-conc-badge">— mg/mL</span>
            </div>
          </div>

          <div class="helper-note">
            Formula: <strong>Diluent to Add (mL) = Total Make-Up Vol − Drug Draw-Up Vol</strong>
          </div>
        </div>

        <!-- Continuous Infusion Syringe Concentration -->
        <div id="s3-infusion-wrap" style="display:none; flex-direction:column; gap:10px;">
          <div class="field-group">
            <label class="field-label" id="lbl-inf-conc" for="in-inf-conc">1. Final Syringe Concentration (mg/mL)</label>
            <input type="number" step="0.0001" id="in-inf-conc" class="num-input" placeholder="e.g. 2.4 or 1.6" />
          </div>
          <div class="field-group">
            <label class="field-label" id="lbl-inf-conc-mcg" for="in-inf-conc-mcg">2. Final Syringe Concentration (microgram/mL) <span class="dp-tag">Whole no.</span></label>
            <input type="number" step="1" id="in-inf-conc-mcg" class="num-input" placeholder="e.g. 2400 or 1600" />
          </div>
          <div class="helper-note" id="s3-inf-helper-note">
            Formula: <strong>Conc (mg/mL) = Ordered mg ÷ 25 mL</strong><br>
            <strong>Conc (microgram/mL) = Conc (mg/mL) × 1,000</strong>
          </div>
        </div>
      </div>

    </section>

    <!-- Validation Alert Banner -->
    <div class="validation-banner" id="validation-banner"></div>

    <!-- Bottom Action Bar -->
    <section class="action-bar" id="action-bar" aria-label="Workspace Actions">
      <div class="btn-group">
        <button type="button" id="clear-btn" class="btn-secondary">Clear Inputs</button>
      </div>
      <div class="btn-group">
        <button type="button" id="submit-calc-btn" class="btn-primary" style="display:none;">✔ Check Step 2 &amp; Step 3</button>
        <button type="button" id="next-btn" class="btn-next" style="display:none;">Next Question →</button>
      </div>
    </section>

    <!-- Detailed Step-by-Step Feedback Card -->
    <section class="feedback-card" id="feedback-card" aria-live="polite">
      <div class="feedback-header" id="feedback-header">
        <div>
          <div style="font-size:14.5px; font-weight:800;" id="feedback-title">Verification &amp; Calculation Review</div>
          <div style="font-size:11.5px; color:#cbd5e1;" id="feedback-subtitle">Compare your entries against TMH Neonatal IV Guideline calculations</div>
        </div>
        <span style="background:rgba(255,255,255,0.16); padding:4px 10px; border-radius:999px; font-size:12px; font-weight:800;" id="feedback-score-pill"></span>
      </div>
      <div class="feedback-body">
        <div id="feedback-rows" style="display:flex; flex-direction:column; gap:8px;"></div>
      </div>
    </section>

    <!-- Final 15-Question Round Summary & Printable Score Report -->
    <section class="summary-card" id="summary-card" aria-label="Printable Competency Score Report">
      <div class="summary-header">
        <div>
          <div style="font-size:17px; font-weight:800;">TMH Department of Paediatrics &amp; Adolescent Medicine — NICU IV Medication Assessment</div>
          <div style="font-size:12.5px; color:#ccfbf1;" id="summary-subtitle">15-Question Competency Verification &amp; Calculation Result Sheet</div>
        </div>
        <div class="btn-group no-print">
          <button type="button" id="print-report-btn" class="btn-print">
            🖨 Print Result (列印成績)
          </button>
          <button type="button" id="summary-restart-btn" class="new-round-btn" style="background:#ffffff; color:#1e3a8a; border-color:#ffffff;">
            ↻ New 15-Q Round
          </button>
        </div>
      </div>

      <!-- Cloud Score Recording Status Bar -->
      <div class="sync-status-bar no-print" id="sync-status-bar">
        <span id="sync-status-text">⏳ Checking ward score database connection...</span>
        <span id="local-attempt-counter" style="font-size:11.5px;"></span>
      </div>

      <!-- Trainee Metadata & Time Used -->
      <div class="report-meta-grid">
        <div class="report-meta-cell">
          <div class="report-meta-label">Trainee / Nurse Name (護士姓名)</div>
          <input type="text" id="report-trainee-name" class="report-name-inline" placeholder="Enter Name Before Printing" />
        </div>
        <div class="report-meta-cell">
          <div class="report-meta-label">Assessment Date &amp; Time</div>
          <div class="report-meta-val" id="report-date-val">—</div>
        </div>
        <div class="report-meta-cell">
          <div class="report-meta-label">Time Used (30:00 Limit)</div>
          <div class="report-meta-val" id="report-time-val">—</div>
        </div>
        <div class="report-meta-cell">
          <div class="report-meta-label">Overall Score</div>
          <div class="report-meta-val" id="report-total-val" style="color:#0f766e;">0 / 15 (0%)</div>
        </div>
      </div>

      <!-- 4-Part Domain Breakdown -->
      <div class="domain-breakdown" id="domain-breakdown"></div>

      <!-- Itemized 15-Question Results -->
      <div class="summary-list" id="summary-list"></div>
    </section>

  </main>

  <script>
    // =========================================================================
    // 0. WARD SCORE COLLECTION CONFIGURATION (GOOGLE APPS SCRIPT WEB APP URL)
    // =========================================================================
    // Paste your deployed Google Apps Script Web App URL inside the quotes below
    // to automatically log every nurse's score & attempt count to Google Sheets:
    const GOOGLE_SHEET_WEBHOOK_URL = "https://script.google.com/macros/s/AKfycbxgXDGy_i01lNLxtiJqu7ZuU-EIXJm0Qk-mHgDEdheTUlrYB6fgeHpIXG2iilS31JZo/exec";

    // =========================================================================
    // 1. TMH NEONATAL IV GUIDELINE & DRUG SET REFERENCE DATA (16 IV MEDS + 7 INFUSIONS)
    // =========================================================================
    const DRUG_GUIDELINES = {
      caffeine: {
        id: 'caffeine',
        name: 'Caffeine Citrate',
        prepHtml: `
          <strong>Caffeine Citrate 100mg/10mL</strong><br>
          [= <strong>10 mg/mL</strong>] (Jean Marie)<br>
          Form: <strong>Liquid Vial</strong><br>
          <span style="color:#475569;">No WFI reconstitution required.</span>
        `,
        dosageHtml: `
          <strong>Loading Dose:</strong><br>
          <strong>20–25 mg/kg/dose ONCE</strong> (Drug Set: <strong>20 mg/kg</strong>)<br><br>
          <strong>Maintenance Dose:</strong><br>
          <strong>5–10 mg/kg/dose Q24H</strong> (Drug Set: <strong>5 mg/kg</strong>; start 24h after loading dose)
        `,
        dilutionHtml: `
          <strong>Further Dilution:</strong><br>
          Dilute with <strong>NS (or D5) to 5 mg/mL</strong><br>
          <span style="color:#475569;">(Total Make-Up Vol = Dose ÷ 5 mg/mL; Max conc: 10 mg/mL)</span>
        `,
        rateHtml: `
          <strong>Loading Dose:</strong> Infuse over <strong>60 min</strong> (Min: 30 min)<br>
          <strong>Maintenance Dose:</strong> Infuse over <strong>30 min</strong> (Min: 10 min)<br><br>
          <strong>Remarks:</strong> <strong>Withhold dose if HR &gt; 180/min.</strong>
        `
      },
      ampicillin: {
        id: 'ampicillin',
        name: 'Ampicillin',
        prepHtml: `
          <strong>Ampicillin 500mg/vial</strong><br>
          Form: <strong>Powder Vial</strong><br>
          <span style="color:#475569;">Requires reconstitution with WFI before administration.</span>
        `,
        dosageHtml: `
          <strong>Usual Sepsis:</strong> <strong>50 mg/kg/dose</strong>
          <ul>
            <li>&lt;D7: <strong>Q12H</strong> | D8–27: <strong>Q8H</strong> | ≥D28: <strong>Q6H</strong></li>
          </ul>
          <strong>GBS Meningitis:</strong>
          <ul>
            <li>&lt;D7: <strong>100 mg/kg/dose Q8H</strong></li>
            <li>≥D8: <strong>75 mg/kg/dose Q6H</strong></li>
          </ul>
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          500mg + <strong>4.8 mL WFI</strong> → <strong>100 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong>
          <ul>
            <li>Dose ≤50 mg/kg: <strong>No further dilution needed</strong></li>
            <li>Dose &gt;50 mg/kg (Meningitis): Dilute with <strong>NS</strong> to <strong>≤30 mg/mL</strong></li>
          </ul>
        `,
        rateHtml: `
          <strong>Dose ≤50 mg/kg:</strong> Slow IV over <strong>3–5 min</strong><br><br>
          <strong>GBS Meningitis (&gt;50 mg/kg):</strong> Infuse over <strong>30 min</strong>
        `
      },
      gentamicin: {
        id: 'gentamicin',
        name: 'Gentamicin',
        prepHtml: `
          <strong>Gentamicin 80mg/2mL</strong><br>
          [= <strong>40 mg/mL</strong>]<br>
          Form: <strong>Liquid Ampoule</strong><br>
          <span style="color:#475569;">No WFI reconstitution required.</span>
        `,
        dosageHtml: `
          <ul>
            <li><strong>BW &lt;1.2 kg:</strong> 4–5 mg/kg/dose <strong>Q48H</strong></li>
            <li><strong>BW 1.2–2 kg (&lt;D7):</strong> 4–5 mg/kg/dose <strong>Q36–48H</strong></li>
            <li><strong>BW 1.2–2 kg (≥D8):</strong> 4 mg/kg/dose <strong>Q24H</strong></li>
            <li><strong>BW &gt;2 kg:</strong> 4 mg/kg/dose <strong>Q24H</strong></li>
          </ul>
        `,
        dilutionHtml: `
          <strong>Further Dilution:</strong><br>
          Dilute with <strong>NS to 2 mg/mL</strong><br>
          <span style="color:#475569;">(Total Make-Up Vol = Dose ÷ 2 mg/mL)</span><br><br>
          <strong>Drug Set Notes:</strong> Multiple of 0.2 mg; round volume to <strong>2 decimal points</strong>.
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Intermittent IV infusion over <strong>30 min</strong><br><br>
          <strong>Remarks:</strong> Check serum trough drug level at 3rd–5th dose prn.
        `
      },
      vancomycin: {
        id: 'vancomycin',
        name: 'Vancomycin',
        prepHtml: `
          <strong>Vancomycin 500mg/vial</strong><br>
          Form: <strong>Powder Vial</strong><br>
          <span style="color:#475569;">Reconstitute with WFI, then further dilute with NS.</span>
        `,
        dosageHtml: `
          <strong>Dose:</strong> <strong>15 mg/kg/dose</strong><br>
          <strong>Interval by PMA:</strong>
          <ul>
            <li>PMA &lt;29 wks: <strong>Q24H</strong></li>
            <li>PMA 29–35 wks: <strong>Q12H</strong></li>
            <li>PMA &gt;35 wks: <strong>Q8H</strong></li>
          </ul>
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          500mg + <strong>10 mL WFI</strong> → <strong>50 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong><br>
          Dilute with <strong>NS to 5 mg/mL</strong><br>
          <span style="color:#475569;">Multiple of 0.5 mg; round volume to <strong>2 decimal points</strong>.</span>
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Dose ≤500mg: Infuse over <strong>at least 60 min</strong> (or ≤10 mg/min)<br><br>
          <strong>Remarks:</strong> Slow infusion prevents <strong>"Red Man Syndrome"</strong>.
        `
      },
      meropenem: {
        id: 'meropenem',
        name: 'Meropenem',
        prepHtml: `
          <strong>Meropenem 500mg/vial</strong> (or 1000mg/vial)<br>
          Form: <strong>Powder Vial</strong><br>
          <span style="color:#475569;">Reconstitute with WFI, then dilute with NS.</span>
        `,
        dosageHtml: `
          <strong>Usual (BW ≤2 kg):</strong> &lt;D14: 20 mg/kg <strong>Q12H</strong>; D15–28: 20 mg/kg <strong>Q8H</strong>; D29–60: 30 mg/kg <strong>Q8H</strong><br>
          <strong>Usual (BW &gt;2 kg):</strong> &lt;D14: 20 mg/kg <strong>Q8H</strong>; D15–60: 30 mg/kg <strong>Q8H</strong><br>
          <strong>Meningitis (any BW):</strong> <strong>40 mg/kg/dose Q8H</strong>
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          500mg + <strong>9.6 mL WFI</strong> → <strong>50 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong><br>
          Dilute with <strong>NS</strong> to <strong>1–20 mg/mL</strong> (TMH Drug Set standard: <strong>20 mg/mL</strong>).
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Intermittent IV infusion over <strong>30 min</strong><br><br>
          <strong>Remarks:</strong> Final concentration must not exceed <strong>20 mg/mL</strong>.
        `
      },
      cefotaxime: {
        id: 'cefotaxime',
        name: 'Cefotaxime (Claforan)',
        prepHtml: `
          <strong>Cefotaxime 1000mg/vial</strong> (Claforan®)<br>
          Form: <strong>Powder Vial</strong><br>
          <span style="color:#475569;">Reconstitute with WFI before slow IV bolus.</span>
        `,
        dosageHtml: `
          <strong>Usual Dosage:</strong> <strong>50 mg/kg/dose</strong>
          <ul>
            <li>&lt;D7: <strong>Q12H</strong> | D8–28: <strong>Q8H</strong> | ≥D29: <strong>Q6H</strong></li>
          </ul>
          <strong>Meningitis:</strong> 50 mg/kg/dose (&lt;D7: Q12H; D8–20: Q8H; ≥D21: Q6H)
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          1000mg + <strong>9.6 mL WFI</strong> → <strong>100 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong><br>
          <strong>No further dilution required</strong> for IV bolus (100 mg/mL).
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Slow IV bolus over <strong>3–5 min</strong>
        `
      },
      paracetamol: {
        id: 'paracetamol',
        name: 'Paracetamol (Panadol)',
        prepHtml: `
          <strong>Paracetamol IV Infusion</strong><br>
          1000mg/100mL (or 500mg/50mL) [= <strong>10 mg/mL</strong>]<br>
          Form: <strong>Liquid Ready-to-Use</strong>
        `,
        dosageHtml: `
          <strong>TMH Neonatal Drug Set (PDA Closure / Analgesia):</strong><br>
          <strong>15 mg/kg/dose Q6H</strong> for 3 days
        `,
        dilutionHtml: `
          <strong>Reconstitution &amp; Dilution:</strong><br>
          None — Ready-to-use <strong>10 mg/mL</strong> IV solution.<br>
          <span style="color:#475569;">Draw up 1.5 mL/kg (= Dose ÷ 10 mg/mL).</span>
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Intermittent IV infusion over <strong>15 min</strong>
        `
      },
      sodium_bicarbonate: {
        id: 'sodium_bicarbonate',
        name: 'Sodium Bicarbonate 8.4%',
        prepHtml: `
          <strong>Sodium Bicarbonate 8.4% w/v</strong><br>
          [= <strong>1 mmol/mL</strong>] 100mL/bottle (B Braun)<br>
          Form: <strong>Liquid Bottle</strong>
        `,
        dosageHtml: `
          <strong>Metabolic Acidosis:</strong><br>
          <strong>0.3 mmol/kg/dose × base deficit (mEq/L)</strong><br>
          <span style="color:#475569;">May administer half dose then re-assess need for the remainder.</span>
        `,
        dilutionHtml: `
          <strong>Further Dilution:</strong><br>
          Dilute with <strong>WFI (Water for Injection)</strong> to <strong>≤0.5 mmol/mL [= 4.2%]</strong><br>
          <span style="color:#475569;">(1:1 dilution with WFI: e.g., 1 mL 8.4% + 1 mL WFI → 2 mL of 4.2% [0.5 mmol/mL])</span>
        `,
        rateHtml: `
          <strong>Metabolic Acidosis:</strong><br>
          Infuse over <strong>at least 30 min</strong><br><br>
          <strong>Remarks:</strong> Rapid IV (&gt;10 mmol/min) risks hypernatremia, decreased CSF pressure &amp; IVH. Monitor ABG, Ca²⁺ &amp; K⁺.
        `
      },
      phenytoin: {
        id: 'phenytoin',
        name: 'Phenytoin',
        prepHtml: `
          <strong>Phenytoin 250mg/5mL</strong><br>
          [= <strong>50 mg/mL</strong>] (Hospira / Pfizer)<br>
          Form: <strong>Liquid Ampoule</strong>
        `,
        dosageHtml: `
          <strong>Loading Dose:</strong> <strong>15–20 mg/kg/dose</strong><br>
          <strong>Maintenance Dose:</strong> <strong>4–8 mg/kg/dose Q24H</strong><br>
          <span style="color:#475569;">(After &gt;1 wk age, up to 8 mg/kg/dose Q8–12H)</span>
        `,
        dilutionHtml: `
          <strong>Further Dilution:</strong><br>
          Dilute with <strong>NS ONLY to 5–10 mg/mL</strong><br>
          <span style="color:#991b1b;">Highly unstable in D5 or other IV fluids — Compatible with NS ONLY.</span>
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Infuse <strong>NOT faster than 1 mg/kg/min</strong> (Max: 50 mg/min; e.g., 20 mg/kg over ≥20 min).<br>
          <strong>Remarks:</strong> Use <strong>0.2 micron in-line filter</strong>; watch for Purple Glove Syndrome.
        `
      },
      amphotericin_b: {
        id: 'amphotericin_b',
        name: 'Amphotericin B (Fungizone®)',
        prepHtml: `
          <strong>Amphotericin B (Fungizone®) 50mg/vial</strong><br>
          Form: <strong>Powder Vial</strong><br>
          <span style="color:#991b1b;">LASAD: Check BRAND name (Conventional vs Liposomal).</span>
        `,
        dosageHtml: `
          <strong>Usual Dosage:</strong><br>
          <strong>1–1.5 mg/kg/dose Q24H</strong><br>
          <span style="color:#475569;">(TMH Drug Set: 1 mg/kg Q24H)</span>
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          50mg + <strong>10 mL WFI</strong> → <strong>5 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong><br>
          Further dilute with <strong>D5 ONLY to 0.1 mg/mL</strong><br>
          <span style="color:#991b1b;">Incompatible with NS — Do NOT flush or mix with NS!</span>
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Infuse over <strong>2–6 hours</strong> (Drug Set: 6 hours)<br><br>
          <strong>Remarks:</strong> Protect from light during administration; flush with D5 only.
        `
      },
      augmentin: {
        id: 'augmentin',
        name: 'Augmentin®',
        prepHtml: `
          <strong>Augmentin® 1.2g/vial</strong><br>
          (= 1000mg Amoxicillin + 200mg Clavulanic acid)<br>
          Form: <strong>Powder Vial</strong>
        `,
        dosageHtml: `
          <strong>Dosage (expressed as Augmentin):</strong><br>
          <strong>30 mg/kg/dose Q12H</strong>
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          1.2g (1200mg) + <strong>19.1 mL WFI</strong> → <strong>60 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong><br>
          Further dilute with <strong>NS to 10 mg/mL</strong>
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Infuse over <strong>30–40 min</strong>
        `
      },
      ceftazidime: {
        id: 'ceftazidime',
        name: 'Ceftazidime',
        prepHtml: `
          <strong>Ceftazidime 1G/vial</strong> (= 1000mg/vial)<br>
          Form: <strong>Powder Vial</strong><br>
          <span style="color:#475569;">Reconstitute with WFI before administration.</span>
        `,
        dosageHtml: `
          <strong>Recommended Dosage:</strong><br>
          <strong>0.05G/kg/dose (= 50 mg/kg/dose)</strong>
          <ul>
            <li>&lt;D7: <strong>Q12H</strong></li>
            <li>≥D8: <strong>Q8H</strong></li>
          </ul>
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          1G (1000mg) + <strong>10 mL WFI</strong> → <strong>90 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong><br>
          <strong>No further dilution required</strong> for slow IV injection (90 mg/mL).
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Slow IV over <strong>3–5 min</strong>
        `
      },
      tazocin: {
        id: 'tazocin',
        name: 'Piperacillin + Tazobactam (Tazocin®)',
        prepHtml: `
          <strong>Piperacillin + Tazobactam 4.5g/vial</strong><br>
          (= 4g Piperacillin + 0.5g Tazobactam)<br>
          Form: <strong>Powder Vial</strong>
        `,
        dosageHtml: `
          <strong>Dosage (expressed as Tazocin):</strong><br>
          <strong>0.09G/kg/dose (= 90 mg/kg/dose) Q8H</strong>
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          4.5g (4500mg) + <strong>20 mL WFI</strong> → <strong>195 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong><br>
          Further dilute with <strong>NS to ≤90 mg/mL</strong> (Drug Set: <strong>90 mg/mL</strong>)
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Infuse over <strong>at least 30 min</strong>
        `
      },
      timentin: {
        id: 'timentin',
        name: 'Timentin®',
        prepHtml: `
          <strong>Timentin® 3.2g/vial</strong><br>
          (= 3g Ticarcillin + 200mg Clavulanic acid)<br>
          Form: <strong>Powder Vial</strong>
        `,
        dosageHtml: `
          <strong>Dosage (expressed as Timentin):</strong>
          <ul>
            <li><strong>BW &lt;2 kg:</strong> <strong>80 mg/kg/dose Q12H</strong></li>
            <li><strong>BW ≥2 kg:</strong> <strong>80 mg/kg/dose Q6–8H</strong> (Drug Set: Q8H)</li>
          </ul>
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          3.2g (3200mg) + <strong>7.8 mL WFI</strong> → <strong>320 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong><br>
          Further dilute with <strong>D5 to ≤32 mg/mL</strong>
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Infuse over <strong>30–40 min</strong> (Drug Set: 30 min)
        `
      },
      unasyn: {
        id: 'unasyn',
        name: 'Unasyn®',
        prepHtml: `
          <strong>Unasyn® 750mg/vial</strong><br>
          (= 500mg Ampicillin + 250mg Sulbactam)<br>
          Form: <strong>Powder Vial</strong>
        `,
        dosageHtml: `
          <strong>Dosage (expressed as Unasyn):</strong>
          <ul>
            <li><strong>≤D7:</strong> <strong>75 mg/kg/dose Q12H</strong></li>
            <li><strong>D8–28:</strong> <strong>50 mg/kg/dose Q8H</strong></li>
          </ul>
        `,
        dilutionHtml: `
          <strong>Reconstitution:</strong><br>
          750mg + <strong>1.6 mL WFI</strong> → <strong>375 mg/mL</strong><br><br>
          <strong>Further Dilution:</strong><br>
          Further dilute with <strong>NS to ≤45 mg/mL</strong>
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Infuse over <strong>15–30 min</strong> (Drug Set: 15 min)
        `
      },
      phenobarbitone: {
        id: 'phenobarbitone',
        name: 'Phenobarbitone',
        prepHtml: `
          <strong>Phenobarbitone 200mg/mL</strong><br>
          (= Phenobarbital) [Martindale]<br>
          Form: <strong>Liquid Ampoule</strong>
        `,
        dosageHtml: `
          <strong>Loading Dose:</strong> <strong>20 mg/kg/dose</strong> (Refractory: add 5–10 mg/kg up to total 40 mg/kg)<br>
          <strong>Maintenance Dose:</strong> <strong>3–5 mg/kg/DAY</strong> in 1–2 divided doses (start 12–24h after LD)
        `,
        dilutionHtml: `
          <strong>Further Dilution:</strong><br>
          Dilute with <strong>NS to 10 mg/mL</strong>
        `,
        rateHtml: `
          <strong>Administration Rate:</strong><br>
          Infuse <strong>NOT faster than 1 mg/kg/min</strong> (e.g., 20 mg/kg over ≥20 min)<br><br>
          <strong>Remarks:</strong> Monitor IV site for extravasation &amp; phlebitis.
        `
      },
      dopamine: {
        id: 'dopamine',
        name: 'Dopamine (Continuous IV Infusion)',
        prepHtml: `
          <strong>Dopamine 200mg/5mL</strong><br>
          [= <strong>40 mg/mL</strong>] (Liquid Ampoule)
        `,
        dosageHtml: `
          <strong>Continuous IV Infusion:</strong><br>
          <strong>2 – 20 microgram/kg/min</strong>
        `,
        dilutionHtml: `
          <strong>Standard Concentration:</strong><br>
          Dopamine <strong>40 mg [1 mL]</strong> with <strong>D5 (or NS or D10)</strong> make up to <strong>25 mL</strong> → <strong>1.6 mg/mL</strong> (1,600 mcg/mL)<br><br>
          <strong>Max Conc:</strong> <strong>3.2 mg/mL</strong> (peripheral); <strong>8 mg/mL</strong> (central)
        `,
        rateHtml: `
          <strong>Dose Check Formula:</strong><br>
          mcg/kg/min = [Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]<br><br>
          <strong>Monitoring:</strong> HR, BP, urine output &amp; IV site for blanching/infiltration.
        `
      },
      dobutamine: {
        id: 'dobutamine',
        name: 'Dobutamine (Continuous IV Infusion)',
        prepHtml: `
          <strong>Dobutamine 250mg/20mL</strong><br>
          [= <strong>12.5 mg/mL</strong>] (Liquid Vial)
        `,
        dosageHtml: `
          <strong>Continuous IV Infusion:</strong><br>
          <strong>0.5 – 20 microgram/kg/min</strong>
        `,
        dilutionHtml: `
          <strong>Standard Concentration:</strong><br>
          Dobutamine <strong>40 mg [3.2 mL]</strong> with <strong>D5 (or NS or D10)</strong> make up to <strong>25 mL</strong> → <strong>1.6 mg/mL</strong> (1,600 mcg/mL)<br><br>
          <strong>Max Conc:</strong> <strong>5 mg/mL</strong> (peripheral); <strong>8 mg/mL</strong> (central)
        `,
        rateHtml: `
          <strong>Dose Check Formula:</strong><br>
          mcg/kg/min = [Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]<br><br>
          <strong>Monitoring:</strong> HR &amp; BP; observe IV site for signs of extravasation.
        `
      },
      morphine: {
        id: 'morphine',
        name: 'Morphine Sulphate (Continuous IV Infusion)',
        prepHtml: `
          <strong>Morphine Sulphate 15mg/mL</strong><br>
          [= <strong>15 mg/mL</strong>] (Liquid Ampoule)
        `,
        dosageHtml: `
          <strong>Continuous IV Infusion:</strong><br>
          <strong>10 – 20 microgram/kg/HOUR</strong><br>
          <span style="color:#0f766e; font-weight:700;">(= 0.17 – 0.33 microgram/kg/min)</span>
        `,
        dilutionHtml: `
          <strong>Standard Concentration:</strong><br>
          Morphine <strong>2.5 mg [0.17 mL]</strong> with <strong>D5 (or NS)</strong> make up to <strong>25 mL</strong> → <strong>0.1 mg/mL</strong> (100 mcg/mL)<br><br>
          <strong>Max Conc:</strong> <strong>15 mg/mL</strong>
        `,
        rateHtml: `
          <strong>Dose Check Formula:</strong><br>
          mcg/kg/min = [Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]<br>
          <span style="color:#475569;">(× 60 = microgram/kg/HOUR)</span><br><br>
          <strong>Remarks:</strong> Alert for respiratory depression, abdominal distension &amp; urine retention.
        `
      },
      midazolam: {
        id: 'midazolam',
        name: 'Midazolam (Dormicum®) (Continuous IV Infusion)',
        prepHtml: `
          <strong>Midazolam 5mg/5mL</strong><br>
          [= <strong>1 mg/mL</strong>] (Liquid Ampoule)
        `,
        dosageHtml: `
          <strong>Sedation (Continuous IV):</strong><br>
          <strong>0.01 – 0.06 mg/kg/HOUR</strong> <span style="color:#0f766e; font-weight:700;">(= 0.17 – 1.0 microgram/kg/min)</span><br>
          <strong>Status Epilepticus (Continuous IV):</strong><br>
          <strong>0.06 – 0.4 mg/kg/HOUR</strong> <span style="color:#0f766e; font-weight:700;">(= 1.0 – 6.67 microgram/kg/min)</span>
        `,
        dilutionHtml: `
          <strong>Standard Concentration:</strong><br>
          Midazolam <strong>12.5 mg [12.5 mL]</strong> with <strong>D5 (or NS)</strong> make up to <strong>25 mL</strong> → <strong>0.5 mg/mL</strong> (500 mcg/mL)<br><br>
          <strong>Max Conc:</strong> <strong>1 mg/mL</strong>
        `,
        rateHtml: `
          <strong>Dose Check Formula:</strong><br>
          mcg/kg/min = [Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]<br>
          <span style="color:#475569;">(× 60 ÷ 1,000 = mg/kg/HOUR)</span><br><br>
          <strong>Remarks:</strong> Alert of respiratory depression &amp; hypotension (especially with fentanyl).
        `
      },
      adrenaline: {
        id: 'adrenaline',
        name: 'Adrenaline 1:10,000 (Continuous IV Infusion)',
        prepHtml: `
          <strong>Adrenaline 1:10,000 (1mg/10mL)</strong><br>
          [= <strong>0.1 mg/mL</strong>] (Liquid Ampoule)
        `,
        dosageHtml: `
          <strong>Vasopressor Support (Continuous IV):</strong><br>
          <strong>0.1 – 1 microgram/kg/min</strong>
        `,
        dilutionHtml: `
          <strong>Standard Concentration:</strong><br>
          Adrenaline <strong>0.5 mg [5 mL of 1:10,000]</strong> with <strong>D5 (or NS or D10)</strong> make up to <strong>25 mL</strong> → <strong>0.02 mg/mL</strong> (20 mcg/mL)<br><br>
          <strong>Max Conc:</strong> <strong>0.2 mg/mL</strong> (Central line preferred)
        `,
        rateHtml: `
          <strong>Dose Check Formula:</strong><br>
          mcg/kg/min = [Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]<br><br>
          <strong>Monitoring:</strong> Central line preferred; HR, BP &amp; IV site for infiltration.
        `
      },
      dinoprostone: {
        id: 'dinoprostone',
        name: 'Dinoprostone [PGE2] (Prostin E2®)',
        prepHtml: `
          <strong>Dinoprostone [PGE2] 5mg/0.5mL</strong><br>
          [= <strong>10 mg/mL</strong> = 10,000 mcg/mL] (Liquid)
        `,
        dosageHtml: `
          <strong>Initial Dose:</strong> <strong>5 nanogram/kg/min</strong> (= 0.005 mcg/kg/min)<br>
          <strong>Usual Range:</strong> <strong>5 – 20 nanogram/kg/min</strong> (0.005–0.02 mcg/kg/min)
        `,
        dilutionHtml: `
          <strong>Standard Concentration:</strong><br>
          Dinoprostone <strong>0.5 mg [0.05 mL]</strong> with <strong>D5 (or NS)</strong> make up to <strong>500 mL</strong> → <strong>1 microgram/mL</strong> (0.001 mg/mL = 1,000 ng/mL)<br><br>
          <span style="color:#475569;">Dilute in NON-PVC bag/bottle; administer via PE tubing.</span>
        `,
        rateHtml: `
          <strong>Dose Check Formula:</strong><br>
          ng/kg/min = [Rate (mL/hr) × Conc (ng/mL)] ÷ [BW (kg) × 60]<br><br>
          <strong>Monitoring:</strong> Apnea/RR, HR, BP &amp; temperature.
        `
      },
      noradrenaline: {
        id: 'noradrenaline',
        name: 'Noradrenaline (Continuous IV Infusion)',
        prepHtml: `
          <strong>Noradrenaline 4mg [base] / 4mL</strong><br>
          [= <strong>1 mg/mL</strong>] (Levophed® Liquid)
        `,
        dosageHtml: `
          <strong>Continuous IV Infusion:</strong><br>
          <strong>0.02 – 1 microgram/kg/min</strong>
        `,
        dilutionHtml: `
          <strong>Standard Concentration:</strong><br>
          Noradrenaline <strong>0.4 mg [0.4 mL]</strong> with <strong>D5 ONLY</strong> make up to <strong>25 mL</strong> → <strong>16 microgram/mL</strong> (0.016 mg/mL)<br><br>
          <strong>Max Conc:</strong> <strong>100 mcg/mL</strong> (peripheral); <strong>200 mcg/mL</strong> (central)
        `,
        rateHtml: `
          <strong>Dose Check Formula:</strong><br>
          mcg/kg/min = [Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]<br><br>
          <strong>Monitoring:</strong> Central line preferred; BP, HR, SpO₂ &amp; extremity perfusion.
        `
      }
    };

    // =========================================================================
    // 2. COMPLIANT INTERMITTENT IV SCENARIOS (ALL 16 NICU MEDICATIONS)
    // =========================================================================
    const COMPLIANT_INTERMITTENT_BANK = [
      {
        id: 'caff_c1',
        type: 'intermittent',
        drugId: 'caffeine',
        isCompliant: true,
        bw: 1.25,
        dolText: 'Day 2 (< D7)',
        pma: 29,
        dx: 'Apnea of Prematurity (Loading Dose)',
        ipmoe: {
          line1: 'Caffeine Citrate injection 100mg/10ml (10mg/ml)',
          route: 'intermittent IV infusion:',
          doseStr: '25 mg',
          makeupStr: 'make up to 5 mL Sodium Chloride 0.9%',
          line3: 'over 60 Minutes ONCE',
          condStr: 'Infusion; Loading Dose'
        },
        safe: {
          doseMg: 25,
          form: 'liquid',
          wfiMl: null,
          reconConc: 10,
          drawUpMl: 2.50,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 5.00,
          nsDiluentMl: 2.50
        },
        rationale: {
          s1: 'Compliant: 25 mg ÷ 1.25 kg = 20 mg/kg ONCE (Loading Dose range: 20–25 mg/kg), diluted to 5 mg/mL (5 mL), infused over 60 min.',
          s2: 'Liquid Vial (10 mg/mL): No WFI reconstitution. Draw up 25 mg ÷ 10 mg/mL = 2.50 mL.',
          s3: 'Further NS Dilution (5 mg/mL): Total make-up = 25 mg ÷ 5 mg/mL = 5.00 mL. Add 5.00 − 2.50 = 2.50 mL NS.'
        }
      },
      {
        id: 'amp_c1',
        type: 'intermittent',
        drugId: 'ampicillin',
        isCompliant: true,
        bw: 3.20,
        dolText: 'Day 2 (< D7)',
        pma: 39,
        dx: 'Early-Onset Neonatal Sepsis',
        ipmoe: {
          line1: 'Ampicillin injection 500mg/vial',
          route: 'Slow IV bolus:',
          doseStr: '160 mg',
          makeupStr: '',
          line3: 'over 3–5 Minutes Q12H',
          condStr: '=< D7'
        },
        safe: {
          doseMg: 160,
          form: 'powder',
          wfiMl: 4.8,
          reconConc: 100,
          drawUpMl: 1.60,
          needsDilution: false,
          diluentType: 'NS',
          totalMakeupMl: null,
          nsDiluentMl: null
        },
        rationale: {
          s1: 'Compliant: 160 mg ÷ 3.20 kg = 50 mg/kg/dose Q12H (<D7 sepsis), slow IV over 3–5 min.',
          s2: 'Powder Vial (500 mg + 4.8 mL WFI = 100 mg/mL): Draw up 160 mg ÷ 100 mg/mL = 1.60 mL.',
          s3: 'No Further Dilution Needed: For dose ≤50 mg/kg, administer 1.60 mL directly.'
        }
      },
      {
        id: 'amp_c2',
        type: 'intermittent',
        drugId: 'ampicillin',
        isCompliant: true,
        bw: 3.00,
        dolText: 'Day 4 (< D7)',
        pma: 40,
        dx: 'GBS Meningitis',
        ipmoe: {
          line1: 'Ampicillin injection 500mg/vial',
          route: 'intermittent IV infusion:',
          doseStr: '300 mg',
          makeupStr: 'make up to 10 mL Sodium Chloride 0.9%',
          line3: 'over 30 Minutes Q8H',
          condStr: 'Meningitis =< D7'
        },
        safe: {
          doseMg: 300,
          form: 'powder',
          wfiMl: 4.8,
          reconConc: 100,
          drawUpMl: 3.00,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 10.00,
          nsDiluentMl: 7.00
        },
        rationale: {
          s1: 'Compliant: 300 mg ÷ 3.00 kg = 100 mg/kg Q8H (<D7 GBS Meningitis), diluted with NS to ≤30 mg/mL (10 mL) over 30 min.',
          s2: 'Powder Vial (500 mg + 4.8 mL WFI = 100 mg/mL): Draw up 300 mg ÷ 100 mg/mL = 3.00 mL.',
          s3: 'Further NS Dilution (30 mg/mL): Total make-up = 10.00 mL. Add 10.00 − 3.00 = 7.00 mL NS.'
        }
      },
      {
        id: 'gent_c1',
        type: 'intermittent',
        drugId: 'gentamicin',
        isCompliant: true,
        bw: 3.00,
        dolText: 'Day 3 (< D7)',
        pma: 39,
        dx: 'Suspected Sepsis',
        ipmoe: {
          line1: 'Gentamicin Sulphate injection 40mg/ml',
          route: 'intermittent IV infusion:',
          doseStr: '12 mg',
          makeupStr: 'make up to 6 mL Sodium Chloride 0.9%',
          line3: 'over 30 Minutes Q24H',
          condStr: '> 2kg'
        },
        safe: {
          doseMg: 12,
          form: 'liquid',
          wfiMl: null,
          reconConc: 40,
          drawUpMl: 0.30,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 6.00,
          nsDiluentMl: 5.70
        },
        rationale: {
          s1: 'Compliant: 12 mg ÷ 3.00 kg = 4 mg/kg Q24H (BW >2 kg), diluted with NS to 2 mg/mL (6 mL) over 30 min.',
          s2: 'Liquid Ampoule (40 mg/mL): No WFI reconstitution. Draw up 12 mg ÷ 40 mg/mL = 0.30 mL.',
          s3: 'Further NS Dilution (2 mg/mL): Total make-up = 12 mg ÷ 2 mg/mL = 6.00 mL. Add 6.00 − 0.30 = 5.70 mL NS.'
        }
      },
      {
        id: 'mero_c1',
        type: 'intermittent',
        drugId: 'meropenem',
        isCompliant: true,
        bw: 3.00,
        dolText: 'Day 5 (< D14)',
        pma: 39,
        dx: 'Late-Onset Gram-Negative Sepsis',
        ipmoe: {
          line1: 'Meropenem injection 500mg/vial',
          route: 'intermittent IV infusion:',
          doseStr: '60 mg',
          makeupStr: 'make up to 3 mL Sodium Chloride 0.9%',
          line3: 'over 30 Minutes Q8H',
          condStr: 'BW > 2kg, < D14'
        },
        safe: {
          doseMg: 60,
          form: 'powder',
          wfiMl: 9.6,
          reconConc: 50,
          drawUpMl: 1.20,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 3.00,
          nsDiluentMl: 1.80
        },
        rationale: {
          s1: 'Compliant: 60 mg ÷ 3.00 kg = 20 mg/kg Q8H (BW >2 kg, <D14), diluted with NS to 20 mg/mL (3 mL) over 30 min.',
          s2: 'Powder Vial (500 mg + 9.6 mL WFI = 50 mg/mL): Draw up 60 mg ÷ 50 mg/mL = 1.20 mL.',
          s3: 'Further NS Dilution (20 mg/mL): Total make-up = 60 mg ÷ 20 mg/mL = 3.00 mL. Add 3.00 − 1.20 = 1.80 mL NS.'
        }
      },
      {
        id: 'vanc_c1',
        type: 'intermittent',
        drugId: 'vancomycin',
        isCompliant: true,
        bw: 1.60,
        dolText: 'Day 12',
        pma: 32,
        dx: 'MRSA / CoNS Line Sepsis',
        ipmoe: {
          line1: 'Vancomycin injection 500mg/vial',
          route: 'intermittent IV infusion:',
          doseStr: '24 mg',
          makeupStr: 'make up to 4.8 mL Sodium Chloride 0.9%',
          line3: 'over 60 Minutes Q12H',
          condStr: 'PMA 29–35 wks'
        },
        safe: {
          doseMg: 24,
          form: 'powder',
          wfiMl: 10,
          reconConc: 50,
          drawUpMl: 0.48,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 4.80,
          nsDiluentMl: 4.32
        },
        rationale: {
          s1: 'Compliant: 24 mg ÷ 1.60 kg = 15 mg/kg Q12H (PMA 32 wks), diluted with NS to 5 mg/mL (4.8 mL) over 60 min.',
          s2: 'Powder Vial (500 mg + 10 mL WFI = 50 mg/mL): Draw up 24 mg ÷ 50 mg/mL = 0.48 mL.',
          s3: 'Further NS Dilution (5 mg/mL): Total make-up = 24 mg ÷ 5 mg/mL = 4.80 mL. Add 4.80 − 0.48 = 4.32 mL NS.'
        }
      },
      {
        id: 'cefo_c1',
        type: 'intermittent',
        drugId: 'cefotaxime',
        isCompliant: true,
        bw: 2.80,
        dolText: 'Day 3 (< D7)',
        pma: 38,
        dx: 'Neonatal Sepsis',
        ipmoe: {
          line1: 'Cefotaxime injection 1000mg/vial',
          route: 'Slow IV bolus:',
          doseStr: '140 mg',
          makeupStr: '',
          line3: 'over 3–5 Minutes Q12H',
          condStr: '< D7'
        },
        safe: {
          doseMg: 140,
          form: 'powder',
          wfiMl: 9.6,
          reconConc: 100,
          drawUpMl: 1.40,
          needsDilution: false,
          diluentType: 'NS',
          totalMakeupMl: null,
          nsDiluentMl: null
        },
        rationale: {
          s1: 'Compliant: 140 mg ÷ 2.80 kg = 50 mg/kg Q12H (<D7), slow IV over 3–5 min.',
          s2: 'Powder Vial (1000 mg + 9.6 mL WFI = 100 mg/mL): Draw up 140 mg ÷ 100 mg/mL = 1.40 mL.',
          s3: 'No Further Dilution Needed: Administer 1.40 mL (100 mg/mL) directly over 3–5 min.'
        }
      },
      {
        id: 'para_c1',
        type: 'intermittent',
        drugId: 'paracetamol',
        isCompliant: true,
        bw: 1.40,
        dolText: 'Day 4',
        pma: 30,
        dx: 'PDA Closure',
        ipmoe: {
          line1: 'Paracetamol IV infusion 10mg/ml',
          route: 'intermittent IV infusion:',
          doseStr: '21 mg',
          makeupStr: '',
          line3: 'over 15 Minutes Q6H',
          condStr: 'PDA closure (3 days)'
        },
        safe: {
          doseMg: 21,
          form: 'liquid',
          wfiMl: null,
          reconConc: 10,
          drawUpMl: 2.10,
          needsDilution: false,
          diluentType: 'NS',
          totalMakeupMl: null,
          nsDiluentMl: null
        },
        rationale: {
          s1: 'Compliant: 21 mg ÷ 1.40 kg = 15 mg/kg Q6H, infused over 15 min.',
          s2: 'Ready-to-Use Liquid (10 mg/mL): No reconstitution. Draw up 21 mg ÷ 10 mg/mL = 2.10 mL.',
          s3: 'No Further Dilution Needed: Ready-to-use 10 mg/mL solution.'
        }
      },
      {
        id: 'sbic_c1',
        type: 'intermittent',
        drugId: 'sodium_bicarbonate',
        isCompliant: true,
        bw: 2.00,
        dolText: 'Day 2 (< D7)',
        pma: 36,
        dx: 'Metabolic Acidosis (Base Deficit = 10 mEq/L)',
        ipmoe: {
          line1: 'Sodium Bicarbonate 8.4% (1mmol/ml) injection',
          route: 'intermittent IV infusion:',
          doseStr: '6 mmol',
          makeupStr: 'make up to 12 mL Water for Injection',
          line3: 'over 30 Minutes STAT',
          condStr: 'Metabolic acidosis (Base Deficit: 10 mEq/L)'
        },
        safe: {
          doseMg: 6,
          doseUnit: 'mmol',
          form: 'liquid',
          wfiMl: null,
          reconConc: 1,
          drawUpMl: 6.00,
          needsDilution: true,
          diluentType: 'WFI',
          totalMakeupMl: 12.00,
          nsDiluentMl: 6.00
        },
        rationale: {
          s1: 'Compliant: Metabolic acidosis dose = 0.3 mmol/kg × 2.00 kg × 10 mEq/L = 6 mmol, diluted 1:1 with WFI to 0.5 mmol/mL (4.2% = 12 mL) and infused over at least 30 min.',
          s2: 'Liquid Bottle (8.4% = 1 mmol/mL): No powder reconstitution. Draw up 6 mmol ÷ 1 mmol/mL = 6.00 mL.',
          s3: 'Further WFI Dilution (0.5 mmol/mL = 4.2%): Total make-up = 6 mmol ÷ 0.5 mmol/mL = 12.00 mL. Add 12.00 − 6.00 = 6.00 mL WFI.'
        }
      },
      {
        id: 'sbic_c2',
        type: 'intermittent',
        drugId: 'sodium_bicarbonate',
        isCompliant: true,
        bw: 2.50,
        dolText: 'Day 3 (< D7)',
        pma: 38,
        dx: 'Metabolic Acidosis (Base Deficit = 8 mEq/L; Half Dose)',
        ipmoe: {
          line1: 'Sodium Bicarbonate 8.4% (1mmol/ml) injection',
          route: 'intermittent IV infusion:',
          doseStr: '3 mmol',
          makeupStr: 'make up to 6 mL Water for Injection',
          line3: 'over 30 Minutes STAT',
          condStr: 'Metabolic acidosis (Half dose; Base Deficit: 8 mEq/L)'
        },
        safe: {
          doseMg: 3,
          doseUnit: 'mmol',
          form: 'liquid',
          wfiMl: null,
          reconConc: 1,
          drawUpMl: 3.00,
          needsDilution: true,
          diluentType: 'WFI',
          totalMakeupMl: 6.00,
          nsDiluentMl: 3.00
        },
        rationale: {
          s1: 'Compliant: Full dose = 0.3 mmol/kg × 2.50 kg × 8 mEq/L = 6 mmol; half dose = 3 mmol (permitted per TMH guideline), diluted 1:1 with WFI to 0.5 mmol/mL (4.2% = 6 mL) over 30 min.',
          s2: 'Liquid Bottle (8.4% = 1 mmol/mL): No powder reconstitution. Draw up 3 mmol ÷ 1 mmol/mL = 3.00 mL.',
          s3: 'Further WFI Dilution (0.5 mmol/mL = 4.2%): Total make-up = 3 mmol ÷ 0.5 mmol/mL = 6.00 mL. Add 6.00 − 3.00 = 3.00 mL WFI.'
        }
      },
      {
        id: 'pheny_c1',
        type: 'intermittent',
        drugId: 'phenytoin',
        isCompliant: true,
        bw: 3.00,
        dolText: 'Day 3',
        pma: 39,
        dx: 'Refractory Neonatal Seizures (Loading Dose)',
        ipmoe: {
          line1: 'Phenytoin Sodium injection 250mg/5ml (50mg/ml)',
          route: 'intermittent IV infusion:',
          doseStr: '60 mg',
          makeupStr: 'make up to 6 mL Sodium Chloride 0.9%',
          line3: 'over 20 Minutes STAT',
          condStr: 'Loading Dose; NS ONLY; 0.2 micron in-line filter'
        },
        safe: {
          doseMg: 60,
          form: 'liquid',
          wfiMl: null,
          reconConc: 50,
          drawUpMl: 1.20,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 6.00,
          nsDiluentMl: 4.80
        },
        rationale: {
          s1: 'Compliant: 60 mg ÷ 3.00 kg = 20 mg/kg Loading Dose, diluted with NS ONLY to 10 mg/mL (within 5–10 mg/mL), infused at ≤1 mg/kg/min (20 min).',
          s2: 'Liquid Ampoule (50 mg/mL): No WFI reconstitution. Draw up 60 mg ÷ 50 mg/mL = 1.20 mL.',
          s3: 'Further NS Dilution (10 mg/mL): Total make-up = 60 mg ÷ 10 mg/mL = 6.00 mL. Add 6.00 − 1.20 = 4.80 mL NS.'
        }
      },
      {
        id: 'amph_c1',
        type: 'intermittent',
        drugId: 'amphotericin_b',
        isCompliant: true,
        bw: 1.50,
        dolText: 'Day 14',
        pma: 32,
        dx: 'Systemic Candidiasis',
        ipmoe: {
          line1: 'Amphotericin B (Fungizone®) injection 50mg/vial',
          route: 'intermittent IV infusion:',
          doseStr: '1.5 mg',
          makeupStr: 'make up to 15 mL Dextrose 5%',
          line3: 'over 6 Hours Q24H',
          condStr: 'Dilute with D5 ONLY; Protect from light'
        },
        safe: {
          doseMg: 1.5,
          form: 'powder',
          wfiMl: 10,
          reconConc: 5,
          drawUpMl: 0.30,
          needsDilution: true,
          diluentType: 'D5',
          totalMakeupMl: 15.00,
          nsDiluentMl: 14.70
        },
        rationale: {
          s1: 'Compliant: 1.5 mg ÷ 1.50 kg = 1 mg/kg Q24H, diluted with D5 ONLY to 0.1 mg/mL (15 mL), infused over 6 hours.',
          s2: 'Powder Vial (50 mg + 10 mL WFI = 5 mg/mL): Draw up 1.5 mg ÷ 5 mg/mL = 0.30 mL.',
          s3: 'Further D5 Dilution (0.1 mg/mL): Total make-up = 1.5 mg ÷ 0.1 mg/mL = 15.00 mL. Add 15.00 − 0.30 = 14.70 mL D5.'
        }
      },
      {
        id: 'aug_c1',
        type: 'intermittent',
        drugId: 'augmentin',
        isCompliant: true,
        bw: 2.00,
        dolText: 'Day 5 (< D7)',
        pma: 37,
        dx: 'Intra-abdominal / Aspiration Sepsis',
        ipmoe: {
          line1: 'Augmentin® injection 1.2g/vial',
          route: 'intermittent IV infusion:',
          doseStr: '60 mg',
          makeupStr: 'make up to 6 mL Sodium Chloride 0.9%',
          line3: 'over 30 Minutes Q12H',
          condStr: '30mg/kg Q12H'
        },
        safe: {
          doseMg: 60,
          form: 'powder',
          wfiMl: 19.1,
          reconConc: 60,
          drawUpMl: 1.00,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 6.00,
          nsDiluentMl: 5.00
        },
        rationale: {
          s1: 'Compliant: 60 mg ÷ 2.00 kg = 30 mg/kg Q12H, diluted with NS to 10 mg/mL (6 mL), infused over 30–40 min.',
          s2: 'Powder Vial (1.2 g [1200 mg] + 19.1 mL WFI = 60 mg/mL): Draw up 60 mg ÷ 60 mg/mL = 1.00 mL.',
          s3: 'Further NS Dilution (10 mg/mL): Total make-up = 60 mg ÷ 10 mg/mL = 6.00 mL. Add 6.00 − 1.00 = 5.00 mL NS.'
        }
      },
      {
        id: 'ceftaz_c1',
        type: 'intermittent',
        drugId: 'ceftazidime',
        isCompliant: true,
        bw: 2.70,
        dolText: 'Day 4 (< D7)',
        pma: 38,
        dx: 'Pseudomonas / Gram-Negative Sepsis',
        ipmoe: {
          line1: 'Ceftazidime injection 1G/vial',
          route: 'Slow IV bolus:',
          doseStr: '135 mg',
          makeupStr: '',
          line3: 'over 3–5 Minutes Q12H',
          condStr: '< D7'
        },
        safe: {
          doseMg: 135,
          form: 'powder',
          wfiMl: 10,
          reconConc: 90,
          drawUpMl: 1.50,
          needsDilution: false,
          diluentType: 'NS',
          totalMakeupMl: null,
          nsDiluentMl: null
        },
        rationale: {
          s1: 'Compliant: 135 mg ÷ 2.70 kg = 50 mg/kg (0.05G/kg) Q12H (<D7), slow IV over 3–5 min.',
          s2: 'Powder Vial (1G [1000 mg] + 10 mL WFI = 90 mg/mL): Draw up 135 mg ÷ 90 mg/mL = 1.50 mL.',
          s3: 'No Further Dilution Needed: Administer 1.50 mL (90 mg/mL) directly over 3–5 min.'
        }
      },
      {
        id: 'tazo_c1',
        type: 'intermittent',
        drugId: 'tazocin',
        isCompliant: true,
        bw: 2.60,
        dolText: 'Day 10',
        pma: 37,
        dx: 'NEC / Nosocomial Sepsis',
        ipmoe: {
          line1: 'Piperacillin + Tazobactam (Tazocin®) 4.5g/vial',
          route: 'intermittent IV infusion:',
          doseStr: '234 mg',
          makeupStr: 'make up to 2.6 mL Sodium Chloride 0.9%',
          line3: 'over 30 Minutes Q8H',
          condStr: '0.09G/kg (90mg/kg) Q8H'
        },
        safe: {
          doseMg: 234,
          form: 'powder',
          wfiMl: 20,
          reconConc: 195,
          drawUpMl: 1.20,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 2.60,
          nsDiluentMl: 1.40
        },
        rationale: {
          s1: 'Compliant: 234 mg ÷ 2.60 kg = 90 mg/kg (0.09G/kg) Q8H, diluted with NS to 90 mg/mL (≤90 mg/mL) over 30 min.',
          s2: 'Powder Vial (4.5 g + 20 mL WFI = 195 mg/mL): Draw up 234 mg ÷ 195 mg/mL = 1.20 mL.',
          s3: 'Further NS Dilution (90 mg/mL): Total make-up = 234 mg ÷ 90 mg/mL = 2.60 mL. Add 2.60 − 1.20 = 1.40 mL NS.'
        }
      },
      {
        id: 'tim_c1',
        type: 'intermittent',
        drugId: 'timentin',
        isCompliant: true,
        bw: 1.60,
        dolText: 'Day 6',
        pma: 32,
        dx: 'Neonatal Sepsis (BW < 2 kg)',
        ipmoe: {
          line1: 'Timentin® injection 3.2g/vial',
          route: 'intermittent IV infusion:',
          doseStr: '128 mg',
          makeupStr: 'make up to 4 mL Dextrose 5%',
          line3: 'over 30 Minutes Q12H',
          condStr: '< 2kg; Dilute with D5 to =< 32mg/ml'
        },
        safe: {
          doseMg: 128,
          form: 'powder',
          wfiMl: 7.8,
          reconConc: 320,
          drawUpMl: 0.40,
          needsDilution: true,
          diluentType: 'D5',
          totalMakeupMl: 4.00,
          nsDiluentMl: 3.60
        },
        rationale: {
          s1: 'Compliant: 128 mg ÷ 1.60 kg = 80 mg/kg Q12H (BW <2 kg), diluted with D5 to 32 mg/mL (≤32 mg/mL), infused over 30 min.',
          s2: 'Powder Vial (3.2 g + 7.8 mL WFI = 320 mg/mL): Draw up 128 mg ÷ 320 mg/mL = 0.40 mL.',
          s3: 'Further D5 Dilution (32 mg/mL): Total make-up = 128 mg ÷ 32 mg/mL = 4.00 mL. Add 4.00 − 0.40 = 3.60 mL D5.'
        }
      },
      {
        id: 'una_c1',
        type: 'intermittent',
        drugId: 'unasyn',
        isCompliant: true,
        bw: 2.00,
        dolText: 'Day 4 (≤ D7)',
        pma: 36,
        dx: 'Neonatal Sepsis (≤ D7)',
        ipmoe: {
          line1: 'Unasyn® injection 750mg/vial',
          route: 'intermittent IV infusion:',
          doseStr: '150 mg',
          makeupStr: 'make up to 3.75 mL Sodium Chloride 0.9%',
          line3: 'over 15 Minutes Q12H',
          condStr: '=< D7; Dilute with NS to =< 45mg/ml'
        },
        safe: {
          doseMg: 150,
          form: 'powder',
          wfiMl: 1.6,
          reconConc: 375,
          drawUpMl: 0.40,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 3.75,
          nsDiluentMl: 3.35
        },
        rationale: {
          s1: 'Compliant: 150 mg ÷ 2.00 kg = 75 mg/kg Q12H (≤D7), diluted with NS to 40 mg/mL (≤45 mg/mL), infused over 15 min.',
          s2: 'Powder Vial (750 mg + 1.6 mL WFI = 375 mg/mL): Draw up 150 mg ÷ 375 mg/mL = 0.40 mL.',
          s3: 'Further NS Dilution (40 mg/mL): Total make-up = 3.75 mL. Add 3.75 − 0.40 = 3.35 mL NS.'
        }
      },
      {
        id: 'pheno_c1',
        type: 'intermittent',
        drugId: 'phenobarbitone',
        isCompliant: true,
        bw: 2.50,
        dolText: 'Day 2',
        pma: 38,
        dx: 'Neonatal Seizures (Loading Dose)',
        ipmoe: {
          line1: 'Phenobarbitone injection 200mg/ml',
          route: 'intermittent IV infusion:',
          doseStr: '50 mg',
          makeupStr: 'make up to 5 mL Sodium Chloride 0.9%',
          line3: 'over 20 Minutes STAT',
          condStr: 'Loading Dose; Infuse NOT faster than 1mg/kg/min'
        },
        safe: {
          doseMg: 50,
          form: 'liquid',
          wfiMl: null,
          reconConc: 200,
          drawUpMl: 0.25,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 5.00,
          nsDiluentMl: 4.75
        },
        rationale: {
          s1: 'Compliant: 50 mg ÷ 2.50 kg = 20 mg/kg Loading Dose, diluted with NS to 10 mg/mL (5 mL), infused at 1 mg/kg/min (20 min).',
          s2: 'Liquid Ampoule (200 mg/mL): No WFI reconstitution. Draw up 50 mg ÷ 200 mg/mL = 0.25 mL.',
          s3: 'Further NS Dilution (10 mg/mL): Total make-up = 50 mg ÷ 10 mg/mL = 5.00 mL. Add 5.00 − 0.25 = 4.75 mL NS.'
        }
      }
    ];

    // =========================================================================
    // 3. NON-COMPLIANT INTERMITTENT IV SCENARIOS (1 RANDOMLY INCLUDED IN Q6-Q11)
    // =========================================================================
    const WRONG_INTERMITTENT_BANK = [
      {
        id: 'amph_w1',
        type: 'intermittent',
        drugId: 'amphotericin_b',
        isCompliant: false,
        errors: ['dilution', 'rate'],
        bw: 1.50,
        dolText: 'Day 14',
        pma: 32,
        dx: 'Systemic Candidiasis',
        ipmoe: {
          line1: 'Amphotericin B (Fungizone®) injection 50mg/vial',
          route: 'intermittent IV infusion:',
          doseStr: '1.5 mg',
          makeupStr: 'make up to 15 mL Sodium Chloride 0.9%',
          line3: 'over 30 Minutes Q24H',
          condStr: 'Conventional Amphotericin B'
        },
        correctedIpmoe: {
          line1: 'Amphotericin B (Fungizone®) injection 50mg/vial',
          route: 'intermittent IV infusion:',
          doseStr: '1.5 mg',
          makeupStr: 'make up to 15 mL Dextrose 5%',
          line3: 'over 6 Hours Q24H',
          condStr: 'Dilute with D5 ONLY; Protect from light',
          summary: '<strong>Correction Applied:</strong> (1) Amphotericin B is <strong>incompatible with NS</strong> (causes precipitation) — must dilute with <strong>Dextrose 5% (D5) ONLY</strong> to 0.1 mg/mL (15 mL). (2) Infuse slowly over <strong>2–6 hours</strong> (Drug Set: 6 hours), NOT 30 minutes.'
        },
        correctedSafe: {
          doseMg: 1.5,
          form: 'powder',
          wfiMl: 10,
          reconConc: 5,
          drawUpMl: 0.30,
          needsDilution: true,
          diluentType: 'D5',
          totalMakeupMl: 15.00,
          nsDiluentMl: 14.70
        },
        rationale: {
          s1: 'Discrepancy Identified (Dilution & Rate): (1) Amphotericin B is incompatible with NS — must dilute with D5 ONLY to 0.1 mg/mL. (2) Infuse over 2–6 hours (not 30 min).',
          s2: 'Corrected Order — Powder Vial (50 mg + 10 mL WFI = 5 mg/mL): Draw up 1.5 mg ÷ 5 mg/mL = 0.30 mL.',
          s3: 'Corrected Order — Further D5 Dilution (0.1 mg/mL): Total make-up = 15.00 mL D5. Add 15.00 − 0.30 = 14.70 mL D5.'
        }
      },
      {
        id: 'pheny_w1',
        type: 'intermittent',
        drugId: 'phenytoin',
        isCompliant: false,
        errors: ['dilution', 'rate'],
        bw: 3.00,
        dolText: 'Day 3',
        pma: 39,
        dx: 'Refractory Neonatal Seizures (Loading Dose)',
        ipmoe: {
          line1: 'Phenytoin Sodium injection 250mg/5ml (50mg/ml)',
          route: 'intermittent IV infusion:',
          doseStr: '60 mg',
          makeupStr: 'make up to 6 mL Dextrose 5%',
          line3: 'over 5 Minutes STAT',
          condStr: 'Loading Dose'
        },
        correctedIpmoe: {
          line1: 'Phenytoin Sodium injection 250mg/5ml (50mg/ml)',
          route: 'intermittent IV infusion:',
          doseStr: '60 mg',
          makeupStr: 'make up to 6 mL Sodium Chloride 0.9%',
          line3: 'over 20 Minutes STAT',
          condStr: 'Loading Dose; NS ONLY; 0.2 micron in-line filter',
          summary: '<strong>Correction Applied:</strong> (1) Phenytoin precipitates in Dextrose — must dilute with <strong>Sodium Chloride 0.9% (NS) ONLY</strong> to 5–10 mg/mL (6 mL). (2) Infuse <strong>NOT faster than 1 mg/kg/min</strong> (60 mg over ≥20 min, not 5 min) to prevent arrhythmias &amp; Purple Glove Syndrome.'
        },
        correctedSafe: {
          doseMg: 60,
          form: 'liquid',
          wfiMl: null,
          reconConc: 50,
          drawUpMl: 1.20,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 6.00,
          nsDiluentMl: 4.80
        },
        rationale: {
          s1: 'Discrepancy Identified (Dilution & Rate): (1) Phenytoin is compatible with NS ONLY (precipitates in D5). (2) Max rate is 1 mg/kg/min (20 min for 60 mg in 3 kg), not 5 min.',
          s2: 'Corrected Order — Liquid Ampoule (50 mg/mL): Draw up 60 mg ÷ 50 mg/mL = 1.20 mL.',
          s3: 'Corrected Order — Further NS Dilution (10 mg/mL): Total make-up = 6.00 mL NS. Add 6.00 − 1.20 = 4.80 mL NS.'
        }
      },
      {
        id: 'sbic_w1',
        type: 'intermittent',
        drugId: 'sodium_bicarbonate',
        isCompliant: false,
        errors: ['dilution', 'rate'],
        bw: 2.00,
        dolText: 'Day 2 (< D7)',
        pma: 36,
        dx: 'Metabolic Acidosis (Base Deficit = 10 mEq/L)',
        ipmoe: {
          line1: 'Sodium Bicarbonate 8.4% (1mmol/ml) injection',
          route: 'intermittent IV infusion:',
          doseStr: '6 mmol',
          makeupStr: 'make up to 12 mL Sodium Chloride 0.9%',
          line3: 'over 5 Minutes STAT',
          condStr: 'Metabolic acidosis (Base Deficit: 10 mEq/L)'
        },
        correctedIpmoe: {
          line1: 'Sodium Bicarbonate 8.4% (1mmol/ml) injection',
          route: 'intermittent IV infusion:',
          doseStr: '6 mmol',
          makeupStr: 'make up to 12 mL Water for Injection',
          line3: 'over 30 Minutes STAT',
          condStr: 'Metabolic acidosis (Base Deficit: 10 mEq/L)',
          summary: '<strong>Correction Applied:</strong> Dose = 0.3 mmol/kg × 2.00 kg × 10 mEq/L = <strong>6 mmol</strong>. (1) Dilute with <strong>Water for Injection (WFI)</strong> (not NS) to ≤0.5 mmol/mL [4.2%] (= 12 mL). (2) For Metabolic Acidosis, infuse <strong>over at least 30 minutes</strong> (not 5 min) to prevent hypernatremia &amp; IVH.'
        },
        correctedSafe: {
          doseMg: 6,
          doseUnit: 'mmol',
          form: 'liquid',
          wfiMl: null,
          reconConc: 1,
          drawUpMl: 6.00,
          needsDilution: true,
          diluentType: 'WFI',
          totalMakeupMl: 12.00,
          nsDiluentMl: 6.00
        },
        rationale: {
          s1: 'Discrepancy Identified (Dilution & Rate): (1) Dilute 8.4% Sodium Bicarbonate with WFI (not NS) to ≤0.5 mmol/mL (4.2%). (2) For Metabolic Acidosis, infuse over at least 30 minutes (5 min push risks hypernatremia & IVH).',
          s2: 'Corrected Order — Liquid Bottle (8.4% = 1 mmol/mL): No powder reconstitution. Draw up 6 mmol ÷ 1 mmol/mL = 6.00 mL.',
          s3: 'Corrected Order — Further WFI Dilution (0.5 mmol/mL = 4.2%): Total make-up = 12.00 mL WFI. Add 12.00 − 6.00 = 6.00 mL WFI.'
        }
      },
      {
        id: 'tim_w1',
        type: 'intermittent',
        drugId: 'timentin',
        isCompliant: false,
        errors: ['dilution', 'frequency'],
        bw: 1.60,
        dolText: 'Day 6',
        pma: 32,
        dx: 'Neonatal Sepsis (BW < 2 kg)',
        ipmoe: {
          line1: 'Timentin® injection 3.2g/vial',
          route: 'intermittent IV infusion:',
          doseStr: '128 mg',
          makeupStr: 'make up to 4 mL Sodium Chloride 0.9%',
          line3: 'over 30 Minutes Q6H',
          condStr: '< 2kg'
        },
        correctedIpmoe: {
          line1: 'Timentin® injection 3.2g/vial',
          route: 'intermittent IV infusion:',
          doseStr: '128 mg',
          makeupStr: 'make up to 4 mL Dextrose 5%',
          line3: 'over 30 Minutes Q12H',
          condStr: '< 2kg; Dilute with D5 to =< 32mg/ml',
          summary: '<strong>Correction Applied:</strong> (1) For BW &lt;2 kg, Timentin interval is <strong>Q12H</strong> (not Q6H). (2) Dilute with <strong>Dextrose 5% (D5)</strong> (not NS) to ≤32 mg/mL (4 mL).'
        },
        correctedSafe: {
          doseMg: 128,
          form: 'powder',
          wfiMl: 7.8,
          reconConc: 320,
          drawUpMl: 0.40,
          needsDilution: true,
          diluentType: 'D5',
          totalMakeupMl: 4.00,
          nsDiluentMl: 3.60
        },
        rationale: {
          s1: 'Discrepancy Identified (Frequency & Dilution): (1) BW <2 kg requires Q12H (not Q6H). (2) TMH guideline specifies diluting Timentin with D5 (not NS) to ≤32 mg/mL.',
          s2: 'Corrected Order — Powder Vial (3.2 g + 7.8 mL WFI = 320 mg/mL): Draw up 128 mg ÷ 320 mg/mL = 0.40 mL.',
          s3: 'Corrected Order — Further D5 Dilution (32 mg/mL): Total make-up = 4.00 mL D5. Add 4.00 − 0.40 = 3.60 mL D5.'
        }
      },
      {
        id: 'vanc_w1',
        type: 'intermittent',
        drugId: 'vancomycin',
        isCompliant: false,
        errors: ['dilution', 'rate'],
        bw: 2.00,
        dolText: 'Day 10',
        pma: 33,
        dx: 'Late-Onset Sepsis',
        ipmoe: {
          line1: 'Vancomycin injection 500mg/vial',
          route: 'intermittent IV infusion:',
          doseStr: '30 mg',
          makeupStr: 'make up to 1.5 mL Sodium Chloride 0.9%',
          line3: 'over 15 Minutes Q12H',
          condStr: 'PMA 29–35 wks'
        },
        correctedIpmoe: {
          line1: 'Vancomycin injection 500mg/vial',
          route: 'intermittent IV infusion:',
          doseStr: '30 mg',
          makeupStr: 'make up to 6 mL Sodium Chloride 0.9%',
          line3: 'over 60 Minutes Q12H',
          condStr: 'PMA 29–35 wks; Dilution 5mg/ml',
          summary: '<strong>Correction Applied:</strong> (1) Dilute 30 mg with NS to <strong>5 mg/mL = 6 mL</strong> (1.5 mL = 20 mg/mL is 4× too concentrated). (2) Infuse over <strong>at least 60 minutes</strong> (not 15 min) to prevent Red Man Syndrome.'
        },
        correctedSafe: {
          doseMg: 30,
          form: 'powder',
          wfiMl: 10,
          reconConc: 50,
          drawUpMl: 0.60,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 6.00,
          nsDiluentMl: 5.40
        },
        rationale: {
          s1: 'Discrepancy Identified (Dilution & Rate): (1) Concentration 30 mg/1.5 mL = 20 mg/mL exceeds 5 mg/mL standard. (2) Must infuse over ≥60 min (15 min risks Red Man Syndrome).',
          s2: 'Corrected Order — Powder Vial (500 mg + 10 mL WFI = 50 mg/mL): Draw up 30 mg ÷ 50 mg/mL = 0.60 mL.',
          s3: 'Corrected Order — Further NS Dilution (5 mg/mL): Total make-up = 6.00 mL NS. Add 6.00 − 0.60 = 5.40 mL NS.'
        }
      },
      {
        id: 'gent_w1',
        type: 'intermittent',
        drugId: 'gentamicin',
        isCompliant: false,
        errors: ['dose', 'frequency'],
        bw: 1.50,
        dolText: 'Day 2 (< D7)',
        pma: 31,
        dx: 'Early-Onset Sepsis',
        ipmoe: {
          line1: 'Gentamicin Sulphate injection 40mg/ml',
          route: 'intermittent IV infusion:',
          doseStr: '12 mg',
          makeupStr: 'make up to 6 mL Sodium Chloride 0.9%',
          line3: 'over 30 Minutes Q12H',
          condStr: '1.2–2kg AND =< D7'
        },
        correctedIpmoe: {
          line1: 'Gentamicin Sulphate injection 40mg/ml',
          route: 'intermittent IV infusion:',
          doseStr: '7.5 mg',
          makeupStr: 'make up to 3.75 mL Sodium Chloride 0.9%',
          line3: 'over 30 Minutes Q48H',
          condStr: '1.2–2kg AND =< D7 [5mg/kg Q48H]',
          summary: '<strong>Correction Applied:</strong> For BW 1.50 kg and &lt;D7, Gentamicin dose is <strong>5 mg/kg = 7.5 mg</strong> (12 mg was 8 mg/kg overdose) given <strong>Q48H</strong> (not Q12H), diluted with NS to 2 mg/mL (3.75 mL).'
        },
        correctedSafe: {
          doseMg: 7.5,
          form: 'liquid',
          wfiMl: null,
          reconConc: 40,
          drawUpMl: 0.19,
          needsDilution: true,
          diluentType: 'NS',
          totalMakeupMl: 3.75,
          nsDiluentMl: 3.56
        },
        rationale: {
          s1: 'Discrepancy Identified (Dose & Frequency): 12 mg ÷ 1.50 kg = 8 mg/kg Q12H is a major overdose. Guideline for BW 1.2–2 kg (<D7) is 4–5 mg/kg (7.5 mg) Q36–48H.',
          s2: 'Corrected Order — Liquid Ampoule (40 mg/mL): Draw up 7.5 mg ÷ 40 mg/mL = 0.1875 ≈ 0.19 mL.',
          s3: 'Corrected Order — Further NS Dilution (2 mg/mL): Total make-up = 7.5 mg ÷ 2 mg/mL = 3.75 mL. Add 3.75 − 0.19 = 3.56 mL NS.'
        }
      }
    ];

    // =========================================================================
    // 4. COMPLIANT CONTINUOUS IV INFUSION SCENARIOS (ALL 7 INFUSION DRUGS)
    // =========================================================================
    const COMPLIANT_INFUSION_BANK = [
      {
        id: 'inf_dopa_c1',
        type: 'infusion',
        drugId: 'dopamine',
        isCompliant: true,
        bw: 2.00,
        dolText: 'Day 2',
        pma: 36,
        dx: 'Neonatal Hypotension (Peripheral IV)',
        ipmoe: {
          line1: 'DoPAmine (Peripheral line) 40 mg with D5',
          route: 'make up to 25 ml at 0.3 ml/hr *Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Dopamine 200mg/5ml (= 40 mg/ml)',
          condStr: 'Peripheral line Max Conc: 3.2 mg/ml'
        },
        infusion: {
          orderedMg: 40,
          vialConcMgMl: 40,
          diluentType: 'D5',
          totalVolMl: 25,
          drugVolMl: 1.00,
          diluentVolMl: 24.00,
          finalConcMgMl: 1.6,
          finalConcMcgMl: 1600,
          orderedRateMlHr: 0.30,
          orderedDoseRate: 4.0,
          doseRateDp: 1,
          concMgDp: 1,
          doseUnitLabel: 'microgram/kg/min',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        rationale: {
          s1: 'Compliant: Conc = 40 mg ÷ 25 mL = 1.6 mg/mL (1,600 mcg/mL ≤ 3.2 mg/mL peripheral max). Dose rate = (0.3 × 1,600) ÷ (2.0 × 60) = 4.0 microgram/kg/min (within 2–20 mcg/kg/min).',
          s2: 'Diluent: D5. Draw up 40 mg ÷ 40 mg/mL = 1.00 mL Dopamine + 24.00 mL D5 = 25 mL.',
          s3: 'Final Syringe Concentration: 40 mg ÷ 25 mL = 1.6 mg/mL = 1,600 microgram/mL.'
        }
      },
      {
        id: 'inf_dopa_c2',
        type: 'infusion',
        drugId: 'dopamine',
        isCompliant: true,
        bw: 1.20,
        dolText: 'Day 3',
        pma: 30,
        dx: 'Hypotension (UVC / Central Line)',
        ipmoe: {
          line1: 'DoPAmine (Central line ONLY) 60 mg with NS',
          route: 'make up to 25 ml at 0.18 ml/hr *Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Dopamine 200mg/5ml (= 40 mg/ml)',
          condStr: 'Central line Max Conc: 8 mg/ml'
        },
        infusion: {
          orderedMg: 60,
          vialConcMgMl: 40,
          diluentType: 'NS',
          totalVolMl: 25,
          drugVolMl: 1.50,
          diluentVolMl: 23.50,
          finalConcMgMl: 2.4,
          finalConcMcgMl: 2400,
          orderedRateMlHr: 0.18,
          orderedDoseRate: 6.0,
          doseRateDp: 1,
          concMgDp: 1,
          doseUnitLabel: 'microgram/kg/min',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        rationale: {
          s1: 'Compliant: Conc = 60 mg ÷ 25 mL = 2.4 mg/mL (2,400 mcg/mL ≤ 8 mg/mL central max). Dose rate = (0.18 × 2,400) ÷ (1.2 × 60) = 6.0 microgram/kg/min (within 2–20 mcg/kg/min).',
          s2: 'Diluent: NS. Draw up 60 mg ÷ 40 mg/mL = 1.50 mL Dopamine + 23.50 mL NS = 25 mL.',
          s3: 'Final Syringe Concentration: 60 mg ÷ 25 mL = 2.4 mg/mL = 2,400 microgram/mL.'
        }
      },
      {
        id: 'inf_dobu_c1',
        type: 'infusion',
        drugId: 'dobutamine',
        isCompliant: true,
        bw: 2.00,
        dolText: 'Day 2',
        pma: 37,
        dx: 'Myocardial Dysfunction (Central Line)',
        ipmoe: {
          line1: 'DoBUTamine (Central line ONLY) 60 mg with NS',
          route: 'make up to 25 ml at 0.15 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Dobutamine 250mg/20ml (= 12.5 mg/ml)',
          condStr: 'Central line Max Conc: 8 mg/ml'
        },
        infusion: {
          orderedMg: 60,
          vialConcMgMl: 12.5,
          diluentType: 'NS',
          totalVolMl: 25,
          drugVolMl: 4.80,
          diluentVolMl: 20.20,
          finalConcMgMl: 2.4,
          finalConcMcgMl: 2400,
          orderedRateMlHr: 0.15,
          orderedDoseRate: 3.0,
          doseRateDp: 1,
          concMgDp: 1,
          doseUnitLabel: 'microgram/kg/min',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        rationale: {
          s1: 'Compliant: Conc = 60 mg ÷ 25 mL = 2.4 mg/mL (2,400 mcg/mL ≤ 8 mg/mL central max). Dose rate = (0.15 × 2,400) ÷ (2.0 × 60) = 3.0 microgram/kg/min (within 0.5–20 mcg/kg/min).',
          s2: 'Diluent: NS. Draw up 60 mg ÷ 12.5 mg/mL = 4.80 mL Dobutamine + 20.20 mL NS = 25 mL.',
          s3: 'Final Syringe Concentration: 60 mg ÷ 25 mL = 2.4 mg/mL = 2,400 microgram/mL.'
        }
      },
      {
        id: 'inf_mor_c1',
        type: 'infusion',
        drugId: 'morphine',
        isCompliant: true,
        bw: 2.50,
        dolText: 'Day 3',
        pma: 38,
        dx: 'Post-Op Analgesia / Mechanical Ventilation',
        ipmoe: {
          line1: 'Morphine Sulphate 2.5 mg with D5',
          route: 'make up to 25 ml at 0.3 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Morphine Sulphate 15mg/ml',
          condStr: 'Standard Conc: 0.1 mg/ml (100 microgram/ml)'
        },
        infusion: {
          orderedMg: 2.5,
          vialConcMgMl: 15,
          diluentType: 'D5',
          totalVolMl: 25,
          drugVolMl: 0.17,
          diluentVolMl: 24.83,
          finalConcMgMl: 0.1,
          finalConcMcgMl: 100,
          orderedRateMlHr: 0.30,
          orderedDoseRate: 0.2,
          doseRateDp: 1,
          concMgDp: 1,
          doseUnitLabel: 'microgram/kg/min',
          equivNote: '(= 12.0 microgram/kg/HOUR)',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        rationale: {
          s1: 'Compliant: Conc = 2.5 mg ÷ 25 mL = 0.1 mg/mL (100 mcg/mL). Dose rate = (0.30 × 100) ÷ (2.50 × 60) = 0.2 microgram/kg/min (= 12.0 microgram/kg/HOUR, within 0.17–0.33 mcg/kg/min [10–20 mcg/kg/HR]).',
          s2: 'Diluent: D5. Draw up 2.5 mg ÷ 15 mg/mL = 0.167 ≈ 0.17 mL Morphine + 24.83 mL D5 = 25 mL.',
          s3: 'Final Syringe Concentration: 2.5 mg ÷ 25 mL = 0.1 mg/mL = 100 microgram/mL.'
        }
      },
      {
        id: 'inf_mid_c1',
        type: 'infusion',
        drugId: 'midazolam',
        isCompliant: true,
        bw: 2.50,
        dolText: 'Day 4',
        pma: 37,
        dx: 'Ventilator Sedation',
        ipmoe: {
          line1: 'Midazolam (Dormicum®) 12.5 mg with NS',
          route: 'make up to 25 ml at 0.15 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Midazolam 5mg/5ml (= 1 mg/ml)',
          condStr: 'Sedation; Standard Conc: 0.5 mg/ml'
        },
        infusion: {
          orderedMg: 12.5,
          vialConcMgMl: 1,
          diluentType: 'NS',
          totalVolMl: 25,
          drugVolMl: 12.50,
          diluentVolMl: 12.50,
          finalConcMgMl: 0.5,
          finalConcMcgMl: 500,
          orderedRateMlHr: 0.15,
          orderedDoseRate: 0.5,
          doseRateDp: 1,
          concMgDp: 1,
          doseUnitLabel: 'microgram/kg/min',
          equivNote: '(= 0.03 mg/kg/HOUR)',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        rationale: {
          s1: 'Compliant: Conc = 12.5 mg ÷ 25 mL = 0.5 mg/mL (500 mcg/mL). Dose rate = (0.15 × 500) ÷ (2.50 × 60) = 0.5 microgram/kg/min (= 0.03 mg/kg/HOUR, within 0.17–1.0 mcg/kg/min [0.01–0.06 mg/kg/HR]).',
          s2: 'Diluent: NS. Draw up 12.5 mg ÷ 1 mg/mL = 12.50 mL Midazolam + 12.50 mL NS = 25 mL.',
          s3: 'Final Syringe Concentration: 12.5 mg ÷ 25 mL = 0.5 mg/mL = 500 microgram/mL.'
        }
      },
      {
        id: 'inf_adr_c1',
        type: 'infusion',
        drugId: 'adrenaline',
        isCompliant: true,
        bw: 1.00,
        dolText: 'Day 2',
        pma: 28,
        dx: 'Refractory Shock (Central Line)',
        ipmoe: {
          line1: 'Adrenaline (Central line preferred) 0.5 mg with D5',
          route: 'make up to 25 ml at 0.6 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Adrenaline 1:10,000 (1mg/10ml = 0.1 mg/ml)',
          condStr: 'Standard Conc: 0.02 mg/ml (20 microgram/ml)'
        },
        infusion: {
          orderedMg: 0.5,
          vialConcMgMl: 0.1,
          diluentType: 'D5',
          totalVolMl: 25,
          drugVolMl: 5.00,
          diluentVolMl: 20.00,
          finalConcMgMl: 0.02,
          finalConcMcgMl: 20,
          orderedRateMlHr: 0.60,
          orderedDoseRate: 0.2,
          doseRateDp: 1,
          concMgDp: 2,
          doseUnitLabel: 'microgram/kg/min',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        rationale: {
          s1: 'Compliant: Conc = 0.5 mg ÷ 25 mL = 0.02 mg/mL (20 mcg/mL). Dose rate = (0.60 × 20) ÷ (1.0 × 60) = 0.2 microgram/kg/min (within 0.1–1 mcg/kg/min).',
          s2: 'Diluent: D5. Draw up 0.5 mg ÷ 0.1 mg/mL = 5.00 mL Adrenaline 1:10,000 + 20.00 mL D5 = 25 mL.',
          s3: 'Final Syringe Concentration: 0.5 mg ÷ 25 mL = 0.02 mg/mL = 20 microgram/mL.'
        }
      },
      {
        id: 'inf_dino_c1',
        type: 'infusion',
        drugId: 'dinoprostone',
        isCompliant: true,
        bw: 3.00,
        dolText: 'Day 1',
        pma: 39,
        dx: 'Duct-Dependent Congenital Heart Disease (PGE2)',
        ipmoe: {
          line1: 'Dinoprostone [PGE2] (Prostin E2®) 0.5 mg with D5',
          route: 'make up to 500 ml at 0.9 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Dinoprostone 5mg/0.5ml (= 10 mg/ml)',
          condStr: 'NON-PVC bag/PE tubing; Standard Conc: 1 microgram/ml'
        },
        infusion: {
          orderedMg: 0.5,
          vialConcMgMl: 10,
          diluentType: 'D5',
          totalVolMl: 500,
          drugVolMl: 0.05,
          diluentVolMl: 499.95,
          finalConcMgMl: 0.001,
          finalConcMcgMl: 1,
          orderedRateMlHr: 0.90,
          orderedDoseRate: 0.005,
          doseRateDp: 3,
          concMgDp: 3,
          doseUnitLabel: 'microgram/kg/min',
          equivNote: '(= 5.0 nanogram/kg/min)',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        rationale: {
          s1: 'Compliant: Conc = 0.5 mg ÷ 500 mL = 0.001 mg/mL = 1 mcg/mL. Dose rate = (0.90 × 1) ÷ (3.0 × 60) = 0.005 microgram/kg/min (= 5.0 nanogram/kg/min, initial dose: 0.005 mcg/kg/min).',
          s2: 'Diluent: D5 (500 mL NON-PVC). Draw up 0.5 mg ÷ 10 mg/mL = 0.05 mL Dinoprostone + 499.95 mL D5 = 500 mL.',
          s3: 'Final Concentration: 0.5 mg ÷ 500 mL = 0.001 mg/mL = 1 microgram/mL.'
        }
      },
      {
        id: 'inf_nor_c1',
        type: 'infusion',
        drugId: 'noradrenaline',
        isCompliant: true,
        bw: 2.00,
        dolText: 'Day 3',
        pma: 37,
        dx: 'Warm Septic Shock (Central Line)',
        ipmoe: {
          line1: 'Noradrenaline (Central line preferred) 0.4 mg with D5',
          route: 'make up to 25 ml at 0.75 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Noradrenaline 4mg/4ml (= 1 mg/ml)',
          condStr: 'Dilute with D5 ONLY; Standard Conc: 16 microgram/ml'
        },
        infusion: {
          orderedMg: 0.4,
          vialConcMgMl: 1,
          diluentType: 'D5',
          totalVolMl: 25,
          drugVolMl: 0.40,
          diluentVolMl: 24.60,
          finalConcMgMl: 0.016,
          finalConcMcgMl: 16,
          orderedRateMlHr: 0.75,
          orderedDoseRate: 0.1,
          doseRateDp: 1,
          concMgDp: 3,
          doseUnitLabel: 'microgram/kg/min',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        rationale: {
          s1: 'Compliant: Conc = 0.4 mg ÷ 25 mL = 0.016 mg/mL (16 mcg/mL) in D5 ONLY. Dose rate = (0.75 × 16) ÷ (2.0 × 60) = 0.1 microgram/kg/min (within 0.02–1 mcg/kg/min).',
          s2: 'Diluent: D5 ONLY. Draw up 0.4 mg ÷ 1 mg/mL = 0.40 mL Noradrenaline + 24.60 mL D5 = 25 mL.',
          s3: 'Final Syringe Concentration: 0.4 mg ÷ 25 mL = 0.016 mg/mL = 16 microgram/mL.'
        }
      }
    ];

    // =========================================================================
    // 5. NON-COMPLIANT CONTINUOUS IV INFUSION SCENARIOS (1 RANDOMLY IN Q12-Q15)
    // =========================================================================
    const WRONG_INFUSION_BANK = [
      {
        id: 'inf_nor_w1',
        type: 'infusion',
        drugId: 'noradrenaline',
        isCompliant: false,
        errors: ['dilution', 'dose'],
        bw: 2.00,
        dolText: 'Day 3',
        pma: 37,
        dx: 'Septic Shock (Central Line)',
        ipmoe: {
          line1: 'Noradrenaline (Central line) 0.4 mg with NS',
          route: 'make up to 25 ml at 15 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Noradrenaline 4mg/4ml (= 1 mg/ml)',
          condStr: 'Central line'
        },
        infusion: {
          orderedMg: 0.4,
          vialConcMgMl: 1,
          diluentType: 'NS',
          totalVolMl: 25,
          drugVolMl: 0.40,
          diluentVolMl: 24.60,
          finalConcMgMl: 0.016,
          finalConcMcgMl: 16,
          orderedRateMlHr: 15.0,
          orderedDoseRate: 2.0,
          doseRateDp: 1,
          concMgDp: 3,
          doseUnitLabel: 'microgram/kg/min',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        correctedIpmoe: {
          line1: 'Noradrenaline (Central line preferred) 0.4 mg with D5',
          route: 'make up to 25 ml at 0.75 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Noradrenaline 4mg/4ml (= 1 mg/ml)',
          condStr: 'Dilute with D5 ONLY; Standard Conc: 16 microgram/ml',
          summary: '<strong>Correction Applied:</strong> (1) Noradrenaline must be diluted with <strong>D5 ONLY</strong> (not NS, which causes oxidation/loss of potency). (2) 15 mL/hr delivers <strong>2.0 microgram/kg/min</strong> (exceeds max 1 mcg/kg/min); amended to <strong>0.75 mL/hr</strong> (= <strong>0.1 microgram/kg/min</strong>).'
        },
        correctedInfusion: {
          orderedMg: 0.4,
          vialConcMgMl: 1,
          diluentType: 'D5',
          totalVolMl: 25,
          drugVolMl: 0.40,
          diluentVolMl: 24.60,
          finalConcMgMl: 0.016,
          finalConcMcgMl: 16
        },
        rationale: {
          s1: 'Discrepancy Identified (Dilution & Dose): (1) Noradrenaline must be diluted with D5 ONLY (not NS). (2) 15 mL/hr = 2.0 microgram/kg/min (exceeds 0.02–1 mcg/kg/min limit).',
          s2: 'Corrected Order — Diluent: D5 ONLY. Draw up 0.4 mg ÷ 1 mg/mL = 0.40 mL Noradrenaline + 24.60 mL D5 = 25 mL.',
          s3: 'Corrected Order — Final Concentration: 0.4 mg ÷ 25 mL = 0.016 mg/mL = 16 microgram/mL.'
        }
      },
      {
        id: 'inf_dobu_w1',
        type: 'infusion',
        drugId: 'dobutamine',
        isCompliant: false,
        errors: ['dose'],
        bw: 2.00,
        dolText: 'Day 2',
        pma: 37,
        dx: 'Low Cardiac Output (Central Line)',
        ipmoe: {
          line1: 'DoBUTamine (Central line ONLY) 60 mg with NS',
          route: 'make up to 25 ml at 2.5 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Dobutamine 250mg/20ml (= 12.5 mg/ml)',
          condStr: 'Central line ONLY'
        },
        infusion: {
          orderedMg: 60,
          vialConcMgMl: 12.5,
          diluentType: 'NS',
          totalVolMl: 25,
          drugVolMl: 4.80,
          diluentVolMl: 20.20,
          finalConcMgMl: 2.4,
          finalConcMcgMl: 2400,
          orderedRateMlHr: 2.50,
          orderedDoseRate: 50.0,
          doseRateDp: 1,
          concMgDp: 1,
          doseUnitLabel: 'microgram/kg/min',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        correctedIpmoe: {
          line1: 'DoBUTamine (Central line ONLY) 60 mg with NS',
          route: 'make up to 25 ml at 0.25 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Dobutamine 250mg/20ml (= 12.5 mg/ml)',
          condStr: 'Central line Max Conc: 8 mg/ml',
          summary: '<strong>Correction Applied:</strong> At 2.5 mL/hr (2.4 mg/mL), Dobutamine delivers <strong>50 microgram/kg/min</strong> (2.5× max 20 mcg/kg/min). Rate reduced to <strong>0.25 mL/hr</strong> (= <strong>5.0 microgram/kg/min</strong>).'
        },
        correctedInfusion: {
          orderedMg: 60,
          vialConcMgMl: 12.5,
          diluentType: 'NS',
          totalVolMl: 25,
          drugVolMl: 4.80,
          diluentVolMl: 20.20,
          finalConcMgMl: 2.4,
          finalConcMcgMl: 2400
        },
        rationale: {
          s1: 'Discrepancy Identified (Dose): Conc = 60 mg ÷ 25 mL = 2.4 mg/mL (2,400 mcg/mL). Rate 2.5 mL/hr = (2.5 × 2,400) ÷ (2.0 × 60) = 50 microgram/kg/min (exceeds max 20 mcg/kg/min).',
          s2: 'Corrected Order — Diluent: NS. Draw up 60 mg ÷ 12.5 mg/mL = 4.80 mL Dobutamine + 20.20 mL NS = 25 mL.',
          s3: 'Corrected Order — Final Concentration: 60 mg ÷ 25 mL = 2.4 mg/mL = 2,400 microgram/mL.'
        }
      },
      {
        id: 'inf_mor_w1',
        type: 'infusion',
        drugId: 'morphine',
        isCompliant: false,
        errors: ['dose'],
        bw: 2.00,
        dolText: 'Day 3',
        pma: 36,
        dx: 'Post-Op Analgesia',
        ipmoe: {
          line1: 'Morphine Sulphate 2.5 mg with D5',
          route: 'make up to 25 ml at 1.2 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Morphine Sulphate 15mg/ml',
          condStr: 'Standard Conc: 0.1 mg/ml (100 microgram/ml)'
        },
        infusion: {
          orderedMg: 2.5,
          vialConcMgMl: 15,
          diluentType: 'D5',
          totalVolMl: 25,
          drugVolMl: 0.17,
          diluentVolMl: 24.83,
          finalConcMgMl: 0.1,
          finalConcMcgMl: 100,
          orderedRateMlHr: 1.20,
          orderedDoseRate: 1.0,
          doseRateDp: 1,
          concMgDp: 1,
          doseUnitLabel: 'microgram/kg/min',
          equivNote: '(= 60.0 microgram/kg/HOUR)',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        correctedIpmoe: {
          line1: 'Morphine Sulphate 2.5 mg with D5',
          route: 'make up to 25 ml at 0.3 ml/hr Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Morphine Sulphate 15mg/ml',
          condStr: 'Standard Conc: 0.1 mg/ml (100 microgram/ml)',
          summary: '<strong>Correction Applied:</strong> At 1.2 mL/hr (100 mcg/mL), Morphine delivers <strong>1.0 microgram/kg/min (= 60 microgram/kg/HOUR)</strong> (3× max 0.33 mcg/kg/min). Amended to <strong>0.3 mL/hr</strong> (= <strong>0.2 microgram/kg/min [12 mcg/kg/HR]</strong>).'
        },
        correctedInfusion: {
          orderedMg: 2.5,
          vialConcMgMl: 15,
          diluentType: 'D5',
          totalVolMl: 25,
          drugVolMl: 0.17,
          diluentVolMl: 24.83,
          finalConcMgMl: 0.1,
          finalConcMcgMl: 100
        },
        rationale: {
          s1: 'Discrepancy Identified (Dose): Conc = 0.1 mg/mL (100 mcg/mL). Rate 1.2 mL/hr = (1.2 × 100) ÷ (2.0 × 60) = 1.0 microgram/kg/min (= 60 mcg/kg/HOUR, exceeds 0.17–0.33 mcg/kg/min [10–20 mcg/kg/HR]).',
          s2: 'Corrected Order — Diluent: D5. Draw up 2.5 mg ÷ 15 mg/mL = 0.17 mL Morphine + 24.83 mL D5 = 25 mL.',
          s3: 'Corrected Order — Final Concentration: 2.5 mg ÷ 25 mL = 0.1 mg/mL = 100 microgram/mL.'
        }
      },
      {
        id: 'inf_dopa_w1',
        type: 'infusion',
        drugId: 'dopamine',
        isCompliant: false,
        errors: ['dilution'],
        bw: 2.50,
        dolText: 'Day 2',
        pma: 38,
        dx: 'Hypotension (Peripheral Line Only)',
        ipmoe: {
          line1: 'DoPAmine (Peripheral line) 100 mg with NS',
          route: 'make up to 25 ml at 0.3 ml/hr *Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Dopamine 200mg/5ml (= 40 mg/ml)',
          condStr: 'Peripheral line'
        },
        infusion: {
          orderedMg: 100,
          vialConcMgMl: 40,
          diluentType: 'NS',
          totalVolMl: 25,
          drugVolMl: 2.50,
          diluentVolMl: 22.50,
          finalConcMgMl: 4.0,
          finalConcMcgMl: 4000,
          orderedRateMlHr: 0.30,
          orderedDoseRate: 8.0,
          doseRateDp: 1,
          concMgDp: 1,
          doseUnitLabel: 'microgram/kg/min',
          formulaHint: '[Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60]'
        },
        correctedIpmoe: {
          line1: 'DoPAmine (Peripheral line) 40 mg with NS',
          route: 'make up to 25 ml at 0.75 ml/hr *Continuous IV',
          doseStr: '',
          makeupStr: '',
          line3: 'Stock: Dopamine 200mg/5ml (= 40 mg/ml)',
          condStr: 'Peripheral line Max Conc: 3.2 mg/ml',
          summary: '<strong>Correction Applied:</strong> Dose rate (8.0 mcg/kg/min) is within range, but 100 mg/25 mL = <strong>4.0 mg/mL exceeds Peripheral Line Max (3.2 mg/mL)</strong>. Amended to standard <strong>40 mg/25 mL (1.6 mg/mL) at 0.75 mL/hr</strong> (= 8.0 mcg/kg/min).'
        },
        correctedInfusion: {
          orderedMg: 40,
          vialConcMgMl: 40,
          diluentType: 'NS',
          totalVolMl: 25,
          drugVolMl: 1.00,
          diluentVolMl: 24.00,
          finalConcMgMl: 1.6,
          finalConcMcgMl: 1600
        },
        rationale: {
          s1: 'Discrepancy Identified (Dilution): Conc = 100 mg ÷ 25 mL = 4.0 mg/mL (4,000 mcg/mL), exceeding Peripheral Line max 3.2 mg/mL. Dose rate = (0.3 × 4,000) ÷ (2.5 × 60) = 8.0 microgram/kg/min (within 2–20 mcg/kg/min).',
          s2: 'Corrected Order — Diluent: NS. Draw up 40 mg ÷ 40 mg/mL = 1.00 mL Dopamine + 24.00 mL NS = 25 mL.',
          s3: 'Corrected Order — Final Concentration: 40 mg ÷ 25 mL = 1.6 mg/mL = 1,600 microgram/mL.'
        }
      }
    ];

    // =========================================================================
    // 6. RANDOMIZATION HELPERS & Q1-Q5 GENERATORS
    // =========================================================================
    const usedUnitIds = new Set();
    const usedDexIds = new Set();
    const usedScenarioIds = new Set();

    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function pickFromPool(pool, count, usedSet) {
      let available = pool.filter(item => !usedSet.has(item.id));
      if (available.length < count) {
        pool.forEach(item => usedSet.delete(item.id));
        available = [...pool];
      }
      const picked = shuffleArray(available).slice(0, count);
      picked.forEach(item => usedSet.add(item.id));
      return picked;
    }

    function formatDpInstruction(dp) {
      if (dp === 0) return 'Whole number (0 decimal places)';
      if (dp === 1) return '1 decimal place';
      return `${dp} decimal places`;
    }

    function generateUnitConversionQuestions() {
      const naclConfigs = [
        { vol: 1.5, dp: 4 },
        { vol: 2, dp: 3 },
        { vol: 2.5, dp: 4 },
        { vol: 3, dp: 4 },
        { vol: 4, dp: 3 },
        { vol: 5, dp: 4 },
        { vol: 6, dp: 3 },
        { vol: 7.5, dp: 4 },
        { vol: 8, dp: 3 },
        { vol: 10, dp: 3 }
      ];
      const naclPool = naclConfigs.map(({ vol, dp }) => {
        const ans = Number((vol * 0.0585).toFixed(dp));
        const dpText = formatDpInstruction(dp);
        return {
          id: `uc_nacl_${vol}`,
          type: 'unit_conversion',
          subcat: 'Hypertonic Saline (5.85% NaCl) % w/v → Grams (g)',
          dp: dp,
          dpLabel: dpText,
          prompt: `<strong>${vol} mL</strong> of <strong>5.85% Sodium Chloride (NaCl)</strong> is added into 500 mL IV fluid. How many <strong>grams (g)</strong> of NaCl are in the 500 mL bag? <span class="dp-tag">Give answer to ${dpText}</span>`,
          targetUnit: 'g',
          answer: ans,
          tolerance: 0.002,
          explanation: `5.85% w/v = 5.85 g per 100 mL = 0.0585 g/mL. Therefore, ${vol} mL × 0.0585 g/mL = <strong>${ans} g</strong> of NaCl (${dpText}).`
        };
      });

      const kclConfigs = [
        { vol: 1, dp: 3 },
        { vol: 2, dp: 3 },
        { vol: 2.5, dp: 4 },
        { vol: 3, dp: 3 },
        { vol: 4, dp: 3 },
        { vol: 5, dp: 3 },
        { vol: 6, dp: 3 },
        { vol: 8, dp: 3 },
        { vol: 10, dp: 2 }
      ];
      const kclPool = kclConfigs.map(({ vol, dp }) => {
        const ans = Number((vol * 0.149).toFixed(dp));
        const dpText = formatDpInstruction(dp);
        return {
          id: `uc_kcl_${vol}`,
          type: 'unit_conversion',
          subcat: 'Potassium Chloride (14.9% KCl) % w/v → Grams (g)',
          dp: dp,
          dpLabel: dpText,
          prompt: `<strong>${vol} mL</strong> of <strong>14.9% Potassium Chloride (KCl)</strong> is diluted in 250 mL IV fluid. How many <strong>grams (g)</strong> of KCl are present? <span class="dp-tag">Give answer to ${dpText}</span>`,
          targetUnit: 'g',
          answer: ans,
          tolerance: 0.002,
          explanation: `14.9% w/v = 14.9 g per 100 mL = 0.149 g/mL. Therefore, ${vol} mL × 0.149 g/mL = <strong>${ans} g</strong> of KCl (${dpText}).`
        };
      });

      const dexConfigs = [
        { name: 'D5 (5% Dextrose)', pct: 5, vol: 50, dp: 1 },
        { name: 'D5 (5% Dextrose)', pct: 5, vol: 120, dp: 0 },
        { name: 'D10 (10% Dextrose)', pct: 10, vol: 35, dp: 1 },
        { name: 'D10 (10% Dextrose)', pct: 10, vol: 75, dp: 1 },
        { name: 'D10 (10% Dextrose)', pct: 10, vol: 150, dp: 0 },
        { name: 'D50 (50% Dextrose)', pct: 50, vol: 15, dp: 1 },
        { name: 'D50 (50% Dextrose)', pct: 50, vol: 25, dp: 1 },
        { name: 'D50 (50% Dextrose)', pct: 50, vol: 40, dp: 0 }
      ];
      const dexPool = dexConfigs.map((cfg, i) => {
        const ans = Number(((cfg.pct / 100) * cfg.vol).toFixed(cfg.dp));
        const dpText = formatDpInstruction(cfg.dp);
        return {
          id: `uc_dex_${i}`,
          type: 'unit_conversion',
          subcat: 'Dextrose Solution (D5 / D10 / D50) → Grams (g)',
          dp: cfg.dp,
          dpLabel: dpText,
          prompt: `How many <strong>grams (g)</strong> of glucose are contained in <strong>${cfg.vol} mL</strong> of <strong>${cfg.name}</strong>? <span class="dp-tag">Give answer to ${dpText}</span>`,
          targetUnit: 'g',
          answer: ans,
          tolerance: 0.05,
          explanation: `${cfg.name} = ${cfg.pct} g per 100 mL. Therefore, (${cfg.pct} ÷ 100) × ${cfg.vol} mL = <strong>${ans} g</strong> of glucose (${dpText}).`
        };
      });

      const mcgConfigs = [
        { prompt: 'Convert <strong>0.05 mg</strong> of Dinoprostone (PGE2) into <strong>micrograms (mcg)</strong>.', unit: 'mcg', ans: 50, dp: 0, tol: 0.1, exp: '0.05 mg × 1,000 = <strong>50 mcg</strong>.' },
        { prompt: 'Convert <strong>0.125 mg</strong> of Digoxin into <strong>micrograms (mcg)</strong>.', unit: 'mcg', ans: 125, dp: 0, tol: 0.1, exp: '0.125 mg × 1,000 = <strong>125 mcg</strong>.' },
        { prompt: 'Convert <strong>250 micrograms (mcg)</strong> of Fentanyl into <strong>milligrams (mg)</strong>.', unit: 'mg', ans: 0.25, dp: 2, tol: 0.005, exp: '250 mcg ÷ 1,000 = <strong>0.25 mg</strong>.' },
        { prompt: 'Convert <strong>400 micrograms (mcg)</strong> of Noradrenaline into <strong>milligrams (mg)</strong>.', unit: 'mg', ans: 0.4, dp: 1, tol: 0.005, exp: '400 mcg ÷ 1,000 = <strong>0.4 mg</strong>.' },
        { prompt: 'Convert <strong>0.09 G (grams)</strong> of Tazocin® per kg into <strong>milligrams (mg)</strong>.', unit: 'mg', ans: 90, dp: 0, tol: 0.1, exp: '0.09 G × 1,000 = <strong>90 mg</strong>.' },
        { prompt: 'Convert <strong>1,200 mg</strong> (1.2g Augmentin® vial) into <strong>grams (g)</strong>.', unit: 'g', ans: 1.2, dp: 1, tol: 0.01, exp: '1,200 mg ÷ 1,000 = <strong>1.2 g</strong>.' }
      ];
      const mcgPool = mcgConfigs.map((cfg, i) => {
        const dpText = formatDpInstruction(cfg.dp);
        return {
          id: `uc_mcg_${i}`,
          type: 'unit_conversion',
          subcat: 'Metric Mass Conversion (g ↔ mg ↔ mcg)',
          dp: cfg.dp,
          dpLabel: dpText,
          prompt: `${cfg.prompt} <span class="dp-tag">Give answer to ${dpText}</span>`,
          targetUnit: cfg.unit,
          answer: cfg.ans,
          tolerance: cfg.tol,
          explanation: cfg.exp
        };
      });

      return [
        pickFromPool(naclPool, 1, usedUnitIds)[0],
        pickFromPool(kclPool, 1, usedUnitIds)[0],
        pickFromPool(dexPool, 1, usedUnitIds)[0],
        pickFromPool(mcgPool, 1, usedUnitIds)[0]
      ];
    }

    function generateDextroseMixQuestion() {
      const mixConfigs = [
        { targetName: 'D7.5', targetPct: 7.5, highName: 'D10 (10%)', highPct: 10, lowName: 'D5 (5%)', lowPct: 5, totalVol: 200 },
        { targetName: 'D7.5', targetPct: 7.5, highName: 'D10 (10%)', highPct: 10, lowName: 'D5 (5%)', lowPct: 5, totalVol: 300 },
        { targetName: 'D7.5', targetPct: 7.5, highName: 'D50 (50%)', highPct: 50, lowName: 'D5 (5%)', lowPct: 5, totalVol: 450 },
        { targetName: 'D7.5', targetPct: 7.5, highName: 'D10 (10%)', highPct: 10, lowName: 'WFI (0%)', lowPct: 0, totalVol: 400 },
        { targetName: 'D12.5', targetPct: 12.5, highName: 'D20 (20%)', highPct: 20, lowName: 'D10 (10%)', lowPct: 10, totalVol: 200 },
        { targetName: 'D12.5', targetPct: 12.5, highName: 'D20 (20%)', highPct: 20, lowName: 'D10 (10%)', lowPct: 10, totalVol: 300 },
        { targetName: 'D12.5', targetPct: 12.5, highName: 'D50 (50%)', highPct: 50, lowName: 'D10 (10%)', lowPct: 10, totalVol: 400 },
        { targetName: 'D12.5', targetPct: 12.5, highName: 'D50 (50%)', highPct: 50, lowName: 'D5 (5%)', lowPct: 5, totalVol: 300 },
        { targetName: 'D15', targetPct: 15, highName: 'D20 (20%)', highPct: 20, lowName: 'D10 (10%)', lowPct: 10, totalVol: 250 },
        { targetName: 'D15', targetPct: 15, highName: 'D20 (20%)', highPct: 20, lowName: 'D10 (10%)', lowPct: 10, totalVol: 500 },
        { targetName: 'D15', targetPct: 15, highName: 'D50 (50%)', highPct: 50, lowName: 'D10 (10%)', lowPct: 10, totalVol: 400 },
        { targetName: 'D15', targetPct: 15, highName: 'D50 (50%)', highPct: 50, lowName: 'D5 (5%)', lowPct: 5, totalVol: 450 },
        { targetName: 'D17.5', targetPct: 17.5, highName: 'D20 (20%)', highPct: 20, lowName: 'D10 (10%)', lowPct: 10, totalVol: 200 },
        { targetName: 'D17.5', targetPct: 17.5, highName: 'D20 (20%)', highPct: 20, lowName: 'D10 (10%)', lowPct: 10, totalVol: 400 },
        { targetName: 'D17.5', targetPct: 17.5, highName: 'D50 (50%)', highPct: 50, lowName: 'D10 (10%)', lowPct: 10, totalVol: 400 },
        { targetName: 'D17.5', targetPct: 17.5, highName: 'D50 (50%)', highPct: 50, lowName: 'D5 (5%)', lowPct: 5, totalVol: 360 }
      ];

      const pool = mixConfigs.map((cfg, idx) => {
        const highVol = Number((cfg.totalVol * (cfg.targetPct - cfg.lowPct) / (cfg.highPct - cfg.lowPct)).toFixed(2));
        const lowVol = Number((cfg.totalVol - highVol).toFixed(2));
        return {
          id: `dex_mix_${idx}`,
          type: 'dextrose_mix',
          subcat: `Prepare ${cfg.totalVol} mL of ${cfg.targetName} (${cfg.targetPct}% Dextrose)`,
          prompt: `Prepare <strong>${cfg.totalVol} mL</strong> of <strong>${cfg.targetName} (${cfg.targetPct}% Dextrose)</strong> using <strong>${cfg.highName}</strong> and <strong>${cfg.lowName}</strong>. Calculate the exact volume (mL) required for each solution. <span class="dp-tag">Give volumes to 1 decimal place (or whole number if exact)</span>`,
          highName: cfg.highName,
          lowName: cfg.lowName,
          totalVol: cfg.totalVol,
          highVol: highVol,
          lowVol: lowVol,
          explanation: `V(${cfg.highName}) = ${cfg.totalVol} × (${cfg.targetPct} − ${cfg.lowPct}) ÷ (${cfg.highPct} − ${cfg.lowPct}) = <strong>${highVol} mL</strong>; V(${cfg.lowName}) = ${cfg.totalVol} − ${highVol} = <strong>${lowVol} mL</strong> (Total = ${cfg.totalVol} mL of ${cfg.targetName}).`
        };
      });

      return pickFromPool(pool, 1, usedDexIds)[0];
    }

    // =========================================================================
    // 7. APPLICATION STATE & 30-MINUTE TIMER
    // =========================================================================
    const MAX_ATTEMPTS = 3;
    const TOTAL_TIME_SECONDS = 30 * 60; // 30 minutes
    const appState = {
      started: false,
      round: [],
      currentIdx: 0,
      results: [], // { passed, attempted, exhausted, ucAttempts, s1Attempts, s23Attempts, summaryText }
      step1Passed: false,
      correctedShown: false,
      secondsRemaining: TOTAL_TIME_SECONDS,
      timerInterval: null,
      roundCompleted: false,
      resultSubmittedToCloud: false
    };

    function updateAttemptBadge(elId, used, prefix = 'Attempts') {
      const el = document.getElementById(elId);
      if (!el) return;
      el.textContent = `${prefix}: ${used} / ${MAX_ATTEMPTS}`;
      el.classList.remove('warn', 'exhausted');
      if (used >= MAX_ATTEMPTS) {
        el.classList.add('exhausted');
      } else if (used > 0) {
        el.classList.add('warn');
      }
    }

    function formatTime(secs) {
      const safeSecs = Math.max(0, Math.floor(secs));
      const m = Math.floor(safeSecs / 60);
      const s = safeSecs % 60;
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
    }

    function setBtnDisabled(btnId, disabled) {
      const btn = document.getElementById(btnId);
      if (!btn) return;
      btn.disabled = disabled;
      btn.style.opacity = disabled ? '0.5' : '1';
      btn.style.pointerEvents = disabled ? 'none' : 'auto';
    }

    function resetTimerDisplay() {
      if (appState.timerInterval) clearInterval(appState.timerInterval);
      appState.secondsRemaining = TOTAL_TIME_SECONDS;
      const badge = document.getElementById('timer-badge');
      const text = document.getElementById('timer-text');
      badge.className = 'timer-badge';
      text.textContent = formatTime(appState.secondsRemaining);
    }

    function startCountdownTimer() {
      resetTimerDisplay();
      const badge = document.getElementById('timer-badge');
      const text = document.getElementById('timer-text');

      appState.timerInterval = setInterval(() => {
        if (!appState.started || appState.roundCompleted) return;
        appState.secondsRemaining--;
        if (appState.secondsRemaining < 0) appState.secondsRemaining = 0;
        text.textContent = formatTime(appState.secondsRemaining);

        if (appState.secondsRemaining <= 60) {
          badge.className = 'timer-badge critical';
        } else if (appState.secondsRemaining <= 300) {
          badge.className = 'timer-badge warning';
        }

        if (appState.secondsRemaining === 0) {
          clearInterval(appState.timerInterval);
          showRoundSummary(true);
        }
      }, 1000);
    }

    function showPreQuizScreen() {
      appState.started = false;
      resetTimerDisplay();
      updateScoreBadge();

      document.getElementById('start-instruction-card').style.display = 'block';
      document.getElementById('intro-validation-banner').style.display = 'none';
      document.getElementById('q-nav-card').style.display = 'none';
      document.getElementById('uc-card').style.display = 'none';
      document.getElementById('dex-mix-card').style.display = 'none';
      document.getElementById('ipmoe-order-section').style.display = 'none';
      document.getElementById('inline-ref-section').style.display = 'none';
      document.getElementById('safety-omit-banner').style.display = 'none';
      document.getElementById('corrected-order-wrap').classList.remove('visible');
      document.getElementById('workspace-grid').style.display = 'none';
      document.getElementById('action-bar').style.display = 'none';
      document.getElementById('validation-banner').style.display = 'none';
      document.getElementById('feedback-card').style.display = 'none';
      document.getElementById('summary-card').style.display = 'none';
    }

    function startAssessment() {
      const introNameEl = document.getElementById('intro-trainee-name');
      const headerNameEl = document.getElementById('header-trainee-name');
      const nurseName = (introNameEl.value || headerNameEl.value || '').trim();
      const introBanner = document.getElementById('intro-validation-banner');

      if (!nurseName) {
        introBanner.textContent = '⚠️ Please enter your Nurse Name before clicking Start so your assessment result can be recorded.';
        introBanner.style.display = 'block';
        introNameEl.focus();
        return;
      }

      introBanner.style.display = 'none';
      syncTraineeNameInputs(nurseName);

      appState.started = true;
      document.getElementById('start-instruction-card').style.display = 'none';
      document.getElementById('q-nav-card').style.display = 'flex';
      document.getElementById('action-bar').style.display = 'flex';
      startCountdownTimer();
      renderCurrentQuestion();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // Build 15-Question Round
    function buildRound(autoStart = false) {
      const partA1 = generateUnitConversionQuestions(); // 4 Qs
      const partA2 = [generateDextroseMixQuestion()];    // 1 Q

      const compIntermPicked = [];
      const usedIntermDrugs = new Set();
      let availCompInterm = shuffleArray(COMPLIANT_INTERMITTENT_BANK.filter(s => !usedScenarioIds.has(s.id)));
      if (availCompInterm.length < 5) {
        COMPLIANT_INTERMITTENT_BANK.forEach(s => usedScenarioIds.delete(s.id));
        availCompInterm = shuffleArray([...COMPLIANT_INTERMITTENT_BANK]);
      }
      for (const item of availCompInterm) {
        if (!usedIntermDrugs.has(item.drugId)) {
          compIntermPicked.push(item);
          usedIntermDrugs.add(item.drugId);
          usedScenarioIds.add(item.id);
          if (compIntermPicked.length === 5) break;
        }
      }

      let availWrongInterm = shuffleArray(WRONG_INTERMITTENT_BANK.filter(s => !usedScenarioIds.has(s.id) && !usedIntermDrugs.has(s.drugId)));
      if (availWrongInterm.length === 0) {
        WRONG_INTERMITTENT_BANK.forEach(s => usedScenarioIds.delete(s.id));
        availWrongInterm = shuffleArray([...WRONG_INTERMITTENT_BANK]);
      }
      const wrongIntermPicked = availWrongInterm[0];
      usedScenarioIds.add(wrongIntermPicked.id);
      const partB = shuffleArray([...compIntermPicked, wrongIntermPicked]); // 6 Qs

      const compInfPicked = [];
      const usedInfDrugs = new Set();
      let availCompInf = shuffleArray(COMPLIANT_INFUSION_BANK.filter(s => !usedScenarioIds.has(s.id)));
      if (availCompInf.length < 3) {
        COMPLIANT_INFUSION_BANK.forEach(s => usedScenarioIds.delete(s.id));
        availCompInf = shuffleArray([...COMPLIANT_INFUSION_BANK]);
      }
      for (const item of availCompInf) {
        if (!usedInfDrugs.has(item.drugId)) {
          compInfPicked.push(item);
          usedInfDrugs.add(item.drugId);
          usedScenarioIds.add(item.id);
          if (compInfPicked.length === 3) break;
        }
      }

      let availWrongInf = shuffleArray(WRONG_INFUSION_BANK.filter(s => !usedScenarioIds.has(s.id) && !usedInfDrugs.has(s.drugId)));
      if (availWrongInf.length === 0) {
        WRONG_INFUSION_BANK.forEach(s => usedScenarioIds.delete(s.id));
        availWrongInf = shuffleArray([...WRONG_INFUSION_BANK]);
      }
      const wrongInfPicked = availWrongInf[0];
      usedScenarioIds.add(wrongInfPicked.id);
      const partC = shuffleArray([...compInfPicked, wrongInfPicked]); // 4 Qs

      appState.round = [...partA1, ...partA2, ...partB, ...partC];
      appState.currentIdx = 0;
      appState.results = appState.round.map(() => ({
        passed: false,
        attempted: false,
        exhausted: false,
        ucAttempts: 0,
        s1Attempts: 0,
        s23Attempts: 0,
        summaryText: 'Not yet attempted'
      }));
      appState.roundCompleted = false;
      appState.resultSubmittedToCloud = false;

      document.getElementById('summary-card').style.display = 'none';
      if (autoStart) {
        startAssessment();
      } else {
        showPreQuizScreen();
      }
    }

    function updateScoreBadge() {
      const passedCount = appState.results.filter(r => r.passed).length;
      document.getElementById('score-text').textContent = `${passedCount} / 15`;
    }

    function renderQuestionPills() {
      const container = document.getElementById('q-pills-container');
      container.innerHTML = '';

      appState.round.forEach((item, idx) => {
        const res = appState.results[idx];
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'q-pill';
        if (idx === appState.currentIdx) btn.classList.add('active');
        else if (res.passed) btn.classList.add('passed');
        else if (res.exhausted && !res.passed) btn.classList.add('failed');

        btn.textContent = `Q${idx + 1}`;
        btn.addEventListener('click', () => {
          appState.currentIdx = idx;
          renderCurrentQuestion();
        });
        container.appendChild(btn);
      });
    }

    function clearWorkspace() {
      const res = appState.results[appState.currentIdx] || {
        passed: false,
        exhausted: false,
        ucAttempts: 0,
        s1Attempts: 0,
        s23Attempts: 0
      };

      appState.step1Passed = false;
      appState.correctedShown = false;

      updateAttemptBadge('uc-attempt-badge', res.ucAttempts, 'Attempts');
      updateAttemptBadge('dex-attempt-badge', res.ucAttempts, 'Attempts');
      updateAttemptBadge('s1-attempt-badge', res.s1Attempts, 'Attempts');
      updateAttemptBadge('s23-attempt-badge', res.s23Attempts, 'Calc');

      setBtnDisabled('check-uc-btn', res.passed || res.ucAttempts >= MAX_ATTEMPTS);
      setBtnDisabled('check-dex-btn', res.passed || res.ucAttempts >= MAX_ATTEMPTS);
      setBtnDisabled('check-s1-btn', res.passed || res.s1Attempts >= MAX_ATTEMPTS);
      setBtnDisabled('submit-calc-btn', res.passed || res.s23Attempts >= MAX_ATTEMPTS);

      document.getElementById('in-uc-answer').value = '';
      document.getElementById('in-dex-high-vol').value = '';
      document.getElementById('in-dex-low-vol').value = '';
      document.getElementById('dex-live-total').textContent = '— mL';

      document.getElementById('in-s1-inf-dose').value = '';
      document.querySelectorAll('input[name="s1-verdict"]').forEach(r => { r.checked = false; });
      document.querySelectorAll('input[name="s1-error"]').forEach(c => { c.checked = false; });
      document.getElementById('opt-compliant').classList.remove('selected-ok');
      document.getElementById('opt-discrepant').classList.remove('selected-err');
      document.getElementById('discrepancy-box').classList.add('hidden');
      document.getElementById('show-corrected-btn').style.display = 'none';
      document.getElementById('corrected-order-wrap').classList.remove('visible');

      document.querySelectorAll('input[name="s2-form"]').forEach(r => { r.checked = false; });
      document.getElementById('opt-powder').classList.remove('selected-blue');
      document.getElementById('opt-liquid').classList.remove('selected-blue');
      document.getElementById('powder-inputs-box').classList.add('hidden');
      document.getElementById('in-wfi').value = '';
      document.getElementById('in-recon-conc').value = '';
      document.getElementById('in-drawup').value = '';

      document.querySelectorAll('input[name="s2-inf-diluent"]').forEach(r => { r.checked = false; });
      ['opt-inf-d5', 'opt-inf-ns', 'opt-inf-d10', 'opt-inf-wfi'].forEach(id => {
        document.getElementById(id).classList.remove('selected-blue');
      });
      document.getElementById('in-inf-drug-vol').value = '';
      document.getElementById('in-inf-diluent-vol').value = '';

      document.querySelectorAll('input[name="s3-dilute"]').forEach(r => { r.checked = false; });
      document.getElementById('opt-dilute-yes').classList.remove('selected-blue');
      document.getElementById('opt-dilute-no').classList.remove('selected-blue');
      document.getElementById('dilution-inputs-box').classList.add('hidden');
      document.querySelectorAll('input[name="s3-diluent"]').forEach(r => { r.checked = false; });
      ['opt-s3-ns', 'opt-s3-d5', 'opt-s3-wfi'].forEach(id => {
        document.getElementById(id).classList.remove('selected-blue');
      });
      document.getElementById('in-total-vol').value = '';
      document.getElementById('in-ns-vol').value = '';
      document.getElementById('live-conc-badge').textContent = '— mg/mL';

      document.getElementById('in-inf-conc').value = '';
      document.getElementById('in-inf-conc-mcg').value = '';

      ['step1-card', 'step2-card', 'step3-card'].forEach(id => {
        const el = document.getElementById(id);
        el.classList.remove('pass', 'fail');
      });
      document.getElementById('step2-card').classList.add('locked');
      document.getElementById('step3-card').classList.add('locked');

      ['step1-status', 'step2-status', 'step3-status'].forEach(id => {
        const el = document.getElementById(id);
        el.className = 'step-status';
        el.textContent = '';
      });

      document.getElementById('validation-banner').style.display = 'none';
      document.getElementById('feedback-card').style.display = 'none';
      document.getElementById('submit-calc-btn').style.display = 'none';
      document.getElementById('next-btn').style.display = (res.passed || res.exhausted) ? 'inline-block' : 'none';
    }

    function renderCurrentQuestion() {
      if (!appState.started) return;
      const item = appState.round[appState.currentIdx];
      const res = appState.results[appState.currentIdx];
      const qNum = appState.currentIdx + 1;

      renderQuestionPills();
      updateScoreBadge();
      clearWorkspace();

      const ucCard = document.getElementById('uc-card');
      const dexCard = document.getElementById('dex-mix-card');
      const ipmoeSec = document.getElementById('ipmoe-order-section');
      const refSec = document.getElementById('inline-ref-section');
      const wsGrid = document.getElementById('workspace-grid');
      const safetyBanner = document.getElementById('safety-omit-banner');

      if (item.type === 'unit_conversion') {
        ucCard.style.display = 'block';
        dexCard.style.display = 'none';
        ipmoeSec.style.display = 'none';
        refSec.style.display = 'none';
        wsGrid.style.display = 'none';
        safetyBanner.style.display = 'none';

        document.getElementById('uc-heading').textContent = `Question ${qNum} of 15 — Unit Conversion & Solution Strength`;
        document.getElementById('uc-subcat').textContent = item.subcat;
        document.getElementById('uc-prompt-text').innerHTML = item.prompt;
        document.getElementById('lbl-uc-answer').innerHTML = `Calculated Answer <span class="dp-tag">${item.dpLabel}</span>:`;
        document.getElementById('uc-target-unit').textContent = item.targetUnit;
        if (res.exhausted && !res.passed) {
          revealUnitConversionAnswer(item, null);
        }
        return;
      }

      if (item.type === 'dextrose_mix') {
        ucCard.style.display = 'none';
        dexCard.style.display = 'block';
        ipmoeSec.style.display = 'none';
        refSec.style.display = 'none';
        wsGrid.style.display = 'none';
        safetyBanner.style.display = 'none';

        document.getElementById('dex-heading').textContent = `Question ${qNum} of 15 — Dextrose IV Solution Preparation`;
        document.getElementById('dex-subcat').textContent = item.subcat;
        document.getElementById('dex-prompt-text').innerHTML = item.prompt;
        document.getElementById('lbl-dex-high').innerHTML = `1. Volume of ${item.highName} (mL) <span class="dp-tag">1 d.p. / Whole no.</span>:`;
        document.getElementById('lbl-dex-low').innerHTML = `2. Volume of ${item.lowName} (mL) <span class="dp-tag">1 d.p. / Whole no.</span>:`;
        if (res.exhausted && !res.passed) {
          revealDextroseMixAnswer(item, null, null);
        }
        return;
      }

      ucCard.style.display = 'none';
      dexCard.style.display = 'none';
      ipmoeSec.style.display = 'block';
      refSec.style.display = 'block';
      wsGrid.style.display = 'grid';

      document.getElementById('pt-bw').textContent = `${item.bw.toFixed(2)} kg`;
      document.getElementById('pt-dol').textContent = item.dolText;
      document.getElementById('pt-pma').textContent = `${item.pma} weeks`;
      document.getElementById('pt-dx').textContent = item.dx;

      const isInfusion = item.type === 'infusion';
      const categoryLabel = isInfusion ? 'Continuous IV Infusion' : 'Intermittent IV Medication';
      document.getElementById('question-heading').textContent = `Question ${qNum} of 15 — HA IPMOE Active Order (${categoryLabel})`;

      const stripEl = document.getElementById('ipmoe-strip');
      const stripTextEl = document.getElementById('ipmoe-strip-text');
      if (isInfusion) {
        stripEl.classList.add('is-infusion');
        stripTextEl.textContent = 'INFUSION';
      } else {
        stripEl.classList.remove('is-infusion');
        stripTextEl.textContent = 'INJECTION';
      }

      document.getElementById('ipmoe-line1').textContent = item.ipmoe.line1;
      const line2El = document.getElementById('ipmoe-line2');
      if (isInfusion) {
        line2El.innerHTML = `<span class="ipmoe-route">${item.ipmoe.route}</span>`;
      } else if (item.ipmoe.makeupStr) {
        line2El.innerHTML = `<span class="ipmoe-route">${item.ipmoe.route}</span> <strong>${item.ipmoe.doseStr}</strong> ${item.ipmoe.makeupStr}`;
      } else {
        line2El.innerHTML = `<span class="ipmoe-route">${item.ipmoe.route}</span> <strong>${item.ipmoe.doseStr}</strong>`;
      }
      document.getElementById('ipmoe-line3').textContent = item.ipmoe.line3;
      document.getElementById('ipmoe-line4').textContent = item.ipmoe.condStr;

      const drugRef = DRUG_GUIDELINES[item.drugId];
      document.getElementById('ref-drug-name').textContent = drugRef.name;
      document.getElementById('ref-prep').innerHTML = drugRef.prepHtml;
      document.getElementById('ref-dosage').innerHTML = drugRef.dosageHtml;
      document.getElementById('ref-dilution').innerHTML = drugRef.dilutionHtml;
      document.getElementById('ref-rate').innerHTML = drugRef.rateHtml;

      safetyBanner.style.display = item.isCompliant ? 'none' : 'flex';

      const s1InfBox = document.getElementById('s1-infusion-dose-box');
      const s2IntermWrap = document.getElementById('s2-intermittent-wrap');
      const s2InfWrap = document.getElementById('s2-infusion-wrap');
      const s3IntermWrap = document.getElementById('s3-intermittent-wrap');
      const s3InfWrap = document.getElementById('s3-infusion-wrap');
      const roundingBar = document.getElementById('order-rounding-rule');

      if (isInfusion) {
        const doseDp = item.infusion.doseRateDp || 1;
        const concMgDp = item.infusion.concMgDp || 1;
        const doseDpText = formatDpInstruction(doseDp);
        const concMgDpText = formatDpInstruction(concMgDp);

        roundingBar.innerHTML = `Rounding Requirement: Dose Rate (mcg/kg/min) = <strong>${doseDpText}</strong> &nbsp;|&nbsp; Drug &amp; Diluent Vol (mL) = <strong>2 decimal places</strong> &nbsp;|&nbsp; Final Conc (mg/mL) = <strong>${concMgDpText}</strong> &nbsp;|&nbsp; Final Conc (mcg/mL) = <strong>Whole number</strong>`;

        s1InfBox.classList.remove('hidden');
        document.getElementById('lbl-s1-inf-dose').innerHTML = `1. Calculate Current Ordered Dose Rate (microgram/kg/min) <span class="dp-tag">${doseDpText}</span>:`;
        document.getElementById('s1-inf-formula-note').innerHTML = `Formula: <strong>${item.infusion.formulaHint}</strong><br>Give your answer to <strong>${doseDpText}</strong> and compare against the TMH recommended dosage.`;

        document.getElementById('lbl-inf-conc').innerHTML = `1. Final Syringe Concentration (mg/mL) <span class="dp-tag">${concMgDpText}</span>`;

        document.getElementById('step2-title').textContent = 'Step 2: Infusion Syringe / Bag Prep';
        document.getElementById('step3-title').textContent = 'Step 3: Final Concentration Check';
        s2IntermWrap.style.display = 'none';
        s2InfWrap.style.display = 'flex';
        s3IntermWrap.style.display = 'none';
        s3InfWrap.style.display = 'flex';
      } else {
        roundingBar.innerHTML = `Rounding Requirement: WFI Vol (mL) = <strong>1 decimal place</strong> &nbsp;|&nbsp; Reconstituted Conc (mg/mL) = <strong>Whole number</strong> &nbsp;|&nbsp; Draw-Up &amp; Diluent Vol (mL) = <strong>2 decimal places</strong>`;

        s1InfBox.classList.add('hidden');
        document.getElementById('step2-title').textContent = 'Step 2: Reconstitution & Draw-Up';
        document.getElementById('step3-title').textContent = 'Step 3: Further Dilution (Make Up)';
        s2IntermWrap.style.display = 'flex';
        s2InfWrap.style.display = 'none';
        s3IntermWrap.style.display = 'flex';
        s3InfWrap.style.display = 'none';
      }

      if (res.exhausted && !res.passed) {
        revealClinicalFullAnswer(item, res.s1Attempts >= MAX_ATTEMPTS ? 'Step 1 (Order Verification)' : 'Step 2 & Step 3 (Preparation & Dilution)');
      }
    }

    function showValidation(msg) {
      const banner = document.getElementById('validation-banner');
      banner.textContent = msg;
      banner.style.display = 'block';
    }

    function hideValidation() {
      document.getElementById('validation-banner').style.display = 'none';
    }

    function isWithinTol(actual, expected, tol) {
      return !isNaN(actual) && Math.abs(actual - expected) <= tol;
    }

    function showNextButton() {
      const nextBtn = document.getElementById('next-btn');
      nextBtn.style.display = 'inline-block';
      nextBtn.textContent = appState.currentIdx < 14
        ? `Next Question (Q${appState.currentIdx + 2}) →`
        : 'View & Submit 15-Q Result →';
    }

    // =========================================================================
    // 8. 3-ATTEMPT LOGIC & FULL EXPLANATION REVEAL HELPERS
    // =========================================================================
    function revealUnitConversionAnswer(item, lastUserVal) {
      const fbCard = document.getElementById('feedback-card');
      const fbHeader = document.getElementById('feedback-header');
      const fbRows = document.getElementById('feedback-rows');

      fbHeader.className = 'feedback-header';
      document.getElementById('feedback-title').textContent = '3 Attempts Used — Correct Answer & Calculation Logic';
      document.getElementById('feedback-subtitle').textContent = item.subcat;
      document.getElementById('feedback-score-pill').textContent = '0 / 1 Point (3/3 Used)';

      const enteredLine = lastUserVal !== null ? `<strong>Your Last Entry:</strong> ${lastUserVal} ${item.targetUnit} &nbsp;|&nbsp; ` : '';
      fbRows.innerHTML = `
        <div class="fb-row err">
          <span class="fb-badge err">3 / 3 USED</span>
          <div>
            ${enteredLine}<strong>Correct Answer:</strong> <span style="color:#065f46; font-weight:800; font-size:14px;">${item.answer} ${item.targetUnit}</span>
          </div>
        </div>
        <div class="logic-reveal-box">
          <div class="logic-reveal-title">📘 Step-by-Step Logic Explanation (計算邏輯詳解)</div>
          <div>${item.explanation}</div>
        </div>
      `;
      fbCard.style.display = 'block';
      showNextButton();
    }

    function handleCheckUnitConversion() {
      hideValidation();
      const item = appState.round[appState.currentIdx];
      const res = appState.results[appState.currentIdx];
      if (res.passed || res.ucAttempts >= MAX_ATTEMPTS) return;

      const userVal = parseFloat(document.getElementById('in-uc-answer').value);
      if (isNaN(userVal)) {
        showValidation('Please enter your calculated numerical answer before checking.');
        return;
      }

      res.ucAttempts += 1;
      res.attempted = true;
      updateAttemptBadge('uc-attempt-badge', res.ucAttempts, 'Attempts');

      const ok = isWithinTol(userVal, item.answer, item.tolerance);
      const fbCard = document.getElementById('feedback-card');
      const fbHeader = document.getElementById('feedback-header');
      const fbRows = document.getElementById('feedback-rows');

      if (ok) {
        res.passed = true;
        res.summaryText = `${item.subcat} — Passed on Attempt ${res.ucAttempts}/3 (${userVal} ${item.targetUnit})`;
        setBtnDisabled('check-uc-btn', true);
        renderQuestionPills();
        updateScoreBadge();

        fbHeader.className = 'feedback-header all-ok';
        document.getElementById('feedback-title').textContent = `Unit Conversion Correct! (Attempt ${res.ucAttempts} of 3)`;
        document.getElementById('feedback-subtitle').textContent = item.subcat;
        document.getElementById('feedback-score-pill').textContent = '1 / 1 Point';

        fbRows.innerHTML = `
          <div class="fb-row ok">
            <span class="fb-badge ok">PASS</span>
            <div>
              <strong>Your Answer:</strong> ${userVal} ${item.targetUnit} &nbsp;|&nbsp;
              <strong>Correct Answer:</strong> ${item.answer} ${item.targetUnit}<br>
              <span style="color:#475569;">${item.explanation}</span>
            </div>
          </div>
        `;
        fbCard.style.display = 'block';
        showNextButton();
        return;
      }

      if (res.ucAttempts < MAX_ATTEMPTS) {
        const remaining = MAX_ATTEMPTS - res.ucAttempts;
        res.summaryText = `${item.subcat} — Attempt ${res.ucAttempts}/3 incorrect`;
        renderQuestionPills();

        const hintText = res.ucAttempts === 1
          ? 'Hint 1: Check your decimal places and unit factor (1 g = 1,000 mg; 1 mg = 1,000 mcg; X% w/v = X g per 100 mL).'
          : `Hint 2: For "% w/v", divide the percentage by 100 first to get g/mL, then multiply by the mL volume. For g ↔ mg ↔ mcg, multiply or divide by 1,000.`;

        fbHeader.className = 'feedback-header';
        document.getElementById('feedback-title').textContent = `Incorrect — Attempt ${res.ucAttempts} of ${MAX_ATTEMPTS} (${remaining} ${remaining === 1 ? 'chance' : 'chances'} remaining)`;
        document.getElementById('feedback-subtitle').textContent = 'Review the formula hint below and try again';
        document.getElementById('feedback-score-pill').textContent = `Attempt ${res.ucAttempts} / 3`;

        fbRows.innerHTML = `
          <div class="fb-row err">
            <span class="fb-badge err">TRY AGAIN</span>
            <div>
              <strong>Your Entry:</strong> ${userVal} ${item.targetUnit} is incorrect.<br>
              <span style="color:#7f1d1d;">${hintText}</span>
            </div>
          </div>
        `;
        fbCard.style.display = 'block';
      } else {
        res.exhausted = true;
        res.summaryText = `${item.subcat} — Failed after 3/3 attempts (Answer: ${item.answer} ${item.targetUnit})`;
        setBtnDisabled('check-uc-btn', true);
        renderQuestionPills();
        updateScoreBadge();
        revealUnitConversionAnswer(item, userVal);
      }
    }

    function revealDextroseMixAnswer(item, uHigh, uLow) {
      const fbCard = document.getElementById('feedback-card');
      const fbHeader = document.getElementById('feedback-header');
      const fbRows = document.getElementById('feedback-rows');

      fbHeader.className = 'feedback-header';
      document.getElementById('feedback-title').textContent = '3 Attempts Used — Correct Answer & Calculation Logic';
      document.getElementById('feedback-subtitle').textContent = item.subcat;
      document.getElementById('feedback-score-pill').textContent = '0 / 1 Point (3/3 Used)';

      const enteredHtml = (uHigh !== null && uLow !== null)
        ? `<strong>Your Last Entry:</strong> ${uHigh} mL (${item.highName}) + ${uLow} mL (${item.lowName})<br>`
        : '';

      fbRows.innerHTML = `
        <div class="fb-row err">
          <span class="fb-badge err">3 / 3 USED</span>
          <div>
            ${enteredHtml}
            <strong>Correct Volumes:</strong> <span style="color:#065f46; font-weight:800; font-size:14px;">${item.highVol} mL of ${item.highName} + ${item.lowVol} mL of ${item.lowName} = ${item.totalVol} mL</span>
          </div>
        </div>
        <div class="logic-reveal-box">
          <div class="logic-reveal-title">📘 Step-by-Step Logic Explanation (計算邏輯詳解)</div>
          <div>${item.explanation}</div>
        </div>
      `;
      fbCard.style.display = 'block';
      showNextButton();
    }

    function handleCheckDextroseMix() {
      hideValidation();
      const item = appState.round[appState.currentIdx];
      const res = appState.results[appState.currentIdx];
      if (res.passed || res.ucAttempts >= MAX_ATTEMPTS) return;

      const uHigh = parseFloat(document.getElementById('in-dex-high-vol').value);
      const uLow = parseFloat(document.getElementById('in-dex-low-vol').value);

      if (isNaN(uHigh) || isNaN(uLow)) {
        showValidation('Please enter both solution volumes (mL) before checking.');
        return;
      }

      res.ucAttempts += 1;
      res.attempted = true;
      updateAttemptBadge('dex-attempt-badge', res.ucAttempts, 'Attempts');

      const highOk = isWithinTol(uHigh, item.highVol, 0.5);
      const lowOk = isWithinTol(uLow, item.lowVol, 0.5);
      const ok = highOk && lowOk;

      const fbCard = document.getElementById('feedback-card');
      const fbHeader = document.getElementById('feedback-header');
      const fbRows = document.getElementById('feedback-rows');

      if (ok) {
        res.passed = true;
        res.summaryText = `${item.subcat} — Passed on Attempt ${res.ucAttempts}/3 (${uHigh} mL + ${uLow} mL)`;
        setBtnDisabled('check-dex-btn', true);
        renderQuestionPills();
        updateScoreBadge();

        fbHeader.className = 'feedback-header all-ok';
        document.getElementById('feedback-title').textContent = `Dextrose Solution Preparation Correct! (Attempt ${res.ucAttempts} of 3)`;
        document.getElementById('feedback-subtitle').textContent = item.subcat;
        document.getElementById('feedback-score-pill').textContent = '1 / 1 Point';

        fbRows.innerHTML = `
          <div class="fb-row ok">
            <span class="fb-badge ok">PASS</span>
            <div>
              <strong>Your Volumes:</strong> ${uHigh} mL (${item.highName}) + ${uLow} mL (${item.lowName}) = ${(uHigh + uLow).toFixed(1)} mL<br>
              <strong>Expected Volumes:</strong> ${item.highVol} mL (${item.highName}) + ${item.lowVol} mL (${item.lowName}) = ${item.totalVol} mL<br>
              <span style="color:#475569;">${item.explanation}</span>
            </div>
          </div>
        `;
        fbCard.style.display = 'block';
        showNextButton();
        return;
      }

      if (res.ucAttempts < MAX_ATTEMPTS) {
        const remaining = MAX_ATTEMPTS - res.ucAttempts;
        res.summaryText = `${item.subcat} — Attempt ${res.ucAttempts}/3 incorrect`;
        renderQuestionPills();

        const whichOff = !highOk && !lowOk
          ? 'Both volumes need adjustment.'
          : (!highOk ? `Volume of ${item.highName} is off.` : `Volume of ${item.lowName} is off.`);
        const hintText = res.ucAttempts === 1
          ? `${whichOff} Make sure the two volumes add up to ${item.totalVol} mL and use V_high = V_total × (C_target − C_low) ÷ (C_high − C_low).`
          : `${whichOff} Remember: WFI = 0%, D5 = 5%, D10 = 10%, D20 = 20%, D50 = 50%. Subtract V_high from ${item.totalVol} mL to get V_low.`;

        fbHeader.className = 'feedback-header';
        document.getElementById('feedback-title').textContent = `Incorrect — Attempt ${res.ucAttempts} of ${MAX_ATTEMPTS} (${remaining} ${remaining === 1 ? 'chance' : 'chances'} remaining)`;
        document.getElementById('feedback-subtitle').textContent = 'Review the formula hint below and try again';
        document.getElementById('feedback-score-pill').textContent = `Attempt ${res.ucAttempts} / 3`;

        fbRows.innerHTML = `
          <div class="fb-row err">
            <span class="fb-badge err">TRY AGAIN</span>
            <div>
              <strong>Your Entry:</strong> ${uHigh} mL + ${uLow} mL = ${(uHigh + uLow).toFixed(1)} mL.<br>
              <span style="color:#7f1d1d;">${hintText}</span>
            </div>
          </div>
        `;
        fbCard.style.display = 'block';
      } else {
        res.exhausted = true;
        res.summaryText = `${item.subcat} — Failed after 3/3 attempts (${item.highVol} mL + ${item.lowVol} mL)`;
        setBtnDisabled('check-dex-btn', true);
        renderQuestionPills();
        updateScoreBadge();
        revealDextroseMixAnswer(item, uHigh, uLow);
      }
    }

    function revealClinicalFullAnswer(item, failedStageLabel) {
      if (!item.isCompliant && item.correctedIpmoe) {
        const corrStripEl = document.getElementById('corr-ipmoe-strip');
        const corrStripTextEl = document.getElementById('corr-ipmoe-strip-text');
        if (item.type === 'infusion') {
          corrStripEl.classList.add('is-infusion');
          corrStripTextEl.textContent = 'INFUSION';
        } else {
          corrStripEl.classList.remove('is-infusion');
          corrStripTextEl.textContent = 'INJECTION';
        }
        const corr = item.correctedIpmoe;
        document.getElementById('corr-ipmoe-line1').textContent = corr.line1;
        const corrLine2El = document.getElementById('corr-ipmoe-line2');
        if (item.type === 'infusion') {
          corrLine2El.innerHTML = `<span class="ipmoe-route">${corr.route}</span>`;
        } else if (corr.makeupStr) {
          corrLine2El.innerHTML = `<span class="ipmoe-route">${corr.route}</span> <strong>${corr.doseStr}</strong> ${corr.makeupStr}`;
        } else {
          corrLine2El.innerHTML = `<span class="ipmoe-route">${corr.route}</span> <strong>${corr.doseStr}</strong>`;
        }
        document.getElementById('corr-ipmoe-line3').textContent = corr.line3;
        document.getElementById('corr-ipmoe-line4').textContent = corr.condStr;
        document.getElementById('corrected-summary-box').innerHTML = corr.summary;
        document.getElementById('corrected-order-wrap').classList.add('visible');
      }

      const fbCard = document.getElementById('feedback-card');
      const fbHeader = document.getElementById('feedback-header');
      const fbRows = document.getElementById('feedback-rows');

      fbHeader.className = 'feedback-header';
      document.getElementById('feedback-title').textContent = `3 Attempts Used (${failedStageLabel}) — Complete Answer & Logic`;
      document.getElementById('feedback-subtitle').textContent = 'Review the complete verification & calculation logic below before moving on';
      document.getElementById('feedback-score-pill').textContent = '0 / 1 Point (3/3 Used)';

      fbRows.innerHTML = `
        <div class="logic-reveal-box">
          <div class="logic-reveal-title">📘 Complete Correct Answer &amp; Step-by-Step Logic (正確答案與計算邏輯)</div>
          <div style="margin-bottom:6px;"><strong>Step 1 (Order Verification):</strong> ${item.rationale.s1}</div>
          <div style="margin-bottom:6px;"><strong>Step 2 (Preparation &amp; Draw-Up):</strong> ${item.rationale.s2}</div>
          <div><strong>Step 3 (Dilution / Final Concentration):</strong> ${item.rationale.s3}</div>
        </div>
      `;
      fbCard.style.display = 'block';
      showNextButton();
    }

    function handleCheckStep1() {
      hideValidation();
      const item = appState.round[appState.currentIdx];
      const res = appState.results[appState.currentIdx];
      if (res.passed || res.exhausted || res.s1Attempts >= MAX_ATTEMPTS) return;

      let infDoseOk = true;
      let uInfDose = null;
      if (item.type === 'infusion') {
        uInfDose = parseFloat(document.getElementById('in-s1-inf-dose').value);
        if (isNaN(uInfDose)) {
          showValidation('Step 1: You must calculate the Current Ordered Dose Rate (microgram/kg/min) first before verifying the order.');
          return;
        }
        const tol = Math.max(0.0005, item.infusion.orderedDoseRate * 0.03);
        infDoseOk = isWithinTol(uInfDose, item.infusion.orderedDoseRate, tol);
      }

      const verdictEl = document.querySelector('input[name="s1-verdict"]:checked');
      if (!verdictEl) {
        showValidation('Step 1: Please select whether the order is Compliant or has a Discrepancy.');
        return;
      }

      const verdict = verdictEl.value;
      const checkedErrors = Array.from(document.querySelectorAll('input[name="s1-error"]:checked')).map(c => c.value);

      if (verdict === 'discrepant' && checkedErrors.length === 0) {
        showValidation('Step 1: Please tick at least one discrepancy type (Dose, Frequency, Dilution, or Rate).');
        return;
      }

      let verdictOk = false;
      if (item.isCompliant) {
        verdictOk = (verdict === 'compliant');
      } else {
        const expectedSorted = [...item.errors].sort().join(',');
        const userSorted = [...checkedErrors].sort().join(',');
        verdictOk = (verdict === 'discrepant') && (expectedSorted === userSorted);
      }

      res.s1Attempts += 1;
      res.attempted = true;
      updateAttemptBadge('s1-attempt-badge', res.s1Attempts, 'Attempts');

      const step1Ok = infDoseOk && verdictOk;
      const s1Card = document.getElementById('step1-card');
      const s1Status = document.getElementById('step1-status');
      const fbCard = document.getElementById('feedback-card');
      const fbHeader = document.getElementById('feedback-header');
      const fbRows = document.getElementById('feedback-rows');

      s1Card.classList.remove('pass', 'fail');
      s1Card.classList.add(step1Ok ? 'pass' : 'fail');
      s1Status.className = `step-status ${step1Ok ? 'pass' : 'fail'}`;
      s1Status.textContent = step1Ok ? 'VERIFIED' : `ATTEMPT ${res.s1Attempts}/3`;

      let s1DetailHtml = item.rationale.s1;
      if (item.type === 'infusion') {
        const eqStr = item.infusion.equivNote ? ` ${item.infusion.equivNote}` : '';
        s1DetailHtml = `<strong>Your Ordered Dose Rate:</strong> ${uInfDose} microgram/kg/min (Expected: ${item.infusion.orderedDoseRate} microgram/kg/min${eqStr})<br>${item.rationale.s1}`;
      }

      if (!step1Ok) {
        if (res.s1Attempts < MAX_ATTEMPTS) {
          const remaining = MAX_ATTEMPTS - res.s1Attempts;
          res.summaryText = `${DRUG_GUIDELINES[item.drugId].name} — Step 1 Attempt ${res.s1Attempts}/3 incorrect`;
          renderQuestionPills();

          let hintMsg = '';
          if (item.type === 'infusion' && !infDoseOk) {
            hintMsg = `Hint: Your calculated dose rate (${uInfDose} microgram/kg/min) is inaccurate. First find the syringe/bag concentration in mcg/mL [(Ordered mg ÷ Total mL) × 1,000], then apply: [Rate (mL/hr) × Conc (mcg/mL)] ÷ [BW (kg) × 60].`;
          } else if (!verdictOk) {
            hintMsg = res.s1Attempts === 1
              ? 'Hint 1: Compare all 4 parameters against the TMH Guideline box above: (1) Dose per kg (or dose rate), (2) Frequency/Interval for BW/DOL/PMA, (3) Diluent type & concentration limit, and (4) Infusion duration/rate.'
              : 'Hint 2: Re-check whether ALL parameters match the TMH Guideline, or if you missed/over-selected a discrepancy checkbox (Dose, Frequency, Dilution, Rate).';
          }

          fbHeader.className = 'feedback-header';
          document.getElementById('feedback-title').textContent = `Step 1 Incomplete — Attempt ${res.s1Attempts} of ${MAX_ATTEMPTS} (${remaining} ${remaining === 1 ? 'chance' : 'chances'} left)`;
          document.getElementById('feedback-subtitle').textContent = 'Review the clinical hint below and retry Step 1';
          document.getElementById('feedback-score-pill').textContent = `Step 1: ${res.s1Attempts} / 3`;
          fbRows.innerHTML = `
            <div class="fb-row err">
              <span class="fb-badge err">TRY AGAIN</span>
              <div>${hintMsg}</div>
            </div>
          `;
          fbCard.style.display = 'block';
        } else {
          res.exhausted = true;
          res.summaryText = `${DRUG_GUIDELINES[item.drugId].name} — Failed Step 1 after 3/3 attempts`;
          setBtnDisabled('check-s1-btn', true);
          renderQuestionPills();
          updateScoreBadge();
          revealClinicalFullAnswer(item, 'Step 1: Order Verification');
        }
        return;
      }

      appState.step1Passed = true;
      setBtnDisabled('check-s1-btn', true);

      if (item.isCompliant) {
        document.getElementById('step2-card').classList.remove('locked');
        document.getElementById('step3-card').classList.remove('locked');
        document.getElementById('submit-calc-btn').style.display = 'inline-block';

        fbHeader.className = 'feedback-header all-ok';
        document.getElementById('feedback-title').textContent = 'Step 1 Verified — Proceed to Step 2 & Step 3';
        document.getElementById('feedback-subtitle').textContent = 'Complete drug preparation and dilution/concentration calculations below (Up to 3 attempts)';
        document.getElementById('feedback-score-pill').textContent = 'Step 1 OK';
        fbRows.innerHTML = `
          <div class="fb-row ok">
            <span class="fb-badge ok">STEP 1</span>
            <div>${s1DetailHtml}</div>
          </div>
        `;
        fbCard.style.display = 'block';
      } else {
        document.getElementById('show-corrected-btn').style.display = 'inline-block';

        fbHeader.className = 'feedback-header all-ok';
        document.getElementById('feedback-title').textContent = 'Step 1 Discrepancy Caught — Click "Show Corrected Order"';
        document.getElementById('feedback-subtitle').textContent = 'Click "Show Corrected Order" to view the safe amended order and calculate Step 2 & Step 3';
        document.getElementById('feedback-score-pill').textContent = 'Step 1 OK';
        fbRows.innerHTML = `
          <div class="fb-row ok">
            <span class="fb-badge ok">STEP 1</span>
            <div>${s1DetailHtml}</div>
          </div>
        `;
        fbCard.style.display = 'block';
      }
    }

    function handleShowCorrectedOrder() {
      const item = appState.round[appState.currentIdx];
      if (!item || !item.correctedIpmoe) return;

      appState.correctedShown = true;

      const corrStripEl = document.getElementById('corr-ipmoe-strip');
      const corrStripTextEl = document.getElementById('corr-ipmoe-strip-text');
      if (item.type === 'infusion') {
        corrStripEl.classList.add('is-infusion');
        corrStripTextEl.textContent = 'INFUSION';
      } else {
        corrStripEl.classList.remove('is-infusion');
        corrStripTextEl.textContent = 'INJECTION';
      }

      const corr = item.correctedIpmoe;
      document.getElementById('corr-ipmoe-line1').textContent = corr.line1;
      const corrLine2El = document.getElementById('corr-ipmoe-line2');
      if (item.type === 'infusion') {
        corrLine2El.innerHTML = `<span class="ipmoe-route">${corr.route}</span>`;
      } else if (corr.makeupStr) {
        corrLine2El.innerHTML = `<span class="ipmoe-route">${corr.route}</span> <strong>${corr.doseStr}</strong> ${corr.makeupStr}`;
      } else {
        corrLine2El.innerHTML = `<span class="ipmoe-route">${corr.route}</span> <strong>${corr.doseStr}</strong>`;
      }
      document.getElementById('corr-ipmoe-line3').textContent = corr.line3;
      document.getElementById('corr-ipmoe-line4').textContent = corr.condStr;
      document.getElementById('corrected-summary-box').innerHTML = corr.summary;

      document.getElementById('corrected-order-wrap').classList.add('visible');

      document.getElementById('step2-card').classList.remove('locked');
      document.getElementById('step3-card').classList.remove('locked');
      document.getElementById('submit-calc-btn').style.display = 'inline-block';
    }

    function handleCheckStep2And3() {
      hideValidation();
      const item = appState.round[appState.currentIdx];
      const res = appState.results[appState.currentIdx];
      if (res.passed || res.exhausted || res.s23Attempts >= MAX_ATTEMPTS) return;

      if (!appState.step1Passed) {
        showValidation('Please complete and verify Step 1 first.');
        return;
      }

      if (!item.isCompliant && !appState.correctedShown) {
        showValidation('Please click "Show Corrected Order" first before calculating Step 2 & Step 3.');
        return;
      }

      let step2Ok = false;
      let step3Ok = false;

      if (item.type === 'intermittent') {
        const targetSafe = item.isCompliant ? item.safe : item.correctedSafe;

        const formEl = document.querySelector('input[name="s2-form"]:checked');
        if (!formEl) {
          showValidation('Step 2: Please select Powder Vial or Liquid Ampoule/Vial.');
          return;
        }
        const formVal = formEl.value;
        const uWfi = parseFloat(document.getElementById('in-wfi').value);
        const uReconConc = parseFloat(document.getElementById('in-recon-conc').value);
        const uDrawUp = parseFloat(document.getElementById('in-drawup').value);

        if (formVal === 'powder' && (isNaN(uWfi) || isNaN(uReconConc))) {
          showValidation('Step 2: Please enter both WFI volume (mL) and Reconstituted Concentration.');
          return;
        }
        if (isNaN(uDrawUp)) {
          showValidation('Step 2: Please enter the Drug Volume to Draw Up (mL).');
          return;
        }

        const diluteEl = document.querySelector('input[name="s3-dilute"]:checked');
        if (!diluteEl) {
          showValidation('Step 3: Please select whether Further Dilution is needed.');
          return;
        }
        const diluteVal = diluteEl.value;
        const s3DiluentEl = document.querySelector('input[name="s3-diluent"]:checked');
        const uTotalVol = parseFloat(document.getElementById('in-total-vol').value);
        const uNsVol = parseFloat(document.getElementById('in-ns-vol').value);

        if (diluteVal === 'yes') {
          if (!s3DiluentEl) {
            showValidation('Step 3: Please select the Diluent Solution (NS, D5, or WFI).');
            return;
          }
          if (isNaN(uTotalVol) || isNaN(uNsVol)) {
            showValidation('Step 3: Please enter both Total Make-Up Vol (mL) and Diluent Vol to Add (mL).');
            return;
          }
        }

        if (formVal === targetSafe.form) {
          if (targetSafe.form === 'powder') {
            step2Ok = isWithinTol(uWfi, targetSafe.wfiMl, 0.25)
                   && isWithinTol(uReconConc, targetSafe.reconConc, 2.0)
                   && isWithinTol(uDrawUp, targetSafe.drawUpMl, 0.03);
          } else {
            step2Ok = isWithinTol(uDrawUp, targetSafe.drawUpMl, 0.03);
          }
        }

        if (targetSafe.needsDilution) {
          step3Ok = (diluteVal === 'yes')
                 && (s3DiluentEl && s3DiluentEl.value === targetSafe.diluentType)
                 && isWithinTol(uTotalVol, targetSafe.totalMakeupMl, 0.06)
                 && isWithinTol(uNsVol, targetSafe.nsDiluentMl, 0.06);
        } else {
          step3Ok = (diluteVal === 'no');
        }
      } else if (item.type === 'infusion') {
        const infTarget = item.isCompliant ? item.infusion : item.correctedInfusion;

        const dilEl = document.querySelector('input[name="s2-inf-diluent"]:checked');
        if (!dilEl) {
          showValidation('Step 2: Please select the Diluent Solution matching the order.');
          return;
        }
        const uDrugVol = parseFloat(document.getElementById('in-inf-drug-vol').value);
        const uDilVol = parseFloat(document.getElementById('in-inf-diluent-vol').value);
        if (isNaN(uDrugVol) || isNaN(uDilVol)) {
          showValidation('Step 2: Please enter both Drug Volume (mL) and Diluent Volume (mL).');
          return;
        }

        const uConcMg = parseFloat(document.getElementById('in-inf-conc').value);
        const uConcMcg = parseFloat(document.getElementById('in-inf-conc-mcg').value);
        if (isNaN(uConcMg) || isNaN(uConcMcg)) {
          showValidation('Step 3: Please enter Final Syringe Concentration in both mg/mL and microgram/mL.');
          return;
        }

        step2Ok = (dilEl.value === infTarget.diluentType)
               && isWithinTol(uDrugVol, infTarget.drugVolMl, 0.03)
               && isWithinTol(uDilVol, infTarget.diluentVolMl, 0.05);

        const tolMg = Math.max(0.0005, infTarget.finalConcMgMl * 0.02);
        const tolMcg = Math.max(0.5, infTarget.finalConcMcgMl * 0.02);
        step3Ok = isWithinTol(uConcMg, infTarget.finalConcMgMl, tolMg)
               && isWithinTol(uConcMcg, infTarget.finalConcMcgMl, tolMcg);
      }

      res.s23Attempts += 1;
      res.attempted = true;
      updateAttemptBadge('s23-attempt-badge', res.s23Attempts, 'Calc');

      const s2Card = document.getElementById('step2-card');
      const s3Card = document.getElementById('step3-card');
      const s2Status = document.getElementById('step2-status');
      const s3Status = document.getElementById('step3-status');

      s2Card.classList.remove('pass', 'fail');
      s2Card.classList.add(step2Ok ? 'pass' : 'fail');
      s2Status.className = `step-status ${step2Ok ? 'pass' : 'fail'}`;
      s2Status.textContent = step2Ok ? 'PASS' : 'CHECK';

      s3Card.classList.remove('pass', 'fail');
      s3Card.classList.add(step3Ok ? 'pass' : 'fail');
      s3Status.className = `step-status ${step3Ok ? 'pass' : 'fail'}`;
      s3Status.textContent = step3Ok ? 'PASS' : 'CHECK';

      const allPassed = step2Ok && step3Ok;
      const fbCard = document.getElementById('feedback-card');
      const fbHeader = document.getElementById('feedback-header');
      const fbRows = document.getElementById('feedback-rows');

      if (allPassed) {
        res.passed = true;
        res.summaryText = `${DRUG_GUIDELINES[item.drugId].name} (${item.isCompliant ? 'Compliant' : 'Corrected'}) — Passed (Calc Attempt ${res.s23Attempts}/3)`;
        setBtnDisabled('submit-calc-btn', true);
        renderQuestionPills();
        updateScoreBadge();

        fbHeader.className = 'feedback-header all-ok';
        document.getElementById('feedback-title').textContent = `All Steps Verified & Calculated Accurately! (Calc Attempt ${res.s23Attempts} of 3)`;
        document.getElementById('feedback-subtitle').textContent = 'Compare your figures against the TMH Neonatal IV Guideline solution below';
        document.getElementById('feedback-score-pill').textContent = '1 / 1 Point';

        fbRows.innerHTML = `
          <div class="fb-row ok">
            <span class="fb-badge ok">STEP 1</span>
            <div>${item.rationale.s1}</div>
          </div>
          <div class="fb-row ok">
            <span class="fb-badge ok">STEP 2</span>
            <div>${item.rationale.s2}</div>
          </div>
          <div class="fb-row ok">
            <span class="fb-badge ok">STEP 3</span>
            <div>${item.rationale.s3}</div>
          </div>
        `;
        fbCard.style.display = 'block';
        showNextButton();
        return;
      }

      if (res.s23Attempts < MAX_ATTEMPTS) {
        const remaining = MAX_ATTEMPTS - res.s23Attempts;
        res.summaryText = `${DRUG_GUIDELINES[item.drugId].name} — Calc Attempt ${res.s23Attempts}/3 incorrect`;
        renderQuestionPills();

        const s2Hint = step2Ok
          ? 'Step 2 is correct!'
          : (item.type === 'infusion'
              ? 'Check Step 2: Verify the diluent solution matching the order, Drug Vol = Ordered mg ÷ Stock Conc (mg/mL), and Diluent Vol = Total Make-Up Vol − Drug Vol.'
              : 'Check Step 2: Verify Powder vs Liquid form, WFI reconstitution volume/conc (if powder), and Draw-Up Vol = Ordered Dose ÷ Stock Conc.');
        const s3Hint = step3Ok
          ? 'Step 3 is correct!'
          : (item.type === 'infusion'
              ? 'Check Step 3: Final Conc (mg/mL) = Ordered mg ÷ Total Volume (mL), and multiply by 1,000 for microgram/mL.'
              : 'Check Step 3: Verify whether further dilution is needed, the compatible diluent (NS/D5/WFI), Total Make-Up Vol = Dose ÷ Target Conc, and Diluent to Add = Total Vol − Drug Vol.');

        fbHeader.className = 'feedback-header';
        document.getElementById('feedback-title').textContent = `Calculation Discrepancy — Attempt ${res.s23Attempts} of ${MAX_ATTEMPTS} (${remaining} ${remaining === 1 ? 'chance' : 'chances'} left)`;
        document.getElementById('feedback-subtitle').textContent = 'Review which step needs adjustment and recalculate';
        document.getElementById('feedback-score-pill').textContent = `Calc: ${res.s23Attempts} / 3`;

        fbRows.innerHTML = `
          <div class="fb-row ${step2Ok ? 'ok' : 'err'}">
            <span class="fb-badge ${step2Ok ? 'ok' : 'err'}">STEP 2</span>
            <div>${s2Hint}</div>
          </div>
          <div class="fb-row ${step3Ok ? 'ok' : 'err'}">
            <span class="fb-badge ${step3Ok ? 'ok' : 'err'}">STEP 3</span>
            <div>${s3Hint}</div>
          </div>
        `;
        fbCard.style.display = 'block';
      } else {
        res.exhausted = true;
        res.summaryText = `${DRUG_GUIDELINES[item.drugId].name} — Failed Step 2 & 3 after 3/3 attempts`;
        setBtnDisabled('submit-calc-btn', true);
        renderQuestionPills();
        updateScoreBadge();
        revealClinicalFullAnswer(item, 'Step 2 & Step 3: Preparation & Dilution');
      }
    }

    // =========================================================================
    // 9. CLOUD GOOGLE SHEETS SUBMISSION & LOCAL LOGGING
    // =========================================================================
    function recordAndSyncAssessment(payload) {
      // 1. Always save backup to browser localStorage
      try {
        const key = 'tmh_nicu_iv_assessment_logs';
        const existing = JSON.parse(localStorage.getItem(key) || '[]');
        existing.push(payload);
        localStorage.setItem(key, JSON.stringify(existing));
        document.getElementById('local-attempt-counter').textContent = `This Device Attempts: ${existing.length}`;
      } catch (e) {
        // Ignore storage quota issues
      }

      // 2. If GOOGLE_SHEET_WEBHOOK_URL is configured, POST result to Google Sheets
      const syncBar = document.getElementById('sync-status-bar');
      const syncText = document.getElementById('sync-status-text');

      if (!GOOGLE_SHEET_WEBHOOK_URL || !GOOGLE_SHEET_WEBHOOK_URL.startsWith('http')) {
        syncBar.className = 'sync-status-bar local-only';
        syncText.textContent = 'ℹ️ Standalone Mode: Paste your Google Apps Script Web App URL in GOOGLE_SHEET_WEBHOOK_URL to auto-record scores to Google Sheets.';
        return;
      }

      syncBar.className = 'sync-status-bar';
      syncText.textContent = '⏳ Recording assessment result to Ward Google Sheet...';

      fetch(GOOGLE_SHEET_WEBHOOK_URL, {
        method: 'POST',
        mode: 'no-cors',
        headers: {
          'Content-Type': 'text/plain;charset=utf-8'
        },
        body: JSON.stringify(payload)
      })
        .then(() => {
          syncBar.className = 'sync-status-bar synced';
          syncText.textContent = `✅ Result automatically submitted to Ward Google Sheet for "${payload.nurseName}" (${payload.score}/15 — ${payload.status}).`;
        })
        .catch(() => {
          syncBar.className = 'sync-status-bar local-only';
          syncText.textContent = '⚠️ Network offline — Please click "Print Result" or screenshot this sheet to submit your score.';
        });
    }

    function showRoundSummary(isTimeUp = false) {
      appState.roundCompleted = true;
      if (appState.timerInterval) clearInterval(appState.timerInterval);

      const summaryCard = document.getElementById('summary-card');
      const totalPassed = appState.results.filter(r => r.passed).length;
      const pct = Math.round((totalPassed / 15) * 100);
      const isCompetent = totalPassed === 15;

      const headerName = document.getElementById('header-trainee-name').value.trim() || 'Anonymous Nurse';
      const reportNameInput = document.getElementById('report-trainee-name');
      reportNameInput.value = headerName;

      const now = new Date();
      const timestampStr = now.toLocaleString('en-HK', {
        year: 'numeric',
        month: 'short',
        day: '2-digit',
        hour: '2-digit',
        minute: '2-digit'
      });
      document.getElementById('report-date-val').textContent = timestampStr;

      const usedSecs = TOTAL_TIME_SECONDS - appState.secondsRemaining;
      const timeUsedStr = isTimeUp
        ? '30:00 (Time Limit Reached)'
        : `${formatTime(usedSecs)} / 30:00`;
      document.getElementById('report-time-val').textContent = timeUsedStr;

      const totalEl = document.getElementById('report-total-val');
      totalEl.textContent = `${totalPassed} / 15 (${pct}%) — ${isCompetent ? 'PASSED' : 'NOT PASSED'}`;
      totalEl.style.color = isCompetent ? '#0f766e' : '#b91c1c';

      document.getElementById('summary-subtitle').textContent = isTimeUp
        ? 'Time Limit Expired — Passing Rate Requirement is 100% (15 / 15)'
        : `Passing Rate Requirement: 100% (15 / 15) — ${isCompetent ? 'Competency Achieved' : '100% Required to Pass'}`;

      const countPassedInRange = (start, end) => {
        let count = 0;
        for (let i = start; i <= end; i++) {
          if (appState.results[i] && appState.results[i].passed) count++;
        }
        return count;
      };

      const d1 = countPassedInRange(0, 3);
      const d2 = countPassedInRange(4, 4);
      const d3 = countPassedInRange(5, 10);
      const d4 = countPassedInRange(11, 14);

      document.getElementById('domain-breakdown').innerHTML = `
        <div class="domain-box">
          <div class="domain-box-title">Q1–Q4: Unit Conversion</div>
          <div class="domain-box-score">${d1} / 4</div>
        </div>
        <div class="domain-box">
          <div class="domain-box-title">Q5: Dextrose Solution Mix</div>
          <div class="domain-box-score">${d2} / 1</div>
        </div>
        <div class="domain-box">
          <div class="domain-box-title">Q6–Q11: Intermittent IV Meds</div>
          <div class="domain-box-score">${d3} / 6</div>
        </div>
        <div class="domain-box">
          <div class="domain-box-title">Q12–Q15: Continuous Infusions</div>
          <div class="domain-box-score">${d4} / 4</div>
        </div>
      `;

      const summaryListEl = document.getElementById('summary-list');
      summaryListEl.innerHTML = '';
      const itemizedLog = [];

      appState.round.forEach((item, idx) => {
        const res = appState.results[idx];
        let qTitle = '';
        if (item.type === 'unit_conversion') {
          qTitle = `Unit Conversion — ${item.subcat}`;
        } else if (item.type === 'dextrose_mix') {
          qTitle = `Dextrose Mix — ${item.subcat}`;
        } else {
          const drugName = DRUG_GUIDELINES[item.drugId] ? DRUG_GUIDELINES[item.drugId].name : item.drugId;
          qTitle = `${drugName} (${item.isCompliant ? 'Compliant Order' : 'Discrepant Order'})`;
        }

        const badgeClass = res.passed ? 'ok' : 'err';
        const badgeText = res.passed ? 'PASS' : (res.attempted ? 'FAIL' : 'UNATTEMPTED');
        itemizedLog.push(`Q${idx + 1}[${badgeText}]: ${qTitle}`);

        const rowDiv = document.createElement('div');
        rowDiv.className = 'summary-item';
        rowDiv.innerHTML = `
          <div>
            <strong>Q${idx + 1}:</strong> ${qTitle}<br>
            <span style="color:#475569; font-size:11.5px;">${res.summaryText}</span>
          </div>
          <span class="fb-badge ${badgeClass}">${badgeText}</span>
        `;
        summaryListEl.appendChild(rowDiv);
      });

      // Automatically submit result once per completed round
      if (!appState.resultSubmittedToCloud) {
        appState.resultSubmittedToCloud = true;
        recordAndSyncAssessment({
          timestamp: timestampStr,
          nurseName: headerName,
          score: totalPassed,
          totalQuestions: 15,
          percentage: `${pct}%`,
          status: isCompetent ? 'PASSED' : 'NOT PASSED',
          timeUsed: timeUsedStr,
          unitConversionScore: `${d1}/4`,
          dextroseMixScore: `${d2}/1`,
          intermittentIvScore: `${d3}/6`,
          continuousInfusionScore: `${d4}/4`,
          itemizedDetails: itemizedLog.join(' | ')
        });
      }

      summaryCard.style.display = 'block';
      summaryCard.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    // =========================================================================
    // 10. UI EVENT LISTENERS & INITIALIZATION
    // =========================================================================
    function syncTraineeNameInputs(sourceVal) {
      const ids = ['header-trainee-name', 'intro-trainee-name', 'report-trainee-name'];
      ids.forEach(id => {
        const el = document.getElementById(id);
        if (el && el.value !== sourceVal) {
          el.value = sourceVal;
        }
      });
    }

    function updateLiveDextroseTotal() {
      const hVal = parseFloat(document.getElementById('in-dex-high-vol').value);
      const lVal = parseFloat(document.getElementById('in-dex-low-vol').value);
      const badge = document.getElementById('dex-live-total');
      if (!isNaN(hVal) && !isNaN(lVal)) {
        badge.textContent = `${(hVal + lVal).toFixed(1)} mL`;
      } else {
        badge.textContent = '— mL';
      }
    }

    function updateLiveDilutionConc() {
      const item = appState.round[appState.currentIdx];
      const badge = document.getElementById('live-conc-badge');
      if (!item || item.type !== 'intermittent') {
        badge.textContent = '— mg/mL';
        return;
      }
      const targetSafe = item.isCompliant ? item.safe : item.correctedSafe;
      const totalVol = parseFloat(document.getElementById('in-total-vol').value);
      if (targetSafe && !isNaN(totalVol) && totalVol > 0) {
        const unit = targetSafe.doseUnit || 'mg';
        const conc = targetSafe.doseMg / totalVol;
        badge.textContent = `${conc.toFixed(2)} ${unit}/mL`;
      } else {
        badge.textContent = '— mg/mL';
      }
    }

    ['header-trainee-name', 'intro-trainee-name', 'report-trainee-name'].forEach(id => {
      document.getElementById(id).addEventListener('input', e => {
        syncTraineeNameInputs(e.target.value);
      });
    });

    document.getElementById('start-quiz-btn').addEventListener('click', () => {
      startAssessment();
    });

    document.getElementById('intro-trainee-name').addEventListener('keydown', e => {
      if (e.key === 'Enter') startAssessment();
    });

    document.getElementById('new-round-btn').addEventListener('click', () => {
      buildRound(false);
    });

    document.getElementById('summary-restart-btn').addEventListener('click', () => {
      buildRound(false);
    });

    document.getElementById('print-report-btn').addEventListener('click', () => {
      window.print();
    });

    document.getElementById('check-uc-btn').addEventListener('click', handleCheckUnitConversion);
    document.getElementById('in-uc-answer').addEventListener('keydown', e => {
      if (e.key === 'Enter') handleCheckUnitConversion();
    });

    document.getElementById('check-dex-btn').addEventListener('click', handleCheckDextroseMix);
    document.getElementById('in-dex-high-vol').addEventListener('input', updateLiveDextroseTotal);
    document.getElementById('in-dex-low-vol').addEventListener('input', updateLiveDextroseTotal);
    document.getElementById('in-dex-low-vol').addEventListener('keydown', e => {
      if (e.key === 'Enter') handleCheckDextroseMix();
    });

    document.querySelectorAll('input[name="s1-verdict"]').forEach(radio => {
      radio.addEventListener('change', e => {
        const isComp = e.target.value === 'compliant';
        document.getElementById('opt-compliant').classList.toggle('selected-ok', isComp);
        document.getElementById('opt-discrepant').classList.toggle('selected-err', !isComp);
        document.getElementById('discrepancy-box').classList.toggle('hidden', isComp);
      });
    });

    document.getElementById('check-s1-btn').addEventListener('click', handleCheckStep1);
    document.getElementById('show-corrected-btn').addEventListener('click', handleShowCorrectedOrder);

    document.querySelectorAll('input[name="s2-form"]').forEach(radio => {
      radio.addEventListener('change', e => {
        const isPowder = e.target.value === 'powder';
        document.getElementById('opt-powder').classList.toggle('selected-blue', isPowder);
        document.getElementById('opt-liquid').classList.toggle('selected-blue', !isPowder);
        document.getElementById('powder-inputs-box').classList.toggle('hidden', !isPowder);
      });
    });

    document.querySelectorAll('input[name="s2-inf-diluent"]').forEach(radio => {
      radio.addEventListener('change', e => {
        const map = {
          D5: 'opt-inf-d5',
          NS: 'opt-inf-ns',
          D10: 'opt-inf-d10',
          WFI: 'opt-inf-wfi'
        };
        Object.entries(map).forEach(([val, optId]) => {
          document.getElementById(optId).classList.toggle('selected-blue', e.target.value === val);
        });
      });
    });

    document.querySelectorAll('input[name="s3-dilute"]').forEach(radio => {
      radio.addEventListener('change', e => {
        const needsDil = e.target.value === 'yes';
        document.getElementById('opt-dilute-yes').classList.toggle('selected-blue', needsDil);
        document.getElementById('opt-dilute-no').classList.toggle('selected-blue', !needsDil);
        document.getElementById('dilution-inputs-box').classList.toggle('hidden', !needsDil);
      });
    });

    document.querySelectorAll('input[name="s3-diluent"]').forEach(radio => {
      radio.addEventListener('change', e => {
        const map = {
          NS: 'opt-s3-ns',
          D5: 'opt-s3-d5',
          WFI: 'opt-s3-wfi'
        };
        Object.entries(map).forEach(([val, optId]) => {
          document.getElementById(optId).classList.toggle('selected-blue', e.target.value === val);
        });
      });
    });

    document.getElementById('in-total-vol').addEventListener('input', updateLiveDilutionConc);

    document.getElementById('clear-btn').addEventListener('click', () => {
      const item = appState.round[appState.currentIdx];
      const res = appState.results[appState.currentIdx];
      if (item && (item.type === 'unit_conversion' || item.type === 'dextrose_mix')) {
        if (!res.passed && !res.exhausted) {
          document.getElementById('in-uc-answer').value = '';
          document.getElementById('in-dex-high-vol').value = '';
          document.getElementById('in-dex-low-vol').value = '';
          document.getElementById('dex-live-total').textContent = '— mL';
          hideValidation();
        }
        return;
      }
      if (!res.passed && !res.exhausted) {
        renderCurrentQuestion();
      }
    });

    document.getElementById('submit-calc-btn').addEventListener('click', handleCheckStep2And3);

    document.getElementById('next-btn').addEventListener('click', () => {
      if (appState.currentIdx < 14) {
        appState.currentIdx += 1;
        renderCurrentQuestion();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      } else {
        showRoundSummary(false);
      }
    });

    window.addEventListener('DOMContentLoaded', () => {
      buildRound(false);
    });
  </script>
</body>
</html>
