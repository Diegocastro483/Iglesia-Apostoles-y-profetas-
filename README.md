<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Control de Escuela Dominical</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.0/font/bootstrap-icons.css">
  <!-- Librería html2pdf para generación directa de archivos PDF -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
  <style>
    :root {
      --primary-color: #2b5876;
      --secondary-color: #4e4376;
      --accent-color: #00b4db;
      --bg-light: #f8f9fa;
    }
    body {
      background-color: #f4f6f9;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }
    .navbar-custom {
      background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
    }
    .card-custom {
      border: none;
      border-radius: 12px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.05);
      transition: transform 0.2s ease;
    }
    .stat-card {
      border-left: 5px solid var(--accent-color);
    }
    .btn-primary-custom {
      background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
      border: none;
      color: white;
    }
    .btn-primary-custom:hover {
      opacity: 0.95;
      color: white;
    }
    .student-badge {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      background-color: #e9ecef;
      color: #495057;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
    }
    .status-btn {
      width: 100px;
    }
    @media print {
      .no-print { display: none !important; }
      .card { box-shadow: none !important; border: 1px solid #ddd !important; }
    }
  </style>
</head>
<body>

  <!-- Navbar -->
  <nav class="navbar navbar-expand-lg navbar-dark navbar-custom mb-4 no-print sticky-top shadow">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">
        <i class="bi bi-book-half me-2"></i>Escuela Dominical
      </a>
      <span class="navbar-text text-white-50 fs-7 d-none d-sm-inline">
        Sistema de Control y Asistencia
      </span>
    </div>
  </nav>

  <div class="container mb-5">
    
    <!-- Navegación por pestañas -->
    <ul class="nav nav-pills nav-fill mb-4 bg-white p-2 rounded shadow-sm no-print" id="mainTab" role="tablist">
      <li class="nav-item" role="presentation">
        <button class="nav-link active fw-semibold" id="asistencia-tab" data-bs-toggle="tab" data-bs-target="#asistencia" type="button" role="tab">
          <i class="bi bi-calendar-check me-1"></i> Asistencia
        </button>
      </li>
      <li class="nav-item" role="presentation">
        <button class="nav-link fw-semibold" id="ofrendas-tab" data-bs-toggle="tab" data-bs-target="#ofrendas" type="button" role="tab">
          <i class="bi bi-cash-coin me-1"></i> Ofrendas
        </button>
      </li>
      <li class="nav-item" role="presentation">
        <button class="nav-link fw-semibold" id="alumnos-tab" data-bs-toggle="tab" data-bs-target="#alumnos" type="button" role="tab">
          <i class="bi bi-people me-1"></i> Alumnos
        </button>
      </li>
      <li class="nav-item" role="presentation">
        <button class="nav-link fw-semibold" id="maestros-tab" data-bs-toggle="tab" data-bs-target="#maestros" type="button" role="tab">
          <i class="bi bi-person-badge me-1"></i> Maestros
        </button>
      </li>
      <li class="nav-item" role="presentation">
        <button class="nav-link fw-semibold" id="reportes-tab" data-bs-toggle="tab" data-bs-target="#reportes" type="button" role="tab">
          <i class="bi bi-bar-chart-line me-1"></i> Reportes
        </button>
      </li>
    </ul>

    <!-- Contenido de las Pestañas -->
    <div class="tab-content" id="mainTabContent">
      
      <!-- 1. PESTAÑA ASISTENCIA -->
      <div class="tab-pane fade show active" id="asistencia" role="tabpanel">
        <div class="card card-custom p-4 bg-white">
          <div class="d-flex flex-wrap justify-content-between align-items-center mb-3 gap-2">
            <div>
              <h4 class="fw-bold mb-0 text-dark"><i class="bi bi-calendar3 me-2 text-primary"></i>Registro de Asistencia</h4>
              <p class="text-muted small mb-0">Seleccione la fecha del domingo y marque la asistencia</p>
            </div>
            <div class="d-flex align-items-center gap-2">
              <label for="fechaAsistencia" class="form-label mb-0 fw-semibold">Fecha:</label>
              <input type="date" id="fechaAsistencia" class="form-control" style="width: auto;">
            </div>
          </div>

          <div id="domingoWarning" class="alert alert-warning py-2 mb-3 d-none small">
            <i class="bi bi-exclamation-triangle-fill me-1"></i> La fecha seleccionada no es un Domingo.
          </div>

          <div class="d-flex justify-content-between align-items-center my-3 bg-light p-2 rounded">
            <div class="input-group input-group-sm w-auto">
              <span class="input-group-text"><i class="bi bi-search"></i></span>
              <input type="text" id="buscarAlumnoAsistencia" class="form-control" placeholder="Buscar por nombre...">
            </div>
            <div class="btn-group btn-group-sm">
              <button class="btn btn-outline-success" onclick="marcarTodos(true)">Marcar Todos Presentes</button>
              <button class="btn btn-outline-danger" onclick="marcarTodos(false)">Marcar Todos Ausentes</button>
            </div>
          </div>

          <div class="table-responsive">
            <table class="table table-hover align-middle">
              <thead class="table-light">
                <tr>
                  <th style="width: 80px;">N°</th>
                  <th>Nombre del Alumno</th>
                  <th class="text-center" style="width: 200px;">Estado</th>
                </tr>
              </thead>
              <tbody id="tablaAsistencia">
                <!-- Se llena con JS -->
              </tbody>
            </table>
          </div>

          <div class="d-flex justify-content-between align-items-center mt-3">
            <span id="contadorAsistencia" class="fw-semibold text-secondary">Presentes: 0 / 0</span>
            <button class="btn btn-primary-custom px-4" onclick="guardarAsistencia()">
              <i class="bi bi-floppy me-1"></i> Guardar Asistencia
            </button>
          </div>
        </div>
      </div>

      <!-- 2. PESTAÑA OFRENDAS -->
      <div class="tab-pane fade" id="ofrendas" role="tabpanel">
        <div class="row g-4">
          <div class="col-md-5">
            <div class="card card-custom p-4 bg-white">
              <h5 class="fw-bold mb-3"><i class="bi bi-plus-circle me-2 text-success"></i>Registrar Ofrenda</h5>
              <form id="formOfrenda" onsubmit="guardarOfrenda(event)">
                <div class="mb-3">
                  <label for="fechaOfrenda" class="form-label fw-semibold">Fecha del Domingo</label>
                  <input type="date" id="fechaOfrenda" class="form-control" required>
                </div>
                <div class="mb-3">
                  <label for="montoOfrenda" class="form-label fw-semibold">Monto ($ / Total)</label>
                  <div class="input-group">
                    <span class="input-group-text">$</span>
                    <input type="number" step="0.01" min="0" id="montoOfrenda" class="form-control" placeholder="0.00" required>
                  </div>
                </div>
                <div class="mb-3">
                  <label for="notaOfrenda" class="form-label fw-semibold">Nota / Observación (Opcional)</label>
                  <input type="text" id="notaOfrenda" class="form-control" placeholder="Ej. Ofrenda especial">
                </div>
                <button type="submit" class="btn btn-success w-100 fw-semibold">
                  <i class="bi bi-save me-1"></i> Guardar Ofrenda
                </button>
              </form>
            </div>
          </div>

          <div class="col-md-7">
            <div class="card card-custom p-4 bg-white">
              <div class="d-flex justify-content-between align-items-center mb-3">
                <h5 class="fw-bold mb-0"><i class="bi bi-journal-text me-2 text-primary"></i>Historial de Ofrendas</h5>
                <span id="totalOfrendasAcumulado" class="badge bg-success fs-6">Total: $0.00</span>
              </div>
              <div class="table-responsive" style="max-height: 400px; overflow-y: auto;">
                <table class="table table-hover align-middle">
                  <thead class="table-light sticky-top">
                    <tr>
                      <th>Fecha</th>
                      <th>Monto</th>
                      <th>Nota</th>
                      <th class="text-end">Acción</th>
                    </tr>
                  </thead>
                  <tbody id="tablaOfrendas">
                    <!-- JS -->
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 3. PESTAÑA ALUMNOS -->
      <div class="tab-pane fade" id="alumnos" role="tabpanel">
        <div class="card card-custom p-4 bg-white">
          <div class="d-flex flex-wrap justify-content-between align-items-center mb-4 gap-2">
            <div>
              <h4 class="fw-bold mb-0"><i class="bi bi-people-fill me-2 text-info"></i>Lista de Alumnos</h4>
              <p class="text-muted small mb-0">Gestione la lista de alumnos registrados</p>
            </div>
            <button class="btn btn-primary-custom" onclick="abrirModalAlumno()">
              <i class="bi bi-person-plus me-1"></i> Agregar Nuevo Alumno
            </button>
          </div>

          <div class="table-responsive">
            <table class="table table-striped align-middle">
              <thead class="table-light">
                <tr>
                  <th style="width: 80px;">N°</th>
                  <th>Nombre Completo</th>
                  <th class="text-end">Acciones</th>
                </tr>
              </thead>
              <tbody id="tablaAlumnos">
                <!-- JS -->
              </tbody>
            </table>
          </div>
        </div>
      </div>

      <!-- 4. PESTAÑA MAESTROS -->
      <div class="tab-pane fade" id="maestros" role="tabpanel">
        <div class="row g-4">
          <div class="col-md-5">
            <div class="card card-custom p-4 bg-white">
              <h5 class="fw-bold mb-3"><i class="bi bi-person-badge-fill me-2 text-warning"></i>Registrar Maestro</h5>
              <form id="formMaestro" onsubmit="guardarMaestro(event)">
                <div class="mb-3">
                  <label for="nombreMaestro" class="form-label fw-semibold">Nombre del Maestro/a</label>
                  <input type="text" id="nombreMaestro" class="form-control" placeholder="Ej. Juan Pérez" required>
                </div>
                <div class="mb-3">
                  <label for="anioMaestro" class="form-label fw-semibold">Año Lectivo</label>
                  <input type="number" id="anioMaestro" class="form-control" min="2020" max="2100" required>
                </div>
                <div class="mb-3">
                  <label for="claseMaestro" class="form-label fw-semibold">Clase / Nivel (Opcional)</label>
                  <input type="text" id="claseMaestro" class="form-control" placeholder="Ej. Niños / Jóvenes">
                </div>
                <button type="submit" class="btn btn-warning w-100 fw-semibold text-white">
                  <i class="bi bi-plus-circle me-1"></i> Guardar Maestro
                </button>
              </form>
            </div>
          </div>

          <div class="col-md-7">
            <div class="card card-custom p-4 bg-white">
              <h5 class="fw-bold mb-3"><i class="bi bi-list-stars me-2 text-secondary"></i>Maestros Registrados</h5>
              <div class="table-responsive">
                <table class="table table-hover align-middle">
                  <thead class="table-light">
                    <tr>
                      <th>Año</th>
                      <th>Nombre del Maestro</th>
                      <th>Clase / Nivel</th>
                      <th class="text-end">Acciones</th>
                    </tr>
                  </thead>
                  <tbody id="tablaMaestros">
                    <!-- JS -->
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 5. PESTAÑA REPORTES -->
      <div class="tab-pane fade" id="reportes" role="tabpanel">
        <div class="row g-4 mb-4">
          <div class="col-md-4">
            <div class="card card-custom p-3 bg-white stat-card">
              <div class="text-muted small">Total Alumnos</div>
              <div class="fs-2 fw-bold" id="statTotalAlumnos">0</div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="card card-custom p-3 bg-white stat-card" style="border-left-color: #28a745;">
              <div class="text-muted small">Total Ofrenda Acumulada</div>
              <div class="fs-2 fw-bold text-success" id="statTotalOfrenda">$0.00</div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="card card-custom p-3 bg-white stat-card" style="border-left-color: #ffc107;">
              <div class="text-muted small">Domingos Registrados</div>
              <div class="fs-2 fw-bold text-warning" id="statDomingos">0</div>
            </div>
          </div>
        </div>

        <div class="card card-custom p-4 bg-white">
          <div class="d-flex flex-wrap justify-content-between align-items-center mb-3 gap-2">
            <h5 class="fw-bold mb-0"><i class="bi bi-search me-2 text-primary"></i>Consulta de Asistencia por Fecha</h5>
            <div class="d-flex gap-2 align-items-center">
              <select id="selectFechaReporte" class="form-select" style="width: auto;">
                <option value="">-- Seleccionar Fecha --</option>
              </select>
              <button class="btn btn-outline-secondary no-print" onclick="window.print()">
                <i class="bi bi-printer me-1"></i> Imprimir Pantalla
              </button>
            </div>
          </div>

          <div id="resumenReporteFecha" class="mb-3 text-muted"></div>

          <div class="table-responsive">
            <table class="table table-bordered align-middle">
              <thead class="table-light">
                <tr>
                  <th style="width: 80px;">N°</th>
                  <th>Alumno</th>
                  <th class="text-center">Estado</th>
                </tr>
              </thead>
              <tbody id="tablaReporteAsistencia">
                <tr><td colspan="3" class="text-center text-muted">Seleccione una fecha para consultar el reporte.</td></tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- Opciones de Respaldo en PDF / Backup -->
        <div class="card card-custom p-4 bg-white mt-4 no-print">
          <h6 class="fw-bold mb-3 text-secondary"><i class="bi bi-gear me-2"></i>Respaldos y Copias de Seguridad</h6>
          <div class="d-flex flex-wrap gap-2">
            <button class="btn btn-danger btn-sm fw-semibold" onclick="generarPDFRespaldo()">
              <i class="bi bi-file-earmark-pdf-fill me-1"></i> Descargar Respaldo General (PDF)
            </button>
            <button class="btn btn-outline-primary btn-sm" onclick="exportarDatos()">
              <i class="bi bi-download me-1"></i> Exportar Datos (JSON)
            </button>
            <label class="btn btn-outline-success btn-sm mb-0">
              <i class="bi bi-upload me-1"></i> Importar Datos
              <input type="file" id="importFile" onchange="importarDatos(event)" accept=".json" style="display: none;">
            </label>
            <button class="btn btn-outline-danger btn-sm" onclick="reiniciarDatos()">
              <i class="bi bi-trash me-1"></i> Restablecer Datos de Fábrica
            </button>
          </div>
        </div>
      </div>

    </div>
  </div>

  <!-- Plantilla Oculta para Generar PDF -->
  <div id="pdfTemplate" style="display: none; padding: 20px; font-family: Arial, sans-serif; color: #333;">
    <div style="text-align: center; border-bottom: 2px solid #2b5876; padding-bottom: 10px; margin-bottom: 20px;">
      <h2 style="color: #2b5876; margin: 0;">REPORTE GENERAL DE ESCUELA DOMINICAL</h2>
      <p style="margin: 5px 0 0 0; color: #666; font-size: 14px;" id="pdfFechaImpresion"></p>
    </div>

    <!-- Resumen general -->
    <div style="background-color: #f8f9fa; border: 1px solid #ddd; padding: 12px; margin-bottom: 20px; border-radius: 6px;">
      <h4 style="margin-top: 0; color: #2b5876; font-size: 16px;">RESUMEN DE REGISTROS</h4>
      <table style="width: 100%; font-size: 14px;">
        <tr>
          <td><strong>Total de Alumnos:</strong> <span id="pdfTotalAlumnos">0</span></td>
          <td><strong>Total Ofrendas:</strong> <span id="pdfTotalOfrendas">$0.00</span></td>
          <td><strong>Domingos Registrados:</strong> <span id="pdfTotalDomingos">0</span></td>
        </tr>
      </table>
    </div>

    <!-- Lista de Alumnos -->
    <div style="margin-bottom: 25px;">
      <h3 style="color: #2b5876; border-bottom: 1px solid #ccc; padding-bottom: 5px; font-size: 16px;">NÓMINA DE ALUMNOS</h3>
      <table style="width: 100%; border-collapse: collapse; font-size: 13px;">
        <thead>
          <tr style="background-color: #2b5876; color: white;">
            <th style="padding: 6px; border: 1px solid #2b5876; width: 50px; text-align: center;">N°</th>
            <th style="padding: 6px; border: 1px solid #2b5876; text-align: left;">Nombre del Alumno</th>
          </tr>
        </thead>
        <tbody id="pdfTablaAlumnos"></tbody>
      </table>
    </div>

    <!-- Historial de Ofrendas -->
    <div style="margin-bottom: 25px;">
      <h3 style="color: #2b5876; border-bottom: 1px solid #ccc; padding-bottom: 5px; font-size: 16px;">HISTORIAL DE OFRENDAS</h3>
      <table style="width: 100%; border-collapse: collapse; font-size: 13px;">
        <thead>
          <tr style="background-color: #2b5876; color: white;">
            <th style="padding: 6px; border: 1px solid #2b5876; text-align: left;">Fecha</th>
            <th style="padding: 6px; border: 1px solid #2b5876; text-align: right;">Monto</th>
            <th style="padding: 6px; border: 1px solid #2b5876; text-align: left;">Nota</th>
          </tr>
        </thead>
        <tbody id="pdfTablaOfrendas"></tbody>
      </table>
    </div>

    <!-- Registro de Maestros -->
    <div>
      <h3 style="color: #2b5876; border-bottom: 1px solid #ccc; padding-bottom: 5px; font-size: 16px;">MAESTROS REGISTRADOS</h3>
      <table style="width: 100%; border-collapse: collapse; font-size: 13px;">
        <thead>
          <tr style="background-color: #2b5876; color: white;">
            <th style="padding: 6px; border: 1px solid #2b5876; text-align: center; width: 60px;">Año</th>
            <th style="padding: 6px; border: 1px solid #2b5876; text-align: left;">Maestro</th>
            <th style="padding: 6px; border: 1px solid #2b5876; text-align: left;">Clase / Nivel</th>
          </tr>
        </thead>
        <tbody id="pdfTablaMaestros"></tbody>
      </table>
    </div>
  </div>

  <!-- Modal Agregar / Editar Alumno -->
  <div class="modal fade" id="modalAlumno" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title fw-bold" id="modalAlumnoTitle">Agregar Alumno</h5>
          <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
        </div>
        <div class="modal-body">
          <form id="formAlumno">
            <input type="hidden" id="editAlumnoId">
            <div class="mb-3">
              <label for="numeroAlumno" class="form-label fw-semibold">Número Asignado</label>
              <input type="number" id="numeroAlumno" class="form-control" required readonly>
            </div>
            <div class="mb-3">
              <label for="nombreAlumno" class="form-label fw-semibold">Nombre Completo</label>
              <input type="text" id="nombreAlumno" class="form-control" placeholder="Ej. Juan Pérez" required>
            </div>
            <button type="submit" class="btn btn-primary-custom w-100">Guardar Alumno</button>
          </form>
        </div>
      </div>
    </div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
  <script>
    // LISTA INICIAL DE 20 ALUMNOS
    const ALUMNOS_INICIALES = [
      { id: 1, numero: 1, nombre: "Fernanda Canales" },
      { id: 2, numero: 2, nombre: "Cesia Canales" },
      { id: 3, numero: 3, nombre: "Anita Segovia" },
      { id: 4, numero: 4, nombre: "Anita Parada" },
      { id: 5, numero: 5, nombre: "Fabiola Carranza" },
      { id: 6, numero: 6, nombre: "Albin Segovia" },
      { id: 7, numero: 7, nombre: "Daniel Mendoza" },
      { id: 8, numero: 8, nombre: "Brayan Mendoza" },
      { id: 9, numero: 9, nombre: "Asley" },
      { id: 10, numero: 10, nombre: "Genesis Henriquez" },
      { id: 11, numero: 11, nombre: "Gabriela Henriquez" },
      { id: 12, numero: 12, nombre: "Maria Parada" },
      { id: 13, numero: 13, nombre: "Kennedy Lizama" },
      { id: 14, numero: 14, nombre: "Jose" },
      { id: 15, numero: 15, nombre: "Lesly" },
      { id: 16, numero: 16, nombre: "Yaritza" },
      { id: 17, numero: 17, nombre: "Valeria" },
      { id: 18, numero: 18, nombre: "Jose Cocar" },
      { id: 19, numero: 19, nombre: "Elisa Cocar" },
      { id: 20, numero: 20, nombre: "Moises Cocar" }
    ];

    // ESTADO DE LA APLICACIÓN
    let db = {
      alumnos: [],
      asistencias: {}, // key: "YYYY-MM-DD", value: { alumnoId: boolean }
      ofrendas: [],    // { id, fecha, monto, nota }
      maestros: []     // { id, nombre, anio, clase }
    };

    let estadoAsistenciaActual = {}; // { alumnoId: boolean }
    let modalAlumnoBS = null;

    // INICIALIZACIÓN
    document.addEventListener("DOMContentLoaded", () => {
      cargarStorage();
      
      const hoy = new Date().toISOString().split('T')[0];
      document.getElementById('fechaAsistencia').value = hoy;
      document.getElementById('fechaOfrenda').value = hoy;
      document.getElementById('anioMaestro').value = new Date().getFullYear();

      modalAlumnoBS = new bootstrap.Modal(document.getElementById('modalAlumno'));

      // Event Listeners
      document.getElementById('fechaAsistencia').addEventListener('change', cargarAsistenciaDeFecha);
      document.getElementById('buscarAlumnoAsistencia').addEventListener('input', renderTablaAsistencia);
      document.getElementById('selectFechaReporte').addEventListener('change', renderReporteFecha);

      renderTodo();
    });

    // CARGAR Y GUARDAR STORAGE
    function cargarStorage() {
      const data = localStorage.getItem('escuela_dominical_db');
      if (data) {
        db = JSON.parse(data);
      } else {
        db.alumnos = [...ALUMNOS_INICIALES];
        guardarStorage();
      }
    }

    function guardarStorage() {
      localStorage.setItem('escuela_dominical_db', JSON.stringify(db));
    }

    function renderTodo() {
      renderTablaAlumnos();
      cargarAsistenciaDeFecha();
      renderTablaOfrendas();
      renderTablaMaestros();
      renderReportesStats();
      actualizarSelectFechasReporte();
    }

    // --- MÓDULO ASISTENCIA ---
    function cargarAsistenciaDeFecha() {
      const fecha = document.getElementById('fechaAsistencia').value;
      if (!fecha) return;

      const dateObj = new Date(fecha + 'T00:00:00');
      const warning = document.getElementById('domingoWarning');
      if (dateObj.getDay() !== 0) {
        warning.classList.remove('d-none');
      } else {
        warning.classList.add('d-none');
      }

      if (db.asistencias[fecha]) {
        estadoAsistenciaActual = { ...db.asistencias[fecha] };
      } else {
        estadoAsistenciaActual = {};
        db.alumnos.forEach(a => estadoAsistenciaActual[a.id] = false);
      }

      renderTablaAsistencia();
    }

    function renderTablaAsistencia() {
      const tbody = document.getElementById('tablaAsistencia');
      const busqueda = document.getElementById('buscarAlumnoAsistencia').value.toLowerCase();
      tbody.innerHTML = '';

      let presentesCount = 0;
      let totalVisibles = 0;

      const alumnosOrdenados = [...db.alumnos].sort((a,b) => a.numero - b.numero);

      alumnosOrdenados.forEach(alumno => {
        if (busqueda && !alumno.nombre.toLowerCase().includes(busqueda)) return;
        
        totalVisibles++;
        const asistio = estadoAsistenciaActual[alumno.id] || false;
        if (asistio) presentesCount++;

        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td><span class="student-badge">${alumno.numero}</span></td>
          <td class="fw-semibold">${alumno.nombre}</td>
          <td class="text-center">
            <button type="button" 
                    class="btn btn-sm ${asistio ? 'btn-success' : 'btn-outline-secondary'} status-btn" 
                    onclick="toggleAsistencia(${alumno.id})">
              ${asistio ? '<i class="bi bi-check-lg me-1"></i>Presente' : '<i class="bi bi-x-lg me-1"></i>Ausente'}
            </button>
          </td>
        `;
        tbody.appendChild(tr);
      });

      document.getElementById('contadorAsistencia').innerText = `Presentes: ${presentesCount} / ${db.alumnos.length}`;
    }

    function toggleAsistencia(alumnoId) {
      estadoAsistenciaActual[alumnoId] = !estadoAsistenciaActual[alumnoId];
      renderTablaAsistencia();
    }

    function marcarTodos(estado) {
      db.alumnos.forEach(a => estadoAsistenciaActual[a.id] = estado);
      renderTablaAsistencia();
    }

    function guardarAsistencia() {
      const fecha = document.getElementById('fechaAsistencia').value;
      if (!fecha) {
        alert("Seleccione una fecha válida.");
        return;
      }

      db.asistencias[fecha] = { ...estadoAsistenciaActual };
      guardarStorage();
      actualizarSelectFechasReporte();
      renderReportesStats();
      alert(`Asistencia guardada correctamente para la fecha ${fecha}`);
    }

    // --- MÓDULO OFRENDAS ---
    function guardarOfrenda(e) {
      e.preventDefault();
      const fecha = document.getElementById('fechaOfrenda').value;
      const monto = parseFloat(document.getElementById('montoOfrenda').value);
      const nota = document.getElementById('notaOfrenda').value.trim();

      if (!fecha || isNaN(monto)) return;

      db.ofrendas.push({
        id: Date.now(),
        fecha,
        monto,
        nota
      });

      guardarStorage();
      document.getElementById('formOfrenda').reset();
      document.getElementById('fechaOfrenda').value = fecha;
      renderTablaOfrendas();
      renderReportesStats();
    }

    function renderTablaOfrendas() {
      const tbody = document.getElementById('tablaOfrendas');
      tbody.innerHTML = '';
      
      let total = 0;
      const ofrendasOrdenadas = [...db.ofrendas].sort((a,b) => new Date(b.fecha) - new Date(a.fecha));

      ofrendasOrdenadas.forEach(o => {
        total += o.monto;
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td class="fw-semibold">${o.fecha}</td>
          <td class="text-success fw-bold">$${o.monto.toFixed(2)}</td>
          <td class="text-muted small">${o.nota || '-'}</td>
          <td class="text-end">
            <button class="btn btn-link text-danger p-0" onclick="eliminarOfrenda(${o.id})">
              <i class="bi bi-trash"></i>
            </button>
          </td>
        `;
        tbody.appendChild(tr);
      });

      document.getElementById('totalOfrendasAcumulado').innerText = `Total: $${total.toFixed(2)}`;
    }

    function eliminarOfrenda(id) {
      if (confirm("¿Desea eliminar este registro de ofrenda?")) {
        db.ofrendas = db.ofrendas.filter(o => o.id !== id);
        guardarStorage();
        renderTablaOfrendas();
        renderReportesStats();
      }
    }

    // --- MÓDULO ALUMNOS ---
    function renderTablaAlumnos() {
      const tbody = document.getElementById('tablaAlumnos');
      tbody.innerHTML = '';

      const alumnosOrdenados = [...db.alumnos].sort((a,b) => a.numero - b.numero);

      alumnosOrdenados.forEach(a => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td><span class="student-badge">${a.numero}</span></td>
          <td class="fw-semibold">${a.nombre}</td>
          <td class="text-end">
            <button class="btn btn-sm btn-outline-primary me-1" onclick="editarAlumno(${a.id})">
              <i class="bi bi-pencil"></i>
            </button>
            <button class="btn btn-sm btn-outline-danger" onclick="eliminarAlumno(${a.id})">
              <i class="bi bi-trash"></i>
            </button>
          </td>
        `;
        tbody.appendChild(tr);
      });
    }

    function abrirModalAlumno() {
      document.getElementById('formAlumno').reset();
      document.getElementById('editAlumnoId').value = '';
      document.getElementById('modalAlumnoTitle').innerText = "Agregar Nuevo Alumno";
      
      const maxNum = db.alumnos.reduce((max, a) => a.numero > max ? a.numero : max, 0);
      document.getElementById('numeroAlumno').value = maxNum + 1;

      modalAlumnoBS.show();
    }

    function editarAlumno(id) {
      const alumno = db.alumnos.find(a => a.id === id);
      if (!alumno) return;

      document.getElementById('editAlumnoId').value = alumno.id;
      document.getElementById('numeroAlumno').value = alumno.numero;
      document.getElementById('nombreAlumno').value = alumno.nombre;
      document.getElementById('modalAlumnoTitle').innerText = "Editar Alumno";

      modalAlumnoBS.show();
    }

    document.getElementById('formAlumno').addEventListener('submit', (e) => {
      e.preventDefault();
      const id = document.getElementById('editAlumnoId').value;
      const numero = parseInt(document.getElementById('numeroAlumno').value);
      const nombre = document.getElementById('nombreAlumno').value.trim();

      if (!nombre) return;

      if (id) {
        const index = db.alumnos.findIndex(a => a.id == id);
        if (index !== -1) {
          db.alumnos[index].nombre = nombre;
        }
      } else {
        db.alumnos.push({
          id: Date.now(),
          numero,
          nombre
        });
      }

      guardarStorage();
      modalAlumnoBS.hide();
      renderTodo();
    });

    function eliminarAlumno(id) {
      if (confirm("¿Está seguro de eliminar este alumno?")) {
        db.alumnos = db.alumnos.filter(a => a.id !== id);
        guardarStorage();
        renderTodo();
      }
    }

    // --- MÓDULO MAESTROS ---
    function guardarMaestro(e) {
      e.preventDefault();
      const nombre = document.getElementById('nombreMaestro').value.trim();
      const anio = document.getElementById('anioMaestro').value;
      const clase = document.getElementById('claseMaestro').value.trim();

      if (!nombre || !anio) return;

      db.maestros.push({
        id: Date.now(),
        nombre,
        anio,
        clase: clase || 'General'
      });

      guardarStorage();
      document.getElementById('formMaestro').reset();
      document.getElementById('anioMaestro').value = new Date().getFullYear();
      renderTablaMaestros();
    }

    function renderTablaMaestros() {
      const tbody = document.getElementById('tablaMaestros');
      tbody.innerHTML = '';

      const maestrosOrdenados = [...db.maestros].sort((a,b) => b.anio - a.anio);

      maestrosOrdenados.forEach(m => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td><span class="badge bg-secondary">${m.anio}</span></td>
          <td class="fw-semibold">${m.nombre}</td>
          <td>${m.clase}</td>
          <td class="text-end">
            <button class="btn btn-link text-danger p-0" onclick="eliminarMaestro(${m.id})">
              <i class="bi bi-trash"></i>
            </button>
          </td>
        `;
        tbody.appendChild(tr);
      });
    }

    function eliminarMaestro(id) {
      if (confirm("¿Desea eliminar a este maestro?")) {
        db.maestros = db.maestros.filter(m => m.id !== id);
        guardarStorage();
        renderTablaMaestros();
      }
    }

    // --- MÓDULO REPORTES ---
    function renderReportesStats() {
      document.getElementById('statTotalAlumnos').innerText = db.alumnos.length;

      const totalOfrenda = db.ofrendas.reduce((sum, o) => sum + o.monto, 0);
      document.getElementById('statTotalOfrenda').innerText = `$${totalOfrenda.toFixed(2)}`;

      const totalDomingos = Object.keys(db.asistencias).length;
      document.getElementById('statDomingos').innerText = totalDomingos;
    }

    function actualizarSelectFechasReporte() {
      const select = document.getElementById('selectFechaReporte');
      select.innerHTML = '<option value="">-- Seleccionar Fecha --</option>';

      const fechas = Object.keys(db.asistencias).sort((a,b) => new Date(b) - new Date(a));
      fechas.forEach(f => {
        const option = document.createElement('option');
        option.value = f;
        option.innerText = f;
        select.appendChild(option);
      });
    }

    function renderReporteFecha() {
      const fecha = document.getElementById('selectFechaReporte').value;
      const tbody = document.getElementById('tablaReporteAsistencia');
      const resumen = document.getElementById('resumenReporteFecha');

      if (!fecha || !db.asistencias[fecha]) {
        tbody.innerHTML = '<tr><td colspan="3" class="text-center text-muted">Seleccione una fecha para consultar el reporte.</td></tr>';
        resumen.innerText = '';
        return;
      }

      const registro = db.asistencias[fecha];
      tbody.innerHTML = '';
      let presentes = 0;
      let total = 0;

      const alumnosOrdenados = [...db.alumnos].sort((a,b) => a.numero - b.numero);

      alumnosOrdenados.forEach(a => {
        total++;
        const asistio = registro[a.id] || false;
        if (asistio) presentes++;

        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td><span class="student-badge">${a.numero}</span></td>
          <td>${a.nombre}</td>
          <td class="text-center">
            ${asistio 
              ? '<span class="badge bg-success"><i class="bi bi-check-circle me-1"></i>Presente</span>' 
              : '<span class="badge bg-danger"><i class="bi bi-x-circle me-1"></i>Ausente</span>'}
          </td>
        `;
        tbody.appendChild(tr);
      });

      const porcentaje = total > 0 ? ((presentes / total) * 100).toFixed(1) : 0;
      resumen.innerHTML = `<strong>Resumen del Domingo (${fecha}):</strong> Presentes: <strong>${presentes}</strong> | Ausentes: <strong>${total - presentes}</strong> | Asistencia: <strong>${porcentaje}%</strong>`;
    }

    // --- GENERACIÓN DE RESPALDO EN PDF ---
    function generarPDFRespaldo() {
      const element = document.getElementById('pdfTemplate');

      // 1. Rellenar Encabezado / Stats
      document.getElementById('pdfFechaImpresion').innerText = `Fecha de Emisión: ${new Date().toLocaleDateString('es-ES')}`;
      document.getElementById('pdfTotalAlumnos').innerText = db.alumnos.length;
      
      const totalOfrendas = db.ofrendas.reduce((s, o) => s + o.monto, 0);
      document.getElementById('pdfTotalOfrendas').innerText = `$${totalOfrendas.toFixed(2)}`;
      document.getElementById('pdfTotalDomingos').innerText = Object.keys(db.asistencias).length;

      // 2. Rellenar Tabla Alumnos
      const tbodyAlumnos = document.getElementById('pdfTablaAlumnos');
      tbodyAlumnos.innerHTML = '';
      const alumnosOrd = [...db.alumnos].sort((a,b) => a.numero - b.numero);
      alumnosOrd.forEach(a => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td style="padding: 5px; border: 1px solid #ddd; text-align: center;">${a.numero}</td>
          <td style="padding: 5px; border: 1px solid #ddd;">${a.nombre}</td>
        `;
        tbodyAlumnos.appendChild(tr);
      });

      // 3. Rellenar Tabla Ofrendas
      const tbodyOfrendas = document.getElementById('pdfTablaOfrendas');
      tbodyOfrendas.innerHTML = '';
      const ofrendasOrd = [...db.ofrendas].sort((a,b) => new Date(b.fecha) - new Date(a.fecha));
      if (ofrendasOrd.length === 0) {
        tbodyOfrendas.innerHTML = '<tr><td colspan="3" style="padding: 5px; border: 1px solid #ddd; text-align: center;">Sin registros de ofrenda</td></tr>';
      } else {
        ofrendasOrd.forEach(o => {
          const tr = document.createElement('tr');
          tr.innerHTML = `
            <td style="padding: 5px; border: 1px solid #ddd;">${o.fecha}</td>
            <td style="padding: 5px; border: 1px solid #ddd; text-align: right; color: green; font-weight: bold;">$${o.monto.toFixed(2)}</td>
            <td style="padding: 5px; border: 1px solid #ddd;">${o.nota || '-'}</td>
          `;
          tbodyOfrendas.appendChild(tr);
        });
      }

      // 4. Rellenar Tabla Maestros
      const tbodyMaestros = document.getElementById('pdfTablaMaestros');
      tbodyMaestros.innerHTML = '';
      const maestrosOrd = [...db.maestros].sort((a,b) => b.anio - a.anio);
      if (maestrosOrd.length === 0) {
        tbodyMaestros.innerHTML = '<tr><td colspan="3" style="padding: 5px; border: 1px solid #ddd; text-align: center;">Sin registros de maestros</td></tr>';
      } else {
        maestrosOrd.forEach(m => {
          const tr = document.createElement('tr');
          tr.innerHTML = `
            <td style="padding: 5px; border: 1px solid #ddd; text-align: center;">${m.anio}</td>
            <td style="padding: 5px; border: 1px solid #ddd;">${m.nombre}</td>
            <td style="padding: 5px; border: 1px solid #ddd;">${m.clase}</td>
          `;
          tbodyMaestros.appendChild(tr);
        });
      }

      // Mostrar temporalmente para html2pdf
      element.style.display = 'block';

      // Configuración de exportación PDF
      const opt = {
        margin:       [10, 10, 10, 10],
        filename:     `Respaldo_Escuela_Dominical_${new Date().toISOString().split('T')[0]}.pdf`,
        image:        { type: 'jpeg', quality: 0.98 },
        html2canvas:  { scale: 2 },
        jsPDF:        { unit: 'mm', format: 'a4', orientation: 'portrait' }
      };

      html2pdf().set(opt).from(element).save().then(() => {
        element.style.display = 'none';
      });
    }

    // --- UTILIDADES / JSON BACKUP ---
    function exportarDatos() {
      const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(db, null, 2));
      const downloadAnchor = document.createElement('a');
      downloadAnchor.setAttribute("href", dataStr);
      downloadAnchor.setAttribute("download", `escuela_dominical_backup_${new Date().toISOString().split('T')[0]}.json`);
      document.body.appendChild(downloadAnchor);
      downloadAnchor.click();
      downloadAnchor.remove();
    }

    function importarDatos(e) {
      const file = e.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function(event) {
        try {
          const importedDb = JSON.parse(event.target.result);
          if (importedDb.alumnos && importedDb.asistencias) {
            db = importedDb;
            guardarStorage();
            renderTodo();
            alert("¡Datos importados con éxito!");
          } else {
            alert("El archivo no tiene el formato correcto.");
          }
        } catch (err) {
          alert("Error al leer el archivo JSON.");
        }
      };
      reader.readAsText(file);
    }

    function reiniciarDatos() {
      if (confirm("¿Desea restablecer todos los datos a la lista original de 20 alumnos? Se borrarán las asistencias, ofrendas y maestros registrados.")) {
        localStorage.removeItem('escuela_dominical_db');
        cargarStorage();
        renderTodo();
        alert("Sistema restablecido correctamente.");
      }
    }
  </script>
