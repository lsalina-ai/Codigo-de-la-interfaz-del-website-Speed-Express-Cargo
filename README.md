# Codigo-de-la-interfaz-del-website-Speed-Express-Cargo
import {
  Activity,
  Plane,
  ArrowDownRight,
  ArrowRight,
  BarChart3,
  CalendarDays,
  Check,
  CheckCircle2,
  ChevronRight,
  CircleAlert,
  Container,
  Globe2,
  History,
  House,
  LocateFixed,
  LockKeyhole,
  MapPin,
  Menu,
  PackageCheck,
  PackageSearch,
  RefreshCw,
  Route,
  Search,
  Ship,
  Truck,
  X,
  Zap,
  type LucideIcon,
} from 'lucide-react';
import { useCallback, useEffect, useRef, useState, type FormEvent } from 'react';
import { Bolt Database } from '@/lib/supabase';

type View = 'tracking' | 'history';
type ShipmentMode = 'Marítimo' | 'Aéreo' | 'Terrestre' | 'Multimodal';
type ShipmentStatus = 'En tránsito' | 'En aduana' | 'Entregado' | 'Preparando';

type Shipment = {
  id: string;
  tracking_code: string;
  reference: string;
  origin: string;
  destination: string;
  mode: ShipmentMode;
  status: ShipmentStatus;
  estimated_delivery: string;
  current_location: string;
  progress: number;
  sender: string;
  recipient: string;
  customer_name: string;
  last_updated: string;
};

type ShipmentEvent = {
  id: string;
  shipment_id: string;
  event_type: string;
  location: string;
  description: string;
  event_time: string;
  sort_order: number;
};

type ModeCard = {
  label: ShipmentMode;
  detail: string;
  icon: LucideIcon;
  accent: string;
};

type LookupResponse = {
  shipment: Shipment;
  events: ShipmentEvent[];
};

const REFRESH_INTERVAL_MS = 30000;

const modeCards: ModeCard[] = [
  { label: 'Marítimo', detail: 'Carga global', icon: Ship, accent: 'sea' },
  { label: 'Aéreo', detail: 'Entregas urgentes', icon: Plane, accent: 'sky' },
  { label: 'Terrestre', detail: 'Última milla', icon: Truck, accent: 'road' },
];

const dateFormatter = new Intl.DateTimeFormat('es-PA', {
  day: '2-digit',
  month: 'short',
  year: 'numeric',
});

const timeFormatter = new Intl.DateTimeFormat('es-PA', {
  hour: '2-digit',
  minute: '2-digit',
});

function formatDate(value: string): string {
  return dateFormatter.format(new Date(value)).replace('.', '');
}

function formatDateTime(value: string): string {
  const date = new Date(value);
  return `${formatDate(value)} · ${timeFormatter.format(date)}`;
}

function statusClass(status: ShipmentStatus): string {
  return `status-${status.toLowerCase().replace(/ /g, '-')}`;
}

function isLookupResponse(value: unknown): value is LookupResponse {
  if (typeof value !== 'object' || value === null) return false;

  const candidate = value as { shipment?: unknown; events?: unknown };
  if (typeof candidate.shipment !== 'object' || candidate.shipment === null || !Array.isArray(candidate.events)) return false;

  const shipment = candidate.shipment as Record<string, unknown>;
  const requiredStringFields = ['id', 'tracking_code', 'reference', 'origin', 'destination', 'mode', 'status', 'estimated_delivery', 'current_location', 'sender', 'recipient', 'customer_name', 'last_updated'];
  const hasShipmentFields = requiredStringFields.every((field) => typeof shipment[field] === 'string');
  const hasProgress = typeof shipment.progress === 'number';
  const hasEvents = candidate.events.every((event) => {
    if (typeof event !== 'object' || event === null) return false;
    const eventRecord = event as Record<string, unknown>;
    return ['id', 'shipment_id', 'event_type', 'location', 'description', 'event_time'].every((field) => typeof eventRecord[field] === 'string') && typeof eventRecord.sort_order === 'number';
  });

  return hasShipmentFields && hasProgress && hasEvents;
}

