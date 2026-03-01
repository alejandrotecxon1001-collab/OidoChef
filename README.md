import { useState, useRef, useEffect } from "react";
import Papa from "papaparse";

const WA_NUMBER = "523334765300";
const waLink = (msg) => `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`;
const ADMIN_PIN = "oido2025";

const EVENTOS = [
  { emoji: "💍", title: "Bodas", desc: "Desde la recepción hasta el último vals. Menús personalizados, servicio de mesa completo y coordinación para que vivan el día sin preocupaciones.", tag: "El gran día" },
  { emoji: "👑", title: "XV Años", desc: "Un banquete tan especial como ella. Coctelería, cena formal, pasteles temáticos y atención a cada invitado.", tag: "Celebración única" },
  { emoji: "🏢", title: "Empresas", desc: "Comidas ejecutivas, inauguraciones, team buildings y eventos corporativos con presentación impecable.", tag: "Eventos corporativos" },
  { emoji: "🎉", title: "Fiestas & Celebraciones", desc: "Cumpleaños, aniversarios, reuniones familiares. Nos adaptamos a cualquier número de personas y temática.", tag: "Celebra a lo grande" },
  { emoji: "🕯️", title: "Cenas Románticas", desc: "Montajes especiales, iluminación cálida, menú de autor para dos. La velada perfecta que recordarán siempre.", tag: "Momentos íntimos" },
  { emoji: "🎓", title: "Graduaciones", desc: "El cierre de un ciclo merece festejarse con estilo. Banquetes para grupos grandes con variedad de opciones.", tag: "Logros que se celebran" },
  { emoji: "🏭", title: "Comedores Industriales", desc: "Servicio de comida diaria para empresas, fábricas y plantas industriales. Menús equilibrados, puntualidad garantizada y capacidad para grandes volúmenes de comensales.", tag: "Servicio empresarial" },
];

const COCINAS = [
  { flag: "🇮🇹", name: "Italiana", platillos: ["Lasaña de res y cerdo artesanal","Pasta fresca al ragú","Risotto de hongos porcini","Carpaccio con parmesano","Tiramisú de la casa","Panna cotta de vainilla"], desc: "Recetas auténticas con ingredientes importados. Sabores que transportan a Italia." },
  { flag: "🇲🇽", name: "Mexicana", platillos: ["Mole negro oaxaqueño","Birria estilo Jalisco","Pozole rojo de cerdo","Tacos de canasta surtidos","Chiles en nogada de temporada","Agua fresca de temporada"], desc: "Lo mejor de nuestra gastronomía, elaborado con técnica y productos frescos de Jalisco." },
];

const PASOS = [
  { num:"01", title:"Cuéntanos tu evento", desc:"Escríbenos por WhatsApp con los detalles: tipo de evento, fecha aproximada y número de personas.", icon:"💬" },
  { num:"02", title:"Diseñamos tu menú", desc:"Nuestro chef propone opciones de menú personalizadas según tu evento, gustos y presupuesto.", icon:"👨‍🍳" },
  { num:"03", title:"Recibe tu cotización", desc:"Te enviamos una propuesta detallada sin compromiso. Ajustamos lo que necesites.", icon:"📋" },
  { num:"04", title:"¡Lo hacemos realidad!", desc:"Confirmamos, coordinamos cada detalle y nos encargamos de todo el día del evento.", icon:"🎉" },
];

const SYSTEM = `Eres el asistente de cotización de "Oído Chef", servicio de banquetes en Guadalajara (Las Fuentes). Cocina italiana y mexicana. Sin precios fijos. Cuando tengas tipo de evento, personas y cocina preferida, responde con "📋 RESUMEN DE COTIZACIÓN:" seguido de los detalles. Sé cálido y usa emojis con moderación. Español mexicano.`;

const MESES = ["Enero","Febrero","Marzo","Abril","Mayo","Junio","Julio","Agosto","Septiembre","Octubre","Noviembre","Diciembre"];
const DIAS_SEMANA = ["Dom","Lun","Mar","Mié","Jue","Vie","Sáb"];

const STATUS_COLORS = {
  "reservado":   { bg: "#5C1A1A", border: "#C0392B", text: "#F5EDD8", dot: "#E74C3C", label: "Reservado" },
  "confirmado":  { bg: "#5C1A1A", border: "#C0392B", text: "#F5EDD8", dot: "#E74C3C", label: "Confirmado" },
  "pendiente":   { bg: "#3D2E00", border: "#C9924A", text: "#F5EDD8", dot: "#C9924A", label: "Pendiente" },
  "ocupado":     { bg: "#5C1A1A", border: "#C0392B", text: "#F5EDD8", dot: "#E74C3C", label: "Ocupado" },
};
const defaultStatus = { bg:"#1A2E1A", border:"#27AE60", text:"#F5EDD8", dot:"#27AE60", label:"Disponible" };

function getStatusStyle(s) {
  if (!s) return defaultStatus;
  return STATUS_COLORS[s.toLowerCase().trim()] || defaultStatus;
}

function parseDate(val) {
  if (!val) return null;
  if (val instanceof Date) return isNaN(val) ? null : val;
  if (typeof val === "number") {
    const d = new Date(Math.round((val - 25569) * 86400 * 1000));
    return isNaN(d) ? null : d;
  }
  const s = String(val).trim();
  const formats = [
    /^(\d{4})-(\d{2})-(\d{2})$/,
    /^(\d{2})\/(\d{2})\/(\d{4})$/,
    /^(\d{2})-(\d{2})-(\d{4})$/,
  ];
  for (const rx of formats) {
    const m = s.match(rx);
    if (m) {
      const [,a,b,c] = m;
      const d = a.length === 4 ? new Date(+a,+b-1,+c) : new Date(+c,+b-1,+a);
      if (!isNaN(d)) return d;
    }
  }
  const d = new Date(s);
  return isNaN(d) ? null : d;
}

