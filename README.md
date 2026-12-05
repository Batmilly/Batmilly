 <!-- HEADER ASTRONÔMICO -->
<div align="center">
  <svg width="100%" height="220" viewBox="0 0 900 220" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <!-- Fundo espacial profundo -->
      <radialGradient id="spaceBg" cx="50%" cy="40%" r="70%">
        <stop offset="0%" stop-color="#1b1446"/>
        <stop offset="55%" stop-color="#0b091c"/>
        <stop offset="100%" stop-color="#04030a"/>
      </radialGradient>

      <!-- Efeito 3D da Lua com iluminação lateral e crateras -->
      <radialGradient id="moon3D" cx="32%" cy="28%" r="72%">
        <stop offset="0%" stop-color="#fffdf5"/>
        <stop offset="45%" stop-color="#d8d3c5"/>
        <stop offset="82%" stop-color="#7c776c"/>
        <stop offset="100%" stop-color="#2c2a26"/>
      </radialGradient>

      <!-- Glow ao redor da Lua -->
      <filter id="moonGlow" x="-40%" y="-40%" width="180%" height="180%">
        <feGaussianBlur stdDeviation="10" result="blur"/>
        <feMerge>
          <feMergeNode in="blur"/>
          <feMergeNode in="SourceGraphic"/>
        </feMerge>
      </filter>

      <!-- Brilho 3D das estrelas -->
      <radialGradient id="starGlow" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="#ffffff" stop-opacity="1"/>
        <stop offset="40%" stop-color="#9bd0ff" stop-opacity="0.7"/>
        <stop offset="100%" stop-color="#9bd0ff" stop-opacity="0"/>
      </radialGradient>
    </defs>

    <!-- Céu noturno -->
    <rect width="900" height="220" rx="16" fill="url(#spaceBg)"/>

    <!-- Órbitas elípticas em perspectiva 3D -->
    <ellipse cx="450" cy="115" rx="340" ry="62" fill="none" stroke="#6c63ff" stroke-opacity="0.22" stroke-width="1.2" stroke-dasharray="6 6"/>
    <ellipse cx="450" cy="115" rx="220" ry="38" fill="none" stroke="#a5b4fc" stroke-opacity="0.25" stroke-width="1"/>

    <!-- Estrelas cintilantes com profundidade -->
    <circle cx="95" cy="45" r="2.2" fill="#fff">
      <animate attributeName="opacity" values="0.2;1;0.2" dur="2.6s" repeatCount="indefinite"/>
    </circle>
    <circle cx="170" cy="155" r="1.6" fill="#bae6fd">
      <animate attributeName="opacity" values="1;0.25;1" dur="3.4s" repeatCount="indefinite"/>
    </circle>
    <circle cx="265" cy="52" r="2" fill="#fef08a">
      <animate attributeName="opacity" values="0.3;1;0.3" dur="2.1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="640" cy="48" r="2.2" fill="#fff">
      <animate attributeName="opacity" values="0.9;0.2;0.9" dur="3.1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="745" cy="160" r="1.8" fill="#c4b5fd">
      <animate attributeName="opacity" values="0.25;1;0.25" dur="2.8s" repeatCount="indefinite"/>
    </circle>
    <circle cx="820" cy="68" r="2.4" fill="#fff">
      <animate attributeName="opacity" values="1;0.3;1" dur="2.3s" repeatCount="indefinite"/>
    </circle>

    <!-- Estrela 3D em destaque (esquerda) -->
    <g transform="translate(215, 110)">
      <circle cx="0" cy="0" r="22" fill="url(#starGlow)">
        <animate attributeName="r" values="18;26;18" dur="3s" repeatCount="indefinite"/>
      </circle>
      <polygon points="0,-14 3.8,-3.8 14,0 3.8,3.8 0,14 -3.8,3.8 -14,0 -3.8,-3.8" fill="#ffffff">
        <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="18s" repeatCount="indefinite"/>
      </polygon>
    </g>

    <!-- Lua 3D flutuante com crateras -->
    <g filter="url(#moonGlow)">
      <g transform="translate(450, 110)">
        <animateTransform attributeName="transform" type="translate" values="450,110; 450,102; 450,110" dur="5s" repeatCount="indefinite" additive="sum"/>
        <circle cx="0" cy="0" r="56" fill="url(#moon3D)"/>
        <!-- Crateras com sombra e relevo -->
        <ellipse cx="-18" cy="-14" rx="11" ry="8" fill="#5e594f" opacity="0.55"/>
        <ellipse cx="-17" cy="-13" rx="9" ry="6.5" fill="#47433b" opacity="0.45"/>
        <ellipse cx="16" cy="12" rx="14" ry="10" fill="#5e594f" opacity="0.5"/>
        <ellipse cx="8" cy="24" rx="7" ry="5" fill="#47433b" opacity="0.45"/>
        <ellipse cx="20" cy="-18" rx="6" ry="4.5" fill="#5e594f" opacity="0.4"/>
      </g>
    </g>

    <!-- Estrela
