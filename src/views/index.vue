<script setup>
const stats = [
  {
    value: '2.500 t',
    line1: 'coletadas por dia em',
    line2: 'Curitiba (Prefeitura, 2026)'
  },
  {
    value: '22,5%',
    line1: 'dos resíduos já',
    line2: 'são reciclados'
  },
  {
    value: '2.094',
    line1: 'composteiras domésticas',
    line2: 'já distribuídas'
  }
]

const threeRs = [
  {
    id: 'reduzir',
    title: 'REDUZIR',
    line1: 'Compre só o necessário',
    line2: 'e evite o desperdício.'
  },
  {
    id: 'reutilizar',
    title: 'REUTILIZAR',
    line1: 'Dê um novo uso a objetos',
    line2: 'antes de descartá-los.'
  },
  {
    id: 'reciclar',
    title: 'RECICLAR',
    line1: 'Separe os recicláveis',
    line2: 'para irem à indústria.'
  }
]

const programs = [
  {
    id: 'lixo',
    color: '#D9822B',
    title: 'Lixo que Não é Lixo',
    description: 'Coleta porta a porta de recicláveis, até 3x por semana.'
  },
  {
    id: 'cambio',
    color: '#183D2B',
    title: 'Câmbio Verde',
    description: 'Trocam-se 4 kg de recicláveis por 1 kg de alimentos.'
  },
  {
    id: 'ecopontos',
    color: '#6C4E3D',
    title: 'Ecopontos',
    description: 'Pontos para descarte de móveis, eletrônicos e óleo de cozinha.'
  },
  {
    id: 'composte',
    color: '#4E8D59',
    title: 'COM-POS-TE Curitiba',
    description: 'Já são 2.094 composteiras domésticas e compostagem comunitária.'
  }
]

const actions = [
  'Separe recicláveis e orgânicos antes de descartar',
  'Leve resíduos especiais a um Ecoponto perto de você',
  'Participe do Câmbio Verde no seu bairro',
  'Comece a compostar, mesmo em pequena escala',
  'Planeje as compras e reduza o desperdício de alimentos'
]
</script>