const CSS = `
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;500;600&display=swap');
*{box-sizing:border-box;margin:0;padding:0}
:root{--bg:#0E0A05;--bg2:#1A1209;--card:#211709;--gold:#C9924A;--gold2:#E8B97A;--cream:#F5EDD8;--muted:#8A7355;--green:#25D366;--border:rgba(201,146,74,0.18)}
html{scroll-behavior:smooth}
body{font-family:'Inter',sans-serif;background:var(--bg);color:var(--cream);overflow-x:hidden}
.serif{font-family:'Playfair Display',serif}
.nav{position:fixed;top:0;left:0;right:0;z-index:200;padding:18px 48px;display:flex;align-items:center;justify-content:space-between;background:rgba(14,10,5,0.9);backdrop-filter:blur(16px);border-bottom:1px solid var(--border)}
.logo{font-family:'Playfair Display',serif;font-size:24px;color:var(--cream)}
.logo span{color:var(--gold)}
.nav-links{display:flex;align-items:center;gap:28px}
.nl{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);cursor:pointer;background:none;border:none;transition:color .2s}
.nl:hover{color:var(--gold)}
.wa-btn{display:flex;align-items:center;gap:8px;padding:10px 22px;background:var(--green);color:#fff;border:none;border-radius:2px;font-size:11px;letter-spacing:1.5px;text-transform:uppercase;font-family:'Inter',sans-serif;font-weight:600;cursor:pointer;transition:opacity .2s}
.wa-btn:hover{opacity:.85}
.hero{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:120px 40px 80px;position:relative;overflow:hidden;text-align:center}
.hero-bg{position:absolute;inset:0;background:radial-gradient(ellipse at 50% 60%,rgba(201,146,74,.12) 0%,transparent 65%),radial-gradient(ellipse at 80% 20%,rgba(139,80,20,.1) 0%,transparent 50%)}
.hero-line{position:absolute;top:0;left:50%;transform:translateX(-50%);width:1px;height:80px;background:linear-gradient(to bottom,transparent,var(--gold))}
.badge{display:inline-flex;align-items:center;gap:8px;padding:7px 18px;border:1px solid var(--border);font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--gold);margin-bottom:28px}
.h1{font-family:'Playfair Display',serif;font-size:clamp(44px,8vw,96px);font-weight:700;line-height:1;color:var(--cream);margin-bottom:8px}
.h1 em{color:var(--gold);font-style:italic}
.h1-sub{font-family:'Playfair Display',serif;font-size:clamp(20px,3vw,32px);font-weight:400;font-style:italic;color:var(--gold2);margin-bottom:24px}
.hero-p{font-size:14px;line-height:1.9;color:var(--muted);max-width:560px;margin:0 auto 40px;letter-spacing:.3px}
.hero-btns{display:flex;gap:16px;flex-wrap:wrap;justify-content:center}
.btn-gold{padding:16px 40px;background:var(--gold);color:#fff;border:none;font-size:11px;letter-spacing:2px;text-transform:uppercase;font-family:'Inter',sans-serif;font-weight:600;cursor:pointer;transition:all .3s}
.btn-gold:hover{background:var(--gold2);transform:translateY(-2px)}
.btn-ghost{padding:16px 40px;background:transparent;color:var(--cream);border:1px solid rgba(245,237,216,.2);font-size:11px;letter-spacing:2px;text-transform:uppercase;font-family:'Inter',sans-serif;font-weight:500;cursor:pointer;transition:all .3s}
.btn-ghost:hover{border-color:var(--gold);color:var(--gold)}
.hero-tags{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;margin-top:40px}
.htag{padding:6px 16px;border:1px solid var(--border);font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--muted)}
.sec{padding:96px 48px}
.sec-dark{background:var(--bg2)}
.sec-label{font-size:10px;letter-spacing:4px;text-transform:uppercase;color:var(--gold);display:flex;align-items:center;gap:12px;justify-content:center;margin-bottom:16px}
.sec-label::before,.sec-label::after{content:'';width:32px;height:1px;background:var(--gold)}
.sec-title{font-family:'Playfair Display',serif;font-size:clamp(32px,5vw,58px);font-weight:700;text-align:center;line-height:1.1}
.sec-title em{color:var(--gold);font-style:italic}
.ev-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--border);border:1px solid var(--border);margin-top:56px}
.ev-card{background:var(--card);padding:44px 36px;transition:background .3s;position:relative;overflow:hidden;cursor:default}
.ev-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(to right,transparent,var(--gold),transparent);opacity:0;transition:opacity .3s}
.ev-card:hover{background:#2a1f0a}
.ev-card:hover::before{opacity:1}
.ev-emoji{font-size:40px;margin-bottom:20px}
.ev-tag{font-size:9px;letter-spacing:3px;text-transform:uppercase;color:var(--gold);margin-bottom:12px}
.ev-name{font-family:'Playfair Display',serif;font-size:26px;color:var(--cream);margin-bottom:14px}
.ev-desc{font-size:12px;line-height:1.9;color:var(--muted)}
.ev-cta{margin-top:24px;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--gold);background:none;border:none;cursor:pointer;padding:0}
.ev-cta:hover{opacity:.7}
.cocina-grid{display:grid;grid-template-columns:1fr 1fr;gap:32px;margin-top:56px}
.cocina-card{border:1px solid var(--border);overflow:hidden}
.cocina-header{padding:36px 40px;background:rgba(201,146,74,.06);border-bottom:1px solid var(--border);display:flex;align-items:center;gap:16px}
.cocina-flag{font-size:48px}
.cocina-name{font-family:'Playfair Display',serif;font-size:36px;color:var(--cream)}
.cocina-body{padding:36px 40px}
.cocina-desc{font-size:12px;line-height:1.9;color:var(--muted);margin-bottom:24px}
.plato-list{list-style:none;display:flex;flex-direction:column;gap:10px}
.plato-item{display:flex;align-items:center;gap:12px;font-size:13px;color:rgba(245,237,216,.75)}
.plato-item::before{content:'';width:20px;height:1px;background:var(--gold);flex-shrink:0}
.pasos-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:0;margin-top:64px;position:relative}
.pasos-grid::before{content:'';position:absolute;top:36px;left:12.5%;right:12.5%;height:1px;background:linear-gradient(to right,transparent,var(--border),var(--border),transparent)}
.paso{padding:0 28px;text-align:center;position:relative}
.paso-num{font-family:'Playfair Display',serif;font-size:13px;color:var(--gold);letter-spacing:2px;margin-bottom:20px;display:block}
.paso-circle{width:72px;height:72px;border:1px solid var(--gold);border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 24px;background:var(--bg);position:relative;z-index:1}
.paso-icon{font-size:28px}
.paso-title{font-family:'Playfair Display',serif;font-size:18px;color:var(--cream);margin-bottom:12px}
.paso-desc{font-size:12px;line-height:1.8;color:var(--muted)}
.chat-wrap{max-width:680px;margin:56px auto 0;border:1px solid var(--border);background:rgba(245,237,216,.02)}
.chat-head{padding:20px 28px;border-bottom:1px solid var(--border);background:rgba(201,146,74,.07);display:flex;align-items:center;gap:12px}
.chat-dot{width:8px;height:8px;border-radius:50%;background:var(--green);animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.4}}
.chat-msgs{height:360px;overflow-y:auto;padding:24px;display:flex;flex-direction:column;gap:14px;scrollbar-width:thin;scrollbar-color:rgba(201,146,74,.3) transparent}
.msg-u{align-self:flex-end;background:var(--gold);color:#fff;padding:12px 18px;max-width:78%;font-size:13px;line-height:1.6}
.msg-b{align-self:flex-start;background:rgba(245,237,216,.06);border:1px solid var(--border);color:var(--cream);padding:12px 18px;max-width:82%;font-size:13px;line-height:1.6}
.msg-lbl{font-size:9px;letter-spacing:2px;text-transform:uppercase;color:var(--gold);margin-bottom:6px}
.quick-area{padding:0 24px 14px;display:flex;flex-wrap:wrap;gap:8px}
.qbtn{padding:7px 14px;border:1px solid var(--border);background:transparent;color:rgba(245,237,216,.45);font-size:10px;letter-spacing:1.5px;text-transform:uppercase;font-family:'Inter',sans-serif;cursor:pointer;transition:all .2s}
.qbtn:hover{border-color:var(--gold);color:var(--gold)}
.chat-inp-row{border-top:1px solid var(--border);padding:18px 24px;display:flex;gap:10px}
.chat-inp{flex:1;background:rgba(245,237,216,.05);border:1px solid var(--border);color:var(--cream);padding:12px 16px;font-size:13px;font-family:'Inter',sans-serif;outline:none;transition:border-color .2s}
.chat-inp::placeholder{color:rgba(245,237,216,.25)}
.chat-inp:focus{border-color:var(--gold)}
.chat-send{padding:12px 22px;background:var(--gold);border:none;color:#fff;font-size:10px;letter-spacing:2px;text-transform:uppercase;font-family:'Inter',sans-serif;font-weight:600;cursor:pointer}
.chat-send:hover{background:var(--gold2)}
.wa-confirm-btn{margin-top:12px;display:block;width:100%;padding:11px;background:var(--green);border:none;color:#fff;font-size:10px;letter-spacing:2px;text-transform:uppercase;font-family:'Inter',sans-serif;font-weight:600;cursor:pointer}
.contact-inner{max-width:900px;margin:0 auto;display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;margin-top:56px}
.info-row{padding:24px 0;border-bottom:1px solid var(--border)}
.info-row:first-child{border-top:1px solid var(--border)}
.info-lbl{font-size:9px;letter-spacing:3px;text-transform:uppercase;color:var(--gold);margin-bottom:6px}
.info-val{font-family:'Playfair Display',serif;font-size:20px;color:var(--cream)}
.wa-card{background:var(--card);padding:48px;border:1px solid var(--border);position:relative;overflow:hidden}
.wa-card::after{content:'';position:absolute;bottom:0;left:0;right:0;height:2px;background:linear-gradient(to right,transparent,var(--green),transparent)}
footer{background:#080603;padding:40px 48px;display:flex;justify-content:space-between;align-items:center;border-top:1px solid var(--border)}
.fade-in{animation:fi .5s ease forwards}
@keyframes fi{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}

/* AGENDA */
.agenda-sec{background:var(--bg);padding:96px 48px}
.agenda-inner{max-width:1100px;margin:56px auto 0;display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:start}
.cal-box{border:1px solid var(--border);background:var(--card);overflow:hidden}
.cal-nav{display:flex;align-items:center;justify-content:space-between;padding:20px 24px;border-bottom:1px solid var(--border);background:rgba(201,146,74,.06)}
.cal-nav-btn{background:none;border:1px solid var(--border);color:var(--gold);width:34px;height:34px;cursor:pointer;font-size:16px;display:flex;align-items:center;justify-content:center;transition:all .2s}
.cal-nav-btn:hover{background:var(--gold);color:#fff;border-color:var(--gold)}
.cal-month-title{font-family:'Playfair Display',serif;font-size:20px;color:var(--cream);letter-spacing:1px}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:1px;background:rgba(201,146,74,.08);padding:16px}
.cal-dow{text-align:center;font-size:9px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);padding:8px 0}
.cal-day{aspect-ratio:1;display:flex;flex-direction:column;align-items:center;justify-content:center;position:relative;cursor:default;border-radius:2px;transition:background .2s;min-height:40px}
.cal-day.has-event{cursor:pointer}
.cal-day.has-event:hover{background:rgba(201,146,74,.12)}
.cal-day.empty{opacity:0}
.day-num{font-size:13px;font-weight:500;color:var(--cream);line-height:1}
.day-num.today{color:var(--gold);font-weight:700}
.day-dot{width:6px;height:6px;border-radius:50%;margin-top:4px}
.event-list-box{display:flex;flex-direction:column;gap:0;border:1px solid var(--border);background:var(--card);overflow:hidden;max-height:520px;overflow-y:auto;scrollbar-width:thin;scrollbar-color:rgba(201,146,74,.3) transparent}
.event-list-header{padding:20px 24px;border-bottom:1px solid var(--border);background:rgba(201,146,74,.06);position:sticky;top:0;z-index:1}
.event-row{padding:18px 24px;border-bottom:1px solid rgba(201,146,74,.08);display:flex;align-items:center;gap:16px;transition:background .2s}
.event-row:last-child{border-bottom:none}
.event-row:hover{background:rgba(201,146,74,.05)}
.event-date-badge{min-width:52px;text-align:center;padding:8px 4px;border:1px solid var(--border)}
.event-date-day{font-family:'Playfair Display',serif;font-size:22px;font-weight:700;line-height:1;color:var(--gold)}
.event-date-mon{font-size:9px;letter-spacing:2px;text-transform:uppercase;color:var(--muted)}
.event-info{flex:1;min-width:0}
.event-name{font-size:13px;font-weight:500;color:var(--cream);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.event-tipo{font-size:10px;color:var(--muted);letter-spacing:.5px;margin-top:3px}
.event-status-chip{padding:4px 10px;border-radius:2px;font-size:9px;letter-spacing:2px;text-transform:uppercase;font-weight:600;white-space:nowrap}
.legend-row{display:flex;gap:20px;flex-wrap:wrap;margin-top:16px;justify-content:center}
.legend-item{display:flex;align-items:center;gap:6px;font-size:10px;letter-spacing:1px;text-transform:uppercase;color:var(--muted)}
.legend-dot{width:8px;height:8px;border-radius:50%;flex-shrink:0}

/* ADMIN PANEL */
.admin-toggle{display:flex;align-items:center;justify-content:center;margin-top:24px}
.admin-link{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);background:none;border:none;cursor:pointer;text-decoration:underline;text-underline-offset:3px;transition:color .2s}
.admin-link:hover{color:var(--gold)}
.admin-panel{max-width:600px;margin:24px auto 0;border:1px solid var(--border);background:var(--card);overflow:hidden}
.admin-head{padding:18px 24px;border-bottom:1px solid var(--border);background:rgba(201,146,74,.08);display:flex;align-items:center;justify-content:space-between}
.admin-body{padding:28px 24px}
.pin-row{display:flex;gap:10px;margin-bottom:20px}
.pin-inp{flex:1;background:rgba(245,237,216,.05);border:1px solid var(--border);color:var(--cream);padding:11px 14px;font-size:13px;font-family:'Inter',sans-serif;outline:none;transition:border-color .2s}
.pin-inp:focus{border-color:var(--gold)}
.pin-btn{padding:11px 22px;background:var(--gold);border:none;color:#fff;font-size:10px;letter-spacing:2px;text-transform:uppercase;font-family:'Inter',sans-serif;font-weight:600;cursor:pointer}
.upload-zone{border:1px dashed rgba(201,146,74,.4);padding:36px;text-align:center;cursor:pointer;transition:all .2s;background:rgba(201,146,74,.03)}
.upload-zone:hover{border-color:var(--gold);background:rgba(201,146,74,.07)}
.upload-icon{font-size:40px;margin-bottom:12px}
.upload-title{font-family:'Playfair Display',serif;font-size:18px;color:var(--cream);margin-bottom:8px}
.upload-sub{font-size:11px;color:var(--muted);line-height:1.7}
.format-box{margin-top:20px;background:rgba(245,237,216,.04);border:1px solid rgba(201,146,74,.12);padding:16px}
.format-title{font-size:9px;letter-spacing:3px;text-transform:uppercase;color:var(--gold);margin-bottom:10px}
.format-table{width:100%;border-collapse:collapse;font-size:11px}
.format-table th{text-align:left;padding:6px 10px;background:rgba(201,146,74,.1);color:var(--gold);font-weight:500;letter-spacing:1px;font-size:10px}
.format-table td{padding:6px 10px;color:var(--muted);border-top:1px solid rgba(201,146,74,.08)}
.success-msg{padding:14px 18px;background:rgba(39,174,96,.12);border:1px solid rgba(39,174,96,.3);color:#2ecc71;font-size:12px;letter-spacing:.5px;margin-top:16px}
.error-msg{padding:14px 18px;background:rgba(231,76,60,.1);border:1px solid rgba(231,76,60,.3);color:#e74c3c;font-size:12px;letter-spacing:.5px;margin-top:16px}
.clear-btn{margin-top:12px;padding:9px 20px;background:transparent;border:1px solid rgba(231,76,60,.4);color:rgba(231,76,60,.7);font-size:10px;letter-spacing:2px;text-transform:uppercase;font-family:'Inter',sans-serif;cursor:pointer;transition:all .2s}
.clear-btn:hover{border-color:#e74c3c;color:#e74c3c}

@media(max-width:900px){
  .nav{padding:14px 20px}.nav-links{display:none}
  .sec,.agenda-sec{padding:60px 20px}
  .ev-grid,.cocina-grid,.pasos-grid,.contact-inner,.agenda-inner{grid-template-columns:1fr}
  .pasos-grid::before{display:none}
  .paso{padding:0 0 40px}
  footer{flex-direction:column;gap:20px;text-align:center}
  .h1{font-size:42px}
}
`;