function App() {
  const [activeView, setActiveView] = useState<View>('tracking');
  const [searchCode, setSearchCode] = useState('SPC-48291');
  const [customerDocument, setCustomerDocument] = useState('DEMO-PA-742031');
  const [shipment, setShipment] = useState<Shipment | null>(null);
  const [events, setEvents] = useState<ShipmentEvent[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [isRefreshing, setIsRefreshing] = useState(false);
  const [errorMessage, setErrorMessage] = useState<string | null>(null);
  const hasShipmentRef = useRef(false);

  const lookupShipment = useCallback(async (code: string, document: string): Promise<boolean> => {
    const normalizedCode = code.trim().toUpperCase();
    const normalizedDocument = document.trim().toUpperCase();
    if (!normalizedCode || !normalizedDocument) {
      setErrorMessage('Escribe el número de guía y el documento del usuario para continuar.');
      return false;
    }

    setIsLoading(true);
    setErrorMessage(null);

    const { data, error } = await supabase.rpc('lookup_shipment', {
      p_tracking_code: normalizedCode,
      p_customer_document: normalizedDocument,
    });

    if (error) {
      setErrorMessage('No pudimos conectar con el centro de seguimiento. Intenta nuevamente.');
      setIsLoading(false);
      return false;
    }

    if (!isLookupResponse(data)) {
      setShipment(null);
      setEvents([]);
      hasShipmentRef.current = false;
      setErrorMessage('No encontramos un envío con esos datos. Verifica el número de guía y el documento.');
      setIsLoading(false);
      return false;
    }

    setShipment(data.shipment);
    setEvents(data.events);
    hasShipmentRef.current = true;
    setSearchCode(normalizedCode);
    setCustomerDocument(normalizedDocument);
    setIsLoading(false);
    return true;
  }, []);

  const refreshShipment = useCallback(async (): Promise<void> => {
    if (!hasShipmentRef.current) return;

    setIsRefreshing(true);

    const { data, error } = await supabase.rpc('lookup_shipment', {
      p_tracking_code: searchCode.trim().toUpperCase(),
      p_customer_document: customerDocument.trim().toUpperCase(),
    });

    if (!error && isLookupResponse(data)) {
      setShipment(data.shipment);
      setEvents(data.events);
    }

    setIsRefreshing(false);
  }, [searchCode, customerDocument]);

  useEffect(() => {
    void lookupShipment('SPC-48291', 'DEMO-PA-742031');
  }, [lookupShipment]);

  useEffect(() => {
    const interval = window.setInterval(() => void refreshShipment(), REFRESH_INTERVAL_MS);
    return () => window.clearInterval(interval);
  }, [refreshShipment]);

  function handleSearch(event: FormEvent<HTMLFormElement>): void {
    event.preventDefault();
    void lookupShipment(searchCode, customerDocument);
  }

  function showHistory(): void {
    if (shipment) {
      setActiveView('history');
    }
  }

  return (
    <div className="app-shell">
      <aside className="sidebar">
        <div className="brand-lockup">
          <div className="brand-mark"><Container size={21} strokeWidth={2.4} /></div>
          <div>
            <span className="brand-name">SPEED EXPRESS</span>
            <span className="brand-caption">CARGO · CONTROL CENTER</span>
          </div>
        </div>

        <div className="sidebar-section-label">Workspace</div>
        <nav className="main-nav" aria-label="Navegación principal">
          <button className={`nav-item ${activeView === 'tracking' ? 'active' : ''}`} onClick={() => setActiveView('tracking')}>
            <House size={18} />
            <span>Resumen</span>
            <ChevronRight className="nav-chevron" size={16} />
          </button>
          <button className={`nav-item ${activeView === 'history' ? 'active' : ''}`} onClick={showHistory}>
            <History size={18} />
            <span>Historial del envío</span>
            {shipment && <span className="nav-count">{events.length}</span>}
          </button>
        </nav>

        <div className="sidebar-section-label sidebar-section-label-spaced">Operación</div>
        <div className="operation-links">
          <div className="operation-link"><BarChart3 size={17} /><span>Indicadores</span></div>
          <div className="operation-link"><Globe2 size={17} /><span>Red global</span><span className="live-dot" /></div>
        </div>

        <div className="sidebar-footer-card">
          <div className="sidebar-footer-icon"><Zap size={16} /></div>
          <div>
            <strong>Control 24/7</strong>
            <span>Tu carga, siempre visible.</span>
          </div>
        </div>
        <div className="sidebar-footer">
          <div className="avatar">SC</div>
          <div className="user-copy"><strong>Speed Cargo</strong><span>Cuenta operativa</span></div>
          <Menu size={17} />
        </div>
      </aside>

      <main className="main-content">
        <header className="topbar">
          <div className="mobile-brand"><div className="brand-mark"><Container size={18} /></div><span>Speed Express</span></div>
          <div className="breadcrumbs"><span>Workspace</span><ChevronRight size={14} /><strong>{activeView === 'tracking' ? 'Resumen' : 'Historial del envío'}</strong></div>
          <div className="topbar-actions">
            <div className="secure-label"><LockKeyhole size={14} /> Conexión segura</div>
            <button className="topbar-menu" aria-label="Abrir menú"><Menu size={20} /></button>
          </div>
        </header>

        <div className="content-wrap">
          <section className="intro-row">
            <div>
              <div className="eyebrow"><span className="eyebrow-line" /> Centro de control 24/7</div>
              <h1>Todo tu envío, <em>bajo control.</em></h1>
              <p className="intro-copy">Consulta el estado de tu carga y sigue cada movimiento hasta su destino.</p>
            </div>
            <div className="intro-date"><CalendarDays size={16} /><span>Actualizado hoy</span><strong>{new Intl.DateTimeFormat('es-PA', { day: '2-digit', month: 'long' }).format(new Date())}</strong></div>
          </section>

          <section className="hero-panel">
            <div className="hero-copy">
              <div className="hero-kicker"><span className="hero-kicker-dot" /> Seguimiento inteligente</div>
              <h2>Rutas que conectan<br /><span>lo esencial.</span></h2>
              <p>Marítimo, aéreo y terrestre. Una sola vista para toda tu operación logística.</p>
              <div className="hero-stats">
                <div><strong>98.6%</strong><span>entregas a tiempo</span></div>
                <div><strong>+42</strong><span>rutas activas</span></div>
                <div><strong>24/7</strong><span>monitoreo</span></div>
              </div>
            </div>
            <div className="hero-route-visual" aria-hidden="true">
              <div className="visual-grid" />
              <div className="route-orbit orbit-one" />
              <div className="route-orbit orbit-two" />
              <div className="route-line line-one"><span className="route-node node-start" /><span className="route-pulse" /><span className="route-node node-end" /></div>
              <div className="route-line line-two"><span className="route-node node-start" /><span className="route-pulse" /><span className="route-node node-end" /></div>
              <div className="visual-icon visual-ship"><Ship size={41} strokeWidth={1.2} /></div>
              <div className="visual-icon visual-air"><Plane size={31} strokeWidth={1.2} /></div>
              <div className="visual-icon visual-truck"><Truck size={35} strokeWidth={1.2} /></div>
              <div className="visual-tag tag-origin"><MapPin size={13} /> COLÓN</div>
              <div className="visual-tag tag-destination"><MapPin size={13} /> MIAMI</div>
              <div className="visual-center-label"><span>RED</span><strong>GLOBAL</strong></div>
            </div>
          </section>

          <section className="search-section">
            <div className="section-heading">
              <div>
                <div className="section-label"><PackageSearch size={15} /> Consulta de envío</div>
                <h2>¿Dónde está tu carga?</h2>
              </div>
              <span className="section-helper">Necesitas ambos datos para ver el estado actual.</span>
            </div>
            <form className="search-form" onSubmit={handleSearch}>
              <div className="search-inputs">
                <div className="search-input-wrap">
                  <Search size={20} />
                  <input value={searchCode} onChange={(event) => setSearchCode(event.target.value.toUpperCase())} placeholder="Número de guía · SPC-48291" aria-label="Número de guía" />
                  {searchCode && <button type="button" className="clear-search" onClick={() => setSearchCode('')} aria-label="Limpiar número de guía"><X size={17} /></button>}
                </div>
                <div className="search-input-wrap">
                  <LockKeyhole size={19} />
                  <input value={customerDocument} onChange={(event) => setCustomerDocument(event.target.value.toUpperCase())} placeholder="Documento · DEMO-PA-742031" aria-label="Documento del usuario" />
                  {customerDocument && <button type="button" className="clear-search" onClick={() => setCustomerDocument('')} aria-label="Limpiar documento"><X size={17} /></button>}
                </div>
              </div>
              <button className="primary-button" type="submit" disabled={isLoading}>{isLoading ? 'Validando…' : 'Consultar estado'} <ArrowRight size={17} /></button>
            </form>
            <div className="search-footnote"><LockKeyhole size={13} /> La guía y el documento deben coincidir para mostrar la información.</div>
          </section>

          {errorMessage && (
            <div className="error-banner" role="alert"><CircleAlert size={18} /><span>{errorMessage}</span><button onClick={() => void lookupShipment(searchCode, customerDocument)}>Reintentar</button></div>
          )}

          {activeView === 'tracking' ? (
            <TrackingView shipment={shipment} events={events} isLoading={isLoading} isRefreshing={isRefreshing} onShowHistory={showHistory} onRefresh={() => void refreshShipment()} />
          ) : (
            <HistoryView shipment={shipment} events={events} isRefreshing={isRefreshing} onBack={() => setActiveView('tracking')} />
          )}

          <section className="mode-section">
            <div className="section-heading mode-heading">
              <div><div className="section-label"><Route size={15} /> Soluciones a tu medida</div><h2>Un solo aliado. Cada destino.</h2></div>
              <span className="section-helper">La flexibilidad que tu cadena necesita.</span>
            </div>
            <div className="mode-grid">
              {modeCards.map(({ label, detail, icon: Icon, accent }) => (
                <div className={`mode-card mode-${accent}`} key={label}>
                  <div className="mode-icon"><Icon size={22} /></div>
                  <div><strong>{label}</strong><span>{detail}</span></div>
                  <ArrowDownRight className="mode-arrow" size={19} />
                </div>
              ))}
            </div>
          </section>

          <footer className="page-footer"><span>© 2026 Speed Express Cargo</span><span>Operación logística con visión</span><span className="footer-status"><span className="live-dot" /> Sistemas operativos</span></footer>
        </div>
      </main>
    </div>
  );
}

type TrackingViewProps = {
  shipment: Shipment | null;
  events: ShipmentEvent[];
  isLoading: boolean;
  isRefreshing: boolean;
  onShowHistory: () => void;
  onRefresh: () => void;
};

function TrackingView({ shipment, events, isLoading, isRefreshing, onShowHistory, onRefresh }: TrackingViewProps) {
  if (isLoading && !shipment) {
    return <section className="result-section loading-card"><div className="loading-line loading-line-lg" /><div className="loading-line" /><div className="loading-route" /></section>;
  }

  if (!shipment) {
    return <section className="empty-result"><div className="empty-icon"><PackageSearch size={23} /></div><div><h3>Tu seguimiento aparecerá aquí</h3><p>Ingresa un número de guía válido para consultar el recorrido de tu envío.</p></div></section>;
  }

  const latestEvent = events[0];
  return (
    <section className="result-section">
      <div className="result-topline"><div className="section-label"><Activity size={15} /> Estado actual</div><span className={`status-pill ${statusClass(shipment.status)}`}><span className="status-dot" /> {shipment.status}</span></div>
      <div className="shipment-head">
        <div><div className="shipment-code">{shipment.tracking_code} <CheckCircle2 size={16} /></div><h2>Tu envío está en movimiento</h2><p>Última actualización: {formatDateTime(shipment.last_updated)}</p><div className="customer-identity"><span>Cliente</span><strong><CheckCircle2 size={14} /> {shipment.customer_name}</strong></div></div>
        <button className="text-button" onClick={onShowHistory}>Ver historial completo <ArrowRight size={16} /></button>
      </div>
      <div className="route-summary">
        <div className="route-place"><span className="place-label">ORIGEN</span><strong>{shipment.origin}</strong><span className="place-sub">Salida confirmada</span></div>
        <div className="route-progress"><div className="progress-meta"><span>{shipment.progress}% recorrido</span><span>ETA · {formatDate(shipment.estimated_delivery)}</span></div><div className="progress-track"><span style={{ width: `${shipment.progress}%` }} /><i style={{ left: `${shipment.progress}%` }} /></div><div className="route-stops"><span>Origen</span><span>En ruta</span><span>Destino</span></div></div>
        <div className="route-place route-place-right"><span className="place-label">DESTINO</span><strong>{shipment.destination}</strong><span className="place-sub">Entrega estimada</span></div>
      </div>
      <div className="detail-grid">
        <div className="detail-cell"><span>Ubicación actual</span><strong><LocateFixed size={15} /> {shipment.current_location}</strong></div>
        <div className="detail-cell"><span>Modalidad</span><strong><Ship size={15} /> {shipment.mode}</strong></div>
        <div className="detail-cell"><span>Fecha estimada</span><strong><CalendarDays size={15} /> {formatDate(shipment.estimated_delivery)}</strong></div>
        <div className="detail-cell"><span>Referencia</span><strong><PackageCheck size={15} /> {shipment.reference}</strong></div>
      </div>
      {latestEvent && <div className="latest-event"><div className="latest-event-icon"><Zap size={16} /></div><div><span>Último movimiento</span><strong>{latestEvent.event_type} · {latestEvent.location}</strong></div><time>{formatDateTime(latestEvent.event_time)}</time></div>}
      <div className="refresh-bar">
        <button className="refresh-button" type="button" onClick={onRefresh} disabled={isRefreshing}>
          <RefreshCw size={16} className={isRefreshing ? 'spin' : undefined} />
          {isRefreshing ? 'Actualizando…' : 'Actualizar envío'}
        </button>
        <span className="refresh-note"><span className="live-dot" /> Se actualiza automáticamente cada 30 segundos</span>
      </div>
    </section>
  );
}

type HistoryViewProps = {
  shipment: Shipment | null;
  events: ShipmentEvent[];
  isRefreshing: boolean;
  onBack: () => void;
};

function HistoryView({ shipment, events, isRefreshing, onBack }: HistoryViewProps) {
  if (!shipment) {
    return <section className="empty-result"><div className="empty-icon"><History size={23} /></div><div><h3>Consulta un envío para ver su historial</h3><p>La línea de tiempo aparecerá aquí cuando encontremos una guía.</p></div></section>;
  }

  return (
    <section className="history-section">
      <div className="history-header"><div><button className="back-button" onClick={onBack}><ArrowRight size={15} className="back-arrow" /> Volver al resumen</button><div className="section-label"><History size={15} /> Historial de movimientos</div><h2>El recorrido de tu carga</h2><p>{shipment.tracking_code} · {shipment.origin} hacia {shipment.destination}</p><span className="customer-verified"><CheckCircle2 size={13} /> {shipment.customer_name}{isRefreshing ? ' · actualizando…' : ''}</span></div><div className={`status-pill ${statusClass(shipment.status)}`}><span className="status-dot" /> {shipment.status}</div></div>
      <div className="history-body">
        <div className="timeline">
          {events.map((event, index) => (
            <div className={`timeline-item ${index === 0 ? 'current' : ''}`} key={event.id}>
              <div className="timeline-marker">{index === 0 ? <LocateFixed size={15} /> : <Check size={15} />}</div>
              <div className="timeline-content"><div className="timeline-meta"><strong>{event.event_type}</strong><time>{formatDateTime(event.event_time)}</time></div><span className="timeline-location"><MapPin size={13} /> {event.location}</span><p>{event.description}</p></div>
            </div>
          ))}
        </div>
        <aside className="history-aside"><div className="aside-icon"><Route size={19} /></div><span className="aside-label">Resumen de ruta</span><strong>{shipment.progress}%</strong><span className="aside-muted">de tu trayecto completado</span><div className="mini-progress"><span style={{ width: `${shipment.progress}%` }} /></div><div className="aside-route"><span>{shipment.origin}</span><ArrowRight size={14} /><span>{shipment.destination}</span></div></aside>
      </div>
    </section>
  );
}

export default App;