<template>
  <div class="cartilha-page">
    <!-- Cabeçalho -->
    <header class="hero-header">
      <div class="container">
        <h1 class="hero-title">
          <span class="title-white">Consumo Consciente,</span>
          <span class="title-orange">Curitiba Sustentável</span>
        </h1>
        <p class="hero-subtitle">
          ODS 12 na prática: reduzir, reaproveitar e reciclar no dia a dia
        </p>
        <hr class="hero-divider" />
        <p class="hero-caption">
          Cartilha de conscientização — Gestão de resíduos sólidos em Curitiba
        </p>
      </div>
    </header>

    <!-- Conteúdo Principal -->
    <main>
      <!-- Seção 1: Indicadores, Introdução e 3 Rs -->
      <section class="section-light">
        <div class="container">
          <!-- Indicadores -->
          <div class="stats-grid">
            <div
              v-for="(stat, index) in stats"
              :key="index"
              class="stat-item"
            >
              <strong class="stat-value">{{ stat.value }}</strong>
              <span class="stat-desc">
                {{ stat.line1 }}<br />
                {{ stat.line2 }}
              </span>
            </div>
          </div>

          <!-- Texto introdutório -->
          <p class="intro-text">
            O crescimento do consumo aumenta a quantidade de resíduos que produzimos todos os dias.
            A ODS 12 da Agenda 2030 da ONU propõe um caminho diferente: consumir de forma mais
            consciente e dar um novo destino àquilo que descartamos.
          </p>

          <!-- Os 3 R -->
          <h2 class="section-heading">Os 3 R do consumo consciente</h2>

          <div class="three-r-grid">
            <article
              v-for="item in threeRs"
              :key="item.id"
              class="r-card"
            >
              <div class="r-icon-wrapper" aria-hidden="true">
                <!-- Ícone Reduzir -->
                <svg v-if="item.id === 'reduzir'" viewBox="0 0 64 64" class="r-svg">
                  <circle cx="32" cy="32" r="29" fill="none" stroke="#183D2B" stroke-width="2.5" />
                  <rect x="18" y="21" width="6.5" height="22" rx="2.5" fill="#183D2B" />
                  <rect x="28.75" y="28" width="6.5" height="15" rx="2.5" fill="#183D2B" />
                  <rect x="39.5" y="34" width="6.5" height="9" rx="2.5" fill="#183D2B" />
                </svg>

                <!-- Ícone Reutilizar -->
                <svg v-else-if="item.id === 'reutilizar'" viewBox="0 0 64 64" class="r-svg">
                  <circle cx="32" cy="32" r="29" fill="none" stroke="#183D2B" stroke-width="2.5" />
                  <path
                    d="M21 29 A12 12 0 0 1 42 23"
                    fill="none"
                    stroke="#183D2B"
                    stroke-width="3"
                    stroke-linecap="round"
                  />
                  <polyline
                    points="37,23 42.5,23.5 42,18"
                    fill="none"
                    stroke="#183D2B"
                    stroke-width="3"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                  <path
                    d="M43 35 A12 12 0 0 1 22 41"
                    fill="none"
                    stroke="#183D2B"
                    stroke-width="3"
                    stroke-linecap="round"
                  />
                  <polyline
                    points="27,41 21.5,40.5 22,46"
                    fill="none"
                    stroke="#183D2B"
                    stroke-width="3"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>

                <!-- Ícone Reciclar -->
                <svg v-else viewBox="0 0 64 64" class="r-svg">
                  <circle cx="32" cy="32" r="29" fill="none" stroke="#183D2B" stroke-width="2.5" />
                  <polygon
                    points="32,20 20,40 44,40"
                    fill="none"
                    stroke="#183D2B"
                    stroke-width="1.8"
                    stroke-dasharray="3 3"
                  />
                  <circle cx="32" cy="20" r="4.5" fill="#D9822B" />
                  <circle cx="20" cy="40" r="4.5" fill="#183D2B" />
                  <circle cx="44" cy="40" r="4.5" fill="#4E8D59" />
                </svg>
              </div>

              <h3 class="r-title">{{ item.title }}</h3>
              <p class="r-desc">
                {{ item.line1 }}<br />
                {{ item.line2 }}
              </p>
            </article>
          </div>
        </div>
      </section>

      <!-- Seção 2: Programas de Curitiba -->
      <section class="section-sand">
        <div class="container">
          <h2 class="section-heading">Programas de Curitiba ligados à ODS 12</h2>

          <ul class="programs-list">
            <li
              v-for="program in programs"
              :key="program.id"
              class="program-item"
            >
              <div
                class="program-badge"
                :style="{ backgroundColor: program.color }"
                aria-hidden="true"
              >
                <!-- Lixo que Não é Lixo -->
                <svg v-if="program.id === 'lixo'" viewBox="0 0 24 24" class="badge-svg">
                  <path
                    d="M7 7h10l-1 11H8L7 7zm-2 0h14M9 7V5h6v2"
                    fill="none"
                    stroke="#FFFFFF"
                    stroke-width="1.8"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>

                <!-- Câmbio Verde -->
                <svg v-else-if="program.id === 'cambio'" viewBox="0 0 24 24" class="badge-svg">
                  <path
                    d="M6 9h12m0 0-3-3m3 3-3 3M18 15H6m0 0 3-3m-3 3 3 3"
                    fill="none"
                    stroke="#FFFFFF"
                    stroke-width="1.8"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>

                <!-- Ecopontos -->
                <svg v-else-if="program.id === 'ecopontos'" viewBox="0 0 24 24" class="badge-svg">
                  <circle cx="12" cy="12" r="4.5" fill="#FFFFFF" />
                </svg>

                <!-- COM-POS-TE Curitiba -->
                <svg v-else viewBox="0 0 24 24" class="badge-svg">
                  <path
                    d="M17 7C11 7 7 11 7 17c6 0 10-4 10-10zM7 17l5-5"
                    fill="none"
                    stroke="#FFFFFF"
                    stroke-width="1.8"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </div>

              <div class="program-content">
                <h3 class="program-title">{{ program.title }}</h3>
                <p class="program-desc">{{ program.description }}</p>
              </div>
            </li>
          </ul>
        </div>
      </section>

      <!-- Seção 3: O que você pode fazer hoje -->
      <section class="section-light">
        <div class="container">
          <h2 class="section-heading">O que você pode fazer hoje</h2>

          <ul class="actions-list">
            <li
              v-for="(action, index) in actions"
              :key="index"
              class="action-item"
            >
              <span class="check-circle" aria-hidden="true">
                <svg viewBox="0 0 24 24" class="check-svg">
                  <polyline
                    points="6.5 12.5 10.2 16 17.5 8.5"
                    fill="none"
                    stroke="#D9822B"
                    stroke-width="2.2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </span>
              <span class="action-text">{{ action }}</span>
            </li>
          </ul>
        </div>
      </section>
    </main>

    <!-- Rodapé -->
    <footer class="cartilha-footer">
      <div class="container">
        <p class="footer-meta">
          Meta 12.8 da ODS 12 — garantir informação e conscientização para estilos de vida sustentáveis.
        </p>
        <p class="footer-source">
          Baseado no Relatório de Pesquisa PIEX — ODS 12: Consumo e Produção Responsáveis.
        </p>
        <p class="footer-author">
          Victor Hugo de Souza • RA: 24205859 • Centro Universitário UniDomBosco • Curitiba — PR, 2026.
        </p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;1,400&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');

