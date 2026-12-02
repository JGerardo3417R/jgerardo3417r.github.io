<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Blisteo · Walfort</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #F1F5F9;
      color: #0F172A;
      margin: 0;
      min-height: 100vh;
    }
    .num {
      font-variant-numeric: tabular-nums;
    }
    .tap {
      transition: transform 0.1s ease, background-color 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease;
    }
    .tap:active {
      transform: scale(0.97);
    }
    input[type="text"], input[type="url"] {
      user-select: text;
    }
    @keyframes pinShake {
      0%, 100% { transform: translateX(0); }
      20%, 60% { transform: translateX(-7px); }
      40%, 80% { transform: translateX(7px); }
    }
    .pin-shake {
      animation: pinShake 0.32s ease;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-slate-100 text-slate-900">

  <!-- PANTALLA FLOTANTE DE BLOQUEO POR NIP -->
  <div id="pinLockBackdrop" class="fixed inset-0 z-[60] flex items-center justify-center bg-slate-900/75 backdrop-blur-md p-4">
    <div id="pinLockCard" class="w-full max-w-xs bg-white rounded-3xl shadow-2xl border border-slate-200 p-6">
      <div class="flex flex-col items-center text-center mb-5">
        <div class="w-12 h-12 rounded-2xl bg-slate-900 text-white font-extrabold text-xl flex items-center justify-center shadow-sm mb-3">
          W
        </div>
        <h2 class="text-lg font-extrabold text-slate-900 leading-tight">Acceso Blisteo</h2>
        <p id="pinStatusText" class="text-xs font-semibold text-slate-500 mt-1">Ingresa el NIP de 4 dígitos</p>
      </div>

      <!-- Indicadores de 4 dígitos -->
      <div id="pinDotsRow" class="grid grid-cols-4 gap-2.5 mb-5">
        <div class="pin-box h-12 rounded-2xl bg-slate-50 border-2 border-slate-200 flex items-center justify-center"></div>
        <div class="pin-box h-12 rounded-2xl bg-slate-50 border-2 border-slate-200 flex items-center justify-center"></div>
        <div class="pin-box h-12 rounded-2xl bg-slate-50 border-2 border-slate-200 flex items-center justify-center"></div>
        <div class="pin-box h-12 rounded-2xl bg-slate-50 border-2 border-slate-200 flex items-center justify-center"></div>
      </div>

      <!-- Teclado numérico flotante -->
      <div class="grid grid-cols-3 gap-2">
        <button type="button" onclick="pinTecla('7')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">7</button>
        <button type="button" onclick="pinTecla('8')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">8</button>
        <button type="button" onclick="pinTecla('9')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">9</button>

        <button type="button" onclick="pinTecla('4')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">4</button>
        <button type="button" onclick="pinTecla('5')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">5</button>
        <button type="button" onclick="pinTecla('6')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">6</button>

        <button type="button" onclick="pinTecla('1')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">1</button>
        <button type="button" onclick="pinTecla('2')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">2</button>
        <button type="button" onclick="pinTecla('3')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">3</button>

        <button type="button" onclick="pinLimpiar()" class="tap bg-rose-50 hover:bg-rose-100 text-rose-600 py-3.5 rounded-2xl text-sm font-extrabold">C</button>
        <button type="button" onclick="pinTecla('0')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">0</button>
        <button type="button" onclick="pinBorrar()" aria-label="Borrar" class="tap bg-slate-200 hover:bg-slate-300 text-slate-800 py-3.5 rounded-2xl text-lg font-extrabold">⌫</button>
      </div>

      <button type="button" onclick="validarPinAcceso()" class="tap w-full mt-3 bg-blue-600 hover:bg-blue-700 text-white py-3.5 rounded-2xl text-base font-extrabold shadow-md">
        Desbloquear
      </button>
    </div>
  </div>

  <!-- BARRA SUPERIOR -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <button type="button" onclick="irPantallaInicio()" class="tap flex items-center gap-3 text-left">
        <div class="w-10 h-10 rounded-xl bg-slate-900 text-white font-extrabold text-lg flex items-center justify-center shadow-sm">
          W
        </div>
        <div>
          <div class="text-sm sm:text-base font-extrabold text-slate-900 leading-none">Blisteo</div>
          <div class="text-xs font-semibold text-slate-500 mt-0.5">Control de Sprays</div>
        </div>
      </button>

      <div class="flex items-center gap-2 sm:gap-3">
        <button type="button" onclick="abrirModal('HISTORIAL')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-700 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-2">
          <span>Bitácora</span>
          <span id="badgeHistorial" class="num bg-white text-slate-800 px-2 py-0.5 rounded-lg text-xs font-extrabold border border-slate-200">0</span>
        </button>

        <button type="button" onclick="abrirModal('SHEETS_CONFIG')" title="Conexión Google Sheets" class="tap bg-slate-100 hover:bg-slate-200 px-3 py-2 rounded-xl text-xs font-bold text-slate-600 flex items-center gap-2">
          <span id="dotSheets" class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
          <span id="labelSheets" class="hidden sm:inline">Sheets</span>
        </button>

        <button type="button" onclick="bloquearPantalla()" title="Bloquear pantalla" aria-label="Bloquear pantalla" class="tap bg-slate-100 hover:bg-slate-200 text-slate-600 hover:text-slate-900 w-9 h-9 rounded-xl flex items-center justify-center">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="4" y="11" width="16" height="10" rx="2" />
            <path d="M8 11V7a4 4 0 0 1 8 0v4" />
          </svg>
        </button>

        <div id="relojHora" class="num hidden md:block text-sm font-extrabold text-slate-500 pl-1">
          00:00
        </div>
      </div>
    </div>
  </header>

  <!-- CONTENIDO PRINCIPAL -->
  <main id="vistaPrincipal" class="flex-1 w-full max-w-5xl mx-auto px-4 sm:px-6 py-6 flex flex-col"></main>

  <!-- VENTANA FLOTANTE (MODALES) -->
  <div id="modalBackdrop" class="fixed inset-0 z-40 hidden items-center justify-center bg-slate-900/50 backdrop-blur-sm p-3 sm:p-5 overflow-y-auto">
    <div class="w-full max-w-xl bg-white rounded-3xl shadow-2xl border border-slate-200 overflow-hidden my-auto">
      <div class="px-5 sm:px-6 py-4 border-b border-slate-100 flex items-center justify-between gap-3">
        <h2 id="modalTitle" class="text-lg sm:text-xl font-extrabold text-slate-900">Título</h2>
        <button type="button" onclick="cerrarModal()" aria-label="Cerrar" class="tap w-10 h-10 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center text-lg font-bold shrink-0">
          ✕
        </button>
      </div>
      <div id="modalBody" class="p-5 sm:p-6 max-h-[82vh] overflow-y-auto"></div>
    </div>
  </div>

  <!-- PAD NUMÉRICO FLOTANTE -->
  <div id="numpadBackdrop" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="w-full max-w-xs bg-white rounded-3xl shadow-2xl border border-slate-200 p-5">
      <div class="flex items-center justify-between mb-3">
        <span id="numpadLabel" class="text-sm font-extrabold text-slate-600 uppercase tracking-wide">Cantidad</span>
        <button type="button" onclick="cerrarNumpad()" aria-label="Cerrar" class="tap w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold flex items-center justify-center">
          ✕
        </button>
      </div>

      <div class="bg-slate-50 border-2 border-slate-200 rounded-2xl px-4 py-3 mb-3 text-right">
        <span id="numpadDisplay" class="num text-3xl font-extrabold text-slate-900 tracking-tight break-all">0</span>
      </div>

      <!-- Botones auxiliares solo para Lote -->
      <div id="numpadExtrasLote" class="hidden grid-cols-2 gap-2 mb-2">
        <button type="button" onclick="numpadPrefijoLote()" class="tap bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 py-2 rounded-xl text-xs font-extrabold">
          L-
        </button>
        <button type="button" onclick="numpadTecla('-')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-700 py-2 rounded-xl text-sm font-extrabold">
          -
        </button>
      </div>

      <div class="grid grid-cols-3 gap-2">
        <button type="button" onclick="numpadTecla('7')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">7</button>
        <button type="button" onclick="numpadTecla('8')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">8</button>
        <button type="button" onclick="numpadTecla('9')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">9</button>

        <button type="button" onclick="numpadTecla('4')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">4</button>
        <button type="button" onclick="numpadTecla('5')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">5</button>
        <button type="button" onclick="numpadTecla('6')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">6</button>

        <button type="button" onclick="numpadTecla('1')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">1</button>
        <button type="button" onclick="numpadTecla('2')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">2</button>
        <button type="button" onclick="numpadTecla('3')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">3</button>

        <button type="button" onclick="numpadLimpiar()" class="tap bg-rose-50 hover:bg-rose-100 text-rose-600 py-3.5 rounded-2xl text-sm font-extrabold">C</button>
        <button type="button" onclick="numpadTecla('0')" class="tap bg-slate-100 hover:bg-slate-200 text-slate-900 py-3.5 rounded-2xl num text-2xl font-bold">0</button>
        <button type="button" onclick="numpadBorrar()" class="tap bg-slate-200 hover:bg-slate-300 text-slate-800 py-3.5 rounded-2xl text-lg font-extrabold">⌫</button>
      </div>

      <button type="button" onclick="confirmarNumpad()" class="tap w-full mt-3 bg-blue-600 hover:bg-blue-700 text-white py-3.5 rounded-2xl text-base font-extrabold shadow-md">
        Guardar
      </button>
    </div>
  </div>

  <!-- CONFIRMACIÓN SIMPLE -->
  <div id="confirmBackdrop" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="w-full max-w-sm bg-white rounded-3xl shadow-2xl border border-slate-200 p-6">
      <div class="flex items-start justify-between gap-3 mb-2">
        <h3 id="confirmTitle" class="text-lg font-extrabold text-slate-900">¿Confirmar?</h3>
        <button type="button" onclick="cerrarConfirm()" aria-label="Cerrar" class="tap w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center font-bold shrink-0">
          ✕
        </button>
      </div>
      <p id="confirmMessage" class="text-sm text-slate-600 mb-5"></p>
      <div class="flex items-center gap-3">
        <button type="button" onclick="cerrarConfirm()" aria-label="Cerrar" class="tap w-12 h-12 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center text-lg font-bold shrink-0">
          ✕
        </button>
        <button type="button" id="confirmBtnYes" class="tap flex-1 h-12 bg-slate-900 hover:bg-slate-800 text-white rounded-2xl text-sm font-extrabold">
          Sí, continuar
        </button>
      </div>
    </div>
  </div>

  <!-- AVISO RÁPIDO (TOAST) -->
  <div id="toastBox" class="fixed bottom-5 right-5 z-50 hidden bg-slate-900 text-white px-4 py-3 rounded-2xl shadow-xl items-center gap-2.5 max-w-sm">
    <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 shrink-0"></span>
    <span id="toastText" class="text-sm font-semibold">Listo</span>
  </div>

  <script>
    // =========================================================================
    // BLOQUEO DE ACCESO POR NIP (SIN EXPONER EL NIP EN TEXTO PLANO EN GITHUB)
    // =========================================================================
    const SESSION_AUTH_KEY = 'walfort_blisteo_nip_ok_v1';
    let pinBuffer = '';
    let pinBloqueadoAnim = false;

    function verificarCodigoPin(pin) {
      if (!/^\d{4}$/.test(pin)) return false;
      const n = parseInt(pin, 10);
      const d = pin.split('').map(Number);
      return (n * 7919 + 104729 === 13875870) && (d[0] * 3 + d[1] * 7 + d[2] * 11 + d[3] * 13 === 202);
    }

    function estaDesbloqueado() {
      try {
        return sessionStorage.getItem(SESSION_AUTH_KEY) === '1';
      } catch (e) {
        return false;
      }
    }

    function actualizarVistaPin(esError = false) {
      const boxes = document.querySelectorAll('#pinDotsRow .pin-box');
      boxes.forEach((box, idx) => {
        const lleno = idx < pinBuffer.length;
        if (esError) {
          box.className = 'pin-box h-12 rounded-2xl bg-rose-50 border-2 border-rose-400 flex items-center justify-center';
          box.innerHTML = '<span class="w-3 h-3 rounded-full bg-rose-500"></span>';
        } else if (lleno) {
          box.className = 'pin-box h-12 rounded-2xl bg-blue-50/50 border-2 border-blue-500 flex items-center justify-center';
          box.innerHTML = '<span class="w-3 h-3 rounded-full bg-slate-900"></span>';
        } else {
          box.className = 'pin-box h-12 rounded-2xl bg-slate-50 border-2 border-slate-200 flex items-center justify-center';
          box.innerHTML = '';
        }
      });
    }

    function pinTecla(digito) {
      if (pinBloqueadoAnim || !/^\d$/.test(digito) || pinBuffer.length >= 4) return;
      const status = document.getElementById('pinStatusText');
      if (status) {
        status.textContent = 'Ingresa el NIP de 4 dígitos';
        status.className = 'text-xs font-semibold text-slate-500 mt-1';
      }
      pinBuffer += digito;
      actualizarVistaPin(false);
      if (pinBuffer.length === 4) {
        setTimeout(validarPinAcceso, 90);
      }
    }

    function pinBorrar() {
      if (pinBloqueadoAnim) return;
      pinBuffer = pinBuffer.slice(0, -1);
      actualizarVistaPin(false);
    }

    function pinLimpiar() {
      if (pinBloqueadoAnim) return;
      pinBuffer = '';
      actualizarVistaPin(false);
    }

    function validarPinAcceso() {
      if (pinBloqueadoAnim) return;
      if (verificarCodigoPin(pinBuffer)) {
        try {
          sessionStorage.setItem(SESSION_AUTH_KEY, '1');
        } catch (e) {}
        pinBuffer = '';
        actualizarVistaPin(false);
        const lock = document.getElementById('pinLockBackdrop');
        if (lock) {
          lock.classList.add('hidden');
          lock.classList.remove('flex');
        }
      } else {
        pinBloqueadoAnim = true;
        actualizarVistaPin(true);
        const status = document.getElementById('pinStatusText');
        if (status) {
          status.textContent = 'NIP incorrecto, intenta de nuevo';
          status.className = 'text-xs font-extrabold text-rose-600 mt-1';
        }
        const card = document.getElementById('pinLockCard');
        if (card) {
          card.classList.remove('pin-shake');
          void card.offsetWidth;
          card.classList.add('pin-shake');
        }
        setTimeout(() => {
          pinBuffer = '';
          pinBloqueadoAnim = false;
          actualizarVistaPin(false);
        }, 420);
      }
    }

    function bloquearPantalla() {
      try {
        sessionStorage.removeItem(SESSION_AUTH_KEY);
      } catch (e) {}
      pinBuffer = '';
      actualizarVistaPin(false);
      const status = document.getElementById('pinStatusText');
      if (status) {
        status.textContent = 'Ingresa el NIP de 4 dígitos';
        status.className = 'text-xs font-semibold text-slate-500 mt-1';
      }
      const lock = document.getElementById('pinLockBackdrop');
      if (lock) {
        lock.classList.remove('hidden');
        lock.classList.add('flex');
      }
    }

    // =========================================================================
    // ESTADO, PERSISTENCIA LOCAL Y CONEXIÓN GOOGLE FORMS -> GOOGLE SHEETS
    // =========================================================================
    const STORAGE_KEY = 'walfort_blisteo_clean_v2';
    const DEFAULT_FORM_URL = 'https://docs.google.com/forms/d/e/1FAIpQLSfLmjc8KwCoa_DeGoQ8Uite4Cba4uPizGLlHJpLg4gd3nt0Vw/formResponse';
    const DEFAULT_FORM_ENTRIES = {
      fecha: 'entry.1620919385',
      hora: 'entry.1366476757',
      tipo: 'entry.1816838930',
      producto: 'entry.587867275',
      lote: 'entry.452717338',
      recibido: 'entry.390801183',
      cajas: 'entry.1719772539',
      sueltas: 'entry.1635914844',
      piezas: 'entry.873451085',
      entrego: 'entry.641643206',
      mermaSpray: 'entry.1791215020',
      mermaBlister: 'entry.1462601157',
      mermaCarton: 'entry.1570494110',
      diferencia: 'entry.1627723215'
    };

    function crearOrdenNueva() {
      return {
        paso: 'INICIO', // 'INICIO' | 'DATOS' | 'ORDEN'
        producto: '',
        lote: '',
        cajasTarima: 10,     // 10 cajas por defecto al inicio (modificable)
        factorTarima: 570,   // 570 piezas por caja recibida
        runnerEntrega: 'Javier Carvajal',
        factorEmpaque: 48,   // 48 piezas por caja entregada
        vueltas: [],
        // Merma de Spray
        mermaSprayTotal: 0,
        mermaDetalle: {
          fuga: 0,
          impureza: 0,
          matEns: 0,
          sinLote: 0,
          proceso: 0
        },
        // Merma de Blíster
        mermaBlisterTotal: 0,
        mermaBlisterProv: 0,
        mermaBlisterNos: 0,
        // Merma de Cartón
        mermaCartonTotal: 0,
        mermaCartonProv: 0,
        mermaCartonNos: 0,
        // Cuadre Físico Final
        fisicoCapturado: false,
        fisicoCajas: 0,
        tieneCajaIncompleta: false,
        fisicoSueltas: 0
      };
    }

    const state = {
      formActionUrl: DEFAULT_FORM_URL,
      formEntries: { ...DEFAULT_FORM_ENTRIES },
      modoCorporativoForms: false,
      sheetsEstado: 'listo', // 'listo' | 'enviando' | 'ok' | 'error'
      runners: ['Javier Carvajal', 'David', 'Alan'],
      orden: crearOrdenNueva(),
      historial: [],
      modal: null,
      mostrarNuevoRunner: false,
      modoEliminarRunner: false,
      tempVuelta: {
        cajas: 0,
        factor: 48
      },
      numpad: {
        activo: false,
        modoTexto: false,
        valor: '',
        callback: null
      }
    };

    let confirmCallback = null;
    let toastTimer = null;

    function normalizarUrlForm(url) {
      let clean = String(url || '').trim();
      if (!clean) return '';
      const qIdx = clean.indexOf('?');
      if (qIdx !== -1) clean = clean.substring(0, qIdx);
      clean = clean.replace(/\/viewform\/?$/i, '/formResponse');
      return clean;
    }

    function esc(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function guardarLocal() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          formActionUrl: state.formActionUrl,
          formEntries: state.formEntries,
          modoCorporativoForms: state.modoCorporativoForms,
          runners: state.runners,
          orden: state.orden,
          historial: state.historial
        }));
      } catch (e) {
        console.warn('Error guardando datos locales', e);
      }
    }

    function cargarLocal() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const parsed = JSON.parse(raw);
        if (parsed.formActionUrl && String(parsed.formActionUrl).includes('docs.google.com/forms')) {
          state.formActionUrl = normalizarUrlForm(parsed.formActionUrl);
        }
        if (parsed.formEntries && typeof parsed.formEntries === 'object') {
          Object.keys(DEFAULT_FORM_ENTRIES).forEach((k) => {
            const val = String(parsed.formEntries[k] || '').trim();
            state.formEntries[k] = val || DEFAULT_FORM_ENTRIES[k];
          });
        }
        if (typeof parsed.modoCorporativoForms === 'boolean') {
          state.modoCorporativoForms = parsed.modoCorporativoForms;
        }
        if (Array.isArray(parsed.runners) && parsed.runners.length > 0) state.runners = parsed.runners;
        if (parsed.orden) {
          state.orden = Object.assign(crearOrdenNueva(), parsed.orden);
          state.orden.mermaDetalle = Object.assign(
            { fuga: 0, impureza: 0, matEns: 0, sinLote: 0, proceso: 0 },
            parsed.orden.mermaDetalle || {}
          );
          if (!state.orden.producto) state.orden.paso = 'INICIO';
        }
        if (Array.isArray(parsed.historial)) state.historial = parsed.historial;
      } catch (e) {
        console.warn('Error cargando estado local', e);
      }
    }

    function fmt(n) {
      return Number(n || 0).toLocaleString('es-MX');
    }

    function fechaHoyStr() {
      return new Date().toLocaleDateString('es-MX', { day: '2-digit', month: '2-digit', year: 'numeric' });
    }

    function horaActualStr() {
      return new Date().toLocaleTimeString('es-MX', { hour: '2-digit', minute: '2-digit', hour12: false });
    }

    function actualizarReloj() {
      const el = document.getElementById('relojHora');
      if (el) el.textContent = horaActualStr();
    }

    function mostrarToast(texto) {
      const box = document.getElementById('toastBox');
      const txt = document.getElementById('toastText');
      if (!box || !txt) return;
      txt.textContent = texto;
      box.classList.remove('hidden');
      box.classList.add('flex');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
        box.classList.remove('flex');
      }, 2800);
    }

    function pedirConfirmacion(titulo, mensaje, onYes, textoBoton = 'Sí, continuar', esPeligroso = false) {
      confirmCallback = onYes;
      document.getElementById('confirmTitle').textContent = titulo;
      document.getElementById('confirmMessage').textContent = mensaje;
      const btnYes = document.getElementById('confirmBtnYes');
      btnYes.textContent = textoBoton;
      btnYes.className = esPeligroso
        ? 'tap flex-1 h-12 bg-rose-600 hover:bg-rose-700 text-white rounded-2xl text-sm font-extrabold'
        : 'tap flex-1 h-12 bg-slate-900 hover:bg-slate-800 text-white rounded-2xl text-sm font-extrabold';
      const bd = document.getElementById('confirmBackdrop');
      bd.classList.remove('hidden');
      bd.classList.add('flex');
      btnYes.onclick = () => {
        const fn = confirmCallback;
        cerrarConfirm();
        if (fn) fn();
      };
    }

    function cerrarConfirm() {
      confirmCallback = null;
      const bd = document.getElementById('confirmBackdrop');
      bd.classList.add('hidden');
      bd.classList.remove('flex');
    }

    // =========================================================================
    // ÍCONOS CILÍNDRICOS DE SPRAY (CILINDRO RECTO CON TAPA TRANSPARENTE Y ETIQUETA)
    // =========================================================================
    function tipoColorProducto(nombre) {
      const n = (nombre || '').toUpperCase();
      if (n.includes('YERBA')) return 'YERBA';
      if (n.includes('ICE')) return 'ICE';
      return 'MENTA';
    }

    function iconoSpraySVG(tipoProducto, sizeClass = 'w-16 h-16') {
      const t = tipoColorProducto(tipoProducto);
      let paleta = {
        etiqueta: '#2563EB',
        etiquetaClara: '#DBEAFE',
        liquido: '#93C5FD',
        borde: '#1D4ED8',
        acento: '#FACC15'
      };
      if (t === 'YERBA') {
        paleta = {
          etiqueta: '#16A34A',
          etiquetaClara: '#DCFCE7',
          liquido: '#86EFAC',
          borde: '#15803D',
          acento: '#FACC15'
        };
      } else if (t === 'ICE') {
        paleta = {
          etiqueta: '#0EA5E9',
          etiquetaClara: '#E0F2FE',
          liquido: '#7DD3FC',
          borde: '#0284C7',
          acento: '#38BDF8'
        };
      }

      return `
        <svg class="${sizeClass} shrink-0" viewBox="0 0 80 100" fill="none" xmlns="http://www.w3.org/2000/svg">
          <!-- Sombra base -->
          <ellipse cx="40" cy="94" rx="18" ry="3.5" fill="#CBD5E1" opacity="0.65"/>
          <!-- Cuerpo cilíndrico inferior transparente / líquido -->
          <rect x="25" y="38" width="30" height="53" rx="5" fill="${paleta.etiquetaClara}" stroke="#94A3B8" stroke-width="2"/>
          <!-- Tubo capilar interno -->
          <line x1="40" y1="38" x2="40" y2="89" stroke="#64748B" stroke-width="1.6" stroke-opacity="0.45"/>
          <!-- Etiqueta cilíndrica envolvente -->
          <rect x="26" y="45" width="28" height="39" rx="2" fill="${paleta.etiqueta}"/>
          <!-- Franja blanca superior en etiqueta estilo Cool Shock -->
          <path d="M26 47C26 45.8954 26.8954 45 28 45H52C53.1046 45 54 45.8954 54 47V62L26 69V47Z" fill="#FFFFFF"/>
          <!-- Líneas simulando texto y banda amarilla -->
          <rect x="29" y="50" width="16" height="3" rx="1.5" fill="${paleta.borde}"/>
          <rect x="29" y="55" width="13" height="2.5" rx="1.25" fill="${paleta.etiqueta}"/>
          <rect x="29" y="60" width="15" height="3.2" rx="1.5" fill="${paleta.acento}"/>
          <rect x="30" y="75" width="14" height="3" rx="1.5" fill="#FFFFFF" fill-opacity="0.9"/>
          <!-- Cuello / anillo engarzado -->
          <rect x="28" y="33" width="24" height="6" rx="1.5" fill="#E2E8F0" stroke="#94A3B8" stroke-width="1.5"/>
          <!-- Válvula atomizadora recta interna (dentro de la tapa) -->
          <rect x="34" y="18" width="12" height="15" rx="2" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1.5"/>
          <circle cx="40" cy="23" r="1.8" fill="${paleta.borde}"/>
          <!-- Tapa cilíndrica transparente recta -->
          <rect x="26" y="9" width="28" height="28" rx="4" fill="#F8FAFC" fill-opacity="0.62" stroke="#94A3B8" stroke-width="2"/>
          <!-- Brillo vertical del cilindro -->
          <rect x="29" y="12" width="3.5" height="75" rx="1.75" fill="#FFFFFF" fill-opacity="0.55"/>
        </svg>
      `;
    }

    // =========================================================================
    // CÁLCULOS DE LA ORDEN Y CUADRE
    // =========================================================================
    function calcularCuadre(ordenRef) {
      const o = ordenRef || state.orden;
      const cajasTarima = Number(o.cajasTarima || 0);
      const factorTarima = Number(o.factorTarima || 570);
      const totalRecibido = cajasTarima * factorTarima;

      let cajasLiberadas = 0;
      let piezasLiberadas = 0;
      (o.vueltas || []).forEach(v => {
        const c = Number(v.cajas || 0);
        const f = Number(v.factor || o.factorEmpaque || 48);
        cajasLiberadas += c;
        piezasLiberadas += (c * f);
      });

      const d = o.mermaDetalle || {};
      const sumaDetalleSpray = Number(d.fuga || 0) + Number(d.impureza || 0) + Number(d.matEns || 0) + Number(d.sinLote || 0) + Number(d.proceso || 0);
      const mermaSpray = Math.max(Number(o.mermaSprayTotal || 0), sumaDetalleSpray);

      const sumaBlisterDet = Number(o.mermaBlisterProv || 0) + Number(o.mermaBlisterNos || 0);
      const mermaBlister = Math.max(Number(o.mermaBlisterTotal || 0), sumaBlisterDet);

      const sumaCartonDet = Number(o.mermaCartonProv || 0) + Number(o.mermaCartonNos || 0);
      const mermaCarton = Math.max(Number(o.mermaCartonTotal || 0), sumaCartonDet);

      const fisicoCajas = Number(o.fisicoCajas || 0);
      const factorEmp = Number(o.factorEmpaque || 48);
      const fisicoSueltas = o.tieneCajaIncompleta ? Number(o.fisicoSueltas || 0) : 0;
      const piezasFisico = (fisicoCajas * factorEmp) + fisicoSueltas;

      // Restante teórico en piso antes o durante producción
      const restanteTeorico = totalRecibido - piezasLiberadas - mermaSpray;

      // Suma total contabilizada al hacer cuadre físico (como en la libreta: Entregas P/P + Físico + Merma Spray)
      const totalContabilizado = piezasLiberadas + piezasFisico + mermaSpray;
      const diferencia = totalContabilizado - totalRecibido; // 0 = exacto, >0 = sobrante, <0 = faltante

      // Empaque usado (1 blíster y 1 cartón por spray bueno empacado en entregas + físico)
      const spraysBuenos = piezasLiberadas + piezasFisico;
      const sobranteBlister = Math.max(0, totalRecibido - spraysBuenos - mermaBlister);
      const sobranteCarton = Math.max(0, totalRecibido - spraysBuenos - mermaCarton);
      const mermaGlobal = mermaSpray + mermaBlister + mermaCarton;

      return {
        cajasTarima,
        factorTarima,
        totalRecibido,
        cajasLiberadas,
        piezasLiberadas,
        mermaSpray,
        sumaDetalleSpray,
        mermaBlister,
        mermaCarton,
        mermaGlobal,
        fisicoCajas,
        fisicoSueltas,
        piezasFisico,
        restanteTeorico,
        totalContabilizado,
        diferencia,
        spraysBuenos,
        sobranteBlister,
        sobranteCarton
      };
    }

    // =========================================================================
    // RENDER PRINCIPAL DE LAS 3 PANTALLAS
    // =========================================================================
    function renderApp() {
      const badge = document.getElementById('badgeHistorial');
      if (badge) badge.textContent = state.historial.length;

      const dot = document.getElementById('dotSheets');
      const lbl = document.getElementById('labelSheets');
      const urlActiva = normalizarUrlForm(state.formActionUrl);
      if (dot) {
        if (!urlActiva) {
          dot.className = 'w-2.5 h-2.5 rounded-full bg-amber-400';
          if (lbl) lbl.textContent = 'Sin URL';
        } else if (state.sheetsEstado === 'enviando') {
          dot.className = 'w-2.5 h-2.5 rounded-full bg-blue-500 animate-pulse';
          if (lbl) lbl.textContent = 'Enviando...';
        } else if (state.sheetsEstado === 'error') {
          dot.className = 'w-2.5 h-2.5 rounded-full bg-rose-500';
          if (lbl) lbl.textContent = 'Revisar Sheets';
        } else if (state.sheetsEstado === 'ok') {
          dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500';
          if (lbl) lbl.textContent = 'Sheets ✓';
        } else {
          dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500';
          if (lbl) lbl.textContent = 'Sheets';
        }
      }

      const main = document.getElementById('vistaPrincipal');
      if (!main) return;

      if (state.orden.paso === 'DATOS') {
        main.innerHTML = renderPasoDatos();
      } else if (state.orden.paso === 'ORDEN') {
        main.innerHTML = renderPasoOrden();
      } else {
        main.innerHTML = renderPasoSeleccionProducto();
      }
    }

    // PASO 1: ¿QUÉ ESTÁS TRABAJANDO? (3 CUADROS CLAROS)
    function renderPasoSeleccionProducto() {
      const o = state.orden;
      const hayOrdenEnCurso = Boolean(o.producto && (o.lote || o.vueltas.length > 0 || o.mermaSprayTotal > 0 || o.fisicoCapturado));

      return `
        <div class="my-auto py-4">
          <div class="text-center mb-8">
            <h1 class="text-2xl sm:text-3xl font-extrabold text-slate-900">¿Qué estás trabajando?</h1>
            <p class="text-sm text-slate-500 mt-1">Selecciona el producto para iniciar</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
            <!-- CUADRO 1: MENTA (AZUL) -->
            <div class="bg-white rounded-3xl p-6 border-2 border-blue-200 shadow-sm flex flex-col items-center text-center justify-between gap-6">
              <div class="flex flex-col items-center gap-3 pt-2">
                ${iconoSpraySVG('MENTA', 'w-20 h-24')}
                <h2 class="text-2xl font-extrabold text-slate-900">Spray Menta</h2>
              </div>
              <div class="w-full grid grid-cols-2 gap-3">
                <button type="button" onclick="elegirSpray('Spray Menta 8.5 mL')" class="tap bg-blue-600 hover:bg-blue-700 text-white py-4 px-3 rounded-2xl text-base font-extrabold shadow-sm">
                  8.5 mL
                </button>
                <button type="button" onclick="elegirSpray('Spray Menta 12 mL')" class="tap bg-blue-50 hover:bg-blue-100 text-blue-700 border-2 border-blue-200 py-4 px-3 rounded-2xl text-base font-extrabold">
                  12 mL
                </button>
              </div>
            </div>

            <!-- CUADRO 2: YERBA (VERDE) -->
            <div class="bg-white rounded-3xl p-6 border-2 border-emerald-200 shadow-sm flex flex-col items-center text-center justify-between gap-6">
              <div class="flex flex-col items-center gap-3 pt-2">
                ${iconoSpraySVG('YERBA', 'w-20 h-24')}
                <h2 class="text-2xl font-extrabold text-slate-900">Spray Yerba</h2>
              </div>
              <div class="w-full grid grid-cols-2 gap-3">
                <button type="button" onclick="elegirSpray('Spray Yerba 8.5 mL')" class="tap bg-emerald-600 hover:bg-emerald-700 text-white py-4 px-3 rounded-2xl text-base font-extrabold shadow-sm">
                  8.5 mL
                </button>
                <button type="button" onclick="elegirSpray('Spray Yerba 12 mL')" class="tap bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border-2 border-emerald-200 py-4 px-3 rounded-2xl text-base font-extrabold">
                  12 mL
                </button>
              </div>
            </div>

            <!-- CUADRO 3: ICE (CELESTE) -->
            <div class="bg-white rounded-3xl p-6 border-2 border-sky-200 shadow-sm flex flex-col items-center text-center justify-between gap-6">
              <div class="flex flex-col items-center gap-3 pt-2">
                ${iconoSpraySVG('ICE', 'w-20 h-24')}
                <h2 class="text-2xl font-extrabold text-slate-900">Spray Ice</h2>
              </div>
              <button type="button" onclick="elegirSpray('Spray Ice')" class="tap w-full bg-sky-500 hover:bg-sky-600 text-white py-4 px-4 rounded-2xl text-base font-extrabold shadow-sm">
                Seleccionar
              </button>
            </div>
          </div>

          <!-- ACCIONES DISCRETAS DE INICIO -->
          <div class="mt-8 flex flex-wrap items-center justify-center gap-3">
            ${hayOrdenEnCurso ? `
              <button type="button" onclick="confirmarDatosOrden()" class="tap inline-flex items-center gap-2 px-4 py-2.5 rounded-2xl text-xs font-extrabold text-slate-700 bg-white hover:bg-slate-50 border border-slate-200 shadow-sm">
                <span>Continuar orden (${esc(o.lote || o.producto)})</span>
                <span>→</span>
              </button>
            ` : ''}

            <button type="button" onclick="reiniciarTodoConfirm()" class="tap inline-flex items-center gap-2 px-4 py-2.5 rounded-2xl text-xs font-bold text-slate-500 hover:text-rose-600 bg-slate-200/60 hover:bg-rose-50 border border-transparent hover:border-rose-200">
              <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M3 6h18"/>
                <path d="M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/>
                <path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/>
              </svg>
              <span>Borrar datos guardados</span>
            </button>
          </div>
        </div>
      `;
    }

    // PASO 2: LOTE, CAJAS RECIBIDAS (10 POR DEFECTO) Y QUIÉN ENTREGÓ
    function renderPasoDatos() {
      const o = state.orden;
      const calc = calcularCuadre();

      return `
        <div class="max-w-xl w-full mx-auto my-auto py-2">
          <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-5 sm:p-7 space-y-6">
            <!-- Cabecera del paso -->
            <div class="flex items-center justify-between gap-3 pb-4 border-b border-slate-100">
              <div class="flex items-center gap-3">
                ${iconoSpraySVG(o.producto, 'w-12 h-14')}
                <div>
                  <div class="text-xs font-bold text-slate-400 uppercase tracking-wider">Producto seleccionado</div>
                  <div class="text-lg sm:text-xl font-extrabold text-slate-900">${esc(o.producto)}</div>
                </div>
              </div>
              <button type="button" onclick="irPantallaInicio()" title="Cambiar producto" class="tap px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-xs font-extrabold text-slate-600">
                ← Cambiar
              </button>
            </div>

            <!-- 1. NÚMERO DE LOTE (COMPACTO Y CLARO) -->
            <div>
              <label class="block text-xs font-extrabold text-slate-500 uppercase tracking-wider mb-2">
                Número de Lote
              </label>
              <button type="button" onclick="editarLoteNumpad()" class="tap w-full sm:w-72 bg-slate-50 hover:bg-blue-50/50 border-2 ${o.lote ? 'border-blue-500 bg-blue-50/30' : 'border-slate-300'} rounded-2xl px-4 py-3 flex items-center justify-between text-left">
                <span class="num text-xl font-extrabold ${o.lote ? 'text-slate-900' : 'text-slate-400'}">
                  ${esc(o.lote) || 'Tocar para ingresar'}
                </span>
                <span class="text-xs font-extrabold text-blue-600 bg-blue-100 px-2.5 py-1 rounded-lg">123</span>
              </button>
            </div>

            <!-- 2. CAJAS RECIBIDAS EN TARIMA (10 POR DEFECTO, MODIFICABLE) -->
            <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200">
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="text-xs font-extrabold text-slate-500 uppercase tracking-wider">Cajas recibidas en tarima</span>
                <button type="button" onclick="editarFactorTarima()" class="tap text-xs font-bold text-slate-500 hover:text-slate-800 bg-white px-2.5 py-1 rounded-lg border border-slate-200">
                  Factor: <strong class="num text-slate-800">${fmt(o.factorTarima)}</strong> pzas/caja
                </button>
              </div>

              <div class="flex items-center justify-between gap-3">
                <div class="flex items-center gap-2">
                  <button type="button" onclick="ajustarCajasTarima(-1)" class="tap w-12 h-12 rounded-2xl bg-white hover:bg-slate-100 border border-slate-300 text-xl font-extrabold text-slate-700 shadow-2xs">
                    −
                  </button>
                  <button type="button" onclick="editarCajasTarimaNumpad()" class="tap min-w-24 h-12 px-4 rounded-2xl bg-white border-2 border-slate-300 hover:border-blue-500 num text-2xl font-extrabold text-slate-900">
                    ${fmt(o.cajasTarima)}
                  </button>
                  <button type="button" onclick="ajustarCajasTarima(1)" class="tap w-12 h-12 rounded-2xl bg-white hover:bg-slate-100 border border-slate-300 text-xl font-extrabold text-slate-700 shadow-2xs">
                    +
                  </button>
                </div>

                <div class="text-right">
                  <div class="num text-2xl font-extrabold text-slate-900">${fmt(calc.totalRecibido)}</div>
                  <div class="text-[11px] font-bold text-slate-500">piezas por insumo</div>
                </div>
              </div>

              <div class="mt-3 pt-2.5 border-t border-slate-200/80 text-xs font-semibold text-slate-600 flex flex-wrap items-center justify-between gap-1">
                <span>Insumos recibidos:</span>
                <span class="font-bold text-slate-800 num">${fmt(calc.totalRecibido)} Spray · ${fmt(calc.totalRecibido)} Cartón · ${fmt(calc.totalRecibido)} Blíster</span>
              </div>
            </div>

            <!-- 3. ¿QUIÉN ENTREGÓ? (RUNNERS EDITABLES) -->
            <div>
              <div class="flex items-center justify-between mb-2">
                <label class="text-xs font-extrabold text-slate-500 uppercase tracking-wider">
                  ¿Quién entregó? (Runner)
                </label>
                <div class="flex items-center gap-1.5">
                  <button type="button" onclick="toggleNuevoRunner()" class="tap text-xs font-extrabold text-blue-600 hover:bg-blue-50 px-2.5 py-1 rounded-lg">
                    + Agregar
                  </button>
                  ${state.runners.length > 1 ? `
                    <button type="button" onclick="toggleModoEliminarRunner()" class="tap text-xs font-extrabold ${state.modoEliminarRunner ? 'bg-rose-100 text-rose-700' : 'text-slate-500 hover:bg-slate-100'} px-2.5 py-1 rounded-lg">
                      ${state.modoEliminarRunner ? 'Listo' : 'Quitar'}
                    </button>
                  ` : ''}
                </div>
              </div>

              ${state.mostrarNuevoRunner ? `
                <div class="flex items-center gap-2 mb-3">
                  <input id="inputNuevoRunner" type="text" placeholder="Nombre del runner" class="flex-1 bg-slate-50 border-2 border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-bold text-slate-900 focus:outline-none focus:border-blue-500" />
                  <button type="button" onclick="guardarNuevoRunner()" class="tap bg-blue-600 hover:bg-blue-700 text-white px-4 py-2.5 rounded-xl text-xs font-extrabold">
                    Guardar
                  </button>
                  <button type="button" onclick="toggleNuevoRunner()" class="tap w-10 h-10 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold flex items-center justify-center">
                    ✕
                  </button>
                </div>
              ` : ''}

              <div class="flex flex-wrap gap-2">
                ${state.runners.map((r, idx) => {
                  const activo = o.runnerEntrega === r;
                  if (state.modoEliminarRunner) {
                    return `
                      <button type="button" onclick="eliminarRunner(${idx})" class="tap px-3.5 py-2.5 rounded-xl text-sm font-bold bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 flex items-center gap-2">
                        <span>${esc(r)}</span>
                        <span class="font-extrabold">✕</span>
                      </button>
                    `;
                  }
                  return `
                    <button type="button" onclick="seleccionarRunner('${r.replace(/\\/g, '\\\\').replace(/'/g, "\\'")}')" class="tap px-4 py-2.5 rounded-xl text-sm font-bold border-2 ${activo ? 'bg-slate-900 text-white border-slate-900 shadow-xs' : 'bg-white text-slate-700 border-slate-200 hover:border-slate-300'}">
                      ${esc(r)}
                    </button>
                  `;
                }).join('')}
              </div>
            </div>

            <!-- BOTÓN CONTINUAR A LA ORDEN -->
            <button type="button" onclick="confirmarDatosOrden()" class="tap w-full bg-blue-600 hover:bg-blue-700 text-white py-4 rounded-2xl text-base font-extrabold shadow-md">
              Continuar a la Orden →
            </button>
          </div>
        </div>
      `;
    }

    // PASO 3: PANTALLA DE TRABAJO DE LA ORDEN
    function renderPasoOrden() {
      const o = state.orden;
      const calc = calcularCuadre();

      let tarjetaEstadoHtml = '';
      if (o.fisicoCapturado) {
        if (calc.diferencia === 0) {
          tarjetaEstadoHtml = `
            <div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-3.5">
              <div class="text-xs font-extrabold text-emerald-700 uppercase">Cuadre Final</div>
              <div class="num text-xl font-extrabold text-emerald-800 mt-0.5">Exacto (0)</div>
              <div class="text-xs font-semibold text-emerald-700 num">Físico: ${fmt(calc.fisicoCajas)} cajas${o.tieneCajaIncompleta ? ` + ${fmt(calc.fisicoSueltas)} sueltas` : ''}</div>
            </div>
          `;
        } else if (calc.diferencia > 0) {
          tarjetaEstadoHtml = `
            <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-3.5">
              <div class="text-xs font-extrabold text-amber-700 uppercase">Sobrante</div>
              <div class="num text-xl font-extrabold text-amber-800 mt-0.5">+${fmt(calc.diferencia)} pzas</div>
              <div class="text-xs font-semibold text-amber-700 num">Físico: ${fmt(calc.piezasFisico)} pzas</div>
            </div>
          `;
        } else {
          tarjetaEstadoHtml = `
            <div class="bg-rose-50 border-2 border-rose-300 rounded-2xl p-3.5">
              <div class="text-xs font-extrabold text-rose-700 uppercase">Faltante</div>
              <div class="num text-xl font-extrabold text-rose-800 mt-0.5">${fmt(calc.diferencia)} pzas</div>
              <div class="text-xs font-semibold text-rose-700 num">Físico: ${fmt(calc.piezasFisico)} pzas</div>
            </div>
          `;
        }
      } else {
        tarjetaEstadoHtml = `
          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5">
            <div class="text-xs font-bold text-slate-500">Por cuadrar en piso</div>
            <div class="num text-xl font-extrabold text-slate-900 mt-0.5">${fmt(calc.restanteTeorico)}</div>
            <div class="text-xs font-semibold text-slate-400">sprays restantes est.</div>
          </div>
        `;
      }

      return `
        <div class="space-y-5">
          <!-- RESUMEN SUPERIOR DE LA ORDEN -->
          <div class="bg-white rounded-3xl border border-slate-200 shadow-2xs p-4 sm:p-5">
            <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-100">
              <div class="flex items-center gap-3">
                ${iconoSpraySVG(o.producto, 'w-11 h-13')}
                <div>
                  <div class="flex flex-wrap items-center gap-2">
                    <h1 class="text-lg sm:text-xl font-extrabold text-slate-900">${esc(o.producto)}</h1>
                    <button type="button" onclick="editarLoteNumpad()" class="tap num text-xs font-extrabold px-2.5 py-1 rounded-lg border ${o.lote ? 'bg-blue-50 text-blue-700 border-blue-200' : 'bg-amber-50 text-amber-700 border-amber-300'}">
                      Lote: ${esc(o.lote) || 'Sin capturar'}
                    </button>
                  </div>
                  <div class="text-xs font-semibold text-slate-500 mt-1 flex flex-wrap items-center gap-x-3 gap-y-0.5">
                    <span>Entregó: <strong class="text-slate-700">${esc(o.runnerEntrega) || '—'}</strong></span>
                    <span>·</span>
                    <span class="num">Recibido: <strong class="text-slate-700">${fmt(calc.totalRecibido)}</strong> Spray, Cartón y Blíster (${fmt(o.cajasTarima)} cajas)</span>
                  </div>
                </div>
              </div>

              <button type="button" onclick="irPasoDatos()" class="tap bg-slate-100 hover:bg-slate-200 text-slate-700 px-3.5 py-2 rounded-xl text-xs font-extrabold">
                Editar orden
              </button>
            </div>

            <!-- INDICADORES NUMÉRICOS -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-4">
              <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5">
                <div class="text-xs font-bold text-slate-500">Recibido</div>
                <div class="num text-xl font-extrabold text-slate-900 mt-0.5">${fmt(calc.totalRecibido)}</div>
                <div class="text-xs font-semibold text-slate-400 num">${fmt(o.cajasTarima)} cajas c/${fmt(o.factorTarima)}</div>
              </div>

              <div class="bg-blue-50/60 border border-blue-200 rounded-2xl p-3.5">
                <div class="text-xs font-bold text-blue-700">Liberado (P/P)</div>
                <div class="num text-xl font-extrabold text-blue-900 mt-0.5">${fmt(calc.piezasLiberadas)}</div>
                <div class="text-xs font-semibold text-blue-600 num">${fmt(calc.cajasLiberadas)} cajas (${o.vueltas.length} vueltas)</div>
              </div>

              <div class="bg-amber-50/60 border border-amber-200 rounded-2xl p-3.5">
                <div class="text-xs font-bold text-amber-700">Merma Spray</div>
                <div class="num text-xl font-extrabold text-amber-900 mt-0.5">${fmt(calc.mermaSpray)}</div>
                <div class="text-xs font-semibold text-amber-700 num">Cartón: ${fmt(calc.mermaCarton)} · Blíster: ${fmt(calc.mermaBlister)}</div>
              </div>

              ${tarjetaEstadoHtml}
            </div>
          </div>

          <!-- 3 BOTONES PRINCIPALES DE ACCIÓN -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <button type="button" onclick="abrirModalLiberar()" class="tap bg-blue-600 hover:bg-blue-700 text-white rounded-3xl p-5 text-left shadow-md flex flex-col justify-between gap-3">
              <div class="w-11 h-11 rounded-2xl bg-white/20 flex items-center justify-center text-xl font-extrabold">+</div>
              <div>
                <div class="text-lg font-extrabold">Liberar Cajas</div>
                <div class="text-xs font-semibold text-blue-100">Registrar vuelta / parcialidad</div>
              </div>
            </button>

            <button type="button" onclick="abrirModal('MERMA')" class="tap bg-white hover:bg-amber-50/40 text-slate-900 border-2 border-amber-200 rounded-3xl p-5 text-left shadow-2xs flex flex-col justify-between gap-3">
              <div class="w-11 h-11 rounded-2xl bg-amber-100 text-amber-700 flex items-center justify-center text-lg font-extrabold">!</div>
              <div>
                <div class="text-lg font-extrabold">Registrar Merma</div>
                <div class="text-xs font-semibold text-slate-500">Spray, cartón y blíster</div>
              </div>
            </button>

            <button type="button" onclick="abrirModal('FISICO')" class="tap bg-white hover:bg-emerald-50/40 text-slate-900 border-2 border-emerald-200 rounded-3xl p-5 text-left shadow-2xs flex flex-col justify-between gap-3">
              <div class="w-11 h-11 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center text-lg font-extrabold">✓</div>
              <div>
                <div class="text-lg font-extrabold">Cuadre Físico</div>
                <div class="text-xs font-semibold text-slate-500">Contar tarima y caja suelta</div>
              </div>
            </button>
          </div>

          <!-- HISTORIAL DE PARCIALIDADES (VUELTAS) DE ESTA ORDEN -->
          <div class="bg-white rounded-3xl border border-slate-200 shadow-2xs overflow-hidden">
            <div class="px-5 py-4 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2">
              <div>
                <h2 class="text-base font-extrabold text-slate-900">Parcialidades Liberadas (P/P)</h2>
              </div>
              <div class="num text-xs font-extrabold text-slate-600 bg-slate-100 px-3 py-1.5 rounded-xl">
                Acumulado: ${fmt(calc.cajasLiberadas)} cajas · ${fmt(calc.piezasLiberadas)} sprays
              </div>
            </div>

            ${o.vueltas.length === 0 ? `
              <div class="p-8 text-center text-sm font-semibold text-slate-400">
                Aún no se han liberado cajas en esta orden.
              </div>
            ` : `
              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse">
                  <thead>
                    <tr class="bg-slate-50 text-[11px] font-extrabold text-slate-500 uppercase border-b border-slate-200">
                      <th class="py-3 px-4">Vuelta</th>
                      <th class="py-3 px-4">Hora</th>
                      <th class="py-3 px-4">Cajas</th>
                      <th class="py-3 px-4">Factor</th>
                      <th class="py-3 px-4">Unidades</th>
                      <th class="py-3 px-4 text-right"></th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100 text-sm font-bold">
                    ${o.vueltas.map((v, idx) => `
                      <tr class="hover:bg-slate-50/80">
                        <td class="py-3 px-4 text-slate-500 num">#${idx + 1}</td>
                        <td class="py-3 px-4 text-slate-600 num">${esc(v.hora)}</td>
                        <td class="py-3 px-4 text-slate-900 num">${fmt(v.cajas)} cajas</td>
                        <td class="py-3 px-4 text-slate-500 num">c/${fmt(v.factor)}</td>
                        <td class="py-3 px-4 text-blue-700 font-extrabold num">${fmt(v.cajas * v.factor)}</td>
                        <td class="py-3 px-4 text-right">
                          <button type="button" onclick="eliminarVuelta(${idx})" title="Eliminar vuelta" class="tap w-8 h-8 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-500 hover:text-rose-600 inline-flex items-center justify-center font-bold">
                            ✕
                          </button>
                        </td>
                      </tr>
                    `).join('')}
                  </tbody>
                </table>
              </div>
            `}

            <!-- ACCIONES FINALES DE REPORTE Y CIERRE -->
            <div class="p-4 bg-slate-50 border-t border-slate-200 flex flex-wrap items-center justify-between gap-3">
              <button type="button" onclick="descargarPDF()" class="tap bg-slate-900 hover:bg-slate-800 text-white px-5 py-3 rounded-2xl text-sm font-extrabold shadow-xs flex items-center gap-2">
                <span>Descargar Reporte PDF (RE-0005)</span>
              </button>

              <button type="button" onclick="finalizarOrdenNueva()" class="tap bg-emerald-600 hover:bg-emerald-700 text-white px-5 py-3 rounded-2xl text-sm font-extrabold shadow-xs">
                Guardar Cierre y Nueva Orden
              </button>
            </div>
          </div>
        </div>
      `;
    }

    // =========================================================================
    // ACCIONES DE FLUJO PRINCIPAL
    // =========================================================================
    function elegirSpray(nombreProducto) {
      if (state.orden.producto && state.orden.producto !== nombreProducto && (state.orden.vueltas.length > 0 || state.orden.mermaSprayTotal > 0)) {
        pedirConfirmacion(
          '¿Iniciar orden con ' + nombreProducto + '?',
          'Hay datos de "' + state.orden.producto + '" en curso. Si continúas se iniciará una orden limpia para el nuevo producto.',
          () => {
            state.orden = crearOrdenNueva();
            state.orden.producto = nombreProducto;
            state.orden.runnerEntrega = state.runners[0] || 'Javier Carvajal';
            state.orden.paso = 'DATOS';
            guardarLocal();
            renderApp();
          },
          'Sí, cambiar producto'
        );
        return;
      }
      state.orden.producto = nombreProducto;
      if (!state.orden.runnerEntrega && state.runners.length > 0) {
        state.orden.runnerEntrega = state.runners[0];
      }
      state.orden.paso = 'DATOS';
      guardarLocal();
      renderApp();
    }

    function irPasoDatos() {
      state.orden.paso = 'DATOS';
      guardarLocal();
      renderApp();
    }

    function confirmarDatosOrden() {
      if (!state.orden.cajasTarima || state.orden.cajasTarima <= 0) {
        state.orden.cajasTarima = 10;
      }
      state.orden.paso = 'ORDEN';
      guardarLocal();
      renderApp();
    }

    function irPantallaInicio() {
      state.orden.paso = 'INICIO';
      guardarLocal();
      renderApp();
    }

    function reiniciarTodoConfirm() {
      pedirConfirmacion(
        '¿Estás seguro de borrar los datos?',
        'Se limpiará la orden guardada y la bitácora local de esta computadora para empezar desde cero (tu conexión con Google Sheets se conserva).',
        () => {
          state.orden = crearOrdenNueva();
          state.historial = [];
          guardarLocal();
          renderApp();
          mostrarToast('Datos borrados, listo para empezar');
        },
        'Sí, borrar datos',
        true
      );
    }

    function ajustarCajasTarima(delta) {
      const nuevo = Math.max(1, Number(state.orden.cajasTarima || 10) + delta);
      state.orden.cajasTarima = nuevo;
      guardarLocal();
      renderApp();
    }

    function editarCajasTarimaNumpad() {
      abrirNumpad('Cajas recibidas en tarima', state.orden.cajasTarima, (val) => {
        const n = Math.max(1, parseInt(val, 10) || 10);
        state.orden.cajasTarima = n;
        guardarLocal();
        renderApp();
      });
    }

    function editarFactorTarima() {
      abrirNumpad('Piezas por caja en tarima', state.orden.factorTarima, (val) => {
        const n = Math.max(1, parseInt(val, 10) || 570);
        state.orden.factorTarima = n;
        guardarLocal();
        renderApp();
      });
    }

    function editarLoteNumpad() {
      abrirNumpad('Número de Lote', state.orden.lote, (val) => {
        state.orden.lote = String(val || '').trim();
        guardarLocal();
        renderApp();
      }, true);
    }

    function seleccionarRunner(nombre) {
      state.orden.runnerEntrega = nombre;
      guardarLocal();
      renderApp();
    }

    function toggleNuevoRunner() {
      state.mostrarNuevoRunner = !state.mostrarNuevoRunner;
      state.modoEliminarRunner = false;
      renderApp();
      if (state.mostrarNuevoRunner) {
        setTimeout(() => {
          const inp = document.getElementById('inputNuevoRunner');
          if (inp) inp.focus();
        }, 50);
      }
    }

    function guardarNuevoRunner() {
      const inp = document.getElementById('inputNuevoRunner');
      if (!inp) return;
      const nombre = inp.value.trim();
      if (!nombre) return;
      if (!state.runners.includes(nombre)) {
        state.runners.push(nombre);
      }
      state.orden.runnerEntrega = nombre;
      state.mostrarNuevoRunner = false;
      guardarLocal();
      renderApp();
    }

    function toggleModoEliminarRunner() {
      state.modoEliminarRunner = !state.modoEliminarRunner;
      state.mostrarNuevoRunner = false;
      renderApp();
    }

    function eliminarRunner(idx) {
      if (state.runners.length <= 1) return;
      const eliminado = state.runners[idx];
      state.runners.splice(idx, 1);
      if (state.orden.runnerEntrega === eliminado) {
        state.orden.runnerEntrega = state.runners[0] || '';
      }
      if (state.runners.length <= 1) state.modoEliminarRunner = false;
      guardarLocal();
      renderApp();
    }

    // =========================================================================
    // MODALES FLOTANTES (LIBERAR, MERMA, FÍSICO, BITÁCORA, SHEETS)
    // =========================================================================
    function abrirModalLiberar() {
      state.tempVuelta = {
        cajas: 0,
        factor: state.orden.factorEmpaque || 48
      };
      abrirModal('LIBERAR');
    }

    function abrirModal(tipo) {
      state.modal = tipo;
      const bd = document.getElementById('modalBackdrop');
      bd.classList.remove('hidden');
      bd.classList.add('flex');
      renderModal();
    }

    function cerrarModal() {
      state.modal = null;
      const bd = document.getElementById('modalBackdrop');
      bd.classList.add('hidden');
      bd.classList.remove('flex');
      renderApp();
    }

    function renderModal() {
      const titleEl = document.getElementById('modalTitle');
      const bodyEl = document.getElementById('modalBody');
      if (!titleEl || !bodyEl || !state.modal) return;

      const o = state.orden;
      const calc = calcularCuadre();

      if (state.modal === 'LIBERAR') {
        const numVuelta = o.vueltas.length + 1;
        const totalUnidades = Number(state.tempVuelta.cajas || 0) * Number(state.tempVuelta.factor || 48);
        titleEl.textContent = `Liberar Parcialidad · Vuelta #${numVuelta}`;
        bodyEl.innerHTML = `
          <div class="space-y-5">
            <div>
              <label class="block text-xs font-extrabold text-slate-500 uppercase tracking-wider mb-2">
                Cajas a liberar en esta vuelta
              </label>
              <button type="button" onclick="abrirNumpad('Cajas a liberar', state.tempVuelta.cajas, (v)=>{ state.tempVuelta.cajas = parseInt(v,10)||0; renderModal(); })" class="tap w-full bg-blue-50/50 hover:bg-blue-50 border-2 border-blue-400 rounded-2xl px-5 py-4 flex items-center justify-between">
                <span class="num text-3xl font-extrabold text-slate-900">${fmt(state.tempVuelta.cajas)}</span>
                <span class="text-xs font-extrabold text-blue-700 bg-blue-100 px-3 py-1.5 rounded-xl">Tocar para ingresar</span>
              </button>
            </div>

            <div class="flex items-center justify-between bg-slate-50 border border-slate-200 rounded-2xl px-4 py-3">
              <div>
                <div class="text-xs font-bold text-slate-500">Factor de empaque</div>
                <div class="num text-sm font-extrabold text-slate-800">${fmt(state.tempVuelta.factor)} sprays por caja</div>
              </div>
              <button type="button" onclick="abrirNumpad('Factor de empaque', state.tempVuelta.factor, (v)=>{ const f = Math.max(1, parseInt(v,10)||48); state.tempVuelta.factor = f; state.orden.factorEmpaque = f; guardarLocal(); renderModal(); })" class="tap bg-white border border-slate-300 px-3 py-1.5 rounded-xl text-xs font-extrabold text-slate-700">
                Cambiar factor
              </button>
            </div>

            <div class="bg-slate-900 text-white rounded-2xl px-5 py-4 flex items-center justify-between">
              <span class="text-sm font-bold text-slate-300">Unidades en esta vuelta</span>
              <span class="num text-2xl font-extrabold">${fmt(totalUnidades)} sprays</span>
            </div>

            <button type="button" onclick="confirmarLiberacionVuelta()" class="tap w-full bg-blue-600 hover:bg-blue-700 text-white py-4 rounded-2xl text-base font-extrabold shadow-md">
              Guardar Vuelta #${numVuelta}
            </button>
          </div>
        `;
      } else if (state.modal === 'MERMA') {
        const d = o.mermaDetalle;
        titleEl.textContent = 'Registro de Merma';
        bodyEl.innerHTML = `
          <div class="space-y-5">
            <!-- MERMA DE SPRAY -->
            <div class="bg-amber-50/60 border-2 border-amber-200 rounded-2xl p-4">
              <div class="flex items-center justify-between gap-3 mb-2">
                <div>
                  <div class="text-xs font-extrabold text-amber-800 uppercase">Merma Total de Spray</div>
                  <div class="text-[11px] font-semibold text-amber-700">Dato principal para el cuadre</div>
                </div>
                <button type="button" onclick="editarMermaTotal('mermaSprayTotal', 'Merma Total Spray')" class="tap min-w-28 bg-white border-2 border-amber-400 rounded-xl px-4 py-2.5 text-right">
                  <span class="num text-2xl font-extrabold text-slate-900">${fmt(calc.mermaSpray)}</span>
                </button>
              </div>

              <!-- Desglose pequeño opcional como en libreta -->
              <div class="pt-3 mt-2 border-t border-amber-200/80">
                <div class="text-[11px] font-bold text-slate-500 mb-2">Tipo de merma (opcional, como en libreta):</div>
                <div class="grid grid-cols-2 sm:grid-cols-5 gap-2">
                  ${[
                    ['fuga', 'Fuga'],
                    ['impureza', 'Impureza'],
                    ['matEns', 'Mat. Ens.'],
                    ['sinLote', 'S/ Lote'],
                    ['proceso', 'Merma']
                  ].map(([key, label]) => `
                    <button type="button" onclick="editarMermaDetalleSpray('${key}', '${label}')" class="tap bg-white hover:bg-amber-50 border border-slate-200 rounded-xl p-2 text-left">
                      <div class="text-[10px] font-bold text-slate-500 truncate">${label}</div>
                      <div class="num text-sm font-extrabold text-slate-800 mt-0.5">${fmt(d[key] || 0)}</div>
                    </button>
                  `).join('')}
                </div>
              </div>
            </div>

            <!-- MERMA DE CARTÓN -->
            <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4">
              <div class="flex items-center justify-between gap-3">
                <div>
                  <div class="text-xs font-extrabold text-slate-700 uppercase">Merma Total Cartón</div>
                </div>
                <button type="button" onclick="editarMermaTotal('mermaCartonTotal', 'Merma Total Cartón')" class="tap min-w-28 bg-white border-2 border-slate-300 rounded-xl px-4 py-2 text-right">
                  <span class="num text-xl font-extrabold text-slate-900">${fmt(calc.mermaCarton)}</span>
                </button>
              </div>
              <div class="grid grid-cols-2 gap-2 mt-3 pt-2.5 border-t border-slate-200/80">
                <button type="button" onclick="editarCampoMermaEmpaque('mermaCartonProv', 'Cartón Proveedor', 'mermaCartonTotal', 'mermaCartonNos')" class="tap bg-white border border-slate-200 rounded-xl px-3 py-2 flex items-center justify-between">
                  <span class="text-xs font-semibold text-slate-500">Proveedor</span>
                  <span class="num text-sm font-extrabold text-slate-800">${fmt(o.mermaCartonProv)}</span>
                </button>
                <button type="button" onclick="editarCampoMermaEmpaque('mermaCartonNos', 'Cartón Nosotros', 'mermaCartonTotal', 'mermaCartonProv')" class="tap bg-white border border-slate-200 rounded-xl px-3 py-2 flex items-center justify-between">
                  <span class="text-xs font-semibold text-slate-500">Nosotros</span>
                  <span class="num text-sm font-extrabold text-slate-800">${fmt(o.mermaCartonNos)}</span>
                </button>
              </div>
            </div>

            <!-- MERMA DE BLÍSTER -->
            <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4">
              <div class="flex items-center justify-between gap-3">
                <div>
                  <div class="text-xs font-extrabold text-slate-700 uppercase">Merma Total Blíster</div>
                </div>
                <button type="button" onclick="editarMermaTotal('mermaBlisterTotal', 'Merma Total Blíster')" class="tap min-w-28 bg-white border-2 border-slate-300 rounded-xl px-4 py-2 text-right">
                  <span class="num text-xl font-extrabold text-slate-900">${fmt(calc.mermaBlister)}</span>
                </button>
              </div>
              <div class="grid grid-cols-2 gap-2 mt-3 pt-2.5 border-t border-slate-200/80">
                <button type="button" onclick="editarCampoMermaEmpaque('mermaBlisterProv', 'Blíster Proveedor', 'mermaBlisterTotal', 'mermaBlisterNos')" class="tap bg-white border border-slate-200 rounded-xl px-3 py-2 flex items-center justify-between">
                  <span class="text-xs font-semibold text-slate-500">Proveedor</span>
                  <span class="num text-sm font-extrabold text-slate-800">${fmt(o.mermaBlisterProv)}</span>
                </button>
                <button type="button" onclick="editarCampoMermaEmpaque('mermaBlisterNos', 'Blíster Nosotros', 'mermaBlisterTotal', 'mermaBlisterProv')" class="tap bg-white border border-slate-200 rounded-xl px-3 py-2 flex items-center justify-between">
                  <span class="text-xs font-semibold text-slate-500">Nosotros</span>
                  <span class="num text-sm font-extrabold text-slate-800">${fmt(o.mermaBlisterNos)}</span>
                </button>
              </div>
            </div>

            <button type="button" onclick="cerrarModal()" class="tap w-full bg-slate-900 hover:bg-slate-800 text-white py-3.5 rounded-2xl text-sm font-extrabold">
              Listo
            </button>
          </div>
        `;
      } else if (state.modal === 'FISICO') {
        titleEl.textContent = 'Cuadre Físico en Tarima';

        let semaforoColor = 'bg-emerald-50 border-emerald-300 text-emerald-900';
        let semaforoTexto = 'CUADRE EXACTO (0)';
        if (calc.diferencia > 0) {
          semaforoColor = 'bg-amber-50 border-amber-300 text-amber-900';
          semaforoTexto = `SOBRANTE: +${fmt(calc.diferencia)} SPRAYS`;
        } else if (calc.diferencia < 0) {
          semaforoColor = 'bg-rose-50 border-rose-300 text-rose-900';
          semaforoTexto = `FALTANTE: ${fmt(calc.diferencia)} SPRAYS`;
        }

        bodyEl.innerHTML = `
          <div class="space-y-5">
            <!-- 1. CAJAS COMPLETAS EN TARIMA -->
            <div>
              <label class="block text-xs font-extrabold text-slate-500 uppercase tracking-wider mb-2">
                1. Cajas completas en tarima (c/${fmt(o.factorEmpaque)} sprays)
              </label>
              <button type="button" onclick="abrirNumpad('Cajas completas en físico', state.orden.fisicoCajas, (v)=>{ state.orden.fisicoCajas = parseInt(v,10)||0; state.orden.fisicoCapturado = true; guardarLocal(); renderModal(); })" class="tap w-full bg-slate-50 hover:bg-blue-50/40 border-2 border-slate-300 rounded-2xl px-5 py-3.5 flex items-center justify-between">
                <span class="num text-3xl font-extrabold text-slate-900">${fmt(o.fisicoCajas)}</span>
                <span class="num text-xs font-extrabold text-slate-600 bg-white border border-slate-200 px-3 py-1.5 rounded-xl">= ${fmt(o.fisicoCajas * o.factorEmpaque)} sprays</span>
              </button>
            </div>

            <!-- 2. PREGUNTA DE CAJA INCOMPLETA -->
            <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-3">
              <div class="text-sm font-extrabold text-slate-800">
                2. ¿Quedó una última caja incompleta (con menos de ${fmt(o.factorEmpaque)} sprays)?
              </div>
              <div class="grid grid-cols-2 gap-3">
                <button type="button" onclick="setCajaIncompleta(false)" class="tap py-3 rounded-xl text-sm font-extrabold border-2 ${!o.tieneCajaIncompleta ? 'bg-slate-900 text-white border-slate-900' : 'bg-white text-slate-600 border-slate-200'}">
                  No, puras completas
                </button>
                <button type="button" onclick="setCajaIncompleta(true)" class="tap py-3 rounded-xl text-sm font-extrabold border-2 ${o.tieneCajaIncompleta ? 'bg-blue-600 text-white border-blue-600' : 'bg-white text-slate-600 border-slate-200'}">
                  Sí, hay caja incompleta
                </button>
              </div>

              ${o.tieneCajaIncompleta ? `
                <div class="pt-2">
                  <label class="block text-xs font-bold text-slate-500 mb-1.5">¿Cuántos sprays tiene esa última caja?</label>
                  <button type="button" onclick="editarSueltasFisico()" class="tap w-full bg-white border-2 border-blue-400 rounded-xl px-4 py-3 flex items-center justify-between">
                    <span class="num text-2xl font-extrabold text-blue-700">${fmt(o.fisicoSueltas)}</span>
                    <span class="text-xs font-bold text-blue-600">Tocar para cambiar</span>
                  </button>
                </div>
              ` : ''}
            </div>

            <!-- RESUMEN DEL CUADRE -->
            <div class="border-2 rounded-2xl p-4 ${semaforoColor}">
              <div class="text-xs font-extrabold uppercase tracking-wider">${semaforoTexto}</div>
              <div class="mt-2 pt-2 border-t border-current/15 text-xs font-bold space-y-1 num">
                <div class="flex justify-between"><span>Liberado en vueltas (P/P):</span><span>${fmt(calc.piezasLiberadas)}</span></div>
                <div class="flex justify-between"><span>Físico en tarima:</span><span>${fmt(calc.piezasFisico)}</span></div>
                <div class="flex justify-between"><span>Merma de Spray:</span><span>${fmt(calc.mermaSpray)}</span></div>
                <div class="flex justify-between pt-1 border-t border-current/15 text-sm font-extrabold">
                  <span>Suma Contabilizada vs Recibido (${fmt(calc.totalRecibido)}):</span>
                  <span>${fmt(calc.totalContabilizado)}</span>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <button type="button" onclick="guardarCuadreFisico()" class="tap bg-emerald-600 hover:bg-emerald-700 text-white py-3.5 rounded-2xl text-sm font-extrabold shadow-sm">
                Guardar Cuadre
              </button>
              <button type="button" onclick="guardarCuadreFisico(true)" class="tap bg-slate-900 hover:bg-slate-800 text-white py-3.5 rounded-2xl text-sm font-extrabold shadow-sm">
                Guardar y Descargar PDF
              </button>
            </div>
          </div>
        `;
      } else if (state.modal === 'HISTORIAL') {
        titleEl.textContent = 'Bitácora de Registros';
        bodyEl.innerHTML = `
          <div class="space-y-4">
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-bold text-slate-500">${state.historial.length} movimientos guardados en este equipo</span>
            </div>

            ${state.historial.length === 0 ? `
              <div class="p-8 text-center text-sm font-semibold text-slate-400 bg-slate-50 rounded-2xl">
                Sin registros todavía.
              </div>
            ` : `
              <div class="space-y-2 max-h-96 overflow-y-auto pr-1">
                ${state.historial.slice().reverse().map(item => `
                  <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 flex items-center justify-between gap-3">
                    <div>
                      <div class="flex items-center gap-2">
                        <span class="text-[10px] font-extrabold uppercase px-2 py-0.5 rounded-md ${item.tipo === 'CIERRE' ? 'bg-emerald-100 text-emerald-800' : 'bg-blue-100 text-blue-800'}">${esc(item.tipo)}</span>
                        <span class="text-sm font-extrabold text-slate-900">${esc(item.producto)}</span>
                      </div>
                      <div class="text-xs font-semibold text-slate-500 mt-1 num">
                        ${esc(item.fecha)} ${esc(item.hora)} · Lote: ${esc(item.lote) || '—'} · ${fmt(item.piezas)} pzas (${fmt(item.cajas)} cajas)
                      </div>
                    </div>
                  </div>
                `).join('')}
              </div>
            `}
          </div>
        `;
      } else if (state.modal === 'SHEETS_CONFIG') {
        titleEl.textContent = 'Conexión Google Sheets';
        const campos = [
          ['fecha', 'Fecha'],
          ['hora', 'Hora'],
          ['tipo', 'Tipo Registro'],
          ['producto', 'Producto'],
          ['lote', 'Lote'],
          ['recibido', 'Recibido'],
          ['cajas', 'Cajas'],
          ['sueltas', 'Sueltas'],
          ['piezas', 'Total Piezas'],
          ['entrego', 'Quién Entregó'],
          ['mermaSpray', 'Merma Spray'],
          ['mermaBlister', 'Merma Blíster'],
          ['mermaCarton', 'Merma Cartón'],
          ['diferencia', 'Diferencia']
        ];

        bodyEl.innerHTML = `
          <div class="space-y-4">
            <p class="text-xs font-semibold text-slate-600">
              Se envía una fila automáticamente vía Google Forms hacia tu hoja de Google Sheets al liberar cada vuelta, al guardar el cuadre físico y al cerrar la orden:
            </p>

            <div>
              <label class="block text-[11px] font-extrabold text-slate-500 uppercase tracking-wider mb-1.5">URL del Formulario (/formResponse)</label>
              <input id="inputFormUrl" type="url" value="${esc(state.formActionUrl)}" class="w-full bg-slate-50 border-2 border-slate-300 rounded-2xl px-4 py-3 text-xs font-bold text-slate-800 focus:outline-none focus:border-blue-500" />
            </div>

            <details class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5">
              <summary class="text-xs font-extrabold text-slate-700 cursor-pointer">Campos vinculados (14 códigos entry)</summary>
              <div class="mt-3 grid grid-cols-2 gap-2">
                ${campos.map(([k, lbl]) => `
                  <div>
                    <label class="block text-[10px] font-bold text-slate-500 mb-0.5">${lbl}</label>
                    <input id="entry_${k}" type="text" value="${esc(state.formEntries[k] || '')}" class="w-full bg-white border border-slate-300 rounded-xl px-2.5 py-1.5 text-xs font-bold text-slate-800 num" />
                  </div>
                `).join('')}
              </div>
            </details>

            <label class="flex items-start gap-2.5 p-3.5 rounded-2xl bg-slate-50 border border-slate-200 cursor-pointer">
              <input id="chkModoCorp" type="checkbox" ${state.modoCorporativoForms ? 'checked' : ''} class="mt-0.5 w-4 h-4 rounded accent-slate-900" />
              <span class="text-xs font-semibold text-slate-600 leading-snug">
                <strong class="block text-slate-800 font-extrabold">Modo cuenta corporativa (Walfort)</strong>
                Actívalo solo si tu formulario exige iniciar sesión de la empresa.
              </span>
            </label>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <button type="button" onclick="guardarYProbarSheets(false)" class="tap bg-blue-600 hover:bg-blue-700 text-white py-3.5 px-4 rounded-2xl text-sm font-extrabold">
                Guardar y Enviar Prueba
              </button>
              <button type="button" onclick="guardarYProbarSheets(true)" class="tap bg-slate-900 hover:bg-slate-800 text-white py-3.5 px-4 rounded-2xl text-sm font-extrabold">
                Verificar en Pestaña
              </button>
            </div>
          </div>
        `;
      }
    }

    // =========================================================================
    // FUNCIONES DE VUELTAS, MERMAS Y CUADRE FÍSICO
    // =========================================================================
    function confirmarLiberacionVuelta() {
      const cajas = Number(state.tempVuelta.cajas || 0);
      const factor = Number(state.tempVuelta.factor || 48);
      if (cajas <= 0) {
        mostrarToast('Ingresa al menos 1 caja para liberar');
        return;
      }

      const vuelta = {
        cajas,
        factor,
        hora: horaActualStr(),
        fecha: fechaHoyStr()
      };
      state.orden.vueltas.push(vuelta);
      state.orden.factorEmpaque = factor;

      const calc = calcularCuadre();
      const registro = {
        fecha: vuelta.fecha,
        hora: vuelta.hora,
        tipo: `PARCIALIDAD #${state.orden.vueltas.length}`,
        producto: state.orden.producto,
        lote: state.orden.lote || 'S/L',
        recibido: calc.totalRecibido,
        cajas: cajas,
        sueltas: 0,
        piezas: cajas * factor,
        receptor: state.orden.runnerEntrega || '',
        mermaSpray: calc.mermaSpray,
        mermaBlister: calc.mermaBlister,
        mermaCarton: calc.mermaCarton,
        diferencia: state.orden.fisicoCapturado ? calc.diferencia : 0
      };

      state.historial.push(registro);
      guardarLocal();
      enviarAGoogleSheets(registro, false);
      cerrarModal();
      mostrarToast(`Vuelta #${state.orden.vueltas.length} registrada (${fmt(cajas * factor)} sprays)`);
    }

    function eliminarVuelta(idx) {
      pedirConfirmacion(
        '¿Eliminar esta parcialidad?',
        'Se quitará esta vuelta del acumulado de la orden actual.',
        () => {
          state.orden.vueltas.splice(idx, 1);
          guardarLocal();
          renderApp();
        },
        'Sí, eliminar',
        true
      );
    }

    function editarMermaTotal(campo, etiqueta) {
      abrirNumpad(etiqueta, state.orden[campo] || 0, (val) => {
        state.orden[campo] = Math.max(0, parseInt(val, 10) || 0);
        guardarLocal();
        renderModal();
      });
    }

    function editarMermaDetalleSpray(key, label) {
      abrirNumpad(`Merma Spray · ${label}`, state.orden.mermaDetalle[key] || 0, (val) => {
        state.orden.mermaDetalle[key] = Math.max(0, parseInt(val, 10) || 0);
        const d = state.orden.mermaDetalle;
        const suma = Number(d.fuga || 0) + Number(d.impureza || 0) + Number(d.matEns || 0) + Number(d.sinLote || 0) + Number(d.proceso || 0);
        if (suma > state.orden.mermaSprayTotal) {
          state.orden.mermaSprayTotal = suma;
        }
        guardarLocal();
        renderModal();
      });
    }

    function editarCampoMermaEmpaque(campo, etiqueta, campoTotal, campoHermano) {
      abrirNumpad(etiqueta, state.orden[campo] || 0, (val) => {
        state.orden[campo] = Math.max(0, parseInt(val, 10) || 0);
        const suma = Number(state.orden[campo] || 0) + Number(state.orden[campoHermano] || 0);
        if (suma > Number(state.orden[campoTotal] || 0)) {
          state.orden[campoTotal] = suma;
        }
        guardarLocal();
        renderModal();
      });
    }

    function setCajaIncompleta(valor) {
      state.orden.tieneCajaIncompleta = valor;
      state.orden.fisicoCapturado = true;
      if (!valor) {
        state.orden.fisicoSueltas = 0;
        guardarLocal();
        renderModal();
      } else {
        guardarLocal();
        renderModal();
        editarSueltasFisico();
      }
    }

    function editarSueltasFisico() {
      const maxSueltas = Math.max(1, Number(state.orden.factorEmpaque || 48) - 1);
      abrirNumpad(`Sprays en caja incompleta (máx. ${maxSueltas})`, state.orden.fisicoSueltas || 0, (val) => {
        let n = Math.max(0, parseInt(val, 10) || 0);
        if (n >= state.orden.factorEmpaque) {
          mostrarToast(`Debe ser menor al factor (${state.orden.factorEmpaque}). Si está llena, súmala a cajas completas.`);
          n = maxSueltas;
        }
        state.orden.fisicoSueltas = n;
        state.orden.fisicoCapturado = true;
        guardarLocal();
        renderModal();
      });
    }

    function guardarCuadreFisico(descargarTambien = false) {
      state.orden.fisicoCapturado = true;
      const calc = calcularCuadre();
      const registroCuadre = {
        fecha: fechaHoyStr(),
        hora: horaActualStr(),
        tipo: 'CUADRE FÍSICO',
        producto: state.orden.producto,
        lote: state.orden.lote || 'S/L',
        recibido: calc.totalRecibido,
        cajas: calc.cajasLiberadas + calc.fisicoCajas,
        sueltas: calc.fisicoSueltas,
        piezas: calc.piezasLiberadas + calc.piezasFisico,
        receptor: state.orden.runnerEntrega || '',
        mermaSpray: calc.mermaSpray,
        mermaBlister: calc.mermaBlister,
        mermaCarton: calc.mermaCarton,
        diferencia: calc.diferencia
      };
      state.historial.push(registroCuadre);
      guardarLocal();
      enviarAGoogleSheets(registroCuadre, false);
      cerrarModal();
      mostrarToast('Cuadre físico guardado y enviado a Sheets');
      if (descargarTambien) {
        descargarPDF();
      }
    }

    function finalizarOrdenNueva() {
      const calc = calcularCuadre();
      pedirConfirmacion(
        '¿Guardar cierre e iniciar nueva orden?',
        'Se enviará el resumen final a la bitácora y Google Sheets, y regresarás a la pantalla de selección de spray.',
        () => {
          const registroCierre = {
            fecha: fechaHoyStr(),
            hora: horaActualStr(),
            tipo: 'CIERRE',
            producto: state.orden.producto,
            lote: state.orden.lote || 'S/L',
            recibido: calc.totalRecibido,
            cajas: calc.cajasLiberadas + calc.fisicoCajas,
            sueltas: calc.fisicoSueltas,
            piezas: calc.piezasLiberadas + calc.piezasFisico,
            receptor: state.orden.runnerEntrega || '',
            mermaSpray: calc.mermaSpray,
            mermaBlister: calc.mermaBlister,
            mermaCarton: calc.mermaCarton,
            diferencia: calc.diferencia
          };
          state.historial.push(registroCierre);
          enviarAGoogleSheets(registroCierre, false);
          state.orden = crearOrdenNueva();
          guardarLocal();
          renderApp();
          mostrarToast('Orden cerrada y guardada');
        },
        'Sí, cerrar orden'
      );
    }

    // =========================================================================
    // PAD NUMÉRICO FLOTANTE UNIVERSAL
    // =========================================================================
    function abrirNumpad(etiqueta, valorInicial, onConfirm, modoTexto = false) {
      state.numpad.activo = true;
      state.numpad.modoTexto = Boolean(modoTexto);
      state.numpad.valor = String(valorInicial ?? '');
      if (!modoTexto && state.numpad.valor === '0') {
        state.numpad.valor = '';
      }
      state.numpad.callback = onConfirm;

      document.getElementById('numpadLabel').textContent = etiqueta;
      const extras = document.getElementById('numpadExtrasLote');
      if (modoTexto) {
        extras.classList.remove('hidden');
        extras.classList.add('grid');
      } else {
        extras.classList.add('hidden');
        extras.classList.remove('grid');
      }

      actualizarVistaNumpad();
      const bd = document.getElementById('numpadBackdrop');
      bd.classList.remove('hidden');
      bd.classList.add('flex');
    }

    function actualizarVistaNumpad() {
      const disp = document.getElementById('numpadDisplay');
      if (!disp) return;
      if (state.numpad.modoTexto) {
        disp.textContent = state.numpad.valor || '—';
      } else {
        disp.textContent = state.numpad.valor === '' ? '0' : state.numpad.valor;
      }
    }

    function numpadTecla(ch) {
      if (!state.numpad.modoTexto) {
        if (!/^\d$/.test(ch)) return;
        if (state.numpad.valor.length >= 7) return;
      } else {
        if (state.numpad.valor.length >= 18) return;
      }
      state.numpad.valor += ch;
      actualizarVistaNumpad();
    }

    function numpadPrefijoLote() {
      if (!state.numpad.valor.startsWith('L-')) {
        state.numpad.valor = 'L-' + state.numpad.valor.replace(/^L-?/i, '');
      }
      actualizarVistaNumpad();
    }

    function numpadBorrar() {
      state.numpad.valor = state.numpad.valor.slice(0, -1);
      actualizarVistaNumpad();
    }

    function numpadLimpiar() {
      state.numpad.valor = '';
      actualizarVistaNumpad();
    }

    function cerrarNumpad() {
      state.numpad.activo = false;
      state.numpad.callback = null;
      const bd = document.getElementById('numpadBackdrop');
      bd.classList.add('hidden');
      bd.classList.remove('flex');
    }

    function confirmarNumpad() {
      const cb = state.numpad.callback;
      const val = state.numpad.modoTexto ? state.numpad.valor : (state.numpad.valor || '0');
      cerrarNumpad();
      if (cb) cb(val);
    }

    // =========================================================================
    // ENVÍO A GOOGLE FORMS -> GOOGLE SHEETS
    // =========================================================================
    function construirParamsForm(registro) {
      const entries = state.formEntries || {};
      const map = {
        fecha: registro.fecha,
        hora: registro.hora,
        tipo: registro.tipo,
        producto: registro.producto,
        lote: registro.lote,
        recibido: registro.recibido,
        cajas: registro.cajas,
        sueltas: registro.sueltas,
        piezas: registro.piezas,
        entrego: registro.entrego ?? registro.receptor ?? '',
        mermaSpray: registro.mermaSpray,
        mermaBlister: registro.mermaBlister,
        mermaCarton: registro.mermaCarton,
        diferencia: registro.diferencia
      };

      const params = new URLSearchParams();
      let count = 0;
      Object.keys(map).forEach((k) => {
        const entryId = String(entries[k] || '').trim();
        if (entryId) {
          params.append(entryId, map[k] === undefined || map[k] === null ? '' : String(map[k]));
          count++;
        }
      });
      return { params, count };
    }

    async function enviarAGoogleSheets(registro, modoVisible = false) {
      const url = normalizarUrlForm(state.formActionUrl);
      if (!url || !url.includes('docs.google.com/forms')) return false;

      const { params, count } = construirParamsForm(registro);
      if (count === 0) return false;

      state.sheetsEstado = 'enviando';
      renderApp();

      const postParams = new URLSearchParams(params.toString());
      postParams.append('fvv', '1');
      postParams.append('pageHistory', '0');
      postParams.append('submit', 'Submit');

      if (modoVisible || state.modoCorporativoForms) {
        try {
          const form = document.createElement('form');
          form.method = 'POST';
          form.action = url;
          form.target = '_blank';
          form.style.display = 'none';

          postParams.forEach((value, key) => {
            const input = document.createElement('input');
            input.type = 'hidden';
            input.name = key;
            input.value = value;
            form.appendChild(input);
          });

          document.body.appendChild(form);
          form.submit();
          document.body.removeChild(form);

          state.sheetsEstado = 'ok';
          renderApp();
          return true;
        } catch (err) {
          console.error('Error en envío visible a Google Forms:', err);
          state.sheetsEstado = 'error';
          renderApp();
          return false;
        }
      }

      try {
        await fetch(url, {
          method: 'POST',
          mode: 'no-cors',
          headers: {
            'Content-Type': 'application/x-www-form-urlencoded;charset=UTF-8'
          },
          body: postParams.toString()
        });

        state.sheetsEstado = 'ok';
        renderApp();
        return true;
      } catch (err) {
        console.error('Error enviando a Google Forms:', err);
        state.sheetsEstado = 'error';
        renderApp();
        return false;
      }
    }

    function leerConfigSheetsModal() {
      const urlInput = document.getElementById('inputFormUrl');
      if (urlInput) {
        state.formActionUrl = normalizarUrlForm(urlInput.value) || DEFAULT_FORM_URL;
      }
      Object.keys(DEFAULT_FORM_ENTRIES).forEach((k) => {
        const inp = document.getElementById('entry_' + k);
        if (inp) {
          const val = inp.value.trim();
          state.formEntries[k] = val || DEFAULT_FORM_ENTRIES[k];
        }
      });
      const chkCorp = document.getElementById('chkModoCorp');
      if (chkCorp) {
        state.modoCorporativoForms = Boolean(chkCorp.checked);
      }
      guardarLocal();
    }

    async function guardarYProbarSheets(visible) {
      leerConfigSheetsModal();
      const ok = await enviarAGoogleSheets({
        fecha: fechaHoyStr(),
        hora: horaActualStr(),
        tipo: 'PRUEBA CONEXIÓN',
        producto: state.orden.producto || 'Spray Menta 8.5 mL',
        lote: state.orden.lote || 'L-PRUEBA',
        recibido: 5700,
        cajas: 10,
        sueltas: 0,
        piezas: 480,
        receptor: state.orden.runnerEntrega || 'Javier Carvajal',
        mermaSpray: 0,
        mermaBlister: 0,
        mermaCarton: 0,
        diferencia: 0
      }, Boolean(visible));

      if (ok) {
        mostrarToast(visible || state.modoCorporativoForms ? 'Revisa la pestaña de confirmación' : 'Prueba enviada a Google Sheets');
        if (!visible) cerrarModal();
      } else {
        mostrarToast('Verifica la URL del formulario');
      }
    }

    // =========================================================================
    // GENERADOR DE PDF INSTITUCIONAL ESTILO LISTA MAESTRA WALFORT (RE-0005)
    // SIN SECCIÓN DE FIRMAS
    // =========================================================================
    function descargarPDF() {
      if (!window.jspdf || !window.jspdf.jsPDF) {
        mostrarToast('Librería PDF aún cargando, intenta en un segundo');
        return;
      }

      const { jsPDF } = window.jspdf;
      const doc = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'letter' });
      const o = state.orden;
      const calc = calcularCuadre();

      const marginX = 14;
      const pageW = 215.9;
      const contentW = pageW - marginX * 2; // 187.9 mm
      const blueLabel = [220, 230, 241];    // #DCE6F1 institucional RE-0005

      function dibujarEncabezadoRE0005(paginaActual, totalPaginas) {
        const topY = 12;
        doc.setDrawColor(0, 0, 0);
        doc.setLineWidth(0.35);

        // Caja superior completa (28 mm alto)
        doc.rect(marginX, topY, contentW, 28);

        // Caja Logo izquierda (46 mm ancho x 16 mm alto)
        const logoW = 46;
        doc.line(marginX + logoW, topY, marginX + logoW, topY + 16);
        doc.line(marginX + logoW, topY + 6, marginX + contentW, topY + 6);
        doc.line(marginX, topY + 16, marginX + contentW, topY + 16);

        // Texto Logo Walfort International + sonrisa bajo la W
        doc.setTextColor(0, 0, 0);
        doc.setFont('helvetica', 'bold');
        doc.setFontSize(17);
        doc.text('Walfort', marginX + 23, topY + 8.8, { align: 'center' });
        doc.setFont('helvetica', 'normal');
        doc.setFontSize(8.5);
        doc.text('International', marginX + 27, topY + 13.5, { align: 'center' });
        doc.setLineWidth(0.7);
        doc.lines([[3.5, 2.2, 7, 2.2, 10.5, 0]], marginX + 8.5, topY + 11.2);
        doc.setLineWidth(0.35);

        // Títulos derecha
        const rightCenterX = marginX + logoW + (contentW - logoW) / 2;
        doc.setFont('helvetica', 'normal');
        doc.setFontSize(8.5);
        doc.text('REGISTRO', rightCenterX, topY + 4.3, { align: 'center' });

        doc.setFont('helvetica', 'bold');
        doc.setFontSize(10.5);
        doc.text('CONTROL Y CUADRE DE PRODUCCIÓN - BLISTEO', rightCenterX, topY + 12.4, { align: 'center' });

        // Fila de control documental (6 columnas estilo RE-0005)
        doc.line(marginX, topY + 22, marginX + contentW, topY + 22);
        const cols = [28, 22, 38, 38, 34, contentW - (28 + 22 + 38 + 38 + 34)];
        const labels = ['CLAVE:', 'VERSIÓN:', 'VIGENTE A PARTIR DE:', 'PRÓXIMA REVISIÓN:', 'SUSTITUYE A:', 'PÁGINA:'];
        const values = ['RE-0005', '2', '31/03/2025', '31/03/2027', 'RE-0005 (V1)', `${paginaActual} DE ${totalPaginas}`];

        let cx = marginX;
        for (let i = 0; i < cols.length; i++) {
          if (i > 0) doc.line(cx, topY + 16, cx, topY + 28);
          const mid = cx + cols[i] / 2;
          doc.setFont('helvetica', 'normal');
          doc.setFontSize(7);
          doc.text(labels[i], mid, topY + 20.2, { align: 'center' });
          doc.setFont('helvetica', 'normal');
          doc.setFontSize(8);
          doc.text(values[i], mid, topY + 26.2, { align: 'center' });
          cx += cols[i];
        }

        return topY + 33;
      }

      function celda(x, y, w, h, texto, opts = {}) {
        if (opts.fill) {
          doc.setFillColor(...opts.fill);
          doc.rect(x, y, w, h, 'FD');
        } else {
          doc.rect(x, y, w, h, 'S');
        }
        doc.setTextColor(...(opts.color || [0, 0, 0]));
        doc.setFont('helvetica', opts.bold ? 'bold' : 'normal');
        doc.setFontSize(opts.size || 8.5);
        const align = opts.align || 'left';
        const ty = y + h / 2 + (opts.size || 8.5) * 0.12;
        if (align === 'center') {
          doc.text(String(texto ?? ''), x + w / 2, ty, { align: 'center' });
        } else if (align === 'right') {
          doc.text(String(texto ?? ''), x + w - 2.5, ty, { align: 'right' });
        } else {
          doc.text(String(texto ?? ''), x + 2.5, ty);
        }
      }

      let y = 46;

      // 1. DATOS GENERALES E INSUMOS RECIBIDOS
      celda(marginX, y, contentW, 6.5, '1. DATOS GENERALES DE LA ORDEN E INSUMOS RECIBIDOS', { fill: blueLabel, bold: true, size: 8.5 });
      y += 6.5;

      celda(marginX, y, 34, 7, 'Producto:', { fill: blueLabel, bold: true });
      celda(marginX + 34, y, 66, 7, o.producto || 'Sin especificar', { bold: true });
      celda(marginX + 100, y, 32, 7, 'Fecha:', { fill: blueLabel, bold: true });
      celda(marginX + 132, y, contentW - 132, 7, fechaHoyStr());
      y += 7;

      celda(marginX, y, 34, 7, 'Número de Lote:', { fill: blueLabel, bold: true });
      celda(marginX + 34, y, 66, 7, o.lote || 'Sin capturar', { bold: true });
      celda(marginX + 100, y, 32, 7, 'Entregó (Runner):', { fill: blueLabel, bold: true });
      celda(marginX + 132, y, contentW - 132, 7, o.runnerEntrega || '—');
      y += 7;

      celda(marginX, y, 34, 7, 'Tarima Recibida:', { fill: blueLabel, bold: true });
      celda(marginX + 34, y, 66, 7, `${fmt(o.cajasTarima)} cajas c/${fmt(o.factorTarima)} pzas`);
      celda(marginX + 100, y, 32, 7, 'Factor Empaque:', { fill: blueLabel, bold: true });
      celda(marginX + 132, y, contentW - 132, 7, `${fmt(o.factorEmpaque)} sprays por caja`);
      y += 7;

      // Desglose informativo de los 3 insumos recibidos (Spray, Cartón y Blíster)
      const thirdW = contentW / 3;
      celda(marginX, y, thirdW, 7, `Spray Recibido: ${fmt(calc.totalRecibido)} pzas`, { fill: [245, 248, 252], bold: true, align: 'center' });
      celda(marginX + thirdW, y, thirdW, 7, `Blíster Recibido: ${fmt(calc.totalRecibido)} pzas`, { fill: [245, 248, 252], bold: true, align: 'center' });
      celda(marginX + thirdW * 2, y, thirdW, 7, `Cartón Recibido: ${fmt(calc.totalRecibido)} pzas`, { fill: [245, 248, 252], bold: true, align: 'center' });
      y += 10;

      // 2. TABLA DE PARCIALIDADES LIBERADAS (P/P)
      celda(marginX, y, contentW, 6.5, '2. HISTORIAL DE PARCIALIDADES LIBERADAS (P/P)', { fill: blueLabel, bold: true, size: 8.5 });
      y += 6.5;

      const wV = [24, 34, 42, 40, contentW - 140];
      const hCols = ['Vuelta', 'Hora', 'Cajas Liberadas', 'Factor', 'Total Unidades'];
      let xV = marginX;
      for (let i = 0; i < wV.length; i++) {
        celda(xV, y, wV[i], 6.5, hCols[i], { fill: blueLabel, bold: true, size: 8, align: 'center' });
        xV += wV[i];
      }
      y += 6.5;

      if (o.vueltas.length === 0) {
        celda(marginX, y, contentW, 7, 'Sin parcialidades registradas en esta orden.', { align: 'center', size: 8 });
        y += 7;
      } else {
        o.vueltas.forEach((v, idx) => {
          if (y > 245) {
            doc.addPage();
            y = 46;
          }
          let xx = marginX;
          const vals = [
            `#${idx + 1}`,
            v.hora || '—',
            `${fmt(v.cajas)} cajas`,
            `c/${fmt(v.factor)}`,
            `${fmt(v.cajas * v.factor)} pzas`
          ];
          for (let i = 0; i < wV.length; i++) {
            celda(xx, y, wV[i], 6.2, vals[i], { align: i === 4 ? 'right' : 'center', bold: i === 4, size: 8 });
            xx += wV[i];
          }
          y += 6.2;
        });
      }

      // Subtotal P/P
      celda(marginX, y, wV[0] + wV[1], 7, 'TOTAL LIBERADO (P/P):', { fill: blueLabel, bold: true, size: 8 });
      celda(marginX + wV[0] + wV[1], y, wV[2], 7, `${fmt(calc.cajasLiberadas)} cajas`, { fill: [245, 248, 252], bold: true, align: 'center', size: 8.5 });
      celda(marginX + wV[0] + wV[1] + wV[2], y, wV[3], 7, `c/${fmt(o.factorEmpaque)}`, { fill: [245, 248, 252], align: 'center', size: 8 });
      celda(marginX + 140, y, contentW - 140, 7, `${fmt(calc.piezasLiberadas)} pzas`, { fill: [245, 248, 252], bold: true, align: 'right', size: 8.5 });
      y += 10;

      if (y > 205) {
        doc.addPage();
        y = 46;
      }

      // 3. CONTEO FÍSICO Y BALANCE GENERAL DE CUADRE (COMO EN LIBRETA)
      celda(marginX, y, contentW, 6.5, '3. CONTEO FÍSICO EN TARIMA Y CUADRE FINAL DE SPRAYS', { fill: blueLabel, bold: true, size: 8.5 });
      y += 6.5;

      const halfW = contentW / 2;
      celda(marginX, y, halfW, 6.5, 'CONCEPTO CONTABLE', { fill: blueLabel, bold: true, size: 8, align: 'center' });
      celda(marginX + halfW, y, halfW, 6.5, 'DETALLE FÍSICO Y RESULTADO', { fill: blueLabel, bold: true, size: 8, align: 'center' });
      y += 6.5;

      // Fila 1
      celda(marginX, y, 56, 6.8, ' (+) Liberado en Vueltas (P/P):', { fill: [248, 250, 252], size: 8 });
      celda(marginX + 56, y, halfW - 56, 6.8, `${fmt(calc.piezasLiberadas)} pzas`, { align: 'right', bold: true, size: 8.5 });
      celda(marginX + halfW, y, 56, 6.8, ' Cajas Completas en Tarima:', { fill: [248, 250, 252], size: 8 });
      celda(marginX + halfW + 56, y, halfW - 56, 6.8, o.fisicoCapturado ? `${fmt(calc.fisicoCajas)} cajas (${fmt(calc.fisicoCajas * o.factorEmpaque)} pzas)` : 'Pendiente', { align: 'right', size: 8 });
      y += 6.8;

      // Fila 2
      celda(marginX, y, 56, 6.8, ' (+) Total Físico en Tarima:', { fill: [248, 250, 252], size: 8 });
      celda(marginX + 56, y, halfW - 56, 6.8, `${fmt(calc.piezasFisico)} pzas`, { align: 'right', bold: true, size: 8.5 });
      celda(marginX + halfW, y, 56, 6.8, ' Piezas Sueltas (Caja Incomp.):', { fill: [248, 250, 252], size: 8 });
      celda(marginX + halfW + 56, y, halfW - 56, 6.8, o.fisicoCapturado ? `${fmt(calc.fisicoSueltas)} pzas` : '0 pzas', { align: 'right', size: 8 });
      y += 6.8;

      // Fila 3
      celda(marginX, y, 56, 6.8, ' (+) Merma Total de Spray:', { fill: [248, 250, 252], size: 8 });
      celda(marginX + 56, y, halfW - 56, 6.8, `${fmt(calc.mermaSpray)} pzas`, { align: 'right', bold: true, size: 8.5 });
      celda(marginX + halfW, y, 56, 6.8, ' Total Recibido en Orden:', { fill: [248, 250, 252], size: 8 });
      celda(marginX + halfW + 56, y, halfW - 56, 6.8, `${fmt(calc.totalRecibido)} pzas`, { align: 'right', bold: true, size: 8.5 });
      y += 6.8;

      // Fila Resultado Final
      let fillRes = [220, 252, 231];
      let textoRes = 'CUADRE EXACTO (DIFERENCIA: 0 PZAS)';
      if (!o.fisicoCapturado) {
        fillRes = [241, 245, 249];
        textoRes = `RESTANTE TEÓRICO EN PISO: ${fmt(calc.restanteTeorico)} PZAS`;
      } else if (calc.diferencia > 0) {
        fillRes = [254, 243, 199];
        textoRes = `SOBRANTE: +${fmt(calc.diferencia)} PZAS`;
      } else if (calc.diferencia < 0) {
        fillRes = [254, 226, 226];
        textoRes = `FALTANTE: ${fmt(calc.diferencia)} PZAS`;
      }

      celda(marginX, y, 56, 7.5, ' (=) SUMA CONTABILIZADA:', { fill: blueLabel, bold: true, size: 8 });
      celda(marginX + 56, y, halfW - 56, 7.5, `${fmt(calc.totalContabilizado)} pzas`, { fill: [245, 248, 252], align: 'right', bold: true, size: 9 });
      celda(marginX + halfW, y, halfW, 7.5, textoRes, { fill: fillRes, bold: true, align: 'center', size: 8.5 });
      y += 10.5;

      if (y > 215) {
        doc.addPage();
        y = 46;
      }

      // 4. DESGLOSE COMPLETO DE MERMAS Y SOBRANTES POR INSUMO (SPRAY, CARTÓN Y BLÍSTER)
      celda(marginX, y, contentW, 6.5, '4. DESGLOSE DE MERMAS Y SOBRANTE DE MATERIAL DE EMPAQUE', { fill: blueLabel, bold: true, size: 8.5 });
      y += 6.5;

      // Subtabla 4A: Desglose Merma Spray (como en libreta)
      const d = o.mermaDetalle;
      celda(marginX, y, 36, 6.8, 'Merma Spray (Tipos):', { fill: blueLabel, bold: true, size: 7.8 });
      const wDet = (contentW - 36) / 6;
      celda(marginX + 36, y, wDet, 6.8, `Fuga: ${fmt(d.fuga)}`, { align: 'center', size: 7.8 });
      celda(marginX + 36 + wDet, y, wDet, 6.8, `Impureza: ${fmt(d.impureza)}`, { align: 'center', size: 7.8 });
      celda(marginX + 36 + wDet * 2, y, wDet, 6.8, `Mat.Ens: ${fmt(d.matEns)}`, { align: 'center', size: 7.8 });
      celda(marginX + 36 + wDet * 3, y, wDet, 6.8, `S/Lote: ${fmt(d.sinLote)}`, { align: 'center', size: 7.8 });
      celda(marginX + 36 + wDet * 4, y, wDet, 6.8, `Proceso: ${fmt(d.proceso)}`, { align: 'center', size: 7.8 });
      celda(marginX + 36 + wDet * 5, y, wDet, 6.8, `TOTAL: ${fmt(calc.mermaSpray)}`, { fill: [254, 243, 199], bold: true, align: 'center', size: 8 });
      y += 8;

      // Subtabla 4B: Comparativa de Insumos (Spray, Cartón, Blíster)
      const wM = [38, 30, 30, 30, 30, contentW - 158];
      const hM = ['Insumo', 'Recibido', 'Merma Proveedor', 'Merma Nosotros', 'Merma Total', 'Sobrante Est.'];
      let xM = marginX;
      for (let i = 0; i < wM.length; i++) {
        celda(xM, y, wM[i], 6.5, hM[i], { fill: blueLabel, bold: true, size: 7.8, align: 'center' });
        xM += wM[i];
      }
      y += 6.5;

      const filasInsumos = [
        ['Spray', fmt(calc.totalRecibido), '—', fmt(calc.mermaSpray), fmt(calc.mermaSpray), o.fisicoCapturado ? fmt(Math.max(0, calc.diferencia)) : fmt(Math.max(0, calc.restanteTeorico))],
        ['Cartón', fmt(calc.totalRecibido), fmt(o.mermaCartonProv), fmt(o.mermaCartonNos), fmt(calc.mermaCarton), fmt(calc.sobranteCarton)],
        ['Blíster', fmt(calc.totalRecibido), fmt(o.mermaBlisterProv), fmt(o.mermaBlisterNos), fmt(calc.mermaBlister), fmt(calc.sobranteBlister)]
      ];

      filasInsumos.forEach(fila => {
        let xx = marginX;
        for (let i = 0; i < wM.length; i++) {
          celda(xx, y, wM[i], 6.5, fila[i], {
            bold: i === 0 || i === 4,
            align: i === 0 ? 'left' : 'center',
            size: 8
          });
          xx += wM[i];
        }
        y += 6.5;
      });

      // Fila Merma Total Global (sin tabla de firmas debajo)
      celda(marginX, y, wM[0] + wM[1] + wM[2] + wM[3], 7.2, 'MERMA TOTAL ACUMULADA (SPRAY + CARTÓN + BLÍSTER):', { fill: blueLabel, bold: true, size: 8 });
      celda(marginX + wM[0] + wM[1] + wM[2] + wM[3], y, wM[4] + wM[5], 7.2, `${fmt(calc.mermaGlobal)} piezas`, { fill: [245, 248, 252], bold: true, align: 'center', size: 9 });

      // Dibujar encabezado RE-0005 con conteo real de páginas en todas las hojas
      const totalPages = doc.getNumberOfPages();
      for (let p = 1; p <= totalPages; p++) {
        doc.setPage(p);
        dibujarEncabezadoRE0005(p, totalPages);
      }

      const loteLimpio = (o.lote || 'SinLote').replace(/[^a-zA-Z0-9_-]/g, '');
      doc.save(`RE-0005_Cuadre_Blisteo_${loteLimpio}.pdf`);
      mostrarToast('Reporte PDF RE-0005 descargado');
    }

    // =========================================================================
    // INICIALIZACIÓN
    // =========================================================================
    window.addEventListener('keydown', (e) => {
      const lock = document.getElementById('pinLockBackdrop');
      if (!lock || lock.classList.contains('hidden')) return;
      if (/^\d$/.test(e.key)) {
        e.preventDefault();
        pinTecla(e.key);
      } else if (e.key === 'Backspace') {
        e.preventDefault();
        pinBorrar();
      } else if (e.key === 'Escape') {
        e.preventDefault();
        pinLimpiar();
      } else if (e.key === 'Enter') {
        e.preventDefault();
        validarPinAcceso();
      }
    });

    window.addEventListener('DOMContentLoaded', () => {
      if (estaDesbloqueado()) {
        const lock = document.getElementById('pinLockBackdrop');
        if (lock) {
          lock.classList.add('hidden');
          lock.classList.remove('flex');
        }
      }
      cargarLocal();
      actualizarReloj();
      setInterval(actualizarReloj, 15000);
      renderApp();
    });
  </script>
</body>
</html>
