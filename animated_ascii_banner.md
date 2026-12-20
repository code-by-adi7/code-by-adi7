<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 820 190" width="100%" height="190">
  <defs>
    <style>
      .bg { fill: #0d1117; stroke: #21262d; stroke-width: 1.5; rx: 10; }
      .mono { font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace; }
      .prompt { fill: #58a6ff; font-size: 13px; }
      .sub { fill: #8b949e; font-size: 13px; }
      .ascii {
        fill: #00f5d4;
        font-size: 14px;
        font-weight: 700;
        white-space: pre;
        opacity: 0;
        animation: lineIn 0.35s ease-out forwards, glow 3.5s ease-in-out infinite alternate;
      }
      .l1 { animation-delay: 0.2s, 1.5s; }
      .l2 { animation-delay: 0.45s, 1.6s; }
      .l3 { animation-delay: 0.7s, 1.7s; }
      .l4 { animation-delay: 0.95s, 1.8s; }
      .status {
        fill: #c9d1d9;
        font-size: 13px;
        opacity: 0;
        animation: fadeIn 0.5s ease-out 1.35s forwards;
      }
      .cursor {
        fill: #00f5d4;
        animation: blink 1s step-end infinite;
      }
      .scanline {
        fill: rgba(0, 245, 212, 0.04);
        animation: scan 4s linear infinite;
      }
      @keyframes lineIn {
        from { opacity: 0; transform: translateX(-8px); }
        to   { opacity: 1; transform: translateX(0); }
      }
      @keyframes fadeIn {
        to { opacity: 1; }
      }
      @keyframes blink {
        0%, 50% { opacity: 1; }
        51%, 100% { opacity: 0; }
      }
      @keyframes glow {
        0%   { fill: #00f5d4; }
        50%  { fill: #58a6ff; }
        100% { fill: #7ee787; }
      }
      @keyframes scan {
        0%   { transform: translateY(0px); }
        100% { transform: translateY(190px); }
      }
    </style>
  </defs>

  <rect class="bg" x="1" y="1" width="818" height="188" rx="10" />
  <rect class="scanline" x="2" y="0" width="816" height="18" />

  <!-- Terminal window dots -->
  <circle cx="24" cy="22" r="5" fill="#ff5f56" />
  <circle cx="42" cy="22" r="5" fill="#ffbd2e" />
  <circle cx="60" cy="22" r="5" fill="#27c93f" />
  <text x="80" y="26" class="mono sub">adi@terminal: ~/code-by-adi7</text>

  <!-- ASCII Art -->
  <text x="48" y="68"  class="mono ascii l1">   ___  ____  ____  ____     ____  _  _      __   ____  __  ____ </text>
  <text x="48" y="86"  class="mono ascii l2">  / __)/  _ \(  _ \(  __)___(  _ \( \/ )___ / _\ (  _ \(  )(__  )</text>
  <text x="48" y="104" class="mono ascii l3"> ( (__ (  O ))(_) )) _) (___)) _ ( )  /(___)    \ )(_) ))(   / / </text>
  <text x="48" y="122" class="mono ascii l4">  \___)\____/(____/(____)   (____/(__/     \_/\_/(____/(__) (_/  </text>

  <!-- Bottom prompt -->
  <text x="48" y="160" class="mono status">
    <tspan class="prompt">$ whoami</tspan>  // Adithya — building across web, systems &amp; AI
  </text>
  <rect class="cursor" x="498" y="148" width="8" height="15" />
</svg>