/* ─── CALENDAR COMPONENT ─── */
function CalendarioMes({ eventos, mes, anio, onPrev, onNext }) {
  const [selected, setSelected] = useState(null);
  const primerDia = new Date(anio, mes, 1).getDay();
  const diasEnMes = new Date(anio, mes + 1, 0).getDate();
  const hoy = new Date();

  const evsByDay = {};
  eventos.forEach(ev => {
    if (!ev.fecha) return;
    const d = ev.fecha;
    if (d.getFullYear() === anio && d.getMonth() === mes) {
      const k = d.getDate();
      if (!evsByDay[k]) evsByDay[k] = [];
      evsByDay[k].push(ev);
    }
  });

  const cells = [];
  for (let i = 0; i < primerDia; i++) cells.push(null);
  for (let d = 1; d <= diasEnMes; d++) cells.push(d);

  return (
    <div className="cal-box">
      <div className="cal-nav">
        <button className="cal-nav-btn" onClick={onPrev}>‹</button>
        <div className="cal-month-title">{MESES[mes]} {anio}</div>
        <button className="cal-nav-btn" onClick={onNext}>›</button>
      </div>
      <div style={{ padding: "0 16px 8px" }}>
        <div className="cal-grid">
          {DIAS_SEMANA.map(d => <div key={d} className="cal-dow">{d}</div>)}
          {cells.map((day, i) => {
            if (!day) return <div key={`e${i}`} className="cal-day empty" />;
            const evs = evsByDay[day] || [];
            const esHoy = hoy.getDate() === day && hoy.getMonth() === mes && hoy.getFullYear() === anio;
            const firstEv = evs[0];
            const st = firstEv ? getStatusStyle(firstEv.estado) : null;
            return (
              <div key={day} className={`cal-day${evs.length ? " has-event" : ""}`}
                style={evs.length ? { background: st.bg, border: `1px solid ${st.border}` } : {}}
                onClick={() => evs.length && setSelected(selected === day ? null : day)}
                title={evs.length ? evs.map(e => e.nombre || e.tipo).join(", ") : ""}>
                <span className={`day-num${esHoy ? " today" : ""}`}>{day}</span>
                {evs.length > 0 && <div className="day-dot" style={{ background: st.dot }} />}
              </div>
            );
          })}
        </div>
      </div>
      {selected && evsByDay[selected] && (
        <div style={{ padding: "0 16px 16px" }}>
          {evsByDay[selected].map((ev, i) => {
            const st = getStatusStyle(ev.estado);
            return (
              <div key={i} style={{ padding: "12px 14px", background: st.bg, border: `1px solid ${st.border}`, marginBottom: "6px" }}>
                <div style={{ fontSize: "10px", letterSpacing: "2px", textTransform: "uppercase", color: st.dot, marginBottom: "4px" }}>
                  {new Date(anio, mes, selected).toLocaleDateString("es-MX", { weekday: "long", day: "numeric", month: "long" })}
                </div>
                <div style={{ fontSize: "14px", color: "var(--cream)", fontFamily: "Playfair Display, serif" }}>{ev.nombre || "Evento reservado"}</div>
                {ev.tipo && <div style={{ fontSize: "11px", color: "var(--muted)", marginTop: "4px" }}>{ev.tipo}</div>}
                {ev.notas && <div style={{ fontSize: "11px", color: "rgba(245,237,216,.5)", marginTop: "4px", fontStyle: "italic" }}>{ev.notas}</div>}
              </div>
            );
          })}
        </div>
      )}
      <div className="legend-row" style={{ padding: "0 16px 16px" }}>
        <div className="legend-item"><div className="legend-dot" style={{ background: "#E74C3C" }} />Reservado</div>
        <div className="legend-item"><div className="legend-dot" style={{ background: "var(--gold)" }} />Pendiente</div>
        <div className="legend-item"><div className="legend-dot" style={{ background: "rgba(245,237,216,.2)" }} />Libre</div>
      </div>
    </div>
  );
}

