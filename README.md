## Hi there 👋

<svg width="320" height="100" viewBox="0 0 320 100" xmlns="http://www.w3.org/2000/svg">
  <!-- Dark OLED background -->
  <rect width="320" height="100" fill="#050505"/>

  <!-- Panel with subtle green tint -->
  <rect x="20" y="10" width="280" height="80" rx="8" ry="8"
        fill="#0f0f0f" stroke="#00ff88" stroke-width="1.5" opacity="0.9"/>

  <!-- Glow filter for that OLED neon effect -->
  <filter id="glow">
    <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
    <feMerge>
      <feMergeNode in="coloredBlur"/>
      <feMergeNode in="SourceGraphic"/>
    </feMerge>
  </filter>

  <!-- Main text -->
  <text x="50%" y="55%" font-family=" 'Orbitron', 'Digital-7', monospace"
        font-size="52" fill="#00ff88" stroke="none"
        text-anchor="middle" dominant-baseline="middle"
        filter="url(#glow)">
    Ijah9
  </text>

  <!-- Low‑key pixel‑strip accent at the bottom -->
  <g fill="#00ff88">
    <rect x="30" y="90" width="260" height="2" rx="1" ry="1"/>
    <rect x="50" y="92" width="60" height="2"/>
    <rect x="130" y="92" width="60" height="2"/>
    <rect x="210" y="92" width="60" height="2"/>
  </g>
</svg>