.cartilha-page {
  --green-dark: #183D2B;
  --green-mid: #4E8D59;
  --orange-accent: #D9822B;
  --brown-earth: #6C4E3D;
  --bg-cream: #F4EFE6;
  --bg-sand: #EAE2D0;
  --text-dark: #1F2922;
  --text-muted: #4A554E;

  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: var(--bg-cream);
  color: var(--text-dark);
  font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
  -webkit-font-smoothing: antialiased;
}

.container {
  width: 100%;
  max-width: 880px;
  margin: 0 auto;
  padding: 0 28px;
  box-sizing: border-box;
}

/* Cabeçalho */
.hero-header {
  background-color: var(--green-dark);
  padding: 44px 0 28px;
  color: #FFFFFF;
}

.hero-title {
  margin: 0 0 14px;
  font-size: clamp(2rem, 4.5vw, 3.1rem);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.02em;
}

.title-white {
  display: block;
  color: #FFFFFF;
}

.title-orange {
  display: block;
  color: var(--orange-accent);
}

.hero-subtitle {
  margin: 0 0 22px;
  font-family: 'Lora', Georgia, serif;
  font-style: italic;
  font-size: clamp(1.05rem, 2vw, 1.32rem);
  color: #EAECE9;
  line-height: 1.4;
}

.hero-divider {
  border: 0;
  height: 1px;
  background-color: rgba(255, 255, 255, 0.22);
  margin: 0 0 16px;
}

.hero-caption {
  margin: 0;
  font-size: 0.9rem;
  font-weight: 500;
  color: #D2DDD6;
  letter-spacing: 0.01em;
}

/* Seções */
.section-light {
  background-color: var(--bg-cream);
  padding: 40px 0 44px;
}

.section-sand {
  background-color: var(--bg-sand);
  padding: 36px 0 40px;
}

/* Indicadores */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  align-items: start;
  text-align: center;
  margin-bottom: 34px;
}

.stat-item {
  padding: 4px 16px;
  position: relative;
}

