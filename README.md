# Iglesia-Apostoles-y-profetas-
sirve para ver el programas en vivo
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agenda de Cultos - El Redil</title>
    
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

    <style>
        :root {
            --primary: #1e3a8a;
            --secondary: #2563eb;
            --light-bg: #f8fafc;
            --border-color: #cbd5e1;
            --success: #059669;
            --danger: #dc2626;
        }

        * { box-sizing: border-box; }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #e2e8f0;
            margin: 0;
            padding: 10px;
            color: #1e293b;
        }

        .container {
            max-width: 850px;
            margin: 0 auto;
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .access-banner {
            background-color: #1e293b;
            color: white;
            padding: 10px 15px;
            border-radius: 6px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            font-size: 10pt;
        }

        .qr-section {
            text-align: center;
            background-color: #f1f5f9;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            border: 1px dashed var(--secondary);
        }

        #qrcode {
            display: flex;
            justify-content: center;
            margin: 10px 0;
        }

        .header {
            text-align: center;
            border-bottom: 3px solid var(--primary);
            padding-bottom: 15px;
            margin-bottom: 20px;
        }

        .header h1 {
            font-size: 15pt;
            color: var(--primary);
            margin: 0;
            text-transform: uppercase;
        }

        .header h2 { font-size: 12pt; color: var(--secondary); margin: 4px 0; }
        .header h3 { font-size: 11pt; color: #64748b; margin: 0; }

        .dates {
            margin-top: 12px;
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 5px;
            font-weight: bold;
            font-size: 10pt;
        }

        input[type="text"] {
            border: none;
            border-bottom: 1px solid #94a3b8;
            padding: 3px 5px;
            font-size: 10pt;
            outline: none;
            background: transparent;
        }

        .card {
            background-color: var(--light-bg);
            border: 1px solid var(--border-color);
            border-left: 5px solid var(--primary);
            border-radius: 6px;
            padding: 12px 15px;
            margin-bottom: 15px;
            transition: all 0.3s ease;
        }

        .card.no-culto {
            background-color: #fef2f2;
            border-left-color: var(--danger);
        }

        .card.no-culto .grid { display: none; }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
            font-weight: bold;
            color: var(--primary);
            margin-bottom: 10px;
            border-bottom: 1px solid #e2e8f0;
            padding-bottom: 8px;
        }

        .status-badge {
            padding: 6px 12px;
            border-radius: 12px;
            font-size: 9.5pt;
            cursor: pointer;
            border: none;
            font-weight: bold;
            color: white;
        }

        .status-yes { background-color: var(--success); }
        .status-no { background-color: var(--danger); }

        .grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        @media (max-width: 600px) {
            .grid { grid-template-columns: 1fr; }
            .full-width { grid-column: span 1 !important; }
        }

        .field {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 10pt;
        }

        .field label { font-weight: 600; white-space: nowrap; }
        .field input { width: 100%; }
        .full-width { grid-column: span 2; }

        .btn-container {
            text-align: center;
            margin-top: 20px;
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
        }

        .btn {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 10px 18px;
            font-size: 10pt;
            font-weight: bold;
            border-radius: 5px;
            cursor: pointer;
        }

        .btn-copy { background-color: var(--success); }
        .btn-switch { background-color: #475569; }

        body.readonly-mode input {
            pointer-events: none;
            border-bottom: 1px solid transparent;
            font-weight: 600;
            color: #0f172a;
        }

        body.readonly-mode .status-badge { pointer-events: none; }
        body.readonly-mode .admin-only { display: none !important; }

        @media print {
            body { background: white; padding: 0; }
            .container { box-shadow: none; padding: 0; width: 100%; }
            .btn-container, .access-banner, .qr-section { display: none !important; }
        }
    </style>
</head>
<body class="readonly-mode">

<div class="container">

    <div class="access-banner">
        <span id="role-text">👤 Modo: <strong>HERMANOS / LECTOR</strong></span>
        <button class="btn btn-switch" id="btn-login" onclick="toggleAcceso()">🔑 Acceso Administrador</button>
    </div>

    <div class="qr-section">
        <strong style="color: var(--primary);">📲 ESCANEA PARA VER LA AGENDA EN VIVO</strong>
        <div id="qrcode"></div>
        <small style="color: #64748b;">Escanea con la cámara de tu teléfono para abrir esta agenda</small>
    </div>

    <div class="header">
        <h1>Iglesia Evangélica Apóstoles y Profetas de El Salvador</h1>
        <h2>Cantón Piedra Pacha — Misión "El Redil"</h2>
        <h3>AGENDA DE CULTOS SEMANAL</h3>
        <div class="dates">
            Fecha: <input type="text" id="fecha-inicio" value="10" onchange="guardarDatosEnVivo()"> 
            hasta el domingo <input type="text" id="fecha-fin" value="16" onchange="guardarDatosEnVivo()"> 
            de <input type="text" id="fecha-mes" value="Agosto" onchange="guardarDatosEnVivo()"> 
            de <input type="text" id="fecha-anio" value="2026" onchange="guardarDatosEnVivo()">
        </div>
    </div>

    <div class="card" id="card-lunes" data-dia="LUNES (Culto de Oración)">
        <div class="card-header">
            <span>LUNES: Culto de Oración (3:00 PM)</span>
            <button class="status-badge status-yes" onclick="toggleCulto(this)">HAY CULTO</button>
        </div>
        <div class="grid">
            <div class="field"><label>Dirige:</label><input type="text" data-label="Dirige" value="Brenda de Campos" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Oración:</label><input type="text" data-label="Oración" value="Maria de Canales" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Alabanzas:</label><input type="text" data-label="Alabanzas" value="Delmi de Parada" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Mensaje:</label><input type="text" data-label="Mensaje" value="Henry Cuchillas" onchange="guardarDatosEnVivo()"></div>
            <div class="field full-width"><label>Ujier:</label><input type="text" data-label="Ujier" value="Carmen de Cuchillas" onchange="guardarDatosEnVivo()"></div>
        </div>
    </div>

    <div class="card" id="card-martes" data-dia="MARTES (Sociedad de Señoras)">
        <div class="card-header">
            <span>MARTES: Culto Sociedad de Señoras (3:00 PM)</span>
            <button class="status-badge status-yes" onclick="toggleCulto(this)">HAY CULTO</button>
        </div>
        <div class="grid">
            <div class="field"><label>Dirige:</label><input type="text" data-label="Dirige" value="Apolonia de Garay" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Alabanzas:</label><input type="text" data-label="Alabanzas" value="Carmen de Cuchillas" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Presentación:</label><input type="text" data-label="Presentación" value="Maria de Canales" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Avivamiento:</label><input type="text" data-label="Avivamiento" value="Francisca de Henriquez" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Ofrenda:</label><input type="text" data-label="Ofrenda" value="Delmi de Parada" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Adoración:</label><input type="text" data-label="Adoración" value="Apolonia de Garay" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Mensaje:</label><input type="text" data-label="Mensaje" value="Brenda de Campos" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Ujier:</label><input type="text" data-label="Ujier" value="Rafael Segovia" onchange="guardarDatosEnVivo()"></div>
        </div>
    </div>

    <div class="card" id="card-miercoles" data-dia="MIÉRCOLES (Enseñanza / Ayuno)">
        <div class="card-header">
            <span>MIÉRCOLES: Enseñanza (4:00 PM) / Ayuno (8:00 AM)</span>
            <button class="status-badge status-yes" onclick="toggleCulto(this)">HAY CULTO</button>
        </div>
        <div class="grid">
            <div class="field"><label>Dirige:</label><input type="text" data-label="Dirige" value="" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Alabanzas:</label><input type="text" data-label="Alabanzas" value="" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Enseñanza:</label><input type="text" data-label="Enseñanza" value="" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Ujier:</label><input type="text" data-label="Ujier" value="" onchange="guardarDatosEnVivo()"></div>
        </div>
    </div>

    <div class="card" id="card-jueves" data-dia="JUEVES (Sociedad de Caballeros)">
        <div class="card-header">
            <span>JUEVES: Culto Sociedad de Caballeros (3:00 PM)</span>
            <button class="status-badge status-yes" onclick="toggleCulto(this)">HAY CULTO</button>
        </div>
        <div class="grid">
            <div class="field"><label>Dirige:</label><input type="text" data-label="Dirige" value="Marvin Campos" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Alabanzas:</label><input type="text" data-label="Alabanzas" value="Henry Cuchillas" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Presentación:</label><input type="text" data-label="Presentación" value="Wilbert Cocar" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Avivamiento:</label><input type="text" data-label="Avivamiento" value="Rigoberto Henriquez" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Ofrenda:</label><input type="text" data-label="Ofrenda" value="Rubén Lizama" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Adoración:</label><input type="text" data-label="Adoración" value="Rafael Segovia" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Mensaje:</label><input type="text" data-label="Mensaje" value="Fernando Lizama" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Ujier:</label><input type="text" data-label="Ujier" value="Apolonia de Garay" onchange="guardarDatosEnVivo()"></div>
        </div>
    </div>

    <div class="card" id="card-viernes" data-dia="VIERNES (Culto de Célula)">
        <div class="card-header">
            <span>VIERNES: Culto de Célula (5:00 PM)</span>
            <button class="status-badge status-yes" onclick="toggleCulto(this)">HAY CULTO</button>
        </div>
        <div class="grid">
            <div class="field full-width"><label>Detalles:</label><input type="text" data-label="Detalles" value="" onchange="guardarDatosEnVivo()"></div>
        </div>
    </div>

    <div class="card" id="card-sabado" data-dia="SÁBADO (Sociedad de Jóvenes)">
        <div class="card-header">
            <span>SÁBADO: Sociedad de Jóvenes (3:00 PM / 6:00 PM)</span>
            <button class="status-badge status-yes" onclick="toggleCulto(this)">HAY CULTO</button>
        </div>
        <div class="grid">
            <div class="field full-width"><label>Actividad:</label><input type="text" data-label="Actividad" value="Proyección de película (6:00 PM)" onchange="guardarDatosEnVivo()"></div>
        </div>
    </div>

    <div class="card" id="card-domingo" style="border-left-color: #2563eb;" data-dia="DOMINGO (Culto General)">
        <div class="card-header">
            <span>DOMINGO: Culto General (10:00 AM)</span>
            <button class="status-badge status-yes" onclick="toggleCulto(this)">HAY CULTO</button>
        </div>
        <div class="grid">
            <div class="field"><label>Dirige:</label><input type="text" data-label="Dirige" value="Brenda de Campos" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Alabanzas:</label><input type="text" data-label="Alabanzas" value="Wilbert Cocar" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Avivamiento:</label><input type="text" data-label="Avivamiento" value="Ana de Segovia" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Ofrenda:</label><input type="text" data-label="Ofrenda" value="Maria de Canales, Apolonia de Garay" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Adoración:</label><input type="text" data-label="Adoración" value="Diego Castro" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Mensaje:</label><input type="text" data-label="Mensaje" value="Pastor Saúl Canales" onchange="guardarDatosEnVivo()"></div>
            <div class="field full-width"><label>Anuncios:</label><input type="text" data-label="Anuncios" value="Brenda de Campos" onchange="guardarDatosEnVivo()"></div>
        </div>
    </div>

    <div class="card" id="card-apoyo" style="border-left-color: #059669; background-color: #f0fdf4;" data-dia="APOYO">
        <div class="card-header" style="color: #059669;">
            <span>SERVICIOS DE APOYO Y ESCUELA DOMINICAL</span>
        </div>
        <div class="grid">
            <div class="field"><label>Ujieres:</label><input type="text" data-label="Ujieres" value="Maria de Canales, Apolonia de Garay" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Motoristas:</label><input type="text" data-label="Motoristas" value="Henry Cuchillas" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Músicos:</label><input type="text" data-label="Músicos" value="Ministerio de la Iglesia" onchange="guardarDatosEnVivo()"></div>
            <div class="field"><label>Maestros:</label><input type="text" data-label="Maestros Esc. Dom." value="Veronica de Carranza, Milady Rivera" onchange="guardarDatosEnVivo()"></div>
            <div class="field full-width"><label>Refrigerio:</label><input type="text" data-label="Refrigerio" value="Wilbert Cocar" onchange="guardarDatosEnVivo()"></div>
        </div>
    </div>

    <div class="btn-container">
        <button class="btn btn-copy" onclick="copiarPrivilegios()">📋 Copiar Privilegios</button>
        <button class="btn admin-only" onclick="window.print()">🖨️ Imprimir PDF</button>
    </div>

</div>

<script>
let esAdmin = false;
const CLAVE_ADMIN = "redil123";

// Configuración de la base de datos libre en la nube
const firebaseConfig = {
    databaseURL: "https://agenda-el-redil-default-rtdb.firebaseio.com/"
};

firebase.initializeApp(firebaseConfig);
const database = firebase.database();

// Generar Código QR automáticamente con la URL actual
new QRCode(document.getElementById("qrcode"), {
    text: window.location.href,
    width: 130,
    height: 130
});

// Sincronización en tiempo real
database.ref('agenda_actual').on('value', (snapshot) => {
    const data = snapshot.val();
    if (data) {
        if(data.fechaInicio) document.getElementById('fecha-inicio').value = data.fechaInicio;
        if(data.fechaFin) document.getElementById('fecha-fin').value = data.fechaFin;
        if(data.fechaMes) document.getElementById('fecha-mes').value = data.fechaMes;
        if(data.fechaAnio) document.getElementById('fecha-anio').value = data.fechaAnio;

        if(data.tarjetas) {
            data.tarjetas.forEach(tData => {
                let card = document.getElementById(tData.id);
                if (card) {
                    let btnStatus = card.querySelector('.status-badge');
                    if (tData.noCulto) {
                        card.classList.add('no-culto');
                        if (btnStatus) {
                            btnStatus.classList.remove('status-yes');
                            btnStatus.classList.add('status-no');
                            btnStatus.innerText = "NO HAY CULTO";
                        }
                    } else {
                        card.classList.remove('no-culto');
                        if (btnStatus) {
                            btnStatus.classList.remove('status-no');
                            btnStatus.classList.add('status-yes');
                            btnStatus.innerText = "HAY CULTO";
                        }
                    }

                    let inputs = card.querySelectorAll('input');
                    inputs.forEach((input, idx) => {
                        if (tData.inputs && tData.inputs[idx] !== undefined) {
                            input.value = tData.inputs[idx];
                        }
                    });
                }
            });
        }
    }
});

function toggleAcceso() {
    if (!esAdmin) {
        let clave = prompt("Ingresa la clave de Administrador:");
        if (clave === CLAVE_ADMIN) {
            esAdmin = true;
            document.body.classList.remove('readonly-mode');
            document.getElementById('role-text').innerHTML = "✏️ Modo: <strong>ADMINISTRADOR</strong>";
            document.getElementById('btn-login').innerText = "🔒 Salir de Admin";
        } else if (clave !== null) {
            alert("Clave incorrecta.");
        }
    } else {
        esAdmin = false;
        document.body.classList.add('readonly-mode');
        document.getElementById('role-text').innerHTML = "👤 Modo: <strong>HERMANOS / LECTOR</strong>";
        document.getElementById('btn-login').innerText = "🔑 Acceso Administrador";
    }
}

function toggleCulto(btn) {
    if (!esAdmin) return;
    let card = btn.closest('.card');
    
    if (btn.classList.contains('status-yes')) {
        btn.classList.remove('status-yes');
        btn.classList.add('status-no');
        btn.innerText = "NO HAY CULTO";
        card.classList.add('no-culto');
    } else {
        btn.classList.remove('status-no');
        btn.classList.add('status-yes');
        btn.innerText = "HAY CULTO";
        card.classList.remove('no-culto');
    }
    guardarDatosEnVivo();
}

function guardarDatosEnVivo() {
    if (!esAdmin) return;

    let datos = {
        fechaInicio: document.getElementById('fecha-inicio').value,
        fechaFin: document.getElementById('fecha-fin').value,
        fechaMes: document.getElementById('fecha-mes').value,
        fechaAnio: document.getElementById('fecha-anio').value,
        tarjetas: []
    };

    document.querySelectorAll('.card').forEach(card => {
        let btnStatus = card.querySelector('.status-badge');
        let inputs = [];
        card.querySelectorAll('input').forEach(input => {
            inputs.push(input.value);
        });

        datos.tarjetas.push({
            id: card.id,
            noCulto: card.classList.contains('no-culto'),
            inputs: inputs
        });
    });

    database.ref('agenda_actual').set(datos);
}

function copiarPrivilegios() {
    let inicio = document.getElementById('fecha-inicio').value;
    let fin = document.getElementById('fecha-fin').value;
    let mes = document.getElementById('fecha-mes').value;
    let anio = document.getElementById('fecha-anio').value;

    let texto = `*IGLESIA EVANGÉLICA APÓSTOLES Y PROFETAS DE EL SALVADOR*\n`;
    texto += `*CANTÓN PIEDRA PACHA - MISIÓN "EL REDIL"*\n`;
    texto += `*AGENDA DE CULTOS (${inicio} al ${fin} de ${mes} de ${anio})*\n\n`;

    document.querySelectorAll('.card').forEach(card => {
        let tituloDia = card.getAttribute('data-dia');
        let statusBtn = card.querySelector('.status-badge');
        let estado = statusBtn ? statusBtn.innerText : "";
        let campos = card.querySelectorAll('input[data-label]');
        
        let bloqueDia = `📌 *${tituloDia}* [${estado}]\n`;

        if (estado === "NO HAY CULTO") {
            bloqueDia += `• Actividad suspendida / No hay culto\n`;
            texto += bloqueDia + `\n`;
            return;
        }

        let tieneDatos = false;
        campos.forEach(input => {
            let label = input.getAttribute('data-label');
            let valor = input.value.trim();
            if (valor !== "") {
                bloqueDia += `• ${label}: ${valor}\n`;
                tieneDatos = true;
            }
        });

        if (tieneDatos || tituloDia === "APOYO") {
            texto += bloqueDia + `\n`;
        }
    });

    navigator.clipboard.writeText(texto).then(() => {
        alert("¡Agenda copiada para compartir!");
    });
}
</script>

</body>
</html>