/* ─── MAIN ─── */
export default function App() {
  const [msgs, setMsgs] = useState([
    { r:"b", t:"¡Hola! 👋 Soy el asistente de Oído Chef. Estoy aquí para ayudarte a cotizar tu banquete perfecto.\n\n¿Qué tipo de evento estás planeando? 🍽️" }
  ]);
  const [inp, setInp] = useState("");
  const [loading, setLoading] = useState(false);
  const chatRef = useRef(null);

  // Agenda
  const [eventos, setEventos] = useState([]);
  const [mesVista, setMesVista] = useState(new Date().getMonth());
  const [anioVista, setAnioVista] = useState(new Date().getFullYear());
  const [showAdmin, setShowAdmin] = useState(false);
  const [adminOk, setAdminOk] = useState(false);
  const [pinVal, setPinVal] = useState("");
  const [pinErr, setPinErr] = useState(false);
  const [uploadMsg, setUploadMsg] = useState(null);
  const fileRef = useRef(null);

  // Load events from storage on mount
  useEffect(() => {
    (async () => {
      try {
        const r = await window.storage.get("agenda-eventos");
        if (r?.value) setEventos(JSON.parse(r.value));
      } catch {}
    })();
  }, []);

  useEffect(() => {
    if (chatRef.current) chatRef.current.scrollTop = chatRef.current.scrollHeight;
  }, [msgs]);

  const sc = (id) => document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
  const sendWA = (msg) => window.open(waLink(msg), "_blank");

  const sendChat = async (txt) => {
    const text = txt || inp.trim();
    if (!text || loading) return;
    setInp("");
    setMsgs(p => [...p, { r:"u", t:text }]);
    setLoading(true);
    try {
      const history = msgs.map(m => ({ role: m.r==="u"?"user":"assistant", content: m.t }));
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method:"POST", headers:{"Content-Type":"application/json"},
        body: JSON.stringify({ model:"claude-sonnet-4-20250514", max_tokens:1000, system:SYSTEM, messages:[...history,{role:"user",content:text}] })
      });
      const data = await res.json();
      const reply = data.content?.[0]?.text || "Disculpa, hubo un problema.";
      setMsgs(p => [...p, { r:"b", t:reply }]);
    } catch {
      setMsgs(p => [...p, { r:"b", t:"Error de conexión, intenta de nuevo." }]);
    }
    setLoading(false);
  };

  const checkPin = () => {
    if (pinVal === ADMIN_PIN) { setAdminOk(true); setPinErr(false); }
    else { setPinErr(true); }
  };

  const handleFile = (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    Papa.parse(file, {
      header: true,
      skipEmptyLines: true,
      dynamicTyping: false,
      complete: async (results) => {
        try {
          const rows = results.data;
          if (!rows.length) { setUploadMsg({ ok:false, text:"El archivo está vacío o no tiene el formato correcto." }); return; }
          const get = (r, ...names) => {
            for (const n of names) {
              const k = Object.keys(r).find(k => k.toLowerCase().trim() === n);
              if (k !== undefined && r[k] !== "") return String(r[k]).trim();
            }
            return "";
          };
          const parsed = rows.map(r => {
            const fechaRaw = get(r,"fecha","date","día","dia");
            const fecha = parseDate(fechaRaw);
            return {
              fecha,
              nombre: get(r,"nombre","evento","name","descripción","descripcion") || "Evento",
              tipo:   get(r,"tipo","type","categoría","categoria","clase") || "",
              estado: get(r,"estado","status","estatus") || "Reservado",
              notas:  get(r,"notas","notes","nota","comentario","comentarios") || "",
            };
          }).filter(ev => ev.fecha);

          if (!parsed.length) { setUploadMsg({ ok:false, text:"No se encontraron fechas válidas. Revisa el formato de la columna Fecha (ej: 15/03/2026)." }); return; }

          parsed.sort((a,b) => a.fecha - b.fecha);
          setEventos(parsed);
          await window.storage.set("agenda-eventos", JSON.stringify(parsed.map(ev => ({...ev, fecha: ev.fecha.toISOString()}))));
          setUploadMsg({ ok:true, text:`✅ Se cargaron ${parsed.length} evento(s) correctamente.` });
          if (fileRef.current) fileRef.current.value = "";
        } catch {
          setUploadMsg({ ok:false, text:"Error al procesar el archivo. Verifica que sea un CSV válido." });
        }
      },
      error: () => setUploadMsg({ ok:false, text:"Error al leer el archivo. Asegúrate de que sea un .csv válido." })
    });
  };

  const clearEvents = async () => {
    setEventos([]);
    try { await window.storage.delete("agenda-eventos"); } catch {}
    setUploadMsg({ ok:true, text:"Agenda limpiada correctamente." });
  };

  const prevMes = () => { if (mesVista===0){setMesVista(11);setAnioVista(a=>a-1)}else setMesVista(m=>m-1); };
  const nextMes = () => { if (mesVista===11){setMesVista(0);setAnioVista(a=>a+1)}else setMesVista(m=>m+1); };

  const hoy = new Date();
  const proximosEventos = eventos
    .map(e => ({...e, fecha: e.fecha instanceof Date ? e.fecha : new Date(e.fecha)}))
    .filter(e => e.fecha && e.fecha >= new Date(hoy.getFullYear(), hoy.getMonth(), hoy.getDate()))
    .slice(0,12);

  const eventosNormalizados = eventos.map(e => ({...e, fecha: e.fecha instanceof Date ? e.fecha : new Date(e.fecha)}));

  return (
    <>
      <style>{CSS}</style>

      {/* NAV */}
      <nav className="nav">
        <div className="logo">Oído <span>Chef</span></div>
        <div className="nav-links">
          <button className="nl" onClick={()=>sc("eventos")}>Eventos</button>
          <button className="nl" onClick={()=>sc("cocina")}>Cocina</button>
          <button className="nl" onClick={()=>sc("agenda")}>Agenda</button>
          <button className="nl" onClick={()=>sc("cotiza")}>Cotizar</button>
          <button className="nl" onClick={()=>sc("contacto")}>Contacto</button>
        </div>
        <button className="wa-btn" onClick={()=>sendWA("Hola, me gustaría cotizar un banquete con Oído Chef.")}>
          📲 Cotizar ahora
        </button>
      </nav>

      {/* HERO */}
      <section className="hero">
        <div className="hero-bg"/><div className="hero-line"/>
        <div className="badge">🍽️ Banquetes & Catering · Guadalajara</div>
        <h1 className="h1 serif">Banquetes que<br/><em>se recuerdan</em></h1>
        <div className="h1-sub serif">para siempre</div>
        <p className="hero-p">Cocina italiana y mexicana de autor para tu boda, XV años, evento corporativo o celebración especial. Ubicados en Las Fuentes, GDL — servicio a toda la ciudad.</p>
        <div className="hero-btns">
          <button className="btn-gold" onClick={()=>sendWA("Hola, quiero cotizar un banquete con Oído Chef.")}>📲 Cotizar por WhatsApp</button>
          <button className="btn-ghost" onClick={()=>sc("agenda")}>Ver disponibilidad</button>
        </div>
        <div className="hero-tags">
          {["Bodas","XV Años","Empresas","Fiestas","Cenas Románticas","Graduaciones","Comedores Industriales"].map(t=>(
            <div key={t} className="htag">{t}</div>
          ))}
        </div>
      </section>

      {/* EVENTOS */}
      <section className="sec" id="eventos">
        <div className="sec-label">Nuestros Eventos</div>
        <h2 className="sec-title serif">Para cada <em>momento</em> especial</h2>
        <div className="ev-grid">
          {EVENTOS.map(e=>(
            <div key={e.title} className="ev-card">
              <div className="ev-emoji">{e.emoji}</div>
              <div className="ev-tag">{e.tag}</div>
              <div className="ev-name serif">{e.title}</div>
              <div className="ev-desc">{e.desc}</div>
              <button className="ev-cta" onClick={()=>sendWA(`Hola, me interesa cotizar un banquete de Oído Chef para: ${e.title}.`)}>Cotizar este evento →</button>
            </div>
          ))}
        </div>
      </section>

      {/* COCINA */}
      <section className="sec sec-dark" id="cocina">
        <div className="sec-label">Especialidades</div>
        <h2 className="sec-title serif">Dos cocinas,<br/><em>una pasión</em></h2>
        <div className="cocina-grid">
          {COCINAS.map(c=>(
            <div key={c.name} className="cocina-card">
              <div className="cocina-header">
                <div className="cocina-flag">{c.flag}</div>
                <div>
                  <div style={{fontSize:"10px",letterSpacing:"3px",textTransform:"uppercase",color:"var(--gold)",marginBottom:"4px"}}>Cocina</div>
                  <div className="cocina-name serif">{c.name}</div>
                </div>
              </div>
              <div className="cocina-body">
                <p className="cocina-desc">{c.desc}</p>
                <ul className="plato-list">{c.platillos.map(p=><li key={p} className="plato-item">{p}</li>)}</ul>
                <button style={{marginTop:"28px",width:"100%",padding:"14px",background:"var(--gold)",border:"none",color:"#fff",fontSize:"10px",letterSpacing:"2px",textTransform:"uppercase",fontFamily:"Inter,sans-serif",fontWeight:600,cursor:"pointer"}}
                  onClick={()=>sendWA(`Hola, me interesa un banquete con cocina ${c.name} en Oído Chef.`)}>
                  Quiero menú {c.name}
                </button>
              </div>
            </div>
          ))}
        </div>
        <div style={{textAlign:"center",marginTop:"32px"}}>
          <p style={{fontSize:"13px",color:"var(--muted)"}}>También combinamos las dos cocinas en un mismo evento — pregúntanos por menús mixtos 🇮🇹🇲🇽</p>
        </div>
      </section>

      {/* CÓMO FUNCIONA */}
      <section className="sec">
        <div className="sec-label">Proceso</div>
        <h2 className="sec-title serif">Cotizar es <em>muy sencillo</em></h2>
        <div className="pasos-grid">
          {PASOS.map((p,i)=>(
            <div key={i} className="paso">
              <span className="paso-num">{p.num}</span>
              <div className="paso-circle"><span className="paso-icon">{p.icon}</span></div>
              <div className="paso-title serif">{p.title}</div>
              <div className="paso-desc">{p.desc}</div>
            </div>
          ))}
        </div>
        <div style={{textAlign:"center",marginTop:"56px"}}>
          <button className="btn-gold" onClick={()=>sendWA("Hola, me gustaría iniciar una cotización con Oído Chef.")}>📲 Iniciar cotización</button>
        </div>
      </section>

      {/* ─── AGENDA ─── */}
      <section className="agenda-sec" id="agenda">
        <div className="sec-label">Disponibilidad</div>
        <h2 className="sec-title serif">Agenda de <em>Eventos</em></h2>
        <p style={{textAlign:"center",marginTop:"12px",fontSize:"13px",color:"var(--muted)",maxWidth:"500px",margin:"12px auto 0",lineHeight:1.8}}>
          Consulta las fechas que ya están comprometidas y elige la tuya con tiempo.
        </p>

        {eventos.length === 0 ? (
          <div style={{textAlign:"center",padding:"60px 20px",border:"1px dashed rgba(201,146,74,.2)",maxWidth:"500px",margin:"56px auto 0",background:"rgba(201,146,74,.03)"}}>
            <div style={{fontSize:"48px",marginBottom:"16px"}}>📅</div>
            <div style={{fontFamily:"Playfair Display,serif",fontSize:"22px",color:"var(--cream)",marginBottom:"12px"}}>Agenda próximamente</div>
            <div style={{fontSize:"12px",color:"var(--muted)",lineHeight:1.9}}>El equipo de Oído Chef actualizará aquí las fechas ocupadas para que puedas planear con tiempo.<br/>Para consultar disponibilidad ahora, contáctanos por WhatsApp.</div>
            <button className="btn-gold" style={{marginTop:"28px"}} onClick={()=>sendWA("Hola, quiero saber si tienen disponibilidad para mi evento.")}>📲 Consultar disponibilidad</button>
          </div>
        ) : (
          <div className="agenda-inner">
            <CalendarioMes
              eventos={eventosNormalizados}
              mes={mesVista} anio={anioVista}
              onPrev={prevMes} onNext={nextMes}
            />
            <div className="event-list-box">
              <div className="event-list-header">
                <div style={{fontSize:"9px",letterSpacing:"3px",textTransform:"uppercase",color:"var(--gold)"}}>Próximos eventos</div>
                <div style={{fontFamily:"Playfair Display,serif",fontSize:"18px",color:"var(--cream)",marginTop:"4px"}}>{proximosEventos.length} fechas programadas</div>
              </div>
              {proximosEventos.length === 0 ? (
                <div style={{padding:"40px 24px",textAlign:"center",color:"var(--muted)",fontSize:"13px"}}>Sin eventos próximos registrados</div>
              ) : proximosEventos.map((ev,i)=>{
                const d = ev.fecha;
                const st = getStatusStyle(ev.estado);
                return (
                  <div key={i} className="event-row">
                    <div className="event-date-badge">
                      <div className="event-date-day">{d.getDate()}</div>
                      <div className="event-date-mon">{MESES[d.getMonth()].slice(0,3)}</div>
                    </div>
                    <div className="event-info">
                      <div className="event-name">{ev.nombre || "Evento reservado"}</div>
                      {ev.tipo && <div className="event-tipo">{ev.tipo}</div>}
                    </div>
                    <div className="event-status-chip" style={{background:st.bg,border:`1px solid ${st.border}`,color:st.dot}}>
                      {getStatusStyle(ev.estado).label}
                    </div>
                  </div>
                );
              })}
            </div>
          </div>
        )}

        {/* ADMIN */}
        <div className="admin-toggle">
          <button className="admin-link" onClick={()=>setShowAdmin(s=>!s)}>
            {showAdmin ? "▲ Cerrar panel de administración" : "🔒 Actualizar agenda (solo administrador)"}
          </button>
        </div>

        {showAdmin && (
          <div className="admin-panel">
            <div className="admin-head">
              <div style={{fontSize:"11px",letterSpacing:"2px",textTransform:"uppercase",color:"var(--gold)"}}>Panel de Administración</div>
              <button style={{background:"none",border:"none",color:"var(--muted)",fontSize:"20px",cursor:"pointer"}} onClick={()=>setShowAdmin(false)}>×</button>
            </div>
            <div className="admin-body">
              {!adminOk ? (
                <>
                  <div style={{fontSize:"12px",color:"var(--muted)",marginBottom:"16px",lineHeight:1.8}}>Ingresa el PIN para acceder al panel de carga de eventos.</div>
                  <div className="pin-row">
                    <input className="pin-inp" type="password" placeholder="PIN de acceso" value={pinVal}
                      onChange={e=>setPinVal(e.target.value)} onKeyDown={e=>e.key==="Enter"&&checkPin()} />
                    <button className="pin-btn" onClick={checkPin}>Entrar</button>
                  </div>
                  {pinErr && <div className="error-msg">PIN incorrecto. Intenta de nuevo.</div>}
                </>
              ) : (
                <>
                  <div style={{fontSize:"12px",color:"var(--muted)",marginBottom:"20px",lineHeight:1.8}}>
                    Sube tu archivo Excel con los eventos programados. Los datos se guardan automáticamente.
                  </div>

                  <button onClick={() => {
                    const rows = [
                      ["Fecha","Nombre","Tipo","Estado","Notas"],
                      ["15/03/2026","Boda Ramírez","Boda","Confirmado","200 personas, cocina italiana"],
                      ["22/03/2026","XV Sofía López","XV Años","Reservado","150 invitados, cocina mixta"],
                      ["05/04/2026","Evento HSBC","Corporativo","Pendiente","80 personas"],
                      ["12/04/2026","Cena romántica","Cena Romántica","Confirmado","Montaje especial"],
                    ];
                    const csv = rows.map(r => r.join(",")).join("\n");
                    const blob = new Blob(["\uFEFF"+csv], {type:"text/csv;charset=utf-8;"});
                    const a = document.createElement("a");
                    a.href = URL.createObjectURL(blob);
                    a.download = "OidoChef_Agenda_Plantilla.csv";
                    a.click();
                  }} style={{width:"100%",padding:"14px",background:"transparent",border:"1px solid var(--gold)",color:"var(--gold)",fontSize:"11px",letterSpacing:"2px",textTransform:"uppercase",fontFamily:"Inter,sans-serif",fontWeight:600,cursor:"pointer",marginBottom:"16px",display:"flex",alignItems:"center",justifyContent:"center",gap:"8px"}}>
                    📥 Descargar plantilla Excel
                  </button>

                  <div className="upload-zone" onClick={()=>fileRef.current?.click()}>
                    <div className="upload-icon">📊</div>
                    <div className="upload-title serif">Subir archivo CSV</div>
                    <div className="upload-sub">Haz clic aquí para seleccionar tu archivo .csv<br/>Desde Excel: Archivo → Guardar como → CSV<br/>Los datos anteriores serán reemplazados</div>
                    <input ref={fileRef} type="file" accept=".csv,text/csv" style={{display:"none"}} onChange={handleFile}/>
                  </div>

                  <div className="format-box">
                    <div className="format-title">Formato del Excel (columnas recomendadas)</div>
                    <table className="format-table">
                      <thead><tr><th>Fecha</th><th>Nombre</th><th>Tipo</th><th>Estado</th><th>Notas</th></tr></thead>
                      <tbody>
                        <tr><td>15/03/2026</td><td>Boda Ramírez</td><td>Boda</td><td>Reservado</td><td>200 personas</td></tr>
                        <tr><td>22/03/2026</td><td>XV Sofía</td><td>XV Años</td><td>Confirmado</td><td>150 invitados</td></tr>
                        <tr><td>05/04/2026</td><td>Evento HSBC</td><td>Corporativo</td><td>Pendiente</td><td></td></tr>
                      </tbody>
                    </table>
                    <div style={{fontSize:"10px",color:"var(--muted)",marginTop:"10px",lineHeight:1.8}}>
                      Estado puede ser: <strong style={{color:"var(--gold)"}}>Reservado · Confirmado · Pendiente · Ocupado</strong>
                    </div>
                  </div>

                  {uploadMsg && (
                    <div className={uploadMsg.ok ? "success-msg" : "error-msg"}>{uploadMsg.text}</div>
                  )}

                  {eventos.length > 0 && (
                    <button className="clear-btn" onClick={clearEvents}>🗑️ Limpiar toda la agenda</button>
                  )}
                </>
              )}
            </div>
          </div>
        )}
      </section>

      {/* ASISTENTE */}
      <section className="sec sec-dark" id="cotiza">
        <div className="sec-label">Asistente Virtual</div>
        <h2 className="sec-title serif">Cuéntanos <em>tu evento</em></h2>
        <p style={{textAlign:"center",marginTop:"12px",fontSize:"13px",color:"var(--muted)"}}>Nuestro asistente te ayuda a preparar tu solicitud de cotización</p>
        <div className="chat-wrap">
          <div className="chat-head">
            <div className="chat-dot"/>
            <div>
              <div style={{fontSize:"11px",letterSpacing:"2px",textTransform:"uppercase",color:"var(--cream)",fontWeight:600}}>Oído Chef — Cotizador</div>
              <div style={{fontSize:"10px",color:"var(--muted)"}}>Respuesta inmediata · Sin compromiso</div>
            </div>
          </div>
          <div className="chat-msgs" ref={chatRef}>
            {msgs.map((m,i)=>(
              <div key={i} className={`fade-in ${m.r==="u"?"msg-u":"msg-b"}`}>
                {m.r==="b"&&<div className="msg-lbl">Asistente</div>}
                <div style={{whiteSpace:"pre-wrap"}}>{m.t}</div>
                {m.r==="b"&&m.t.includes("RESUMEN DE COTIZACIÓN")&&(
                  <button className="wa-confirm-btn" onClick={()=>sendWA(`Hola Oído Chef, aquí está mi solicitud:\n\n${m.t}`)}>
                    📲 Enviar por WhatsApp
                  </button>
                )}
              </div>
            ))}
            {loading&&<div className="msg-b"><div className="msg-lbl">Asistente</div><span style={{opacity:.5}}>Escribiendo...</span></div>}
          </div>
          <div className="quick-area">
            {["Cotizar boda","XV años ~100 personas","Evento corporativo","Cena romántica","¿Qué incluye el servicio?"].map(s=>(
              <button key={s} className="qbtn" onClick={()=>sendChat(s)}>{s}</button>
            ))}
          </div>
          <div className="chat-inp-row">
            <input className="chat-inp" value={inp} onChange={e=>setInp(e.target.value)}
              onKeyDown={e=>e.key==="Enter"&&sendChat()} placeholder="Describe tu evento..."/>
            <button className="chat-send" onClick={()=>sendChat()}>Enviar</button>
          </div>
        </div>
      </section>

      {/* CONTACTO */}
      <section className="sec" id="contacto">
        <div className="sec-label">Contacto</div>
        <h2 className="sec-title serif">Estamos en <em>Las Fuentes, GDL</em></h2>
        <div className="contact-inner">
          <div>
            {[["WhatsApp & Teléfono","+52 33 3476 5300"],["Ubicación","Las Fuentes, Guadalajara, Jal."],["Especialidades","Cocina Italiana & Mexicana"],["Atendemos","Bodas · XV Años · Empresas · Fiestas · Cenas"]].map(([l,v])=>(
              <div key={l} className="info-row">
                <div className="info-lbl">{l}</div>
                <div className="info-val serif" style={{fontSize:v.length>20?"15px":"20px"}}>{v}</div>
              </div>
            ))}
          </div>
          <div className="wa-card">
            <div style={{fontSize:"9px",letterSpacing:"4px",textTransform:"uppercase",color:"var(--green)",marginBottom:"14px"}}>Cotización Sin Compromiso</div>
            <div className="serif" style={{fontSize:"30px",fontWeight:700,color:"var(--cream)",lineHeight:1.2,marginBottom:"16px"}}>¿Listo para<br/><em style={{color:"var(--gold)"}}>tu evento?</em></div>
            <p style={{fontSize:"12px",lineHeight:1.9,color:"var(--muted)",marginBottom:"32px"}}>Escríbenos por WhatsApp, cuéntanos tu evento y en pocas horas tendrás una propuesta personalizada — sin costo y sin compromiso.</p>
            <button onClick={()=>sendWA("Hola Oído Chef, me gustaría cotizar un banquete.")}
              style={{width:"100%",padding:"18px",background:"var(--green)",border:"none",color:"#fff",fontSize:"12px",letterSpacing:"2px",textTransform:"uppercase",fontFamily:"Inter,sans-serif",fontWeight:700,cursor:"pointer",marginBottom:"12px"}}>
              📲 Escribir al WhatsApp
            </button>
            <button onClick={()=>sc("cotiza")}
              style={{width:"100%",padding:"14px",background:"transparent",border:"1px solid var(--border)",color:"var(--muted)",fontSize:"10px",letterSpacing:"2px",textTransform:"uppercase",fontFamily:"Inter,sans-serif",cursor:"pointer"}}>
              Usar el asistente virtual
            </button>
          </div>
        </div>
      </section>

      <footer>
        <div>
          <div style={{fontFamily:"Playfair Display,serif",fontSize:"22px",color:"var(--cream)",marginBottom:"4px"}}>
            Oído <span style={{color:"var(--gold)"}}>Chef</span>
          </div>
          <div style={{fontSize:"10px",letterSpacing:"2px",color:"var(--muted)",textTransform:"uppercase"}}>Banquetes · Las Fuentes · Guadalajara</div>
        </div>
        <div style={{fontSize:"11px",color:"rgba(245,237,216,.2)",textAlign:"center"}}>
          © 2025 Oído Chef · Todos los derechos reservados<br/>
          <span style={{color:"var(--muted)"}}>Cocina Italiana & Mexicana de autor</span>
        </div>
        <div style={{textAlign:"right"}}>
          <div style={{fontSize:"9px",letterSpacing:"3px",textTransform:"uppercase",color:"var(--gold)",marginBottom:"4px"}}>WhatsApp</div>
          <div style={{fontFamily:"Playfair Display,serif",fontSize:"18px",color:"var(--cream)"}}>+52 33 3476 5300</div>
        </div>
      </footer>
    </>
  );
}