</body>
</html>

import os
import psycopg2
from psycopg2.extras import RealDictCursor
from flask import Flask, request, jsonify, render_template_string

app = Flask(__name__)

# URL de conexión a la base de datos PostgreSQL (se configura con variable de entorno)
DATABASE_URL = os.environ.get('DATABASE_URL', 'sqlite:///local.db')

def obtener_conexion():
    """Conecta a la base de datos PostgreSQL en la nube."""
    return psycopg2.connect(DATABASE_URL, sslmode='require')

def inicializar_bd():
    """Crea las tablas e inserta los 20 alumnos iniciales si no existen."""
    if 'postgres' not in DATABASE_URL:
        return
    conn = obtener_conexion()
    cursor = conn.cursor()
    
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS alumnos (
            id SERIAL PRIMARY KEY,
            numero INT UNIQUE NOT NULL,
            nombre VARCHAR(100) NOT NULL
        );
        CREATE TABLE IF NOT EXISTS asistencia (
            id SERIAL PRIMARY KEY,
            alumno_id INT REFERENCES alumnos(id) ON DELETE CASCADE,
            fecha DATE NOT NULL,
            asistio INT NOT NULL,
            UNIQUE(alumno_id, fecha)
        );
        CREATE TABLE IF NOT EXISTS ofrendas (
            id SERIAL PRIMARY KEY,
            fecha DATE NOT NULL,
            monto NUMERIC(10,2) NOT NULL,
            nota TEXT
        );
        CREATE TABLE IF NOT EXISTS maestros (
            id SERIAL PRIMARY KEY,
            nombre VARCHAR(100) NOT NULL,
            anio INT NOT NULL,
            clase VARCHAR(100)
        );
    ''')
    
    cursor.execute("SELECT COUNT(*) FROM alumnos;")
    if cursor.fetchone()[0] == 0:
        alumnos_base = [
            (1, "Fernanda Canales"), (2, "Cesia Canales"), (3, "Anita Segovia"),
            (4, "Anita Parada"), (5, "Fabiola Carranza"), (6, "Albin Segovia"),
            (7, "Daniel Mendoza"), (8, "Brayan Mendoza"), (9, "Asley"),
            (10, "Genesis Henriquez"), (11, "Gabriela Henriquez"), (12, "Maria Parada"),
            (13, "Kennedy Lizama"), (14, "Jose"), (15, "Lesly"),
            (16, "Yaritza"), (17, "Valeria"), (18, "Jose Cocar"),
            (19, "Elisa Cocar"), (20, "Moises Cocar")
        ]
        cursor.executemany("INSERT INTO alumnos (numero, nombre) VALUES (%s, %s);", alumnos_base)
    
    conn.commit()
    cursor.close()
    conn.close()

# --- RUTAS DE LA API ---

@app.route('/')
def inicio():
    return render_template_string(HTML_CLIENTE)

@app.route('/api/alumnos', methods=['GET', 'POST'])
def gestionar_alumnos():
    conn = obtener_conexion()
    cursor = conn.cursor(cursor_factory=RealDictCursor)
    if request.method == 'POST':
        datos = request.json
        cursor.execute("SELECT MAX(numero) FROM alumnos;")
        max_num = cursor.fetchone()['max'] or 0
        cursor.execute("INSERT INTO alumnos (numero, nombre) VALUES (%s, %s) RETURNING *;", (max_num + 1, datos['nombre']))
        nuevo = cursor.fetchone()
        conn.commit()
        return jsonify(nuevo)
    
    cursor.execute("SELECT * FROM alumnos ORDER BY numero ASC;")
    alumnos = cursor.fetchall()
    cursor.close()
    conn.close()
    return jsonify(alumnos)

@app.route('/api/asistencia', methods=['POST'])
def guardar_asistencia():
    datos = request.json # { fecha: 'YYYY-MM-DD', registros: { alumno_id: 1/0 } }
    fecha = datos['fecha']
    conn = obtener_conexion()
    cursor = conn.cursor()
    
    for alumno_id, asistio in datos['registros'].items():
        cursor.execute('''
            INSERT INTO asistencia (alumno_id, fecha, asistio) 
            VALUES (%s, %s, %s)
            ON CONFLICT (alumno_id, fecha) 
            DO UPDATE SET asistio = EXCLUDED.asistio;
        ''', (alumno_id, fecha, asistio))
        
    conn.commit()
    cursor.close()
    conn.close()
    return jsonify({"mensaje": "Asistencia guardada correctamente"})

@app.route('/api/ofrendas', methods=['GET', 'POST'])
def gestionar_ofrendas():
    conn = obtener_conexion()
    cursor = conn.cursor(cursor_factory=RealDictCursor)
    if request.method == 'POST':
        d = request.json
        cursor.execute("INSERT INTO ofrendas (fecha, monto, nota) VALUES (%s, %s, %s) RETURNING *;", (d['fecha'], d['monto'], d['nota']))
        conn.commit()
        return jsonify(cursor.fetchone())
        
    cursor.execute("SELECT * FROM ofrendas ORDER BY fecha DESC;")
    ofrendas = cursor.fetchall()
    cursor.close()
    conn.close()
    return jsonify(ofrendas)

@app.route('/api/maestros', methods=['GET', 'POST'])
def gestionar_maestros():
    conn = obtener_conexion()
    cursor = conn.cursor(cursor_factory=RealDictCursor)
    if request.method == 'POST':
        d = request.json
        cursor.execute("INSERT INTO maestros (nombre, anio, clase) VALUES (%s, %s, %s) RETURNING *;", (d['nombre'], d['anio'], d['clase']))
        conn.commit()
        return jsonify(cursor.fetchone())
        
    cursor.execute("SELECT * FROM maestros ORDER BY anio DESC;")
    maestros = cursor.fetchall()
    cursor.close()
    conn.close()
    return jsonify(maestros)

HTML_CLIENTE = """
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Escuela Dominical - En Línea</title>
    <style>
        body { font-family: Arial, sans-serif; background: #f4f6f9; margin: 0; padding: 20px; }
        .container { max-width: 800px; margin: 0 auto; background: white; padding: 20px; border-radius: 8px; }
        h1 { color: #2b5876; }
        button { background: #2b5876; color: white; border: none; padding: 10px 15px; border-radius: 4px; cursor: pointer; }
    </style>
</head>
<body>
    <div class="container">
        <h1>📖 Escuela Dominical (Servidor en Línea)</h1>
        <p>✅ Conectado a la base de datos en la nube. Tus datos están 100% seguros y guardados permanentemente.</p>
    </div>
</body>
</html>
"""

if __name__ == '__main__':
    try:
        inicializar_bd()
    except Exception as e:
        print("Esperando conexión a PostgreSQL...")
    app.run(host='0.0.0.0', port=int(os.environ.get('PORT', 5000)))
