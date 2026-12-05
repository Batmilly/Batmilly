<!-- BANNER 3D: LUA E ESTRELAS -->
<div align="center">
  <svg width="100%" height="230" viewBox="0 0 900 230" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <radialGradient id="cosmosGrad" cx="50%" cy="35%" r="75%">
        <stop offset="0%" stop-color="#1e164d"/>
        <stop offset="55%" stop-color="#0a0818"/>
        <stop offset="100%" stop-color="#030207"/>
      </radialGradient>

      <!-- Esfera 3D da Lua com luz direcional e sombra profunda -->
      <radialGradient id="moonSphere3D" cx="30%" cy="26%" r="74%">
        <stop offset="0%" stop-color="#fffef8"/>
        <stop offset="42%" stop-color="#ddd7c7"/>
        <stop offset="78%" stop-color="#757064"/>
        <stop offset="100%" stop-color="#1e1c18"/>
      </radialGradient>

      <!-- Brilho atmosférico suave -->
      <filter id="softGlow" x="-40%" y="-40%" width="180%" height="180%">
        <feGaussianBlur stdDeviation="9" result="blur"/>
        <feMerge>
          <feMergeNode in="blur"/>
          <feMergeNode in="SourceGraphic"/>
        </feMerge>
      </filter>

      <!-- Halo de estrela 3D -->
      <radialGradient id="starAura" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="#ffffff" stop-opacity="1"/>
        <stop offset="35%" stop-color="#93c5fd" stop-opacity="0.75"/>
        <stop offset="100%" stop-color="#93c5fd" stop-opacity="0"/>
      </radialGradient>
    </defs>

    <rect width="900" height="230" rx="16" fill="url(#cosmosGrad)"/>

    <!-- Anéis de profundidade 3D -->
    <ellipse cx="450" cy="118" rx="355" ry="64" fill="none" stroke="#818cf8" stroke-opacity="0.2" stroke-width="1.2" stroke-dasharray="5 7"/>
    <ellipse cx="450" cy="118" rx="245" ry="42" fill="none" stroke="#c4b5fd" stroke-opacity="0.22" stroke-width="1"/>

    <!-- Campo de estrelas cintilantes -->
    <circle cx="80" cy="42" r="2" fill="#fff">
      <animate attributeName="opacity" values="0.2;1;0.2" dur="2.5s" repeatCount="indefinite"/>
    </circle>
    <circle cx="145" cy="168" r="1.5" fill="#bae6fd">
      <animate attributeName="opacity" values="1;0.2;1" dur="3.2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="310" cy="46" r="1.8" fill="#fef08a">
      <animate attributeName="opacity" values="0.3;1;0.3" dur="2.2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="585" cy="44" r="2" fill="#fff">
      <animate attributeName="opacity" values="0.9;0.25;0.9" dur="3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="760" cy="166" r="1.7" fill="#ddd6fe">
      <animate attributeName="opacity" values="0.2;1;0.2" dur="2.7s" repeatCount="indefinite"/>
    </circle>
    <circle cx="825" cy="58" r="2.2" fill="#fff">
      <animate attributeName="opacity" values="1;0.3;1" dur="2.4s" repeatCount="indefinite"/>
    </circle>

    <!-- Estrela 3D giratória à esquerda -->
    <g transform="translate(215, 114)">
      <circle cx="0" cy="0" r="24" fill="url(#starAura)">
        <animate attributeName="r" values="18;28;18" dur="3.2s" repeatCount="indefinite"/>
      </circle>
      <polygon points="0,-15 4,-4 15,0 4,4 0,15 -4,4 -15,0 -4,-4" fill="#ffffff">
        <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="16s" repeatCount="indefinite"/>
      </polygon>
    </g>

    <!-- Lua 3D com flutuação e crateras em relevo -->
    <g filter="url(#softGlow)">
      <g transform="translate(450, 112)">
        <animateTransform attributeName="transform" type="translate" values="450,112; 450,103; 450,112" dur="5.2s" repeatCount="indefinite" additive="sum"/>
        <circle cx="0" cy="0" r="58" fill="url(#moonSphere3D)"/>

        <!-- Crateras com profundidade -->
        <ellipse cx="-19" cy="-15" rx="12" ry="8.5" fill="#4f4a40" opacity="0.6"/>
        <ellipse cx="-18" cy="-14" rx="9.5" ry="6.5" fill="#36322b" opacity="0.5"/>
        <ellipse cx="17" cy="11" rx="15" ry="10.5" fill="#4f4a40" opacity="0.55"/>
        <ellipse cx="18" cy="12" rx="11.5" ry="8" fill="#36322b" opacity="0.45"/>
        <ellipse cx="9" cy="25" rx="7.5" ry="5.5" fill="#4f4a40" opacity="0.5"/>
        <ellipse cx="21" cy="-19" rx="6.5" ry="4.5" fill="#4f4a40" opacity="0.45"/>
        <ellipse cx="-26" cy="14" rx="6" ry="4.2" fill="#4f4a40" opacity="0.4"/>
      </g>
    </g>

    <!-- Estrela 3D giratória à direita -->
    <g transform="translate(685, 114)">
      <circle cx="0" cy="0" r="22" fill="url(#starAura)">
        <animate attributeName="r" values="16;25;16" dur="3.6s" repeatCount="indefinite"/>
      </circle>
      <polygon points="0,-13 3.5,-3.5 13,0 3.5,3.5 0,13 -3.5,3.5 -13,0 -3.5,-3.5" fill="#fde68a">
        <animateTransform attributeName="transform" type="rotate" from="360" to="0" dur="20s" repeatCount="indefinite"/>
      </polygon>
    </g>

    <text x="450" y="198" text-anchor="middle" fill="#f8fafc" font-family="Georgia, 'Times New Roman', serif" font-size="27" letter-spacing="5">
      AGATHA • ASTRONOMIA
    </text>
  </svg>
