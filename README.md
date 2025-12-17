<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>PULSE SOLUÇÕES IA</title>
<style>
:root{ --bg:#070708; --card:#121213; --muted:#9ea6ad; --accent:#8e39eb; --white:#fff; --blue:#1FB6FF; --green:#00ff00; --brown:#ff8000; --center:#F7E91E; --glass: rgba(255,255,255,0.03); --touch:18px; }
*{box-sizing:border-box;font-family:Inter,"Segoe UI",Roboto,Arial,sans-serif}
html,body{height:100%;margin:0;background:var(--bg);color:var(--white);-webkit-font-smoothing:antialiased}
.container{max-width:1200px;margin:0 auto;padding:8px}
header{display:flex;justify-content:space-between;align-items:center;margin-bottom:-1px;gap:12px}
header h1{margin:0;color:var(--accent);font-size:18px;letter-spacing:.6px}
.small{color:var(--muted);font-size:13px;cursor:pointer}
.small-ghost{background:transparent;border:1px solid rgba(255,255,255,0.04);padding:8px;border-radius:8px;color:var(--muted)}
.card{background:var(--card);padding:16px;border-radius:8px;border:1px solid rgba(255,255,255,0.03);box-shadow:0 2px 8px rgba(0,0,0,0.5);margin-bottom:-9px}
.status-pill{display:inline-block;padding:2px 10px;border-radius:24px;background:rgba(255,255,255,0.02);color:var(--muted);font-weight:700;margin:8px 0}
.meta{display:flex;gap:18px;flex-wrap:wrap;margin-top:6px}
.produto{color:var(--accent);font-weight:700;margin-top:8px}
.note{color:var(--muted);font-size:13px}
.event-card{border:2px solid rgba(142,57,235,0.12);position:relative;display:flex;flex-direction:column;justify-content:space-between;min-height:100px}
.event-header{display:flex;justify-content:space-between;align-items:flex-start;gap:12px}
.obs-btn{background:transparent;border:2px solid rgba(255,255,255,0.06);color:var(--white);padding:8px 12px;border-radius:20px;cursor:pointer}
.timer{font-size:60px;font-weight:700;text-align:center;margin:6px 0;color:var(--blue)}
.event-actions{display:flex;justify-content:center;gap:12px}
button.primary{background:var(--accent);border:none;color:#fff;padding:10px 50px;border-radius:28px;cursor:pointer;touch-action:manipulation}
button.secondary{background:transparent;border:2px solid rgba(255,255,255,0.06);color:#fff;padding:10px 20px;border-radius:20px;cursor:pointer}
.oee-row{display:flex;gap:12px;margin-top:12px;flex-wrap:wrap}
.oee-card{display:flex;gap:18px;align-items:stretch;padding:20px;flex-direction:row;justify-content:space-between;min-height:100px;position:relative}
.oee-metrics{flex:1;display:flex;flex-direction:column;gap:12px;justify-content:space-between}
.metric{display:flex;flex-direction:column;flex:1;justify-content:space-between;padding:8px;border-radius:8px;background:rgba()}
.metric-label{color:#fff;font-size:14px}
.metric-value{font-weight:500;margin:2px 0;font-size:22px}
.meter{background:var(--glass);height:10px;border-radius:8px;overflow:hidden}
.meter-fill{height:100%;background:var(--blue);width:0%;transition:width .6s ease}
.meter-fill.brown{background:var(--brown)}
.meter-fill.green{background:var(--green)}
.oee-donut{width:220px;display:flex;align-items:center;justify-content:center;}
.circular-chart{width:160px;height:160px;transform:rotate(0deg)}
.circular-chart .bg{fill:none;stroke:#222;stroke-width:0}
.circular-chart .circle{fill:none;stroke-width:2;stroke-linecap:round;transition:stroke-dasharray .6s, stroke-dashoffset .6s}
.donut-number{fill:#fff;font-size:0.6em;text-anchor:middle;transform:rotate(0deg)}
.donut-label{fill:#fff;font-size:0.3em;text-anchor:middle;transform:rotate(0deg)}
#event-screen,#subevent-screen,#historico-screen,#login-screen,#prod-screen{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.96);padding:18px;z-index:14000;color:#fff;overflow:auto}
.event-screen-top{display:flex;align-items:center;gap:12px;margin-bottom:12px;font-size:18px}
.event-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}

.event-btn{
  background:#ffffff;
  color:#111;
  border:1px solid #e3e3e3;
  border-radius:16px;
  min-height:110px;
  padding:14px;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:6px;
  cursor:pointer;
  transition:all .15s ease;
}
.event-btn:hover{transform:scale(1.03);box-shadow:0 6px 16px rgba(0,0,0,.12)}
.event-btn .code{
  font-size:28px;
  font-weight:800;
}
.event-btn .label{
  font-size:13px;
  font-weight:600;
  text-align:center;
  color:#555;
}

.event-btn:hover{background:var(--accent);color:#fff;transform:translateY(-3px)}
#subevent-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-top:12px}

.subevent-item{
  background:#ffffff;
  color:#111;
  border:1px solid #e3e3e3;
  border-radius:16px;
  min-height:110px;
  padding:14px;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:6px;
  cursor:pointer;
  transition:all .15s ease;
}
.subevent-item:hover{transform:scale(1.03);box-shadow:0 6px 16px rgba(0,0,0,.12)}
.subevent-item .code{
  font-size:28px;
  font-weight:800;
}
.subevent-item .label{
  font-size:13px;
  font-weight:600;
  text-align:center;
  color:#555;
}

.subevent-item.active{background:rgba(142,57,235,0.12);border-color:var(--accent)}
.historic-card{background:#111;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.06);margin-bottom:10px}
.chart-card{display:flex;gap:12px;align-items:flex-start;padding:12px;flex-wrap:wrap}
.chart-left{flex:1;min-width:200px}
.chart-right{width:260px;max-width:260px}
.bar{height:18px;border-radius:6px;display:inline-block;vertical-align:middle;transition:width .6s ease}
.filters{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-bottom:12px}
.filter-item{display:flex;flex-direction:column;gap:6px;} 
.filter-item label{font-size:12px;color:var(--muted)}
@media(max-width:1024px){ .event-grid{grid-template-columns:repeat(2,1fr)} .chart-right{display:none} .top{flex-direction:column} .timer{font-size:40px} header{flex-direction:column;align-items:flex-start;gap:8px} }
@media(max-width:600px){ body{padding:12px} .timer{font-size:32px} button.primary{padding:12px 18px;border-radius:12px} .event-btn{padding:12px;font-size:14px} .event-grid{grid-template-columns:repeat(2,1fr)} .oee-row{flex-direction:column} .chart-card{flex-direction:column} .chart-right{display:none} .circular-chart{width:110px;height:110px} }
.layout-2cols{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.left-col{display:flex;flex-direction:column;gap:18px}
.card.status-card{padding:0 18px;min-height:100px}
.card.oee-big{padding:18px;min-height:290px}
.right-col{display:flex;flex-direction:column;gap:18px}
.card.event-timer-big{padding:18px;min-height:438px}
.card.top-events{padding:18px;min-height:260px}
.oee-menu-btn{position:absolute;top:12px;right:12px;font-size:20px;cursor:pointer;color:#fff;opacity:.8;z-index:120}
.oee-top-slide{position:fixed;left:0;right:0;bottom:-100%;height:58%;background:var(--card);border-top-left-radius:18px;border-top-right-radius:18px;padding:18px;transition:.45s cubic-bezier(.2,.8,.2,1);z-index:16000;display:flex;flex-direction:column}
.oee-top-slide.show{bottom:0}
.oee-top-item{padding:10px 0;display:flex;justify-content:space-between;border-bottom:1px solid rgba(255,255,255,0.03);color:#fff}
.pareto-container{display:flex;flex-direction:column;gap:12px}
.pareto-item{display:grid;grid-template-columns:1fr 220px auto auto;column-gap:16px;align-items:center}
.pareto-label{color:#fff;font-size:13px;font-weight:700;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.pareto-bar{height:14px;background:var(--blue);border-radius:8px}
.pareto-value{color:#ccc;font-size:13px;white-space:nowrap;text-align:right}
.pareto-percent{color:#ccc;font-size:13px;white-space:nowrap;text-align:right}
.login-card{max-width:420px;margin:40px auto;background:var(--card);padding:18px;border-radius:12px}
.input{padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:var(--white);width:100%}
.row{display:flex;gap:8px;align-items:center}
/* small modal styles we add for confirmation and order/meta screens to match look */
.modal-confirm{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.9);z-index:20000;justify-content:center;align-items:center}
.modal-confirm .box{background:var(--card);padding:18px;border-radius:12px;max-width:420px;width:90%}
.screen{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.96);padding:18px;z-index:14000;color:#fff;overflow:auto}

@media (min-width: 1400px){
  .event-grid{grid-template-columns:repeat(6,1fr);}
}
@media (max-width: 1024px){
  .event-grid{grid-template-columns:repeat(4,1fr);}
}
@media (max-width: 768px){
  .event-grid{grid-template-columns:repeat(3,1fr);}
}
@media (max-width: 480px){
  .event-grid{grid-template-columns:repeat(2,1fr);}
}


.subevent-grid,
.subevents,
#subevents{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(120px, 1fr));
  gap:16px;
}

@media (min-width: 1400px){
  .subevent-grid,
  .subevents,
  #subevents{grid-template-columns:repeat(6,1fr);}
}
@media (max-width: 1024px){
  .subevent-grid,
  .subevents,
  #subevents{grid-template-columns:repeat(4,1fr);}
}
@media (max-width: 768px){
  .subevent-grid,
  .subevents,
  #subevents{grid-template-columns:repeat(3,1fr);}
}
@media (max-width: 480px){
  .subevent-grid,
  .subevents,
  #subevents{grid-template-columns:repeat(2,1fr);}
}

/* GRID FIXO 6 COLUNAS PARA EVENTOS */
.subevent-grid,
.subevents,
#subevents{
  display:grid;
  grid-template-columns:repeat(6, 1fr);
  gap:16px;
}


/* GRID FIXO 6 COLUNAS PARA GRUPOS E EVENTOS */
.event-grid,
.group-grid,
.subevent-grid,
.subevents,
#subevents{
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 16px;
}


/* FORÇAR EVENTOS EM GRID 6xN (corrige layout em lista) */
#event-screen .event-list,
#event-screen .events,
#event-screen .event-container,
.event-list,
.events{
  display: grid !important;
  grid-template-columns: repeat(6, 1fr) !important;
  gap: 16px !important;
}

/* BOTÕES DE EVENTO COMO CARD */
#event-screen .event-btn{
  width: 100% !important;
  min-height: 110px !important;
  border-radius: 16px !important;
  display: flex !important;
  flex-direction: column !important;
  justify-content: center !important;
  align-items: center !important;
  background: #ffffff !important;
  color: #111 !important;
  border: 1px solid #e3e3e3 !important;
  font-weight: 700 !important;
  text-align: center !important;
}


/* ===============================
   HARD FIX – EVENTOS EM GRADE 6xN
   =============================== */

/* Container real dos botões de eventos */
#event-screen > div,
#event-screen .content,
#event-screen .panel,
#event-screen .event-list,
#event-screen .events {
  display: grid !important;
  grid-template-columns: repeat(6, minmax(0, 1fr)) !important;
  gap: 16px !important;
}

/* Neutraliza qualquer layout de lista */
#event-screen .event-btn {
  width: auto !important;
  max-width: none !important;
  min-height: 110px !important;
  margin: 0 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  text-align: center !important;
}

/* Remove estilos herdados de lista */
#event-screen .event-btn:not(:last-child){
  margin-bottom: 0 !important;
}


/* ===============================
   MES / SCADA – GRID FIXO 6xN
   (APLICADO EM GRUPOS E EVENTOS)
   =============================== */
.event-grid,
#subevent-grid,
.group-grid{
  display:grid !important;
  grid-template-columns:repeat(6,1fr) !important;
  gap:16px !important;
}

/* ===============================
   BOTÕES TIPO CARD (MES)
   =============================== */
.event-btn,
.subevent-item{
  background:#ffffff !important;
  color:#222 !important;
  border:1px solid #e6e6e6 !important;
  border-radius:6px !important;
  min-height:100px !important;
  padding:10px !important;
  display:flex !important;
  flex-direction:column !important;
  align-items:center !important;
  justify-content:center !important;
  cursor:pointer !important;
  transition:all .12s ease !important;
}

.event-btn:hover,
.subevent-item:hover{
  border-color:var(--accent) !important;
  box-shadow:0 0 0 2px rgba(142,57,235,.15) !important;
}

/* Código grande */
.card-code{
  font-size:26px;
  font-weight:800;
  line-height:1;
  color:#333;
}

/* Texto pequeno */
.card-label{
  margin-top:6px;
  font-size:11px;
  text-transform:uppercase;
  color:#777;
  text-align:center;
  padding:0 6px;
}

</style>

</head>
<body>
<div class="container" id="main-screen">
  <header>
    <h1 style="font-size: 22px;">PULSE SOLUÇÕES IA</h1>
    <div style="position:relative;">
      <div id="menu-dots" class="small-ghost" style="padding:8px 12px;cursor:pointer;user-select:none;">⋮</div>
      <div id="menu-dropdown" style="display:none;position:absolute;right:0;top:38px;background:var(--card);border:1px solid rgba(255,255,255,0.08);border-radius:8px;min-width:160px;z-index:9999;">
        <div class="small" id="menu-historico" style="padding:10px 14px;cursor:pointer;border-bottom:1px solid rgba(255,255,255,0.05);">Histórico</div>
        <div class="small" id="menu-login" style="padding:10px 14px;cursor:pointer;border-bottom:1px solid rgba(255,255,255,0.05);">Login</div>
        <div class="small" id="menu-logout" style="padding:10px 14px;cursor:pointer;">Sair / Trocar usuário</div>
        <div class="small" id="menu-reset" style="padding:10px 14px;cursor:pointer;">🧹 Resetar Sistema</div>
      </div>
    </div>
  </header>

  <main>
    <div class="layout-2cols">
      <div class="left-col">
        <div class="card status-card">
          <label style="font-weight: bold;">STATUS</label>
          <div id="status-pill" class="status-pill">PARADO</div>
          <div class="meta">
            <div><strong>SKU</strong><div id="sku">10000122</div></div>
            <div><strong>ORDEM</strong><div id="ordem">05</div></div>
            <div><strong>PRODUZIDO</strong><div id="produzido">0</div></div>
            <div style="margin-top:4px">
            <button id="btn-prod" class="primary" style="padding:0;width:110%;margin-top:0px;font-size:14px;font-weight: bold;">REGISTRAR PRODUÇÃO</button>
          </div>
          </div>
          <div class="produto" id="produto">PAO FRANCES DE 80G - RÁPIDO</div>
        </div>

        <div class="card oee-card oee-big">
          <div id="oee-menu-btn" class="oee-menu-btn" title="Mais">⋮</div>
          <div class="oee-metrics">
            <div class="metric">
              <div class="metric-label" style="font-size: 18px;">Disponibilidade</div>
              <div style="color:#1FB6FF;" class="metric-value" id="avail-value" >0%</div>
              <div class="meter"><div class="meter-fill" id="avail-bar"></div></div>
            </div>
            <div class="metric">
              <div class="metric-label" style="font-size: 18px;">Performance</div>
              <div style="color:#ff8000;" class="metric-value" id="perf-value">0%</div>
              <div class="meter"><div class="meter-fill brown" id="perf-bar"></div></div>
            </div>
            <div class="metric">
              <div class="metric-label" style="font-size: 18px;">Qualidade</div>
              <div style="color:#00ff00;" class="metric-value" id="qual-value">0%</div>
              <div class="meter"><div class="meter-fill green" id="qual-bar"></div></div>
            </div>
          </div>

          <div class="oee-donut">
            <!-- SVG donut with 3 arcs: availability (blue), performance (orange), quality (green) -->
            <svg viewBox="0 0 36 36" class="circular-chart" role="img" aria-label="OEE donut">
              <!-- background circle -->
              <path class="bg" d="M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831"></path>

              <!-- three arcs: draw on same path but separated by dashoffset -->
              <!-- Availability arc -->
              <path id="donut-avail" class="circle" stroke="#1FB6FF" d="M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831"></path>
              <!-- Performance arc -->
              <path id="donut-perf" class="circle" stroke="#ff8000" d="M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831"></path>
              <!-- Quality arc -->
              <path id="donut-qual" class="circle" stroke="#00ff00" d="M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831"></path>

              <!-- center text: OEE label and percent -->
              <text x="18" y="15" class="donut-label">OEE</text>
              <text x="18" y="24" class="donut-number" id="donut-number">0%</text>
            </svg>
          </div>
        </div>
      </div>

      <div class="right-col">
        <div class="card event-card event-timer-big">
          <div class="event-header">
            <div>
              <h3>EVENTO EM ANDAMENTO</h3>
              <div style="color:#8e39eb; font-weight: bold;" id="event-sub">07 - PRODUÇÃO</div>
              <div class="small" id="event-start">Início --/--/---- --:--:--</div>
            </div>
            <button style="background:#8e39eb;" class="obs-btn" id="btn-obs">Observações</button>
          </div>

          <div class="timer" id="timer">00:00:00</div>

          <div class="event-actions">
            <button id="btn-start" class="primary">INICIAR</button>
          </div>

          <div style="margin-top:2px;text-align: center;" class="small">Clique em <strong>INICIAR</strong> para selecionar o evento.</div>
        </div>

        <div class="card chart-card top-events">
          <div class="chart-left">
            <div style="color:var(--muted);font-weight:600;margin-bottom:8px">Diagrama de Pareto</div>
            <div id="pareto-block" class="pareto-container"></div>
          </div>
          <svg id="pareto-svg" width="0%" height="0"></svg>
        </div>
      </div>
    </div>
  </main>

  <footer style="margin-top:18px" class="small"></footer>
</div>

<!-- overlays and modals omitted for brevity earlier but included below -->

<div id="event-screen" aria-hidden="true">
  <div class="event-screen-top">
    <div id="event-back-btn" style="cursor:pointer;color:var(--accent);font-weight:700;">⬅ GRUPO DE EVENTOS</div>
    <div style="flex:1"></div>
  </div>
  <div class="event-grid group-grid" role="list">
    <div class="event-btn" role="button" data-group="TODOS"><div class="card-label">TODOS</div></div>
    <div class="event-btn" role="button" data-group="MANUTENÇÃO"><div class="card-label">MANUTENÇÃO</div></div>
    <div class="event-btn" role="button" data-group="ORDEM/LOTE"><div class="card-label">ORDEM / LOTE</div></div>
    <div class="event-btn" role="button" data-group="SETUP"><div class="card-label">SETUP</div></div>
    <div class="event-btn" role="button" data-group="PARADAS"><div class="card-label">PARADAS</div></div>
    <div class="event-btn" role="button" data-group="PROGRAMADAS"><div class="card-label">PROGRAMADAS</div></div>
  </div>
</div>

<div id="subevent-screen" aria-hidden="true">
  <div class="event-screen-top">
    <div id="subevent-back-btn" style="cursor:pointer;color:var(--accent);font-weight:700;">⬅ VOLTAR</div>
    <div style="flex:1"></div>
  </div>
  <h2 id="subevent-title" style="color:var(--accent);"></h2>
  <div id="subevent-grid"></div>
</div>

<div id="historico-screen" aria-hidden="true">
  <div class="event-screen-top">
    <div id="historico-back-btn" style="cursor:pointer;color:var(--accent);font-weight:700;">⬅ VOLTAR</div>
    <div style="flex:1"></div>
    <div style="font-size:20px;color:var(--accent);font-weight:700;">Histórico</div>
  </div>

  <div style="margin-bottom:12px">
    <button id="historico-export" class="secondary" style="margin-right:8px;padding:8px 12px;border-radius:8px;">Exportar CSV</button>
    <button id="historico-clear" class="secondary" style="padding:8px 12px;border-radius:8px;">Limpar histórico</button>
  </div>

  <div id="historico-list"></div>
</div>

<div id="login-screen" aria-hidden="true">
  <div class="login-card">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
      <div style="font-size:18px;color:var(--accent);font-weight:700">Login (Mock)</div>
      <div id="login-close" style="cursor:pointer;color:var(--muted)">✕</div>
    </div>

    <div style="display:flex;flex-direction:column;gap:8px">
      <label>Usuário</label>
      <input id="login-username" class="input" placeholder="nome" />
      <label>Senha</label>
      <input id="login-password" class="input" type="password" placeholder="123" />
      <label>Perfil</label>
      <select id="login-role" class="input">
        <option value="operador">Operador</option>
        <option value="supervisor">Supervisor</option>
      </select>
      <div style="display:flex;gap:8px;justify-content:flex-end;margin-top:8px">
        <button id="login-btn" class="primary">Entrar</button>
      </div>
      <div style="margin-top:8px;color:var(--muted);font-size:13px">Observação: este login é mock. Para ambiente real, conectaremos a API.</div>
    </div>
  </div>
</div>

<div id="prod-screen" aria-hidden="true">
  <div style="max-width:420px;margin:40px auto;background:var(--card);padding:18px;border-radius:12px">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
      <div style="font-size:18px;color:var(--accent);font-weight:700">Registrar Produção</div>
      <div id="prod-close" style="cursor:pointer;color:var(--muted);font-size:20px">✕</div>
    </div>

    <label>Quantidade BOAS</label>
    <input id="input-boas" class="input" type="number" placeholder="0">

    <label style="margin-top:12px">Quantidade RUINS</label>
    <input id="input-ruins" class="input" type="number" placeholder="0">

    <div style="display:flex;gap:8px;margin-top:14px">
      <button id="prod-confirm" class="primary" style="flex:1">Confirmar</button>
      <button id="prod-cancel" class="secondary" style="flex:1">Cancelar</button>
    </div>

    <div style="margin-top:10px;color:var(--muted);font-size:13px">Observação: total produzido será boas + ruins.</div>
  </div>
</div>

<!-- Confirmation modal (used for 03 / 09 / 20) -->
<div id="modal-confirm" class="modal-confirm" aria-hidden="true">
  <div class="box">
    <h3 id="confirm-text">Confirmação</h3>
    <div style="display:flex;gap:12px;margin-top:12px">
      <button id="confirm-yes" class="primary" style="flex:1">SIM</button>
      <button id="confirm-no" class="secondary" style="flex:1">NÃO</button>
    </div>
  </div>
</div>

<!-- Order selection screen (full-screen style consistent with rest) -->
<div class="screen" id="order-screen" style="display:none;flex-direction:column;align-items:center;justify-content:flex-start;padding:20px;">
  <div style="display:flex;align-items:center;justify-content:space-between;width:100%;max-width:700px;margin-bottom:12px">
    <h2 style="margin:0;color:var(--accent);">Selecione a OP</h2>
    <div id="orderClose" style="cursor:pointer;color:var(--muted);font-weight:700">FECHAR ✕</div>
  </div>
  <div id="order-list" style="width:100%;max-width:700px;"></div>
</div>

<!-- Meta input screen (asked after selecting OP) -->
<div class="screen" id="meta-screen" aria-hidden="true" style="display:none;align-items:center;justify-content:flex-start;padding:20px;">
  <div style="max-width:480px;width:100%;background:var(--card);padding:14px;border-radius:10px">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
      <div style="font-size:18px;color:var(--accent);font-weight:700" id="meta-title">Meta OP</div>
      <div id="metaClose" style="cursor:pointer;color:var(--muted)">✕</div>
    </div>
    <label>Meta (unidades)</label>
    <input id="metaInput" class="input" placeholder="Ex: 1000" type="number" />
    <div style="display:flex;gap:8px;margin-top:12px">
      <button id="metaConfirm" class="primary" style="flex:1">Confirmar</button>
      <button id="metaCancel" class="secondary" style="flex:1">Cancelar</button>
    </div>
  </div>
</div>

<script>
/* ====================================================
   LÓGICA PRINCIPAL - Unificado completo (FINAL)
   - Mantive todas suas funções originais e variáveis.
   - Inject: order selection screen, confirmation modal, meta screen.
   - Modified: start button flow to implement "Opção A" (startTempEvent)
   - Added: confirmation handling for 03 / 09 / 20.
   ==================================================== */

const LS_KEY = 'oee_partial_state_v1_v2_final';
const EVENTOS_PRODUTIVOS = ["07 - PRODUÇÃO"];
const defaultState = {
  needsSetupAfterOrder: false,
  event:{ name:'07 - PRODUÇÃO', startedAt: null, running:false, elapsed:0 },
  sku:'10000122', ordem:'05', produto:'MASSA CONG P/ PAO FRANCES DE 80G - RÁPIDO',
  produzido:0, boas:0, ruins:0, cicloIdealHora: 11,
  stops:[], availability:0, performance:0, quality:0, oee:0,
  user: { name: null, role: 'operador' }
};
function loadState(){ try{ const raw = localStorage.getItem(LS_KEY); return raw ? JSON.parse(raw) : JSON.parse(JSON.stringify(defaultState)); }catch(e){ console.warn('loadState error', e); return JSON.parse(JSON.stringify(defaultState)); }}
function saveState(s){ try{ localStorage.setItem(LS_KEY, JSON.stringify(s)); }catch(e){ console.warn('saveState error', e); }}
let state = loadState();
const el = id => document.getElementById(id);
function secToHMS(sec){ sec = Math.max(0, Math.floor(sec)); const h = String(Math.floor(sec/3600)).padStart(2,'0'); const m = String(Math.floor((sec%3600)/60)).padStart(2,'0'); const s = String(sec%60).padStart(2,'0'); return `${h}:${m}:${s}`; }
function formatHours(sec){ return (sec/3600).toFixed(1) + 'h'; }
function guessTurno(ts){ const d = new Date(ts); const h = d.getHours(); if(h >= 6 && h < 14) return 'manhã'; if(h >= 14 && h < 22) return 'tarde'; return 'noite'; }
const EVENT_GROUPS = { 'TODOS': ['01 - START UP-INICIO DE TURNO','02 - MANUTENÇÃO CORRETIVA','03 - TROCA DE ORDEM/LOTE','05 - SETUP/AGUARDANDO PRODUTO','06 - AGUARDANDO MANUTENTOR','07 - PRODUÇÃO','08 - MANUTENÇÃO PREVENTIVA','09 - DESCARTE DE ORDEM/LOTE','10 - DEGELO','11 - REFEIÇÃO','12 - FALTA DE MATERIAL','13 - FALTA DE MÃO DE OBRA','14 - ESPERA DA QUALIDADE','15 - AGUARDANDO ORDEM DE PRODUÇÃO','16 - AJUSTE OPERACIONAL','17 - AGUARDANDO PRODUTO','18 - TROCA DE TURNO','19 - FIM DE TURNO - ENCERRAMENTO','20 - FIM DE ORDEM/LOTE','21 - LIMPEZA/HIGIENE','22 - FALHA DE UTILIDADES','23 - TREINAMENTO/EVENTO','24 - REUNIÃO','25 - OUTROS'], 'MANUTENÇÃO': ['02 - MANUTENÇÃO CORRETIVA','06 - AGUARDANDO MANUTENTOR','08 - MANUTENÇÃO PREVENTIVA'], 'ORDEM/LOTE': ['07 - PRODUÇÃO','03 - TROCA DE ORDEM/LOTE','20 - FIM DE ORDEM/LOTE','09 - DESCARTE DE ORDEM/LOTE'], 'SETUP': ['01 - START UP','05 - SETUP'], 'PARADAS': ['12 - FALTA DE MATERIAL','25 - OUTROS','13 - FALTA DE MÃO DE OBRA','14 - ESPERA DA QUALIDADE','15 - AGUARDANDO ORDEM DE PRODUÇÃO','16 - AJUSTE OPERACIONAL','17 - AGUARDANDO PRODUTO','21 - LIMPEZA/HIGIENE','22 - FALHA DE UTILIDADES','23 - TREINAMENTO/EVENTO'], 'PROGRAMADAS': ['11 - REFEIÇÃO','01 - START UP','18 - TROCA DE TURNO','19 - FIM DE TURNO - ENCERRAMENTO','10 - DEGELO','24 - REUNIÃO'] };
function totalStopsSeconds(stops){ return (stops || []).reduce((acc,s) => acc + (s.duracao != null ? s.duracao : (s.fim && s.inicio ? Math.floor((s.fim - s.inicio)/1000) : 0)), 0); }
function computeTotalsFiltered(filters, includeRunning = true){ const totals = {}; const list = (state.stops || []).slice(); list.forEach(s => { const name = s.nome || '—'; const dur = s.duracao != null ? s.duracao : (s.fim && s.inicio ? Math.floor((s.fim - s.inicio)/1000) : 0); totals[name] = (totals[name] || 0) + Math.max(0, dur); }); if(includeRunning && state.event && state.event.running && state.event.startedAt){ const name = state.event.name || '—'; const elapsedNow = Math.floor((Date.now() - state.event.startedAt)/1000); totals[name] = (totals[name] || 0) + elapsedNow; } return totals; }
function computeOperatingSeconds(stops, includeRunning = true) { let total = 0; (stops || []).forEach(s => { if (EVENTOS_PRODUTIVOS.includes(s.nome)) { const dur = s.duracao != null ? s.duracao : (s.fim && s.inicio ? Math.floor((s.fim - s.inicio)/1000) : 0); total += Math.max(0, dur); } }); if (includeRunning && state.event && state.event.running && state.event.startedAt) { if (EVENTOS_PRODUTIVOS.includes(state.event.name)) { const elapsed = Math.floor((Date.now() - state.event.startedAt) / 1000); total += elapsed; } } return total; }
function computeAvailabilityFromStops(stops, includeRunning = true){ const totals = computeTotalsFiltered(null, includeRunning); const totalGeral = Object.values(totals).reduce((a,b)=>a+b,0); if(totalGeral <= 0) return 0; const operating = computeOperatingSeconds(stops, includeRunning); return Math.round((operating / totalGeral) * 100); }
function computePerformance(produced, operatingSec, cicloIdealHora){
    if (operatingSec <= 0 || cicloIdealHora <= 0) return 0;
    const idealCount = (operatingSec / 3600) * cicloIdealHora;
    return Math.round((produced / idealCount) * 100);
}
function computeQuality(boas, total){ if(total <= 0) return 0; return Math.round((boas / total) * 100); }
function computeOEE(a,p,q){ return Math.round((a/100)*(p/100)*(q/100)*100); }
const STATUS_COLORS = { PRODUCAO: '#08cf30', PARADA: '#ff3b30', SETUP: '#ffa500', MANUTENCAO: '#1fb6ff' };
function detectCategory(eventName){ if(!eventName) return 'PARADA'; const n = eventName.toString().toUpperCase(); if(n.includes('PRODU') || n.includes('07 -')) return 'PRODUCAO'; if(n.includes('SETUP') || n.includes('START UP') || n.includes('05 -') || n.includes('01 -')) return 'SETUP'; if(n.includes('MANUT') || n.includes('02 -') || n.includes('08 -')) return 'MANUTENCAO'; return 'PARADA'; }
function applyStatusColor(eventName){ const cat = detectCategory(eventName); const elP = el('status-pill'); if(elP){ elP.style.background = STATUS_COLORS[cat] || STATUS_COLORS.PARADA; elP.style.color = '#fff'; elP.textContent = (cat === 'PRODUCAO' ? 'PRODUÇÃO' : cat === 'PARADA' ? 'PARADA' : cat === 'SETUP' ? 'SETUP' : 'MANUTENÇÃO'); } }

/* ---------------- existing screens handlers ---------------- */
const eventScreen = el('event-screen'), subScreen = el('subevent-screen'), subGrid = el('subevent-grid');
function openEventScreen(){ if(eventScreen){ eventScreen.style.display='block'; eventScreen.setAttribute('aria-hidden','false'); document.body.style.overflow='hidden'; } }
function closeEventScreen(){ if(eventScreen){ eventScreen.style.display='none'; eventScreen.setAttribute('aria-hidden','true'); document.body.style.overflow=''; } }
function openSubScreen(){ if(subScreen){ subScreen.style.display='block'; subScreen.setAttribute('aria-hidden','false'); document.body.style.overflow='hidden'; } }
function closeSubScreen(){ if(subScreen){ subScreen.style.display='none'; subScreen.setAttribute('aria-hidden','true'); document.body.style.overflow=''; subGrid.innerHTML=''; } }

/* ---------- Temporary event logic (Start immed., before selection) ---------- */
function startTempEvent(){
  const now = Date.now();
  // If already running a proper event, don't override
  if(state.event && state.event.running) return;
  // Start a temporary placeholder event
  state.event = {
    name: "SELECIONE O EVENTO",
    startedAt: now,
    running: true,
    elapsed: 0
  };
  saveState(state);
  updateUI();
  startLiveTimer();
}

/* ---------- show subevents for a group (reused) ---------- */

function showSubevents(group){
  subGrid.innerHTML = '';
  const list = EVENT_GROUPS[group] || [];
  list.forEach(item=>{
    const d = document.createElement('div');
    d.className = 'subevent-item';

    // Split "07 - PRODUÇÃO" => code + label
    let code = item;
    let label = '';
    if(item.includes(' - ')){
      const parts = item.split(' - ');
      code = parts[0].trim();
      label = parts.slice(1).join(' - ').trim();
    }

    const c = document.createElement('div');
    c.className = 'card-code';
    c.textContent = code;

    const l = document.createElement('div');
    l.className = 'card-label';
    l.textContent = label || group;

    d.appendChild(c);
    d.appendChild(l);
    d.onclick = ()=> selectSubevent(item);
    subGrid.appendChild(d);
  });
  el('subevent-title').textContent = group;
  closeEventScreen();
  openSubScreen();
}


/* ---------- Confirmation modal handling (for 03/09/20) ---------- */
const modalConfirm = el('modal-confirm');
const confirmText = el('confirm-text');
const confirmYes = el('confirm-yes');
const confirmNo = el('confirm-no');
function openConfirm(text, onYes){
  if(confirmText) confirmText.textContent = text || 'Confirma?';
  if(confirmYes){
    confirmYes.onclick = ()=>{ closeConfirm(); try{ onYes && onYes(); }catch(e){console.warn(e);} };
  }
  if(confirmNo) confirmNo.onclick = closeConfirm;
  if(modalConfirm){ modalConfirm.style.display = 'flex'; modalConfirm.setAttribute('aria-hidden','false'); document.body.style.overflow='hidden'; }
}
function closeConfirm(){ if(modalConfirm){ modalConfirm.style.display = 'none'; modalConfirm.setAttribute('aria-hidden','true'); document.body.style.overflow=''; } }

/* ---------- when a subevent is selected ---------- */
function selectSubevent(name){
  // If this is a critical order action, ask confirmation first
  const code = (name||'').toString().trim().slice(0,2);
  if(code === '03'){
    openConfirm(`Deseja realizar ${name}?`, ()=>{
      stopCurrentEvent();
      saveState(state);
      updateUI();
      // vai direto para seleção de OP
      openOrderScreen();
    });
    return;
  }

  const now = Date.now();
  state.stops = state.stops || [];

  // ----------------------------------------------------------
// FECHAMENTO CONTÍNUO (SEM PERDER SEGUNDOS ENTRE EVENTOS)
// ----------------------------------------------------------
if(state.event && state.event.startedAt){

    if(waitingNextEvent){
        const now2 = Date.now();
        const elapsedOld2 = Math.floor((now2 - state.event.startedAt)/1000);

        state.stops.push({
            nome: state.event.name,
            inicio: state.event.startedAt,
            fim: now2,
            duracao: elapsedOld2,
            turno: guessTurno(state.event.startedAt)
        });

        waitingNextEvent = false;

    } else {
        if(state.event.running && state.event.name.toUpperCase() !== "SELECIONE O EVENTO"){
            const now2 = Date.now();
            const elapsedOld2 = Math.floor((now2 - state.event.startedAt)/1000);

            state.stops.push({
                nome: state.event.name,
                inicio: state.event.startedAt,
                fim: now2,
                duracao: elapsedOld2,
                turno: guessTurno(state.event.startedAt)
            });
        }
    }
}
  // If there was a temporary (placeholder) event, use its start time so elapsed is continuous
  if(state.event && state.event.name === "SELECIONE O EVENTO" && state.event.startedAt){
    state.event = { name: name, startedAt: state.event.startedAt, running: true, elapsed: 0 };
  } else {
    state.event = { name: name, startedAt: now, running: true, elapsed: 0 };
  }

  saveState(state);
  updateUI();
  closeSubScreen();
  scheduleParetoUpdate();

  // Special handling for START UP -> open OP selection
  if((name||'').toString().toUpperCase().includes('01 - START UP')){
    openOrderScreen();
    return;
  }

  // If production selected and no order active -> open order selection
  if((name||'').toString().toUpperCase().includes('07 - PRODUÇÃO') && (!state.ordem || state.ordem === '' || state.ordem === null) ){
    openOrderScreen();
    return;
  }

  // If AJUSTE OPERACIONAL -> open ajuste submenu
  if((name||'').toString().toUpperCase().includes('16 - AJUSTE OPERACIONAL')){
    openAjusteSubmenu();
    return;
  }
}

/* ---------- STOP current event (existing) ---------- */
function stopCurrentEvent(){
  if(!state.event || !state.event.startedAt || !state.event.running) return;
  const now = Date.now();
  const elapsed = Math.floor((now - state.event.startedAt)/1000);
  state.event.elapsed = elapsed;
  state.event.running = false;
  state.stops = state.stops || [];
  state.stops.push({ nome: state.event.name || '—', inicio: state.event.startedAt, fim: now, duracao: elapsed, turno: guessTurno(state.event.startedAt) });
  const operatingSec = computeOperatingSeconds(state.stops, false);
  const totalsObj = computeTotalsFiltered(null, false);
  const totalGeral = Object.values(totalsObj).reduce((a,b)=>a+b,0);
  const avail = totalGeral > 0 ? Math.round((operatingSec / totalGeral) * 100) : 0;
  const perf = computePerformance(Number(state.produzido || 0), operatingSec, Number(state.cicloIdealHora || 3.0));
  const qual = computeQuality(Number(state.boas || 0), Math.max(1, Number(state.produzido || 0)));
  state.availability = avail; state.performance = perf; state.quality = qual; state.oee = computeOEE(avail, perf, qual);
  saveState(state); updateUI(); scheduleParetoUpdate();
}

/* ---------- Attach Start Button (modified to implement single-click behavior) ---------- */
const startBtn = el('btn-start');
function attachStartButton(){
  if(!startBtn) return;

  startBtn.addEventListener('click', ()=>{

    if(state.event && state.event.running){
      waitingNextEvent = true;
      openEventScreen();
      return;
    }

    startTempEvent();
    saveState(state);
    updateUI();
    openEventScreen();
  });
}
/* ---------- Wire group buttons ---------- */
function wireGroupButtons(){
  document.querySelectorAll('#event-screen .event-btn').forEach(b=>{
    b.onclick = ()=> showSubevents(b.dataset.group);
  });
  const backBtn = el('event-back-btn'); if(backBtn) backBtn.onclick = closeEventScreen;
  const subBack = el('subevent-back-btn'); if(subBack) subBack.onclick = ()=> { closeSubScreen(); openEventScreen(); };
}

/* ---------- Ajuste operacional submenu (explicit separate) ---------- */
function openAjusteSubmenu(){
  // show subevent screen with specific ajuste options
  const ajustes = [
    '16 - TROCA DE FACA',
    '16 - TROCA DE MANTA ALONGADORA',
    '16 - AJUSTE DE PARAMETROS',
    '16 - AJUSTE NO PONTO DE MASSA',
    '16 - AJUSTE NO CORTE ALIMENTADOR'
  ];
  subGrid.innerHTML = '';
  ajustes.forEach(a=>{
    const d = document.createElement('div');
    d.className = 'subevent-item';
    d.textContent = a;
    d.onclick = ()=> selectSubevent(a);
    subGrid.appendChild(d);
  });
  el('subevent-title').textContent = 'AJUSTE OPERACIONAL';
  closeEventScreen(); openSubScreen();
}

/* ---------- Order selection screen implementation (we added) ---------- */
const listaOPs = [
  { ordem: "01", sku: "10000126", produto: "PÃO FRANCÊS 100G - RÁPIDO" },
  { ordem: "02", sku: "10000128", produto: "PÃO FRANCÊS 70G - LENTO" },
  { ordem: "03", sku: "10000121", produto: "PÃO FRANCÊS 70G - RÁPIDO" },
  { ordem: "04", sku: "10000129", produto: "PÃO FRANCÊS 80G - LENTO" },
  { ordem: "05", sku: "10000122", produto: "PÃO FRANCÊS 80G - RÁPIDO" }
];

function openOrderScreen(){
  const box = el('order-list');
  if(!box) return;
  box.innerHTML = "";
  listaOPs.forEach(o=>{
    const div = document.createElement('div');
    div.className = 'subevent-item';
    div.style.padding = '12px';
    div.style.marginBottom = '8px';
    div.innerHTML = `<strong>ORDEM:</strong> ${o.ordem} — <strong>SKU:</strong> ${o.sku}<br>${o.produto}`;
    div.onclick = ()=> { selectOrder(o); };
    box.appendChild(div);
  });
  if(el('order-screen')) { el('order-screen').style.display = 'flex'; el('order-screen').setAttribute('aria-hidden','false'); document.body.style.overflow='hidden'; }
}
function closeOrderScreen(){ if(el('order-screen')){ el('order-screen').style.display='none'; el('order-screen').setAttribute('aria-hidden','true'); document.body.style.overflow=''; } }
const orderClose = el('orderClose'); if(orderClose) orderClose.addEventListener('click', closeOrderScreen);

/* ---------- Meta screen for OP (minimal UI) ---------- */
const metaScreen = el('meta-screen'), metaInput = el('metaInput'), metaConfirm = el('metaConfirm'), metaCancel = el('metaCancel'), metaClose = el('metaClose');
function openMetaScreen(title){
  if(metaScreen){
    if(el('meta-title')) el('meta-title').textContent = `Meta ${title}`;
    metaInput.value = state.meta || '';
    metaScreen.style.display = 'flex'; metaScreen.setAttribute('aria-hidden','false'); document.body.style.overflow='hidden';
  }
}
function closeMetaScreen(){ if(metaScreen){ metaScreen.style.display='none'; metaScreen.setAttribute('aria-hidden','true'); document.body.style.overflow=''; } }
if(metaConfirm) metaConfirm.addEventListener('click', ()=>{ const v = Number(metaInput.value || 0); if(!v || v <= 0){ alert('Informe uma meta numérica maior que zero.'); metaInput.focus(); return; } state.meta = v; saveState(state); updateUI(); closeMetaScreen(); });
if(metaCancel) metaCancel.addEventListener('click', ()=>{ closeMetaScreen(); });
if(metaClose) metaClose.addEventListener('click', ()=>{ closeMetaScreen(); });

/* ---------- selectOrder (your original function) ---------- */
function selectOrder(o){
  // If there's an active order and it's different, ask to finalize?
  if(state.ordem && state.ordem !== o.ordem && confirm(`Deseja trocar da ORDEM ${state.ordem} para a ORDEM ${o.ordem}? Será registrada a troca no histórico.`)){
    // finalize current order: register in history
    const now = Date.now();
    state.stops = state.stops || [];
    state.stops.push({ nome: `FINALIZAR ORDEM ${state.ordem}`, inicio: now, fim: now, duracao:0, turno: guessTurno(now), meta: state.meta || null, ordem: state.ordem });
  }
  // Apply new order
  state.ordem = o.ordem;
  state.needsSetupAfterOrder = true;
  state.sku = o.sku;
  state.produto = o.produto;
  // Reset producaoOp for the new order unless you want to keep previous amount (we reset to 0 for fresh order)
  state.producaoOp = 0;
  // Clear produced / boas / ruins values for UI (keeps historical data in stops)
  state.produzido = 0;
  state.boas = 0;
  state.ruins = 0;
  saveState(state);
  updateUI();
  closeOrderScreen();
  // After selecting order, ask for meta automatically
  openMetaScreen(`ORDEM ${state.ordem}`);
  // SETUP automático após troca de OP
  setTimeout(() => {
    state.event = { name: '05 - SETUP / AGUARDANDO PRODUTO', startedAt: Date.now(), running: true, elapsed: 0 };
    state.needsSetupAfterOrder = false;
    saveState(state);
    updateUI();
    // fechar telas automaticamente
    closeEventScreen();
    closeSubScreen();
  }, 300);
}

/* ---------- historic & pareto code left unchanged ---------- */
const historicoScreen = el('historico-screen'); const historicoBack = el('historico-back-btn'); const historicoList = el('historico-list'); const historicoMenuBtn = el('menu-historico'); const historicoExport = el('historico-export'); const historicoClear = el('historico-clear');
function openHistorico(){ if(!historicoScreen) return; historicoScreen.style.display='block'; historicoScreen.setAttribute('aria-hidden','false'); document.body.style.overflow='hidden'; renderHistorico(); }
function closeHistorico(){ if(!historicoScreen) return; historicoScreen.style.display='none'; historicoScreen.setAttribute('aria-hidden','true'); document.body.style.overflow=''; }
function renderHistorico(){ if(!historicoList) return; historicoList.innerHTML = ''; let list = (state.stops || []).slice().reverse(); list.forEach(e=>{ const div = document.createElement('div'); div.className = 'historic-card'; const ini = e.inicio ? new Date(e.inicio).toLocaleString() : '-'; const fim = e.fim ? new Date(e.fim).toLocaleString() : '-'; const dur = e.duracao != null ? e.duracao : (e.fim && e.inicio ? Math.floor((e.fim - e.inicio)/1000) : 0); const h = String(Math.floor(dur/3600)).padStart(2,'0'); const m = String(Math.floor((dur%3600)/60)).padStart(2,'0'); const s = String(dur%60).padStart(2,'0'); div.innerHTML = `<strong>${e.nome}</strong><br>Início: ${ini}<br>Fim: ${fim}<br>Duração: ${h}:${m}:${s}<br><small style="color:var(--muted)">Turno: ${e.turno || '-'}</small>`; historicoList.appendChild(div); }); }
if(historicoMenuBtn) historicoMenuBtn.addEventListener('click', ()=>{ openHistorico(); menuDropdown.style.display='none'; }); if(historicoBack) historicoBack.addEventListener('click', closeHistorico);
if(historicoExport){ historicoExport.addEventListener('click', ()=>{ if(!state.user || state.user.role !== 'supervisor'){ alert('Ação permitida apenas para supervisor'); return; } const rows = [['nome','inicio','fim','duracao_seconds','turno']]; (state.stops || []).forEach(e=>{ rows.push([e.nome || '', e.inicio ? new Date(e.inicio).toISOString() : '', e.fim ? new Date(e.fim).toISOString() : '', e.duracao != null ? e.duracao : '', e.turno || '']); }); const csv = rows.map(r => r.map(c => `"${String(c).replace(/"/g,'""')}"`).join(',')).join('\n'); const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' }); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href = url; a.download = 'historico_oee.csv'; document.body.appendChild(a); a.click(); setTimeout(()=>{ URL.revokeObjectURL(url); a.remove(); }, 1000); }); }
if(historicoClear){ historicoClear.addEventListener('click', ()=>{ if(!state.user || state.user.role !== 'supervisor'){ alert('Ação permitida apenas para supervisor'); return; } if(!confirm('Limpar todo o histórico? Esta ação não pode ser desfeita.')) return; state.stops = []; saveState(state); renderHistorico(); scheduleParetoUpdate(); }); }

/* ---------- Pareto: always show top 7 ---------- */
const paretoBlock = el('pareto-block'); const paretoSvg = el('pareto-svg');
function updateChart(){
  const totalsObj = computeTotalsFiltered(null, true);
  const eventos = Object.entries(totalsObj).map(([nome, segundos])=>({nome, segundos})).sort((a,b)=>b.segundos - a.segundos);
  const totalGeral = eventos.reduce((s,e)=>s+e.segundos,0);
  if(!paretoBlock || !paretoSvg) return;
  paretoBlock.innerHTML = '';
  paretoSvg.innerHTML = '';
  if(totalGeral === 0){
    paretoBlock.innerHTML = "<div style='color:var(--muted)'>Sem dados</div>";
    return;
  }
  let acumulado = 0;
  const max = eventos[0] ? eventos[0].segundos : 1;

  // Build list and show top 7 in the left textual block
  const top = eventos.slice(0, 7); // <-- TOP 7
  top.forEach(ev => {
    acumulado += ev.segundos;
    const pct = (ev.segundos / totalGeral) * 100;
    const pctAcum = (acumulado / totalGeral) * 100;
    const linha = document.createElement("div");
    linha.className = "pareto-item";
    linha.innerHTML = `
      <div class="pareto-label" title="${ev.nome}">${ev.nome}</div>
      <div><div class="pareto-bar" style="width:${Math.max(1, pct).toFixed(2)}%"></div></div>
      <div class="pareto-value">${formatHours(ev.segundos)}</div>
      <div class="pareto-percent">${pctAcum.toFixed(1)}%</div>
    `;
    paretoBlock.appendChild(linha);
  });

  // Draw a small svg representation for the same top 7
  // configure svg height to fit entries
  const entryH = 18;
  const pad = 8;
  const w = 240;
  const svgH = pad * 2 + top.length * entryH;
  paretoSvg.setAttribute('height', svgH);
  let y = pad;
  top.forEach(it=>{
    const width = Math.max(4, (it.segundos / max) * (w - 40));
    const rect = document.createElementNS("http://www.w3.org/2000/svg","rect");
    rect.setAttribute("x", pad);
    rect.setAttribute("y", y);
    rect.setAttribute("width", width);
    rect.setAttribute("height", 12);
    rect.setAttribute("rx", 4);
    // color by accent
    rect.setAttribute("fill", getComputedStyle(document.documentElement).getPropertyValue('--accent').trim() || '#8e39eb');
    paretoSvg.appendChild(rect);
    const txt = document.createElementNS("http://www.w3.org/2000/svg","text");
    txt.setAttribute("x", pad + width + 6);
    txt.setAttribute("y", y + 10);
    txt.setAttribute("fill", "#fff");
    txt.setAttribute("font-size", "10");
    txt.textContent = secToHMS(it.segundos);
    paretoSvg.appendChild(txt);
    y += entryH;
  });
}

let paretoTimer = null; function scheduleParetoUpdate(delay = 300){ clearTimeout(paretoTimer); paretoTimer = setTimeout(()=>{ try{ updateChart(); }catch(e){ console.warn(e); } }, delay); }

/* ---------- Donut: 3 arcs handling ---------- */
const donutAvail = el('donut-avail');
const donutPerf = el('donut-perf');
const donutQual = el('donut-qual');
const donutNumber = el('donut-number');

function setDonutArcs(avail, perf, qual){
  const C = 100;
  const a = Math.max(0, Math.min(100, Number(avail || 0)));
  const p = Math.max(0, Math.min(100, Number(perf || 0)));
  const q = Math.max(0, Math.min(100, Number(qual || 0)));
  const da = (a/100) * C;
  const dp = (p/100) * C;
  const dq = (q/100) * C;
  const offA = 0;
  const offP = da;
  const offQ = da + dp;
  if(donutAvail){ donutAvail.setAttribute('stroke-dasharray', `${da} ${Math.max(0.001, C - da)}`); donutAvail.setAttribute('stroke-dashoffset', `${-offA}`); }
  if(donutPerf){ donutPerf.setAttribute('stroke-dasharray', `${dp} ${Math.max(0.001, C - dp)}`); donutPerf.setAttribute('stroke-dashoffset', `${-offP}`); }
  if(donutQual){ donutQual.setAttribute('stroke-dasharray', `${dq} ${Math.max(0.001, C - dq)}`); donutQual.setAttribute('stroke-dashoffset', `${-offQ}`); }
  if(donutNumber) donutNumber.textContent = computeOEE(a,p,q) + '%';
}

/* ---------- slide/top list (unchanged) ---------- */
const slide = el('oee-top-slide'), slideBtn = el('oee-menu-btn'), slideClose = el('oee-top-close'), slideList = el('oee-top-slide-list');
function openSlide(){ if(!slide) return; slide.classList.add('show'); const totals = computeTotalsFiltered(null, true); const eventos = Object.entries(totals).map(([nome, seg])=>({nome, seg})).sort((a,b)=>b.seg - a.seg); slideList.innerHTML = ''; let acumulado = 0; const totalGeral = eventos.reduce((s,e)=>s+e.seg,0); eventos.forEach(ev=>{ acumulado += ev.seg; const pctAcum = totalGeral > 0 ? ((acumulado/totalGeral)*100).toFixed(1) : 0; const div = document.createElement('div'); div.className = 'oee-top-item'; div.innerHTML = `<span>${ev.nome}</span><span>${formatHours(ev.seg)}</span><span style="margin-left:12px">${pctAcum}%</span>`; slideList.appendChild(div); }); }
function closeSlide(){ if(!slide) return; slide.classList.remove('show'); }
if(slideBtn) slideBtn.addEventListener('click', ()=>{ openSlide(); }); if(slideClose) slideClose.addEventListener('click', closeSlide);

const timerEl = el('timer'); let liveTimerInterval = null; function startLiveTimer(){ if(liveTimerInterval) clearInterval(liveTimerInterval); liveTimerInterval = setInterval(()=>{ if(state.event && state.event.running && state.event.startedAt){ const now = Date.now(); const elapsed = Math.floor((now - state.event.startedAt)/1000); timerEl.textContent = secToHMS(elapsed); } else { timerEl.textContent = "00:00:00"; } }, 1000); }

/* ---------- main UI update ---------- */
function updateUI(){
  if(el('ordem')) el('ordem').textContent = state.ordem || '--';
  if(el('sku')) el('sku').textContent = state.sku || '--';
  if(el('produto')) el('produto').textContent = state.produto || '--';

  applyStatusColor(state.event ? state.event.name : '');
  if(el('event-sub')) el('event-sub').textContent = state.event ? state.event.name : '—';
  if(el('event-start')){ el('event-start').textContent = state.event && state.event.startedAt ? "Início " + new Date(state.event.startedAt).toLocaleString() : "Início --/--/---- --:--:--"; }
  if(el('produzido')) el('produzido').textContent = state.produzido || 0;

  // If there is a running state.event, show it
  if(state.event && state.event.running){
    const now = Date.now();
    const elapsed = Math.floor((now - state.event.startedAt)/1000);
    timerEl.textContent = secToHMS(elapsed);
    startBtn.textContent = "PARAR";
  } else {
    timerEl.textContent = "00:00:00";
    startBtn.textContent = "INICIAR";
  }

  const operatingLive = computeOperatingSeconds(state.stops, true);
  const totalsLive = computeTotalsFiltered(null, true);
  const totalGeralLive = Object.values(totalsLive).reduce((a,b)=>a+b,0);
  const availLive = totalGeralLive > 0 ? Math.round((operatingLive / totalGeralLive) * 100) : 0;
  const perfLive = computePerformance(Number(state.produzido || 0), operatingLive, Number(state.cicloIdealHora || 3.0));
  const qualLive = computeQuality(Number(state.boas || 0), Math.max(1, Number(state.produzido || 0)));
  const oeeLive = computeOEE(availLive, perfLive, qualLive);

  el("avail-value").textContent = availLive + "%";
  el("perf-value").textContent = perfLive + "%";
  el("qual-value").textContent = qualLive + "%";
  el("avail-bar").style.width = availLive + "%";
  el("perf-bar").style.width = perfLive + "%";
  el("qual-bar").style.width = qualLive + "%";

  // update donut arcs
  setDonutArcs(availLive, perfLive, qualLive);

  const menuLogin = el('menu-login'); if(menuLogin){ if(state.user && state.user.name){ menuLogin.textContent = `${state.user.name} (${state.user.role})`; menuLogin.style.color = '#fff'; } else { menuLogin.textContent = 'Login'; menuLogin.style.color = ''; } }
}

/* ---------- login / prod screens unchanged ---------- */
const loginScreen = el("login-screen"), loginBtn = el("menu-login"), loginClose = el("login-close"), loginSubmit = el("login-btn");
function openLogin(){ if(!loginScreen) return; loginScreen.style.display="block"; loginScreen.setAttribute('aria-hidden','false'); document.body.style.overflow='hidden'; } function closeLogin(){ if(!loginScreen) return; loginScreen.style.display="none"; loginScreen.setAttribute('aria-hidden','true'); document.body.style.overflow=''; }
if(loginBtn) loginBtn.addEventListener('click', ()=>{ openLogin(); menuDropdown.style.display='none'; }); if(loginClose) loginClose.addEventListener('click', closeLogin);

function applyPermissions(){ const role = state.user && state.user.role ? state.user.role : 'operador'; const btnClear = document.getElementById("historico-clear"); const btnExport = document.getElementById("historico-export"); const menuLogout = document.getElementById("menu-logout"); if(menuLogout) menuLogout.style.display = 'block'; if (btnClear) btnClear.style.display = (role !== "supervisor") ? "none" : "inline-block"; if (btnExport) btnExport.style.display = (role !== "supervisor") ? "none" : "inline-block"; }
if(loginSubmit) loginSubmit.addEventListener('click', ()=>{ const user = el("login-username").value.trim(); const pass = el("login-password").value.trim(); const roleSel = el("login-role").value; if((user === "operador" && pass === "123") || (user === "supervisor" && pass === "999")){ state.user = { name: user, role: roleSel }; } else { alert("Usuário ou senha inválidos"); return; } saveState(state); updateUI(); applyPermissions(); closeLogin(); });

const prodScreen = el('prod-screen'); const prodBtn = el('btn-prod'); const prodClose = el('prod-close'); const prodCancel = el('prod-cancel'); const prodConfirm = el('prod-confirm');
if(prodBtn){ prodBtn.addEventListener('click', ()=>{ if(!prodScreen) return; prodScreen.style.display = 'block'; prodScreen.setAttribute('aria-hidden','false'); document.body.style.overflow = 'hidden'; document.getElementById('input-boas').value = Number(state.boas || 0); document.getElementById('input-ruins').value = Number(state.ruins || 0); }); }
if(prodClose) prodClose.addEventListener('click', ()=>{ if(prodScreen){ prodScreen.style.display='none'; prodScreen.setAttribute('aria-hidden','true'); document.body.style.overflow=''; }});
if(prodCancel) prodCancel.addEventListener('click', ()=>{ if(prodScreen){ prodScreen.style.display='none'; prodScreen.setAttribute('aria-hidden','true'); document.body.style.overflow=''; }});
if(prodConfirm){ prodConfirm.addEventListener('click', ()=>{ const boas = Math.max(0, Number(document.getElementById('input-boas').value || 0)); const ruins = Math.max(0, Number(document.getElementById('input-ruins').value || 0)); const total = boas + ruins; state.boas = boas; state.ruins = ruins; state.produzido = total; const operatingSec = computeOperatingSeconds(state.stops, true); const totalsObj = computeTotalsFiltered(null, true); const totalGeral = Object.values(totalsObj).reduce((a,b)=>a+b,0); const avail = totalGeral > 0 ? Math.round((operatingSec / totalGeral) * 100) : 0; state.availability = avail; state.performance = computePerformance(Number(state.produzido), operatingSec, Number(state.cicloIdealHora)); state.quality = computeQuality(Number(state.boas), Math.max(1, Number(state.produzido))); state.oee = computeOEE(state.availability, state.performance, state.quality); saveState(state); updateUI(); scheduleParetoUpdate(); if(prodScreen){ prodScreen.style.display='none'; prodScreen.setAttribute('aria-hidden','true'); document.body.style.overflow=''; } }); }

/* ---------- init ---------- */
function init(){
  wireGroupButtons();
  attachStartButton();
  updateUI();
  applyPermissions();
  startLiveTimer();
  scheduleParetoUpdate(100);
  if(historicoMenuBtn) historicoMenuBtn.addEventListener('click', openHistorico);
  document.addEventListener('keydown', (e)=>{
    if(e.key === 'Escape'){
      closeEventScreen(); closeSubScreen(); closeHistorico(); closeLogin();
      if(prodScreen){ prodScreen.style.display='none'; prodScreen.setAttribute('aria-hidden','true'); document.body.style.overflow=''; }
      closeSlide();
      closeOrderScreen();
      closeMetaScreen();
      closeConfirm();
    }
  });
  setInterval(()=>{ scheduleParetoUpdate(0); }, 10000);
}
document.addEventListener('DOMContentLoaded', init);

setInterval(() => { try{ if (typeof updateUI === 'function') updateUI(); if (typeof scheduleParetoUpdate === 'function') scheduleParetoUpdate(0); if (typeof applyPermissions === 'function') applyPermissions(); }catch(e){ console.warn('Auto update error', e); } }, 4000);

window.addEventListener('storage', (event) => { if(event.key === LS_KEY){ try{ state = loadState(); if (typeof updateUI === 'function') updateUI(); if (typeof scheduleParetoUpdate === 'function') scheduleParetoUpdate(0); if (typeof applyPermissions === 'function') applyPermissions(); }catch(e){ console.warn('Storage sync error', e); } } });

// menu dots behavior
const menuDots = document.getElementById("menu-dots"); const menuDropdown = document.getElementById("menu-dropdown"); const menuLogout = document.getElementById("menu-logout"); if(menuDots){ menuDots.addEventListener('click', ()=>{ const open = menuDropdown.style.display === 'block'; menuDropdown.style.display = open ? 'none' : 'block'; }); }
window.addEventListener('click', (e)=>{ if(menuDropdown && menuDots && !menuDropdown.contains(e.target) && !menuDots.contains(e.target)){ menuDropdown.style.display = 'none'; } });
if(menuLogout){ menuLogout.addEventListener('click', ()=>{ state.user = { name:null, role:'operador' }; saveState(state); updateUI(); applyPermissions(); menuDropdown.style.display = 'none'; }); }


// RESETAR SISTEMA (somente supervisor)
const btnReset = document.getElementById("menu-reset");
if(btnReset){
  // mostrar só para supervisor
  if(!(state.user && state.user.role === "supervisor")){
      btnReset.style.display = "none";
  }
  btnReset.addEventListener('click', ()=>{
    if(confirm("⚠️ Você deseja resetar o sistema? Todos os dados serão apagados.")){
        localStorage.removeItem(LS_KEY);
        location.reload();
    }
  });
}

</script>
</body>
</html>
