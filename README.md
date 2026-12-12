<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Verdant Horizon, Bio-Logic AI & Drip Irrigation | Nimai Virmani 7/A</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            forest: {
              950: '#05100b',
              900: '#0a1c14',
              800: '#112c20',
              700: '#183f2e',
              600: '#22563f',
            },
            emeraldGlow: '#34d399',
            amberAccent: '#fbbf24',
          },
          fontFamily: {
            serif: ['"Instrument Serif"', 'serif'],
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
        },
      },
    };
  </script>
  <style>
    body {
      background-color: #05100b;
      color: #ecfdf5;
      background-image:
        radial-gradient(circle at 12% 12%, rgba(52, 211, 153, 0.14) 0%, transparent 42%),
        radial-gradient(circle at 88% 25%, rgba(16, 185, 129, 0.11) 0%, transparent 48%),
        radial-gradient(circle at 50% 85%, rgba(251, 191, 36, 0.08) 0%, transparent 45%);
      overflow-x: hidden;
    }
    .glass-panel {
      background: linear-gradient(145deg, rgba(17, 44, 32, 0.62), rgba(10, 28, 20, 0.78));
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(52, 211, 153, 0.24);
      box-shadow: 0 20px 50px -15px rgba(0, 0, 0, 0.7), inset 0 1px 0 rgba(255, 255, 255, 0.06);
    }
    .glass-card {
      background: linear-gradient(160deg, rgba(14, 36, 26, 0.85), rgba(8, 22, 16, 0.92));
      backdrop-filter: blur(12px);
      border: 1px solid rgba(52, 211, 153, 0.18);
      transition: all 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .glass-card:hover {
      border-color: rgba(52, 211, 153, 0.55);
      transform: translateY(-4px);
      box-shadow: 0 16px 35px -10px rgba(0, 0, 0, 0.75), 0 0 25px rgba(52, 211, 153, 0.16);
    }
    .hero-gradient-text {
      background: linear-gradient(135deg, #6ee7b7 0%, #34d399 45%, #fde68a 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .map-zone {
      cursor: pointer;
      transition: all 0.3s ease;
    }
    .map-zone:hover, .map-zone.active {
      filter: drop-shadow(0 0 16px rgba(52, 211, 153, 0.8));
      stroke: #34d399;
      stroke-width: 2.8px;
    }
    body.presentation-mode {
      font-size: 112%;
    }
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #05100b;
    }
    ::-webkit-scrollbar-thumb {
      background: #183f2e;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #34d399;
    }
    @keyframes pulse-ring {
      0% { transform: scale(0.95); opacity: 0.85; }
      70% { transform: scale(1.45); opacity: 0; }
      100% { transform: scale(1.45); opacity: 0; }
    }
    .pulse-dot::before {
      content: '';
      position: absolute;
      inset: -4px;
      border-radius: 9999px;
      background: #34d399;
      animation: pulse-ring 2s infinite;
    }
    @keyframes float-spore {
      0%, 100% { transform: translateY(0px) translateX(0px); opacity: 0.25; }
      50% { transform: translateY(-22px) translateX(12px); opacity: 0.75; }
    }
    .spore {
      position: fixed;
      border-radius: 9999px;
      background: radial-gradient(circle, #6ee7b7, transparent);
      pointer-events: none;
      z-index: 0;
      animation: float-spore 7s ease-in-out infinite;
    }
    input[type=range] {
      accent-color: #34d399;
    }
  </style>
</head>
<body class="font-sans antialiased selection:bg-emerald-400 selection:text-forest-950 relative">

  <!-- Ambient Floating Botanical Spores -->
  <div class="spore w-2.5 h-2.5 top-28 left-12" style="animation-delay: 0s;"></div>
  <div class="spore w-3 h-3 top-64 right-20" style="animation-delay: 1.8s;"></div>
  <div class="spore w-2 h-2 bottom-40 left-1/4" style="animation-delay: 3.2s;"></div>
  <div class="spore w-3 h-3 bottom-24 right-1/3" style="animation-delay: 4.5s;"></div>

  <!-- Top Welcome & Credit Strip -->
  <div class="relative z-40 bg-gradient-to-r from-forest-900 via-emerald-950 to-forest-900 border-b border-emerald-400/30 px-4 py-2 text-xs">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2 text-emerald-100 font-medium">
        <span class="px-2.5 py-0.5 rounded-full bg-emerald-400/20 border border-emerald-400/30 text-emerald-300 font-mono text-[11px]">WELCOME</span>
        <span>Parents can view website — Path: <code class="text-emerald-300">verdant_horizon_complete.html</code></span>
      </div>
      <div class="font-mono text-amber-300 font-semibold tracking-wide bg-forest-950/90 px-3.5 py-1 rounded-full border border-amber-400/40 shadow-sm">
        Made by Nimai Virmani &bull; 7/A
      </div>
    </div>
  </div>

  <!-- Top Navigation -->
  <header class="sticky top-0 z-40 glass-panel border-b border-emerald-500/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-2">
      <a href="#overview" class="flex items-center gap-3 group shrink-0">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-400 via-teal-400 to-amber-300 flex items-center justify-center text-forest-950 font-bold shadow-lg shadow-emerald-500/25 group-hover:scale-105 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v18m0-18c-4.5 2-7 6-7 10.5C5 17.5 8 20 12 20m0-17c4.5 2 7 6 7 10.5 0 4-3 6.5-7 6.5" />
          </svg>
        </div>
        <div>
          <span class="font-serif text-xl sm:text-2xl tracking-wide text-white block leading-none">Verdant Horizon</span>
          <span class="text-[10px] font-mono uppercase tracking-widest text-emerald-400">Park &bull; Bio-Logic AI &bull; Drip Model</span>
        </div>
      </a>

      <nav class="hidden xl:flex items-center gap-5 text-xs font-medium text-emerald-100/85">
        <a href="#overview" class="hover:text-emerald-300 transition">1. Biome Map</a>
        <a href="#encyclopedia" class="hover:text-emerald-300 transition">2. Species</a>
        <a href="#simulator" class="hover:text-emerald-300 transition">3. Impact Lab</a>
        <a href="#telemetry" class="hover:text-emerald-300 transition">4. Telemetry</a>
        <a href="#biologic-hub" class="hover:text-emerald-300 transition">5. Bio-Logic AI</a>
        <a href="#quiz-section" class="hover:text-emerald-300 transition">6. Quiz</a>
        <a href="#drip-irrigation" class="text-amber-300 hover:text-amber-200 transition">7. Drip Model</a>
      </nav>

      <div class="flex items-center gap-2">
        <button id="audio-btn" onclick="toggleForestAudio()" class="px-3 py-1.5 rounded-xl bg-forest-900/90 hover:bg-forest-800 border border-emerald-500/25 text-xs font-mono text-emerald-300 transition flex items-center gap-1.5" title="Play synthesized forest soundscape">
          <span id="audio-icon">&#128263;</span>
          <span class="hidden sm:inline" id="audio-label">Bio-Audio: Off</span>
        </button>

        <button id="present-btn" onclick="togglePresentationMode()" class="px-3 py-1.5 rounded-xl bg-amber-400/15 hover:bg-amber-400/25 border border-amber-400/40 text-xs font-mono text-amber-300 transition flex items-center gap-1.5" title="Toggle Projector / Presentation Mode (Shortcut: P)">
          <span>&#128253;</span>
          <span class="hidden sm:inline">Present</span>
        </button>

        <button onclick="toggleBioLogicDrawer(true)" class="px-4 py-2 rounded-xl bg-gradient-to-r from-emerald-400 to-teal-300 hover:brightness-110 text-forest-950 font-bold text-xs transition shadow-lg shadow-emerald-500/25 flex items-center gap-1.5">
          <span>Ask Bio-Logic</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Presentation Slide Navigator Bar -->
  <div id="slide-bar" class="hidden sticky top-16 z-30 bg-forest-950/95 border-b border-amber-400/35 px-4 py-2">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2 text-xs font-mono">
      <div class="flex items-center gap-2 text-amber-300">
        <span class="px-2 py-0.5 rounded bg-amber-400/20">PROJECTOR MODE ACTIVE</span>
        <span id="slide-indicator" class="text-emerald-200">Slide 1 / 7: Park Overview &amp; Biome Map</span>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="prevSlide()" class="px-3 py-1 rounded-lg bg-forest-800 hover:bg-forest-700 text-white">&larr; Prev Slide</button>
        <button onclick="nextSlide()" class="px-3 py-1 rounded-lg bg-emerald-400 text-forest-950 font-semibold">Next Slide &rarr;</button>
        <button onclick="togglePresentationMode()" class="px-2.5 py-1 rounded-lg bg-red-500/20 text-red-300 hover:bg-red-500/30">Exit</button>
      </div>
    </div>
  </div>

  <main class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-20">

    <!-- SLIDE 1: HERO & INTERACTIVE PARK MAP -->
    <section id="overview" data-slide-title="Slide 1 / 7: Park Overview & Biome Map" class="space-y-8 pt-2">
      <div class="grid lg:grid-cols-12 gap-8 items-center">
        <div class="lg:col-span-5 space-y-5">
          <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-emerald-500/15 border border-emerald-400/30 text-emerald-300 text-xs font-mono">
            <span class="relative w-2 h-2 rounded-full bg-emerald-400 pulse-dot"></span>
            <span>420 HECTARES PROTECTED BIOSPHERE</span>
          </div>
          <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl leading-[1.06] text-white">
            Living Ecosystems Guided by <span class="italic hero-gradient-text">Bio-Logic AI</span>.
          </h1>
          <p class="text-emerald-100/85 text-sm sm:text-base leading-relaxed">
            Parents can view website anytime to explore our interactive digital twin of <strong>Verdant Horizon Biodiversity Park</strong>—plus our <strong>Drip Irrigation Model</strong> science showcase.
          </p>
          <div class="flex flex-wrap gap-3 pt-1">
            <a href="#biologic-hub" class="px-5 py-3 rounded-xl bg-gradient-to-r from-emerald-400 to-teal-300 hover:brightness-110 text-forest-950 font-bold text-sm transition shadow-lg shadow-emerald-500/20">
              Ask Bio-Logic Anything
            </a>
            <a href="#drip-irrigation" class="px-5 py-3 rounded-xl glass-card hover:bg-forest-800/70 text-amber-200 font-medium text-sm transition">
              Drip Irrigation Model
            </a>
          </div>

          <!-- Quick Park Stats -->
          <div class="grid grid-cols-3 gap-3 pt-4 border-t border-emerald-500/20">
            <div class="p-2.5 rounded-xl bg-forest-900/60 border border-emerald-500/15">
              <div class="font-serif text-2xl sm:text-3xl text-emerald-300">1,248</div>
              <div class="text-[11px] text-emerald-100/70">Cataloged Species</div>
            </div>
            <div class="p-2.5 rounded-xl bg-forest-900/60 border border-emerald-500/15">
              <div class="font-serif text-2xl sm:text-3xl text-amber-300">4 Zones</div>
              <div class="text-[11px] text-emerald-100/70">Micro-Climates</div>
            </div>
            <div class="p-2.5 rounded-xl bg-forest-900/60 border border-emerald-500/15">
              <div class="font-serif text-2xl sm:text-3xl text-cyan-300">98.4%</div>
              <div class="text-[11px] text-emerald-100/70">Canopy Health</div>
            </div>
          </div>
        </div>

        <!-- Interactive SVG Biome Map GUI -->
        <div class="lg:col-span-7 glass-panel rounded-3xl p-4 sm:p-6 shadow-2xl">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
            <div>
              <h2 class="text-sm font-semibold uppercase tracking-wider text-emerald-300 font-mono">Interactive Ecological Sector Map</h2>
              <p class="text-xs text-emerald-100/65">Tap any habitat zone to inspect live sensors and indicator species</p>
            </div>
            <div class="flex gap-1.5 text-[11px] font-mono">
              <span class="px-2.5 py-1 rounded-md bg-forest-950 border border-emerald-500/25 text-emerald-300">LIVE SENSORS: 32</span>
            </div>
          </div>

          <div class="grid md:grid-cols-12 gap-4 items-center">
            <!-- SVG Map -->
            <div class="md:col-span-7 bg-forest-950/95 rounded-2xl p-3 border border-emerald-500/20 relative overflow-hidden">
              <svg viewBox="0 0 400 320" class="w-full h-auto select-none">
                <defs>
                  <pattern id="grid" width="20" height="20" patternUnits="userSpaceOnUse">
                    <path d="M 20 0 L 0 0 0 20" fill="none" stroke="rgba(52,211,153,0.07)" stroke-width="1"/>
                  </pattern>
                </defs>
                <rect width="400" height="320" fill="url(#grid)" />

                <path id="zone-canopy" onclick="selectZone('canopy')"
                  class="map-zone active"
                  d="M 35,45 Q 115,20 190,55 Q 210,115 165,155 Q 90,165 40,125 Z"
                  fill="rgba(16, 185, 129, 0.3)" stroke="#10b981" stroke-width="1.5" />
                <text x="76" y="95" fill="#ecfdf5" font-size="11" font-weight="600" pointer-events="none">Canopy Rainforest</text>
                <text x="95" y="110" fill="#6ee7b7" font-size="9" font-family="monospace" pointer-events="none">SECTOR 01</text>

                <path id="zone-wetland" onclick="selectZone('wetland')"
                  class="map-zone"
                  d="M 210,50 Q 315,35 365,95 Q 355,165 275,170 Q 210,150 210,50 Z"
                  fill="rgba(6, 182, 212, 0.26)" stroke="#22d3ee" stroke-width="1.5" />
                <text x="248" y="105" fill="#ecfdf5" font-size="11" font-weight="600" pointer-events="none">Wetland Sanctuary</text>
                <text x="268" y="120" fill="#67e8f9" font-size="9" font-family="monospace" pointer-events="none">SECTOR 02</text>

                <path id="zone-meadow" onclick="selectZone('meadow')"
                  class="map-zone"
                  d="M 45,175 Q 130,170 185,205 Q 195,275 120,290 Q 45,275 45,175 Z"
                  fill="rgba(251, 191, 36, 0.24)" stroke="#fbbf24" stroke-width="1.5" />
                <text x="72" y="232" fill="#ecfdf5" font-size="11" font-weight="600" pointer-events="none">Pollinator Meadow</text>
                <text x="92" y="247" fill="#fde68a" font-size="9" font-family="monospace" pointer-events="none">SECTOR 03</text>

                <path id="zone-medicinal" onclick="selectZone('medicinal')"
                  class="map-zone"
                  d="M 205,190 Q 290,180 355,215 Q 350,285 265,295 Q 200,280 205,190 Z"
                  fill="rgba(167, 139, 250, 0.26)" stroke="#a78bfa" stroke-width="1.5" />
                <text x="234" y="238" fill="#ecfdf5" font-size="11" font-weight="600" pointer-events="none">Medicinal Flora</text>
                <text x="254" y="253" fill="#ddd6fe" font-size="9" font-family="monospace" pointer-events="none">SECTOR 04</text>

                <path d="M 110,115 Q 195,155 275,130 T 270,225 T 125,220 Z"
                  fill="none" stroke="rgba(255,255,255,0.45)" stroke-width="1.5" stroke-dasharray="4 4" pointer-events="none" />
              </svg>
            </div>

            <!-- Zone Inspector Readout -->
            <div id="zone-inspector" class="md:col-span-5 bg-forest-900/95 rounded-2xl p-4 border border-emerald-500/25 space-y-3">
              <div class="flex items-center justify-between">
                <span id="zone-badge" class="text-[11px] font-mono px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300">SECTOR 01</span>
                <span id="zone-temp" class="text-xs font-mono text-emerald-200/85">23.8&deg;C &bull; 86% RH</span>
              </div>
              <h3 id="zone-title" class="font-serif text-2xl text-white">Canopy Rainforest</h3>
              <p id="zone-desc" class="text-xs text-emerald-100/80 leading-relaxed">
                Multi-tiered evergreen broadleaf forest hosting epiphytic orchids, hornbills, and arboreal mammals across 35-meter emergent trees.
              </p>
              <div class="pt-1">
                <div class="text-[11px] font-mono uppercase text-emerald-400/80 mb-1.5">Key Indicator Species</div>
                <div id="zone-species" class="flex flex-wrap gap-1.5">
                  <span class="text-xs px-2 py-1 rounded-md bg-forest-800 text-emerald-100">Great Hornbill</span>
                  <span class="text-xs px-2 py-1 rounded-md bg-forest-800 text-emerald-100">Strangler Fig</span>
                  <span class="text-xs px-2 py-1 rounded-md bg-forest-800 text-emerald-100">Atlas Moth</span>
                </div>
              </div>
              <button onclick="askBioLogicAboutZone()" class="w-full mt-2 py-2.5 px-3 rounded-xl bg-emerald-400/15 hover:bg-emerald-400/25 border border-emerald-400/40 text-emerald-300 text-xs font-semibold transition flex items-center justify-center gap-1.5">
                <span>Analyze Sector with Bio-Logic AI</span>
                <span>&rarr;</span>
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- SLIDE 2: SPECIES ENCYCLOPEDIA -->
    <section id="encyclopedia" data-slide-title="Slide 2 / 7: Native Species Archive" class="space-y-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div>
          <span class="text-xs font-mono uppercase tracking-widest text-emerald-400">Taxonomic Database</span>
          <h2 class="font-serif text-3xl sm:text-4xl text-white mt-1">Native Species Archive</h2>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <input id="species-search" type="text" placeholder="Search species or habitat..." oninput="renderSpecies()"
            class="px-3.5 py-2 rounded-xl bg-forest-900 border border-emerald-500/25 text-sm text-white placeholder-emerald-100/40 focus:outline-none focus:border-emerald-400" />
          <div class="flex gap-1 bg-forest-900 p-1 rounded-xl border border-emerald-500/20 text-xs font-medium">
            <button onclick="setCategoryFilter('All')" class="filter-btn active px-3 py-1.5 rounded-lg bg-emerald-400 text-forest-950 font-semibold">All</button>
            <button onclick="setCategoryFilter('Flora')" class="filter-btn px-3 py-1.5 rounded-lg text-emerald-100/75 hover:text-white">Flora</button>
            <button onclick="setCategoryFilter('Avian')" class="filter-btn px-3 py-1.5 rounded-lg text-emerald-100/75 hover:text-white">Avian</button>
            <button onclick="setCategoryFilter('Fauna')" class="filter-btn px-3 py-1.5 rounded-lg text-emerald-100/75 hover:text-white">Fauna</button>
            <button onclick="setCategoryFilter('Pollinator')" class="filter-btn px-3 py-1.5 rounded-lg text-emerald-100/75 hover:text-white">Pollinators</button>
          </div>
        </div>
      </div>

      <div id="species-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
    </section>

    <!-- SLIDE 3: INTERACTIVE CONSERVATION IMPACT SIMULATOR -->
    <section id="simulator" data-slide-title="Slide 3 / 7: Conservation Impact Simulator" class="glass-panel rounded-3xl p-6 sm:p-8 space-y-6 border border-emerald-400/25">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-emerald-500/15 pb-5">
        <div>
          <span class="text-xs font-mono uppercase tracking-widest text-amber-300">Interactive Demonstration Lab</span>
          <h2 class="font-serif text-3xl sm:text-4xl text-white mt-1">Biosphere Restoration Simulator</h2>
          <p class="text-xs sm:text-sm text-emerald-100/75 mt-1">Move the sliders live to see how planting trees and protecting wetlands boosts carbon capture and biodiversity.</p>
        </div>
        <button onclick="resetSimulator()" class="self-start md:self-auto px-3.5 py-1.5 rounded-xl bg-forest-900 hover:bg-forest-800 border border-emerald-500/25 text-xs font-mono text-emerald-300">
          Reset Baseline
        </button>
      </div>

      <div class="grid lg:grid-cols-12 gap-8 items-center">
        <div class="lg:col-span-6 space-y-5 bg-forest-900/85 p-5 rounded-2xl border border-emerald-500/20">
          <div class="space-y-1.5">
            <div class="flex justify-between text-xs font-mono">
              <span class="text-emerald-200">NATIVE TREE REFORESTATION</span>
              <span id="sim-trees-val" class="text-emerald-400 font-bold">15,000 Trees</span>
            </div>
            <input id="sim-trees" type="range" min="1000" max="50000" step="1000" value="15000" oninput="updateSimulator()" class="w-full cursor-pointer" />
          </div>

          <div class="space-y-1.5">
            <div class="flex justify-between text-xs font-mono">
              <span class="text-cyan-200">WETLAND BUFFER RESTORATION</span>
              <span id="sim-wetland-val" class="text-cyan-300 font-bold">65 Hectares</span>
            </div>
            <input id="sim-wetland" type="range" min="10" max="150" step="5" value="65" oninput="updateSimulator()" class="w-full cursor-pointer" />
          </div>

          <div class="space-y-1.5">
            <div class="flex justify-between text-xs font-mono">
              <span class="text-amber-200">WILDFLOWER POLLINATOR CORRIDORS</span>
              <span id="sim-meadow-val" class="text-amber-300 font-bold">40% Coverage</span>
            </div>
            <input id="sim-meadow" type="range" min="10" max="100" step="5" value="40" oninput="updateSimulator()" class="w-full cursor-pointer" />
          </div>
        </div>

        <div class="lg:col-span-6 grid sm:grid-cols-2 gap-4">
          <div class="glass-card rounded-2xl p-5">
            <div class="text-xs font-mono text-emerald-400">ANNUAL CO&#8322; ABSORBED</div>
            <div id="out-co2" class="font-serif text-4xl text-white mt-1">612 Tons/yr</div>
            <p class="text-xs text-emerald-100/65 mt-1">Equivalent to removing ~133 cars from roads each year.</p>
          </div>

          <div class="glass-card rounded-2xl p-5">
            <div class="text-xs font-mono text-cyan-300">CLEAN WATER FILTERED</div>
            <div id="out-water" class="font-serif text-4xl text-white mt-1">195M Liters</div>
            <p class="text-xs text-emerald-100/65 mt-1">Natural nitrate &amp; sediment filtration via wetland reeds.</p>
          </div>

          <div class="glass-card rounded-2xl p-5">
            <div class="text-xs font-mono text-amber-300">POLLINATOR ACTIVITY</div>
            <div id="out-pollinators" class="font-serif text-4xl text-white mt-1">+58% Boost</div>
            <p class="text-xs text-emerald-100/65 mt-1">Increases native seed-set and wild fruit yield across sectors.</p>
          </div>

          <div class="glass-card rounded-2xl p-5">
            <div class="text-xs font-mono text-purple-300">PROJECTED SHANNON INDEX</div>
            <div id="out-shannon" class="font-serif text-4xl text-white mt-1">3.92 H'</div>
            <p id="out-rating" class="text-xs text-emerald-300 mt-1 font-medium">Status: Thriving Climax Ecosystem</p>
          </div>
        </div>
      </div>
    </section>

    <!-- SLIDE 4: REAL-TIME ECO-TELEMETRY DASHBOARD -->
    <section id="telemetry" data-slide-title="Slide 4 / 7: Real-Time Eco-Telemetry" class="space-y-6">
      <div>
        <span class="text-xs font-mono uppercase tracking-widest text-emerald-400">Biosphere Sensor Network</span>
        <h2 class="font-serif text-3xl sm:text-4xl text-white mt-1">Real-Time Eco-Telemetry</h2>
      </div>

      <div class="grid md:grid-cols-12 gap-6">
        <div class="md:col-span-5 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-1 gap-4">
          <div class="glass-card rounded-2xl p-4 flex items-center justify-between">
            <div>
              <div class="text-xs font-mono text-emerald-300/80">SHANNON BIODIVERSITY INDEX</div>
              <div class="font-serif text-3xl text-white mt-1">3.84 <span class="text-xs font-sans text-emerald-400">+0.12 YoY</span></div>
              <div class="text-[11px] text-emerald-100/60 mt-0.5">High species evenness &amp; richness</div>
            </div>
            <svg class="w-16 h-16 -rotate-90" viewBox="0 0 36 36">
              <circle cx="18" cy="18" r="15.5" fill="none" stroke="#133022" stroke-width="3.5" />
              <circle cx="18" cy="18" r="15.5" fill="none" stroke="#34d399" stroke-width="3.5" stroke-dasharray="86, 100" stroke-linecap="round" />
            </svg>
          </div>

          <div class="glass-card rounded-2xl p-4 flex items-center justify-between">
            <div>
              <div class="text-xs font-mono text-cyan-300/80">SOIL MOISTURE &amp; MYCORRHIZAL</div>
              <div class="font-serif text-3xl text-white mt-1">64.2% <span class="text-xs font-sans text-cyan-300">Optimal</span></div>
              <div class="text-[11px] text-emerald-100/60 mt-0.5">Root-zone hydration across 32 probes</div>
            </div>
            <svg class="w-16 h-16 -rotate-90" viewBox="0 0 36 36">
              <circle cx="18" cy="18" r="15.5" fill="none" stroke="#133022" stroke-width="3.5" />
              <circle cx="18" cy="18" r="15.5" fill="none" stroke="#22d3ee" stroke-width="3.5" stroke-dasharray="64, 100" stroke-linecap="round" />
            </svg>
          </div>

          <div class="glass-card rounded-2xl p-4 flex items-center justify-between">
            <div>
              <div class="text-xs font-mono text-amber-300/80">NET CARBON SEQUESTRATION</div>
              <div class="font-serif text-3xl text-white mt-1">14.8 t/ha <span class="text-xs font-sans text-amber-300">Active Sink</span></div>
              <div class="text-[11px] text-emerald-100/60 mt-0.5">Measured via eddy covariance tower</div>
            </div>
            <svg class="w-16 h-16 -rotate-90" viewBox="0 0 36 36">
              <circle cx="18" cy="18" r="15.5" fill="none" stroke="#133022" stroke-width="3.5" />
              <circle cx="18" cy="18" r="15.5" fill="none" stroke="#fbbf24" stroke-width="3.5" stroke-dasharray="78, 100" stroke-linecap="round" />
            </svg>
          </div>
        </div>

        <div class="md:col-span-7 glass-card rounded-2xl p-5 flex flex-col justify-between">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
            <div>
              <h3 class="font-semibold text-sm text-white">24-Hour Bio-Acoustic &amp; Photosynthetic Flux</h3>
              <p class="text-xs text-emerald-100/60">Avian vocalization density vs. canopy CO&#8322; uptake</p>
            </div>
            <div class="flex items-center gap-4 text-xs font-mono">
              <span class="flex items-center gap-1.5 text-emerald-300"><span class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>Bio-Acoustics</span>
              <span class="flex items-center gap-1.5 text-amber-300"><span class="w-2.5 h-2.5 rounded-full bg-amber-400"></span>CO&#8322; Uptake</span>
            </div>
          </div>
          <div class="w-full h-56 relative">
            <canvas id="telemetryChart" class="w-full h-full"></canvas>
          </div>
        </div>
      </div>
    </section>

    <!-- SLIDE 5: BIO-LOGIC AI WORKSPACE HUB -->
    <section id="biologic-hub" data-slide-title="Slide 5 / 7: Bio-Logic AI Assistant & Scanner" class="glass-panel rounded-3xl p-6 sm:p-8 border border-emerald-400/35 shadow-2xl space-y-6">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-emerald-500/20 pb-5">
        <div class="flex items-center gap-3.5">
          <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-emerald-400 via-teal-400 to-amber-300 flex items-center justify-center text-forest-950 shadow-lg shadow-emerald-500/30">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9.813 15.904L9 18.75l-.813-2.846a4.5 4.5 0 00-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 003.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 003.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 00-3.09 3.09z" />
            </svg>
          </div>
          <div>
            <div class="flex flex-wrap items-center gap-2">
              <h2 class="font-serif text-3xl text-white">Bio-Logic AI</h2>
              <span class="text-[10px] font-mono px-2.5 py-0.5 rounded-full bg-emerald-400/20 text-emerald-300 border border-emerald-400/35">BIOLOGY + LOGIC ENGINE v5.0</span>
            </div>
            <p class="text-xs sm:text-sm text-emerald-100/80">Ask ANY question about animals, plants, climate, food webs, drip irrigation, or park rules!</p>
          </div>
        </div>

        <div class="flex items-center gap-2">
          <button onclick="askRandomFact()" class="px-3.5 py-1.5 rounded-xl bg-amber-400/15 hover:bg-amber-400/25 border border-amber-400/35 text-xs font-mono text-amber-300 transition">
            &#10024; Amazing Nature Fact
          </button>
          <button onclick="clearChat()" class="px-3.5 py-1.5 rounded-xl bg-forest-900 hover:bg-forest-800 border border-emerald-500/20 text-xs font-mono text-emerald-300 transition">
            Reset Chat
          </button>
        </div>
      </div>

      <div class="grid lg:grid-cols-12 gap-6">
        <!-- Species Trait Identifier Mini-Tool -->
        <div class="lg:col-span-4 bg-forest-900/90 rounded-2xl p-5 border border-emerald-500/25 space-y-4">
          <div class="flex items-center justify-between">
            <div class="text-xs font-mono uppercase tracking-wider text-emerald-400">Species Trait Scanner</div>
            <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300">BIO-LOGIC SCAN</span>
          </div>
          <p class="text-xs text-emerald-100/75">Describe any bird, butterfly, animal, or plant spotted in the park for instant taxonomic identification.</p>

          <div class="space-y-3">
            <div>
              <label class="block text-[11px] font-mono text-emerald-200/80 mb-1">HABITAT SECTOR</label>
              <select id="scan-sector" class="w-full px-3 py-2 rounded-xl bg-forest-950 border border-emerald-500/25 text-xs text-white focus:outline-none">
                <option value="Canopy Rainforest">Sector 01: Canopy Rainforest</option>
                <option value="Wetland Sanctuary">Sector 02: Wetland Sanctuary</option>
                <option value="Pollinator Meadow">Sector 03: Pollinator Meadow</option>
                <option value="Medicinal Flora Trail">Sector 04: Medicinal Flora Trail</option>
              </select>
            </div>
            <div>
              <label class="block text-[11px] font-mono text-emerald-200/80 mb-1">OBSERVED TRAITS</label>
              <textarea id="scan-traits" rows="3" placeholder="e.g., Black butterfly with bright blue bands on wings..."
                class="w-full px-3 py-2 rounded-xl bg-forest-950 border border-emerald-500/25 text-xs text-white placeholder-emerald-100/35 focus:outline-none focus:border-emerald-400"></textarea>
            </div>
            <div class="flex gap-2">
              <button onclick="fillSampleTrait()" class="px-3 py-2 rounded-xl bg-forest-800 hover:bg-forest-700 text-emerald-200 text-xs font-mono transition" title="Cycle through sample sightings">
                Next Sample
              </button>
              <button onclick="runTraitScanner()" class="flex-1 py-2.5 px-4 rounded-xl bg-gradient-to-r from-emerald-400 to-teal-300 hover:brightness-110 text-forest-950 font-bold text-xs transition">
                Identify Specimen
              </button>
            </div>
          </div>
        </div>

        <!-- Bio-Logic Chat Interface -->
        <div class="lg:col-span-8 bg-forest-950/95 rounded-2xl border border-emerald-500/25 flex flex-col h-[460px]">
          <div id="chat-messages" class="flex-1 p-4 sm:p-5 overflow-y-auto space-y-4 text-sm">
            <div class="flex items-start gap-3">
              <div class="w-8 h-8 rounded-lg bg-emerald-400/20 border border-emerald-400/40 flex items-center justify-center text-emerald-300 font-mono text-xs shrink-0">BL</div>
              <div class="bg-forest-900/95 border border-emerald-500/25 rounded-2xl rounded-tl-none p-3.5 text-emerald-50/95 text-xs sm:text-sm leading-relaxed max-w-[90%]">
                Hello! I am <strong class="text-emerald-300">Bio-Logic AI</strong> (short for <em>Biology + Logic</em>), created for <strong>Verdant Horizon Biodiversity Park</strong> (Made by <strong class="text-amber-300">Nimai Virmani, Class 7/A</strong>).<br/><br/>
                Ask me <strong>any question</strong>—about photosynthesis, tigers, bees, drip irrigation, clay pots, or park rules!
              </div>
            </div>
          </div>

          <!-- Suggested Prompts -->
          <div class="px-4 py-2 border-t border-emerald-500/15 flex gap-2 overflow-x-auto">
            <button onclick="sendQuickPrompt('How does photosynthesis work in the canopy?')" class="shrink-0 text-[11px] px-3 py-1 rounded-full bg-forest-900 hover:bg-forest-800 border border-emerald-500/25 text-emerald-200 transition">
              How photosynthesis works
            </button>
            <button onclick="sendQuickPrompt('Tell me rare facts about drip irrigation and clay pots')" class="shrink-0 text-[11px] px-3 py-1 rounded-full bg-forest-900 hover:bg-forest-800 border border-emerald-500/25 text-emerald-200 transition">
              Drip irrigation rare facts
            </button>
            <button onclick="sendQuickPrompt('What happens if bees and butterflies disappear?')" class="shrink-0 text-[11px] px-3 py-1 rounded-full bg-forest-900 hover:bg-forest-800 border border-emerald-500/25 text-emerald-200 transition">
              If pollinators disappear
            </button>
            <button onclick="sendQuickPrompt('Explain the forest food chain')" class="shrink-0 text-[11px] px-3 py-1 rounded-full bg-forest-900 hover:bg-forest-800 border border-emerald-500/25 text-emerald-200 transition">
              Forest food chain
            </button>
          </div>

          <!-- Input Bar -->
          <form onsubmit="handleChatSubmit(event)" class="p-3 border-t border-emerald-500/20 flex gap-2">
            <input id="chat-input" type="text" placeholder="Type any question here (e.g., tigers, drip irrigation, clay pots, birds, plants)..."
              class="flex-1 px-4 py-2.5 rounded-xl bg-forest-900 border border-emerald-500/30 text-sm text-white placeholder-emerald-100/40 focus:outline-none focus:border-emerald-400" />
            <button type="submit" id="chat-send-btn" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-emerald-400 to-teal-300 hover:brightness-110 text-forest-950 font-bold text-sm transition">
              Send
            </button>
          </form>
        </div>
      </div>
    </section>

    <!-- SLIDE 6: INTERACTIVE CLASSROOM / AUDIENCE QUIZ -->
    <section id="quiz-section" data-slide-title="Slide 6 / 7: Audience Ecology Challenge" class="glass-panel rounded-3xl p-6 sm:p-8 border border-amber-400/25 space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-emerald-500/15 pb-4">
        <div>
          <span class="text-xs font-mono uppercase tracking-widest text-amber-300">Audience &amp; Parent Engagement</span>
          <h2 class="font-serif text-3xl sm:text-4xl text-white mt-1">Bio-Logic Ecology Challenge</h2>
        </div>
        <div class="text-xs font-mono px-3 py-1.5 rounded-xl bg-forest-900 border border-emerald-500/25 text-emerald-300">
          SCORE: <span id="quiz-score" class="font-bold text-amber-300">0</span> / 3
        </div>
      </div>

      <div id="quiz-container" class="space-y-4"></div>
    </section>

    <!-- SLIDE 7: DRIP IRRIGATION MODEL & RARE FACTS -->
    <section id="drip-irrigation" data-slide-title="Slide 7 / 7: Drip Irrigation Model & Rare Facts" class="glass-panel rounded-3xl p-6 sm:p-8 border border-amber-400/30 space-y-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 border-b border-emerald-500/20 pb-5">
        <div>
          <span class="text-xs font-mono uppercase tracking-widest text-amber-300">Science Model &amp; Rare Facts</span>
          <h2 class="font-serif text-3xl sm:text-5xl text-white mt-1">Drip Irrigation Model</h2>
          <p class="text-xs sm:text-sm text-emerald-100/80 mt-1 max-w-2xl">
            Slow, root-zone water delivery saves <strong>30% to 70%</strong> water vs. flood irrigation (<strong>80%–90%+</strong> efficiency), reduces weeds and leaf fungus, and has roots going back over <strong>4,000 years</strong>.
          </p>
        </div>
        <span class="text-xs font-mono px-3 py-1.5 rounded-xl bg-forest-950 border border-emerald-500/25 text-emerald-300">
          PATH: verdant_horizon_complete.html
        </span>
      </div>

      <!-- How It Works -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="glass-card rounded-2xl p-4 space-y-1">
          <div class="text-[11px] font-mono text-emerald-400">1. WATER SOURCE</div>
          <h3 class="font-semibold text-sm text-white">Tank or Reservoir</h3>
          <p class="text-xs text-emerald-100/75">Holds clean water (or liquid fertilizer) and supplies gentle pressure via gravity or pump.</p>
        </div>
        <div class="glass-card rounded-2xl p-4 space-y-1">
          <div class="text-[11px] font-mono text-emerald-400">2. DISTRIBUTION TUBES</div>
          <h3 class="font-semibold text-sm text-white">Main &amp; Branch Lines</h3>
          <p class="text-xs text-emerald-100/75">Carries water along crop rows without flooding bare soil in between.</p>
        </div>
        <div class="glass-card rounded-2xl p-4 space-y-1">
          <div class="text-[11px] font-mono text-emerald-400">3. EMITTERS / DRIPPERS</div>
          <h3 class="font-semibold text-sm text-white">Slow Drop Release</h3>
          <p class="text-xs text-emerald-100/75">Drips water slowly right beside plant roots so soil absorbs it without runoff.</p>
        </div>
        <div class="glass-card rounded-2xl p-4 space-y-1">
          <div class="text-[11px] font-mono text-emerald-400">4. ROOT ABSORPTION</div>
          <h3 class="font-semibold text-sm text-white">Deep Hydration</h3>
          <p class="text-xs text-emerald-100/75">Roots drink steady moisture with low evaporation, fewer weeds, and drier leaves.</p>
        </div>
      </div>

      <!-- Rare Facts -->
      <div class="space-y-3">
        <h3 class="font-serif text-2xl sm:text-3xl text-white">Rare Facts Almost No One Knows</h3>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-4">
          <div class="glass-card rounded-2xl p-4 space-y-1">
            <div class="text-[10px] font-mono text-amber-300">~2000 BCE • SELF-REGULATING</div>
            <h4 class="font-semibold text-sm text-white">Ancient Clay Pot Ollas</h4>
            <p class="text-xs text-emerald-100/75 leading-relaxed">Buried unglazed clay pots in ancient China, Persia, and Rome let dry soil pull water out—and slowed automatically when soil got wet.</p>
          </div>
          <div class="glass-card rounded-2xl p-4 space-y-1">
            <div class="text-[10px] font-mono text-amber-300">MEGHALAYA, INDIA • 200+ YEARS</div>
            <h4 class="font-semibold text-sm text-white">Bamboo Drip Channels</h4>
            <p class="text-xs text-emerald-100/75 leading-relaxed">Split bamboo pipes use gravity to carry spring water across hilly terrain down to 20–80 drops per minute at plant roots.</p>
          </div>
          <div class="glass-card rounded-2xl p-4 space-y-1">
            <div class="text-[10px] font-mono text-amber-300">1930s–1960s • ORIGIN STORY</div>
            <h4 class="font-semibold text-sm text-white">Inspired by a Leaking Pipe</h4>
            <p class="text-xs text-emerald-100/75 leading-relaxed">Engineer Simcha Blass noticed a single tree growing taller near a slow pipe leak, sparking modern drip emitters in the 1960s.</p>
          </div>
          <div class="glass-card rounded-2xl p-4 space-y-1">
            <div class="text-[10px] font-mono text-amber-300">MICRO-ENGINEERING</div>
            <h4 class="font-semibold text-sm text-white">Zig-Zag "Maze" Inside Emitters</h4>
            <p class="text-xs text-emerald-100/75 leading-relaxed">Many emitters hide a zig-zag labyrinth inside that slows water with friction and helps resist clogging.</p>
          </div>
          <div class="glass-card rounded-2xl p-4 space-y-1">
            <div class="text-[10px] font-mono text-amber-300">CLIMATE SCIENCE</div>
            <h4 class="font-semibold text-sm text-white">Cuts Rice Methane by 50%–85%</h4>
            <p class="text-xs text-emerald-100/75 leading-relaxed">Flooded rice paddies release heavy methane; drip-irrigated rice avoids deep standing water and cuts methane sharply.</p>
          </div>
          <div class="glass-card rounded-2xl p-4 space-y-1">
            <div class="text-[10px] font-mono text-amber-300">SOIL WETTING SHAPES</div>
            <h4 class="font-semibold text-sm text-white">Sand (Narrow) vs. Clay (Wide)</h4>
            <p class="text-xs text-emerald-100/75 leading-relaxed">Water goes straight down fast in sandy soil, but spreads wider sideways in clay—changing emitter spacing.</p>
          </div>
        </div>
      </div>

      <!-- Interactive Drip Water Savings Calculator + Crop Table -->
      <div class="grid lg:grid-cols-12 gap-6 items-start">
        <div class="lg:col-span-5 bg-forest-900/90 rounded-2xl p-5 border border-emerald-500/25 space-y-4">
          <div class="text-xs font-mono uppercase text-emerald-300">Drip Water Savings Calculator</div>
          <div class="space-y-1.5">
            <div class="flex justify-between text-xs font-mono">
              <span class="text-emerald-100">PLANTS / DRIPPERS</span>
              <span id="drip-plants-val" class="text-emerald-400 font-bold">100 Plants</span>
            </div>
            <input id="drip-plants" type="range" min="10" max="1000" step="10" value="100" oninput="updateDripCalc()" class="w-full cursor-pointer" />
          </div>
          <div class="space-y-1.5">
            <div class="flex justify-between text-xs font-mono">
              <span class="text-amber-200">DRIP FLOW RATE (L/HR)</span>
              <span id="drip-rate-val" class="text-amber-300 font-bold">2.0 L/hr</span>
            </div>
            <input id="drip-rate" type="range" min="1" max="8" step="0.5" value="2" oninput="updateDripCalc()" class="w-full cursor-pointer" />
          </div>
          <div class="grid grid-cols-2 gap-3 pt-2 text-center font-mono">
            <div class="p-3 rounded-xl bg-forest-950 border border-emerald-500/20">
              <div class="text-[10px] text-emerald-400">DRIP / HR</div>
              <div id="drip-out-hr" class="text-xl font-bold text-white mt-0.5">200 L</div>
            </div>
            <div class="p-3 rounded-xl bg-forest-950 border border-emerald-500/20">
              <div class="text-[10px] text-amber-300">EST. SAVED VS FLOOD</div>
              <div id="drip-out-saved" class="text-xl font-bold text-emerald-300 mt-0.5">~100 L/hr</div>
            </div>
          </div>
        </div>

        <div class="lg:col-span-7 bg-forest-950/90 rounded-2xl p-5 border border-emerald-500/20 overflow-x-auto">
          <div class="text-xs font-mono uppercase text-amber-300 mb-3">Crop Impact Snapshot (Drip vs. Flood)</div>
          <table class="w-full text-left text-xs border-collapse">
            <thead>
              <tr class="border-b border-emerald-500/25 font-mono text-emerald-300">
                <th class="py-2 pr-3">Crop</th>
                <th class="py-2 px-3">Water Saved</th>
                <th class="py-2 pl-3">Yield Gain</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-emerald-500/15 text-emerald-100/85">
              <tr><td class="py-2 pr-3 font-medium text-white">Cauliflower</td><td class="py-2 px-3">68%</td><td class="py-2 pl-3 text-emerald-300">+70%</td></tr>
              <tr><td class="py-2 pr-3 font-medium text-white">Chilli</td><td class="py-2 px-3">68%</td><td class="py-2 pl-3 text-emerald-300">+28%</td></tr>
              <tr><td class="py-2 pr-3 font-medium text-white">Watermelon</td><td class="py-2 px-3">66%</td><td class="py-2 pl-3 text-emerald-300">+19%</td></tr>
              <tr><td class="py-2 pr-3 font-medium text-white">Sugarcane</td><td class="py-2 px-3">50%</td><td class="py-2 pl-3 text-emerald-300">+99%</td></tr>
              <tr><td class="py-2 pr-3 font-medium text-white">Tomato</td><td class="py-2 px-3">42%</td><td class="py-2 pl-3 text-emerald-300">+60%</td></tr>
              <tr><td class="py-2 pr-3 font-medium text-white">Groundnut</td><td class="py-2 px-3">40%</td><td class="py-2 pl-3 text-emerald-300">+152%</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

  </main>

  <footer class="relative z-10 border-t border-emerald-500/15 py-6 mt-12 text-center text-xs font-mono text-emerald-100/60 space-y-1">
    <div>Verdant Horizon Biodiversity Park &bull; Bio-Logic AI &bull; Drip Irrigation Model &bull; <span class="text-amber-300">Made by Nimai Virmani (7/A)</span></div>
    <div class="text-[11px] text-emerald-300/75">Parents can view website on any device &bull; Press <span class="text-emerald-300">[P]</span> for Projector Mode</div>
  </footer>

  <!-- Species Detail Modal -->
  <div id="species-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="glass-panel bg-forest-900 rounded-3xl max-w-lg w-full p-6 border border-emerald-400/35 space-y-4 relative">
      <button onclick="closeSpeciesModal()" class="absolute top-4 right-4 w-8 h-8 rounded-full bg-forest-800 text-emerald-200 hover:text-white flex items-center justify-center">&times;</button>
      <div id="modal-category" class="text-xs font-mono uppercase text-emerald-400">AVIAN &bull; SECTOR 01</div>
      <h3 id="modal-title" class="font-serif text-3xl text-white">Great Hornbill</h3>
      <div id="modal-latin" class="text-xs italic font-mono text-emerald-200/70">Buceros bicornis</div>
      <p id="modal-desc" class="text-sm text-emerald-100/85 leading-relaxed"></p>
      <div class="grid grid-cols-2 gap-3 pt-2 text-xs">
        <div class="p-3 rounded-xl bg-forest-950/80 border border-emerald-500/15">
          <div class="text-emerald-400/80 font-mono text-[10px]">CONSERVATION STATUS</div>
          <div id="modal-status" class="text-white font-semibold mt-0.5">Vulnerable (IUCN)</div>
        </div>
        <div class="p-3 rounded-xl bg-forest-950/80 border border-emerald-500/15">
          <div class="text-emerald-400/80 font-mono text-[10px]">ECOLOGICAL ROLE</div>
          <div id="modal-role" class="text-white font-semibold mt-0.5">Seed Disperser</div>
        </div>
      </div>
      <button id="modal-ask-btn" class="w-full py-2.5 rounded-xl bg-emerald-400 hover:bg-emerald-300 text-forest-950 font-semibold text-xs transition">
        Ask Bio-Logic Deeper Ecological Insights
      </button>
    </div>
  </div>

  <script>
    // --- 1. PRESENTATION / PROJECTOR SLIDE CONTROLLER ---
    const SLIDE_IDS = ['overview', 'encyclopedia', 'simulator', 'telemetry', 'biologic-hub', 'quiz-section', 'drip-irrigation'];
    let currentSlideIdx = 0;
    let presentationActive = false;

    function togglePresentationMode() {
      presentationActive = !presentationActive;
      document.body.classList.toggle('presentation-mode', presentationActive);
      const slideBar = document.getElementById('slide-bar');
      const btn = document.getElementById('present-btn');

      if (presentationActive) {
        slideBar.classList.remove('hidden');
        btn.classList.add('bg-amber-400', 'text-forest-950', 'font-bold');
        btn.classList.remove('text-amber-300');
        goToSlide(currentSlideIdx);
      } else {
        slideBar.classList.add('hidden');
        btn.classList.remove('bg-amber-400', 'text-forest-950', 'font-bold');
        btn.classList.add('text-amber-300');
      }
    }

    function goToSlide(idx) {
      currentSlideIdx = (idx + SLIDE_IDS.length) % SLIDE_IDS.length;
      const el = document.getElementById(SLIDE_IDS[currentSlideIdx]);
      if (el) {
        el.scrollIntoView({ behavior: 'smooth', block: 'start' });
        document.getElementById('slide-indicator').textContent = el.getAttribute('data-slide-title') || '';
      }
    }

    function nextSlide() { goToSlide(currentSlideIdx + 1); }
    function prevSlide() { goToSlide(currentSlideIdx - 1); }

    window.addEventListener('keydown', (e) => {
      if (['INPUT', 'TEXTAREA', 'SELECT'].includes(document.activeElement.tagName)) return;
      if (e.key.toLowerCase() === 'p') togglePresentationMode();
      if (presentationActive && e.key === 'ArrowRight') nextSlide();
      if (presentationActive && e.key === 'ArrowLeft') prevSlide();
    });

    // --- 2. SYNTHESIZED FOREST BIO-AUDIO ---
    let audioCtx = null;
    let audioPlaying = false;
    let birdTimer = null;

    function toggleForestAudio() {
      const icon = document.getElementById('audio-icon');
      const label = document.getElementById('audio-label');

      if (!audioPlaying) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        audioPlaying = true;
        icon.innerHTML = '&#128266;';
        label.textContent = 'Bio-Audio: On';

        const bufferSize = 2 * audioCtx.sampleRate;
        const noiseBuffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
        const output = noiseBuffer.getChannelData(0);
        let b0 = 0, b1 = 0, b2 = 0;
        for (let i = 0; i < bufferSize; i++) {
          const white = Math.random() * 2 - 1;
          b0 = 0.99765 * b0 + white * 0.0990460;
          b1 = 0.96300 * b1 + white * 0.2965164;
          b2 = 0.57000 * b2 + white * 1.0526913;
          output[i] = (b0 + b1 + b2 + white * 0.1848) * 0.015;
        }
        const whiteNoise = audioCtx.createBufferSource();
        whiteNoise.buffer = noiseBuffer;
        whiteNoise.loop = true;
        whiteNoise.connect(audioCtx.destination);
        whiteNoise.start(0);

        birdTimer = setInterval(() => {
          if (!audioPlaying || !audioCtx) return;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          const now = audioCtx.currentTime;
          const baseFreq = 1800 + Math.random() * 1400;
          osc.type = 'sine';
          osc.frequency.setValueAtTime(baseFreq, now);
          osc.frequency.exponentialRampToValueAtTime(baseFreq * 1.35, now + 0.09);
          osc.frequency.exponentialRampToValueAtTime(baseFreq * 0.85, now + 0.18);
          gain.gain.setValueAtTime(0.001, now);
          gain.gain.exponentialRampToValueAtTime(0.04, now + 0.04);
          gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.2);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now);
          osc.stop(now + 0.22);
        }, 2800);
      } else {
        audioPlaying = false;
        clearInterval(birdTimer);
        if (audioCtx) {
          audioCtx.close();
          audioCtx = null;
        }
        icon.innerHTML = '&#128263;';
        label.textContent = 'Bio-Audio: Off';
      }
    }

    // --- 3. DATA: HABITAT ZONES ---
    const ZONES = {
      canopy: {
        badge: 'SECTOR 01',
        temp: '23.8°C • 86% RH',
        title: 'Canopy Rainforest',
        desc: 'Multi-tiered evergreen broadleaf forest hosting epiphytic orchids, hornbills, and arboreal mammals across 35-meter emergent trees.',
        species: ['Great Hornbill', 'Strangler Fig', 'Atlas Moth'],
      },
      wetland: {
        badge: 'SECTOR 02',
        temp: '22.4°C • 91% RH',
        title: 'Wetland Sanctuary',
        desc: 'Freshwater marshes, lotus lagoons, and reed beds acting as a natural bio-filter and seasonal stopover for migratory waterfowl.',
        species: ['Sarus Crane', 'Sacred Lotus', 'Smooth-coated Otter'],
      },
      meadow: {
        badge: 'SECTOR 03',
        temp: '26.1°C • 64% RH',
        title: 'Pollinator Meadow',
        desc: 'Sun-drenched native wildflower grasslands engineered to sustain wild honeybees, swallowtail butterflies, and nectar-feeding sunbirds.',
        species: ['Blue Mormon Butterfly', 'Wild Milkweed', 'Purple Sunbird'],
      },
      medicinal: {
        badge: 'SECTOR 04',
        temp: '24.2°C • 74% RH',
        title: 'Medicinal Flora Trail',
        desc: 'Ethnobotanical sanctuary preserving rare Ayurvedic and forest-floor herbs with documented antimicrobial and adaptogenic compounds.',
        species: ['Ashwagandha', 'Brahmi', 'Wild Turmeric'],
      },
    };

    let currentZoneKey = 'canopy';

    function selectZone(key) {
      currentZoneKey = key;
      document.querySelectorAll('.map-zone').forEach(el => el.classList.remove('active'));
      const activeEl = document.getElementById(`zone-${key}`);
      if (activeEl) activeEl.classList.add('active');

      const z = ZONES[key];
      document.getElementById('zone-badge').textContent = z.badge;
      document.getElementById('zone-temp').textContent = z.temp;
      document.getElementById('zone-title').textContent = z.title;
      document.getElementById('zone-desc').textContent = z.desc;

      document.getElementById('zone-species').innerHTML = z.species
        .map(sp => `<span class="text-xs px-2 py-1 rounded-md bg-forest-800 text-emerald-100">${sp}</span>`)
        .join('');
    }

    function askBioLogicAboutZone() {
      const z = ZONES[currentZoneKey];
      sendQuickPrompt(`Give me an ecological briefing on ${z.title} (${z.badge}), including interactions between ${z.species.join(', ')}.`);
    }

    // --- 4. DATA: SPECIES ENCYCLOPEDIA ---
    const SPECIES_DB = [
      {
        name: 'Great Hornbill',
        latin: 'Buceros bicornis',
        category: 'Avian',
        sector: 'Sector 01 • Canopy',
        status: 'Vulnerable',
        role: 'Primary Seed Disperser',
        desc: 'Known as the "farmers of the forest," Great Hornbills disperse seeds of over 30 native canopy tree species across wide distances.',
      },
      {
        name: 'Blue Mormon',
        latin: 'Papilio polymnestor',
        category: 'Pollinator',
        sector: 'Sector 03 • Meadow',
        status: 'Least Concern',
        role: 'Wildflower Pollinator',
        desc: 'One of the largest swallowtail butterflies in Asia, recognizable by its velvety black wings accented with iridescent pale blue bands.',
      },
      {
        name: 'Sacred Lotus',
        latin: 'Nelumbo nucifera',
        category: 'Flora',
        sector: 'Sector 02 • Wetland',
        status: 'Protected Native',
        role: 'Water Bio-Filtration',
        desc: 'Hydrophobic lotus leaves self-clean via micro-nanostructures while root networks oxygenate wetland sediments and absorb excess nitrates.',
      },
      {
        name: 'Smooth-coated Otter',
        latin: 'Lutrogale perspicillata',
        category: 'Fauna',
        sector: 'Sector 02 • Wetland',
        status: 'Vulnerable',
        role: 'Apex Aquatic Indicator',
        desc: 'Social riverine mammals whose presence confirms clean, fish-rich freshwater ecosystems free from industrial runoff.',
      },
      {
        name: 'Brahmi (Water Hyssop)',
        latin: 'Bacopa monnieri',
        category: 'Flora',
        sector: 'Sector 04 • Medicinal',
        status: 'Cultivated Native',
        role: 'Ethnobotanical Herb',
        desc: 'Creeping perennial marsh herb prized in traditional botany for bacoside compounds and its resilience in damp shaded soils.',
      },
      {
        name: 'Malabar Giant Squirrel',
        latin: 'Ratufa indica',
        category: 'Fauna',
        sector: 'Sector 01 • Canopy',
        status: 'Least Concern',
        role: 'Canopy Herbivore',
        desc: 'Multi-colored arboreal squirrel building spherical leaf dreys high in emergent trees and rarely descending to the forest floor.',
      },
    ];

    let activeCategory = 'All';

    function setCategoryFilter(cat) {
      activeCategory = cat;
      document.querySelectorAll('.filter-btn').forEach(btn => {
        if (btn.textContent.trim().startsWith(cat === 'Pollinator' ? 'Pollinator' : cat)) {
          btn.classList.add('bg-emerald-400', 'text-forest-950', 'font-semibold');
          btn.classList.remove('text-emerald-100/75');
        } else {
          btn.classList.remove('bg-emerald-400', 'text-forest-950', 'font-semibold');
          btn.classList.add('text-emerald-100/75');
        }
      });
      renderSpecies();
    }

    function renderSpecies() {
      const query = document.getElementById('species-search').value.toLowerCase().trim();
      const grid = document.getElementById('species-grid');

      const filtered = SPECIES_DB.filter(sp => {
        const matchCat = activeCategory === 'All' || sp.category === activeCategory;
        const matchText =
          sp.name.toLowerCase().includes(query) ||
          sp.latin.toLowerCase().includes(query) ||
          sp.sector.toLowerCase().includes(query) ||
          sp.role.toLowerCase().includes(query);
        return matchCat && matchText;
      });

      grid.innerHTML = filtered
        .map(
          sp => `
        <div onclick="openSpeciesModal(${SPECIES_DB.indexOf(sp)})" class="glass-card rounded-2xl p-5 cursor-pointer flex flex-col justify-between space-y-4">
          <div class="space-y-2">
            <div class="flex items-center justify-between text-[11px] font-mono">
              <span class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300">${sp.category}</span>
              <span class="text-emerald-100/60">${sp.sector}</span>
            </div>
            <h3 class="font-serif text-2xl text-white">${sp.name}</h3>
            <div class="text-xs italic font-mono text-emerald-300/75">${sp.latin}</div>
            <p class="text-xs text-emerald-100/75 leading-relaxed">${sp.desc}</p>
          </div>
          <div class="pt-3 border-t border-emerald-500/15 flex items-center justify-between text-[11px] font-mono">
            <span class="text-amber-300">${sp.status}</span>
            <span class="text-emerald-300">Inspect &rarr;</span>
          </div>
        </div>
      `
        )
        .join('');
    }

    function openSpeciesModal(index) {
      const sp = SPECIES_DB[index];
      document.getElementById('modal-category').textContent = `${sp.category.toUpperCase()} • ${sp.sector.toUpperCase()}`;
      document.getElementById('modal-title').textContent = sp.name;
      document.getElementById('modal-latin').textContent = sp.latin;
      document.getElementById('modal-desc').textContent = sp.desc;
      document.getElementById('modal-status').textContent = sp.status;
      document.getElementById('modal-role').textContent = sp.role;
      document.getElementById('modal-ask-btn').onclick = () => {
        closeSpeciesModal();
        sendQuickPrompt(`Tell me about ${sp.name} (${sp.latin}) in ${sp.sector} and why its role as ${sp.role} is vital to Verdant Horizon.`);
      };
      const modal = document.getElementById('species-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeSpeciesModal() {
      const modal = document.getElementById('species-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // --- 5. CONSERVATION IMPACT SIMULATOR ---
    function updateSimulator() {
      const trees = parseInt(document.getElementById('sim-trees').value, 10);
      const wetland = parseInt(document.getElementById('sim-wetland').value, 10);
      const meadow = parseInt(document.getElementById('sim-meadow').value, 10);

      document.getElementById('sim-trees-val').textContent = `${trees.toLocaleString()} Trees`;
      document.getElementById('sim-wetland-val').textContent = `${wetland} Hectares`;
      document.getElementById('sim-meadow-val').textContent = `${meadow}% Coverage`;

      const co2 = Math.round(trees * 0.022 + wetland * 4.3);
      const water = Math.round(wetland * 3);
      const poll = Math.round(meadow * 1.45);
      const shannon = (3.1 + (trees / 50000) * 0.45 + (wetland / 150) * 0.35 + (meadow / 100) * 0.25).toFixed(2);

      document.getElementById('out-co2').textContent = `${co2.toLocaleString()} Tons/yr`;
      document.getElementById('out-water').textContent = `${water}M Liters`;
      document.getElementById('out-pollinators').textContent = `+${poll}% Boost`;
      document.getElementById('out-shannon').textContent = `${shannon} H'`;

      const ratingEl = document.getElementById('out-rating');
      if (shannon >= 3.85) {
        ratingEl.textContent = 'Status: Thriving Climax Ecosystem';
        ratingEl.className = 'text-xs text-emerald-300 mt-1 font-medium';
      } else if (shannon >= 3.5) {
        ratingEl.textContent = 'Status: Stable Regenerating Habitat';
        ratingEl.className = 'text-xs text-amber-300 mt-1 font-medium';
      } else {
        ratingEl.textContent = 'Status: Early Buffer Recovery';
        ratingEl.className = 'text-xs text-cyan-300 mt-1 font-medium';
      }
    }

    function resetSimulator() {
      document.getElementById('sim-trees').value = 15000;
      document.getElementById('sim-wetland').value = 65;
      document.getElementById('sim-meadow').value = 40;
      updateSimulator();
    }

    // --- 6. TELEMETRY CANVAS CHART ---
    function drawTelemetryChart() {
      const canvas = document.getElementById('telemetryChart');
      if (!canvas) return;
      const dpr = window.devicePixelRatio || 1;
      const rect = canvas.getBoundingClientRect();
      canvas.width = rect.width * dpr;
      canvas.height = rect.height * dpr;
      const ctx = canvas.getContext('2d');
      ctx.scale(dpr, dpr);

      const w = rect.width;
      const h = rect.height;
      const pad = { top: 15, right: 15, bottom: 26, left: 32 };
      const plotW = w - pad.left - pad.right;
      const plotH = h - pad.top - pad.bottom;

      const hours = ['00:00', '04:00', '08:00', '12:00', '16:00', '20:00', '23:59'];
      const bioAcoustics = [35, 58, 94, 62, 71, 85, 42];
      const co2Uptake = [12, 18, 68, 92, 84, 34, 15];

      ctx.strokeStyle = 'rgba(52, 211, 153, 0.1)';
      ctx.lineWidth = 1;
      for (let i = 0; i <= 4; i++) {
        const y = pad.top + (plotH / 4) * i;
        ctx.beginPath();
        ctx.moveTo(pad.left, y);
        ctx.lineTo(w - pad.right, y);
        ctx.stroke();
      }

      ctx.fillStyle = 'rgba(236, 253, 245, 0.55)';
      ctx.font = '10px "JetBrains Mono", monospace';
      ctx.textAlign = 'center';
      hours.forEach((hr, i) => {
        const x = pad.left + (plotW / (hours.length - 1)) * i;
        ctx.fillText(hr, x, h - 6);
      });

      function plotSmoothLine(data, strokeColor, fillColor) {
        const pts = data.map((val, i) => ({
          x: pad.left + (plotW / (data.length - 1)) * i,
          y: pad.top + plotH - (val / 100) * plotH,
        }));

        ctx.beginPath();
        ctx.moveTo(pts[0].x, pts[0].y);
        for (let i = 0; i < pts.length - 1; i++) {
          const xc = (pts[i].x + pts[i + 1].x) / 2;
          const yc = (pts[i].y + pts[i + 1].y) / 2;
          ctx.quadraticCurveTo(pts[i].x, pts[i].y, xc, yc);
        }
        ctx.lineTo(pts[pts.length - 1].x, pts[pts.length - 1].y);

        ctx.strokeStyle = strokeColor;
        ctx.lineWidth = 2.5;
        ctx.stroke();

        ctx.lineTo(pts[pts.length - 1].x, pad.top + plotH);
        ctx.lineTo(pts[0].x, pad.top + plotH);
        ctx.closePath();
        ctx.fillStyle = fillColor;
        ctx.fill();
      }

      plotSmoothLine(bioAcoustics, '#34d399', 'rgba(52, 211, 153, 0.12)');
      plotSmoothLine(co2Uptake, '#fbbf24', 'rgba(251, 191, 36, 0.08)');
    }

    // --- 7. UNIVERSAL BIO-LOGIC AI ENGINE ---
    const API_KEY = "";

    const SYSTEM_PROMPT = `You are Bio-Logic AI (Biology + Logic), the intelligent ecological assistant of Verdant Horizon Biodiversity Park (Made by Nimai Virmani, Class 7/A). Answer any question clearly, accurately, and engagingly with bullet points.`;

    const SAMPLE_TRAITS = [
      {
        sector: 'Canopy Rainforest',
        traits: 'Large black-and-white bird with a bright yellow curved casque on its beak',
      },
      {
        sector: 'Pollinator Meadow',
        traits: 'Large velvety black butterfly with bright iridescent blue bands on its wings',
      },
      {
        sector: 'Wetland Sanctuary',
        traits: 'Sleek brown river mammal swimming in a group near lotus leaves and fish',
      },
      {
        sector: 'Medicinal Flora Trail',
        traits: 'Small creeping green marsh herb with thick succulent leaves growing in damp soil',
      },
    ];
    let sampleTraitIdx = 0;

    function fillSampleTrait() {
      const sample = SAMPLE_TRAITS[sampleTraitIdx];
      document.getElementById('scan-sector').value = sample.sector;
      document.getElementById('scan-traits').value = sample.traits;
      sampleTraitIdx = (sampleTraitIdx + 1) % SAMPLE_TRAITS.length;
    }

    const NATURE_FACTS = [
      '**Did You Know?** A single mature Strangler Fig tree in Sector 01 feeds over 60 species of birds, bats, and squirrels—making it a true keystone tree!',
      '**Ancient Drip:** Buried clay pots (ollas) used around 2000 BCE let dry soil pull water out and slowed automatically as soil became wet.',
      '**Bamboo Drip:** In Meghalaya, split bamboo channels carry hill-spring water across steep terrain down to 20–80 drops per minute.',
      '**Super Pollinators:** One Blue Mormon butterfly can visit hundreds of wildflowers in a single morning, helping plants produce seeds and fruit.',
      '**Oxygen Factory:** One large mature forest tree can produce enough oxygen in a single day for up to 4 people!',
    ];
    let factIdx = 0;

    function askRandomFact() {
      toggleBioLogicDrawer(true);
      appendMessage('user', 'Share an amazing biodiversity or water fact!');
      appendMessage('ai', NATURE_FACTS[factIdx], 'BIO-LOGIC DISCOVERY • VERIFIED');
      factIdx = (factIdx + 1) % NATURE_FACTS.length;
    }

    const KNOWLEDGE_BASE = [
      {
        keywords: ['hello', 'hi', 'hey', 'good morning', 'good afternoon', 'namaste', 'who are you', 'what are you'],
        badge: 'BIO-LOGIC AI • ONLINE & READY',
        reply: `**Namaste & Welcome to Bio-Logic AI!**\nI am the ecological intelligence brain of **Verdant Horizon Biodiversity Park** (built by **Nimai Virmani, Class 7/A**).\n• Ask me about **any animal, plant, climate topic, photosynthesis, food chains, drip irrigation, or park rules**!`,
      },
      {
        keywords: ['drip', 'irrigation', 'olla', 'clay pot', 'bamboo drip', 'emitter', 'methane', 'trickle'],
        badge: 'DRIP IRRIGATION SCIENCE • 99% MATCH',
        reply: `**Drip Irrigation & Rare Facts:**\n• **Water Savings:** Saves **30% to 70%** water vs. flood irrigation (**80%–90%+** efficiency) and reduces weeds and leaf fungus.\n• **4,000-Year History:** Buried unglazed clay pots (**ollas**) around **2000 BCE** pulled water into dry soil and slowed as soil moistened.\n• **Meghalaya Bamboo Drip:** Uses gravity and split bamboo over ~200 years to reach **20–80 drops/min**.\n• **Emitter Maze & Rice:** Modern drippers use a tiny zig-zag labyrinth, and drip-irrigated rice can cut methane by **50%–85%**.`,
      },
      {
        keywords: ['photosynthesis', 'sunlight', 'chlorophyll', 'oxygen', 'make food', 'leaves'],
        badge: 'BOTANY & BIOCHEMISTRY • 99% MATCH',
        reply: `**How Photosynthesis Powers Verdant Horizon:**\n• **Ingredients:** Green leaves use **chlorophyll** to capture sunlight, absorbing **carbon dioxide (CO₂)** from the air and **water (H₂O)** from the roots.\n• **The Reaction:** Sunlight converts CO₂ + Water into **glucose (plant energy)** and releases fresh **oxygen (O₂)**.`,
      },
      {
        keywords: ['disappear', 'extinct', 'extinction', 'without bees', 'no bees', 'pollinators vanish'],
        badge: 'ECOLOGICAL IMPACT ANALYSIS • 99% MATCH',
        reply: `**What Would Happen If Pollinators Disappeared?**\n• **Crop & Fruit Collapse:** Over **75% of flowering plants** and major food crops depend on pollinators.\n• **Food Web Domino Effect:** Birds, squirrels, and mammals lose seeds and fruits.`,
      },
      {
        keywords: ['food chain', 'food web', 'eat', 'predator', 'prey', 'energy flow'],
        badge: 'ECOSYSTEM DYNAMICS • 99% MATCH',
        reply: `**Verdant Horizon Forest Food Chain:**\n• **Producers:** Strangler Figs, Sacred Lotus, and Wild Milkweed.\n• **Primary Consumers:** Blue Mormon butterflies, Malabar Giant Squirrels, and Great Hornbills.\n• **Apex Consumers & Decomposers:** Smooth-coated Otters, raptors, soil fungi, and earthworms.`,
      },
      {
        keywords: ['nimai', 'who made', 'creator', '7/a', 'school', 'project'],
        badge: 'SYSTEM METADATA • VERIFIED',
        reply: `**Project Credits:**\nDesigned and built by **Nimai Virmani (Class 7/A)**—combining **Verdant Horizon Biodiversity Park**, **Bio-Logic AI**, and the **Drip Irrigation Model**.`,
      },
    ];

    function toggleBioLogicDrawer(scrollToHub = true) {
      const hub = document.getElementById('biologic-hub');
      if (hub && scrollToHub) {
        hub.scrollIntoView({ behavior: 'smooth' });
        setTimeout(() => document.getElementById('chat-input').focus(), 450);
      }
    }

    function appendMessage(role, text, badge = '') {
      const container = document.getElementById('chat-messages');
      const wrapper = document.createElement('div');
      wrapper.className = role === 'user' ? 'flex items-start justify-end gap-3' : 'flex items-start gap-3';

      const formatted = text
        .replace(/\*\*(.*?)\*\*/g, '<strong class="text-emerald-300">$1</strong>')
        .replace(/\*(.*?)\*/g, '<em class="text-emerald-200/90">$1</em>')
        .replace(/\n/g, '<br/>');

      if (role === 'user') {
        wrapper.innerHTML = `
          <div class="bg-gradient-to-r from-emerald-400 to-teal-300 text-forest-950 font-semibold rounded-2xl rounded-tr-none p-3.5 text-xs sm:text-sm leading-relaxed max-w-[82%] shadow-md">
            ${formatted}
          </div>
        `;
      } else {
        const badgeHtml = badge
          ? `<div class="text-[10px] font-mono text-amber-300 mb-1.5 tracking-wider">${badge}</div>`
          : '';
        wrapper.innerHTML = `
          <div class="w-8 h-8 rounded-lg bg-emerald-400/20 border border-emerald-400/40 flex items-center justify-center text-emerald-300 font-mono text-xs shrink-0">BL</div>
          <div class="bg-forest-900/95 border border-emerald-500/25 rounded-2xl rounded-tl-none p-3.5 text-emerald-50/95 text-xs sm:text-sm leading-relaxed max-w-[90%] shadow-lg">
            ${badgeHtml}
            ${formatted}
          </div>
        `;
      }
      container.appendChild(wrapper);
      container.scrollTop = container.scrollHeight;
      return wrapper;
    }

    function generateSmartBioLogicResponse(prompt) {
      const p = prompt.toLowerCase().trim();
      let bestMatch = null;
      let highestScore = 0;

      for (const entry of KNOWLEDGE_BASE) {
        let score = 0;
        for (const kw of entry.keywords) {
          if (p.includes(kw)) score += kw.length > 5 ? 3 : 2;
        }
        if (score > highestScore) {
          highestScore = score;
          bestMatch = entry;
        }
      }

      if (bestMatch && highestScore > 0) {
        return { text: bestMatch.reply, badge: bestMatch.badge };
      }

      const stopWords = new Set(['what', 'why', 'how', 'when', 'where', 'who', 'is', 'are', 'the', 'a', 'an', 'in', 'on', 'of', 'for', 'to', 'and', 'tell', 'me', 'about', 'can', 'you', 'explain', 'do', 'does']);
      const keywords = prompt
        .replace(/[?!.,]/g, '')
        .split(/\s+/)
        .filter(w => w.length > 2 && !stopWords.has(w.toLowerCase()));
      const topic = keywords.length > 0 ? keywords.join(' ') : prompt;

      return {
        badge: `BIO-LOGIC SYNTHESIS • TOPIC: "${topic.toUpperCase()}"`,
        text: `**Bio-Logic Analysis on "${topic}":**\n• **Ecosystem Connection:** **${topic}** connects with producers, consumers, decomposers, and water cycles across our biosphere.\n• **How We Monitor It:** Field sensors track micro-climate (**24.6°C**), soil moisture (**64.2%**), and water efficiency.\n• **Ask Deeper:** Ask about **drip irrigation**, **clay ollas**, **Sector 01–04**, or **carbon capture**!`,
      };
    }

    async function queryBioLogic(promptText) {
      appendMessage('user', promptText);
      const loadingEl = appendMessage('ai', '<span class="font-mono text-xs text-emerald-300 animate-pulse">Bio-Logic AI is analyzing your question...</span>');

      try {
        if (!API_KEY) {
          await new Promise(r => setTimeout(r, 350));
          loadingEl.remove();
          const smart = generateSmartBioLogicResponse(promptText);
          appendMessage('ai', smart.text, smart.badge);
          return;
        }

        const res = await fetch(
          `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${API_KEY}`,
          {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              systemInstruction: { parts: [{ text: SYSTEM_PROMPT }] },
              contents: [{ role: 'user', parts: [{ text: promptText }] }],
            }),
          }
        );

        const data = await res.json();
        const reply = data?.candidates?.[0]?.content?.parts?.[0]?.text;
        loadingEl.remove();
        if (reply) {
          appendMessage('ai', reply, 'BIO-LOGIC NEURAL ENGINE • LIVE');
        } else {
          const smart = generateSmartBioLogicResponse(promptText);
          appendMessage('ai', smart.text, smart.badge);
        }
      } catch (err) {
        loadingEl.remove();
        const smart = generateSmartBioLogicResponse(promptText);
        appendMessage('ai', smart.text, smart.badge);
      }
    }

    function handleChatSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('chat-input');
      const text = input.value.trim();
      if (!text) return;
      input.value = '';
      queryBioLogic(text);
    }

    function sendQuickPrompt(text) {
      toggleBioLogicDrawer(true);
      queryBioLogic(text);
    }

    function runTraitScanner() {
      const sector = document.getElementById('scan-sector').value;
      const traits = document.getElementById('scan-traits').value.trim();
      if (!traits) {
        document.getElementById('scan-traits').focus();
        return;
      }
      queryBioLogic(`Specimen Identification in ${sector}: ${traits}`);
    }

    function clearChat() {
      document.getElementById('chat-messages').innerHTML = `
        <div class="flex items-start gap-3">
          <div class="w-8 h-8 rounded-lg bg-emerald-400/20 border border-emerald-400/40 flex items-center justify-center text-emerald-300 font-mono text-xs shrink-0">BL</div>
          <div class="bg-forest-900/95 border border-emerald-500/25 rounded-2xl rounded-tl-none p-3.5 text-emerald-50/95 text-xs sm:text-sm leading-relaxed max-w-[90%]">
            Session cleared! Ask <strong class="text-emerald-300">Bio-Logic AI</strong> any new question about nature, animals, plants, or drip irrigation.
          </div>
        </div>
      `;
    }

    // --- 8. INTERACTIVE CLASSROOM QUIZ ---
    const QUIZ_DATA = [
      {
        q: '1. Why is the Great Hornbill called the "farmer of the forest" in Sector 01?',
        options: [
          'It builds underground burrows that aerate soil',
          'It disperses seeds of over 30 native canopy tree species across long distances',
          'It pollinates aquatic lotus flowers at night'
        ],
        answer: 1,
      },
      {
        q: '2. What did ancient buried clay pots (ollas) do as soil became wet?',
        options: [
          'Water flow naturally slowed down without valves or electricity',
          'They boiled the water using solar mirrors',
          'They pumped water uphill using wind turbines'
        ],
        answer: 0,
      },
      {
        q: '3. How does the Sacred Lotus in Sector 02 help maintain clean wetland water?',
        options: [
          'By freezing surface water during summer',
          'By oxygenating sediments and absorbing excess nitrates through its roots',
          'By blocking all sunlight from reaching fish'
        ],
        answer: 1,
      }
    ];

    let quizScore = 0;
    const answeredQuestions = new Set();

    function renderQuiz() {
      const container = document.getElementById('quiz-container');
      container.innerHTML = QUIZ_DATA.map((item, qIdx) => `
        <div class="bg-forest-900/85 rounded-2xl p-5 border border-emerald-500/20 space-y-3">
          <div class="font-medium text-sm sm:text-base text-white">${item.q}</div>
          <div class="grid sm:grid-cols-3 gap-2.5">
            ${item.options.map((opt, oIdx) => `
              <button id="q-${qIdx}-o-${oIdx}" onclick="answerQuiz(${qIdx}, ${oIdx})"
                class="text-left p-3 rounded-xl bg-forest-950/90 hover:bg-forest-800 border border-emerald-500/20 text-xs text-emerald-100/85 transition">
                ${opt}
              </button>
            `).join('')}
          </div>
        </div>
      `).join('');
    }

    function answerQuiz(qIdx, oIdx) {
      if (answeredQuestions.has(qIdx)) return;
      answeredQuestions.add(qIdx);

      const correctIdx = QUIZ_DATA[qIdx].answer;
      const chosenBtn = document.getElementById(`q-${qIdx}-o-${oIdx}`);
      const correctBtn = document.getElementById(`q-${qIdx}-o-${correctIdx}`);

      if (oIdx === correctIdx) {
        quizScore++;
        document.getElementById('quiz-score').textContent = quizScore;
        chosenBtn.classList.add('border-emerald-400', 'bg-emerald-500/25', 'text-white', 'font-semibold');
      } else {
        chosenBtn.classList.add('border-red-400', 'bg-red-500/20', 'text-red-200');
        correctBtn.classList.add('border-emerald-400', 'bg-emerald-500/25', 'text-white', 'font-semibold');
      }
    }

    // --- 9. DRIP WATER SAVINGS CALCULATOR ---
    function updateDripCalc() {
      const plants = parseInt(document.getElementById('drip-plants').value, 10);
      const rate = parseFloat(document.getElementById('drip-rate').value);
      document.getElementById('drip-plants-val').textContent = `${plants} Plants`;
      document.getElementById('drip-rate-val').textContent = `${rate.toFixed(1)} L/hr`;

      const dripTotal = Math.round(plants * rate);
      const savedEst = Math.round(dripTotal * 0.5);
      document.getElementById('drip-out-hr').textContent = `${dripTotal.toLocaleString()} L`;
      document.getElementById('drip-out-saved').textContent = `~${savedEst.toLocaleString()} L/hr`;
    }

    // Initialize everything on load
    window.addEventListener('DOMContentLoaded', () => {
      renderSpecies();
      updateSimulator();
      drawTelemetryChart();
      renderQuiz();
      updateDripCalc();
    });
    window.addEventListener('resize', drawTelemetryChart);
  </script>
</body>
</html>