</div>

---

### 🔭 Sobre Mim

Sou **Agatha**, apaixonada por **astronomia** — especialmente luas, crateras, estrelas e mecânica celeste — e em constante evolução como desenvolvedora.

* 🌑 **Universo:** Exploração visual de corpos celestes, fases da lua e estrelas.
* 💻 **Estudando agora:** **Java**, **Java Spring**, **HTML** e **CSS**.
* 🚀 **Foco:** Construir aplicações bem estruturadas com identidade inspirada no cosmos.

---

### 🪐 Tecnologias em Estudo

<div align="center">

![Java](https://img.shields.io/badge/Java-0A0818?style=for-the-badge&logo=openjdk&logoColor=FBBF24)
![Spring](https://img.shields.io/badge/Java_Spring-0A0818?style=for-the-badge&logo=spring&logoColor=86EFAC)
![HTML5](https://img.shields.io/badge/HTML5-0A0818?style=for-the-badge&logo=html5&logoColor=93C5FD)
![CSS3](https://img.shields.io/badge/CSS3-0A0818?style=for-the-badge&logo=css3&logoColor=C4B5FD)

</div>

---

### ✨ Órbita & Estrelas em 3D

<div align="center">
  <svg width="100%" height="190" viewBox="0 0 900 190" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <radialGradient id="orbitBg" cx="50%" cy="50%" r="70%">
        <stop offset="0%" stop-color="#17113b"/>
        <stop offset="100%" stop-color="#06050f"/>
      </radialGradient>
      <radialGradient id="starCore3D" cx="35%" cy="35%" r="65%">
        <stop offset="0%" stop-color="#ffffff"/>
        <stop offset="45%" stop-color="#fde047"/>
        <stop offset="85%" stop-color="#f59e0b"/>
        <stop offset="100%" stop-color="#9a3412"/>
      </radialGradient>
      <radialGradient id="miniMoon3D" cx="30%" cy="30%" r="70%">
        <stop offset="0%" stop-color="#f8fafc"/>
        <stop offset="55%" stop-color="#94a3b8"/>
        <stop offset="100%" stop-color="#1e293b"/>
      </radialGradient>
    </defs>

    <rect width="900" height="190" rx="16" fill="url(#orbitBg)"/>

    <!-- Órbita inclinada em perspectiva 3D -->
    <ellipse cx="450" cy="95" rx="260" ry="52" fill="none" stroke="#a5b4fc" stroke-opacity="0.35" stroke-width="1.5" stroke-dasharray="4 6"/>

    <!-- Estrela central com efeito 3D -->
    <circle cx="450" cy="95" r="26" fill="url(#starCore3D)">
      <animate attributeName="r" values="24;28;24" dur="3s" repeatCount="indefinite"/>
    </circle>

    <!-- Lua 3D orbitando ao redor da estrela -->
    <g>
      <circle cx="0" cy="0" r="14" fill="url(#miniMoon3D)">
        <animateMotion dur="9s" repeatCount="indefinite" path="M 450,43 A 260,52 0 1,1 449.9,43 Z"/>
      </circle>
    </g>

    <!-- Estrelas de fundo -->
    <circle cx="120" cy="40" r="1.8" fill="#fff" opacity="0.8"/>
    <circle cx="230" cy="150" r="1.5" fill="#93c5fd" opacity="0.8"/>
    <circle cx="670" cy="38" r="1.8" fill="#fde68a" opacity="0.85"/>
    <circle cx="780" cy="145" r="1.6" fill="#fff" opacity="0.75"/>
  </svg>
</div>

<div align="center">
  <sub>✦ Agatha • Astronomia, Java, Spring, HTML & CSS ✦</sub>
</div>