.stat-item:not(:last-child)::after {
  content: '';
  position: absolute;
  right: 0;
  top: 8%;
  height: 84%;
  width: 1px;
  background-color: rgba(24, 61, 43, 0.16);
}

.stat-value {
  display: block;
  font-size: clamp(1.75rem, 3.2vw, 2.35rem);
  font-weight: 800;
  color: var(--green-dark);
  line-height: 1.15;
  margin-bottom: 6px;
}

.stat-desc {
  display: block;
  font-size: 0.88rem;
  line-height: 1.35;
  color: var(--text-muted);
}

/* Texto introdutório */
.intro-text {
  margin: 0 0 32px;
  font-family: 'Lora', Georgia, serif;
  font-size: clamp(1.05rem, 1.8vw, 1.2rem);
  line-height: 1.55;
  color: var(--text-dark);
}

/* Títulos das seções */
.section-heading {
  margin: 0 0 26px;
  font-size: clamp(1.3rem, 2.4vw, 1.65rem);
  font-weight: 800;
  color: var(--green-dark);
  letter-spacing: -0.01em;
}

/* Os 3 R */
.three-r-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  text-align: center;
}

.r-card {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.r-icon-wrapper {
  width: 72px;
  height: 72px;
  margin-bottom: 14px;
}

.r-svg {
  width: 100%;
  height: 100%;
}

.r-title {
  margin: 0 0 6px;
  font-size: 0.95rem;
  font-weight: 800;
  letter-spacing: 0.04em;
  color: var(--green-dark);
}

.r-desc {
  margin: 0;
  font-size: 0.88rem;
  line-height: 1.4;
  color: var(--text-muted);
}

/* Programas de Curitiba */
.programs-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.program-item {
  display: flex;
  align-items: center;
  gap: 18px;
  padding: 14px 0;
}

.program-item:not(:last-child) {
  border-bottom: 1px solid rgba(24, 61, 43, 0.12);
}

.program-badge {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.badge-svg {
  width: 22px;
  height: 22px;
}

.program-title {
  margin: 0 0 3px;
  font-size: 1.02rem;
  font-weight: 700;
  color: var(--text-dark);
}

.program-desc {
  margin: 0;
  font-family: 'Lora', Georgia, serif;
  font-size: 0.96rem;
  color: var(--text-muted);
  line-height: 1.4;
}

/* Checklist de ações */
.actions-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.action-item {
  display: flex;
  align-items: center;
  gap: 14px;
}

.check-circle {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 1.8px solid var(--orange-accent);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.check-svg {
  width: 16px;
  height: 16px;
}

.action-text {
  font-family: 'Lora', Georgia, serif;
  font-size: 1.06rem;
  color: var(--text-dark);
  line-height: 1.4;
}

/* Rodapé */
.cartilha-footer {
  margin-top: auto;
  background-color: var(--green-dark);
  padding: 24px 0 28px;
  color: #FFFFFF;
}

.footer-meta {
  margin: 0 0 8px;
  font-size: 0.92rem;
  font-weight: 600;
  color: #FFFFFF;
  line-height: 1.45;
}

.footer-source {
  margin: 0 0 4px;
  font-family: 'Lora', Georgia, serif;
  font-style: italic;
  font-size: 0.84rem;
  color: #BDD0C5;
}

.footer-author {
  margin: 0;
  font-family: 'Lora', Georgia, serif;
  font-size: 0.84rem;
  color: #BDD0C5;
}

/* Responsividade Mobile */
@media (max-width: 640px) {
  .container {
    padding: 0 20px;
  }

  .stats-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .stat-item:not(:last-child)::after {
    display: none;
  }

  .stat-item:not(:last-child) {
    padding-bottom: 20px;
    border-bottom: 1px solid rgba(24, 61, 43, 0.14);
  }

  .three-r-grid {
    grid-template-columns: 1fr;
    gap: 28px;
  }
}
</style>
