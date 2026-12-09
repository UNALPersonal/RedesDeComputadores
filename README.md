<div align="center">
  <h1>🌐 Redes de Computadores</h1>
  <p>
    <strong>Universidad Nacional de Colombia</strong> · Sede Bogotá<br>
    Facultad de Ingeniería · Programa de Ingeniería Mecatrónica<br>
    Repositorio Académico — Semestre 2026
  </p>
  <p>
    <a href="https://github.com/JuanJoToAl">
      <img src="https://img.shields.io/badge/Autor-Juan_José_Tobar_Alvarez-1f425f?style=for-the-badge&logo=github" alt="Autor">
    </a>
    <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/Protocolo-OCPP_1.6J_%2F_RFC_6455-009688?style=for-the-badge" alt="OCPP 1.6J">
    <img src="https://img.shields.io/badge/IA-Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-Learn">
    <img src="https://img.shields.io/badge/Metodología-CRISP--DM-4A154B?style=for-the-badge" alt="CRISP-DM">
    <img src="https://img.shields.io/badge/Análisis-Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark">
  </p>
</div>

<hr>

<h2>📂 1. Organización General del Repositorio</h2>
<p>
  Este repositorio consolida las implementaciones, análisis de tráfico y entregables desarrollados en la asignatura <strong>Redes de Computadores</strong>. La estructura se divide en tres directorios principales para separar el proyecto de investigación semestral de las prácticas de laboratorio y evaluaciones:
</p>

<table>
  <thead>
    <tr>
      <th align="left">Directorio</th>
      <th align="left">Alcance Académico y Contenido</th>
      <th align="center">Navegación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>📁 Proyecto/</code></td>
      <td><strong>Proyecto Semestral:</strong> Emulación cliente-servidor OCPP 1.6J sobre WebSockets, explotación de vulnerabilidades de capa de aplicación (<code>CVE-2026-25192</code>), <em>middleware</em> explicable de filtrado y evaluación cuantitativa sobre un agente predictivo de carga inteligente (IA).</td>
      <td align="center"><a href="./Proyecto">Abrir carpeta</a></td>
    </tr>
    <tr>
      <td><code>📁 Talleres/</code></td>
      <td>Prácticas guiadas de laboratorio sobre arquitectura TCP/IP, direccionamiento, análisis de protocolos y disección de paquetes.</td>
      <td align="center"><a href="./Talleres">Abrir carpeta</a></td>
    </tr>
    <tr>
      <td><code>📁 Parciales/</code></td>
      <td>Desarrollo documentado de evaluaciones teórico-prácticas y diseño de topologías de red.</td>
      <td align="center"><a href="./Parciales">Abrir carpeta</a></td>
    </tr>
  </tbody>
</table>

<hr>

<h2>⚡ 2. Proyecto Semestral: Vulnerabilidades de Red en Sistemas de Carga de Vehículos Eléctricos Gestionados por IA</h2>

<h3>2.1. Contextualización y Planteamiento Técnico</h3>
<p>
  La infraestructura moderna de electromovilidad coordina el suministro energético entre las estaciones de carga (<strong>EVSE</strong>, <em>Electric Vehicle Supply Equipment</em>) y un sistema central de gestión (<strong>CSMS</strong>, <em>Charge Station Management System</em>) mediante el protocolo abierto <strong>OCPP 1.6J</strong> (<em>Open Charge Point Protocol</em>). Este estándar encapsula cargas útiles JSON sobre conexiones persistentes bidireccionales <strong>WebSocket</strong> (IETF RFC 6455) encima de TCP.
</p>
<p>
  Dado que el cifrado TLS (<code>wss://</code>) y la autenticación mutua son opcionales en OCPP 1.6J, numerosos despliegues comerciales operan sobre canales en texto claro (<code>ws://</code>), exponiendo la infraestructura a fallas críticas como <code>CVE-2026-25192</code>. Un adversario en la red local puede suplantar estaciones legítimas, inyectar lecturas falsificadas de potencia activa (<code>power_w</code>) o estado de carga (<code>soc</code>), y retransmitir tramas válidas previas (<em>replay attacks</em>) sin alterar las cabeceras TCP/IP ni la sintaxis JSON. Cuando esta telemetría corrupta alimenta algoritmos de Inteligencia Artificial encargados del despacho energético, el sistema toma decisiones erróneas que desencadenan sobrecargas térmicas en los transformadores de distribución.
</p>

<h3>2.2. Topología Experimental y Flujo de Mensajes</h3>
<p>
  El entorno se despliega de forma asíncrona sobre la interfaz de bucle invertido (<code>127.0.0.1</code>) para garantizar determinismo experimental y permitir la captura pasiva de paquetes mediante Wireshark. La topología opera sobre dos puertos TCP diferenciados según el escenario de prueba:
</p>

<pre><code>┌─────────────────────┐      ws://127.0.0.1:8766 (Escenarios E1 y E2)      ┌──────────────────────────────┐
│   Clientes EVSE     │ ─────────────────────────────────────────────────► │        Servidor CSMS         │
│ (CP_001 .. CP_003)  │                                                    │      (csms_server.py)        │
└─────────────────────┘                                                    │              │               │
           │                                                               │              ▼               │
           │          ws://127.0.0.1:8765 (Escenario E3 - Mitigado)        │  ┌────────────────────────┐  │
           └───────────────────► ┌──────────────────────────┐ ───────────► │  │  Agente Predictivo IA  │  │
                                 │    Middleware Proxy      │   Tramas     │  │ (RandomForestRegressor │  │
┌─────────────────────┐          │  (middleware_proxy.py)   │  saneadas    │  │  + Despachador Carga)  │  │
│    Nodo Atacante    │ ───────► │  • Nivel 1: Identidad    │              │  └────────────────────────┘  │
│    (attacker.py)    │  Tramas  │  • Nivel 2: Física EV    │              └──────────────────────────────┘
└─────────────────────┘ malic.   │  • Nivel 3: Z-score ΔP   │
                                 └──────────────────────────┘
                                              │
                                              ▼ (Rechazo en capa de aplicación)
                                 [4, UniqueId, "SecurityError", motivo, {}]
</code></pre>

<h3>2.3. Modelo de Defensa Explicable en Tres Niveles</h3>
<p>
  A diferencia de los detectores basados en aprendizaje profundo que actúan como cajas negras y requieren alta capacidad de cómputo, este proyecto implementa un <strong>proxy inverso WebSocket explicable</strong> (<code>middleware_proxy.py</code>) con aislamiento de estado por sesión que inspecciona cada trama <code>MeterValues</code> antes de entregarla al CSMS:
</p>

<ol>
  <li>
    <strong>Nivel (a) — Validación Sintáctica, Identidad y Anti-Replay:</strong> Verifica que el identificador de estación (<code>ChargePointId</code>) pertenezca a la lista blanca autorizada (<code>CP_001</code>, <code>CP_002</code>, <code>CP_003</code>), valida el esquema OCPP-J de 4 elementos (<code>[MessageTypeId, UniqueId, Action, Payload]</code>) y comprueba la unicidad del campo <code>UniqueId</code> contra un registro histórico para neutralizar ataques de repetición.
  </li>
  <li>
    <strong>Nivel (b) — Invariantes Ciberfísicos del Dominio:</strong> Impone restricciones estrictas derivadas de la física de cargadores AC trifásicos y baterías: rango válido de estado de carga (<code>0% ≤ SoC<sub>t</sub> ≤ 100%</code>), potencia máxima nominal por punto de carga (<code>0 ≤ P<sub>t</sub> ≤ 22 kW</code>) y tasa máxima de variación entre intervalos de 15 minutos (<code>|SoC<sub>t</sub> - SoC<sub>t-1</sub>| ≤ 15%</code>, contemplando el reinicio natural cuando un vehículo finaliza carga con <code>SoC ≥ 90%</code> y se conecta uno nuevo con <code>SoC ≤ 35%</code>).
  </li>
  <li>
    <strong>Nivel (c) — Filtro Estadístico Ligero (Puntuación Z Móvil):</strong> Evalúa la consistencia temporal sobre la primera diferencia de potencia (<code>ΔP<sub>t</sub> = P<sub>t</sub> - P<sub>t-1</sub></code>) empleando una ventana deslizante de tamaño <code>w = 10</code>. Para absorber la curvatura natural de la demanda diaria sin generar falsos positivos, se establece un piso de desviación estándar de <code>750 W</code> y se bloquea toda trama que supere el umbral estadístico <code>|z<sub>t</sub>| = |ΔP<sub>t</sub> - μ<sub>w</sub>| / max(σ<sub>w</sub>, 750) > 3.0</code>.
  </li>
</ol>

<hr>

<h2>🏗️ 3. Arquitectura Modular del Código Fuente</h2>
<p>
  El prototipo está estructurado bajo la metodología estándar <strong>CRISP-DM</strong> en ocho módulos desacoplados en Python:
</p>

<table>
  <thead>
    <tr>
      <th align="left">Módulo</th>
      <th align="left">Responsabilidad Técnica y Función en el Experimento</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>config.py</code></td>
      <td>Centraliza las constantes físicas del sistema eléctrico (<code>P_EVSE_MAX_W = 22000 W</code>, <code>P_GRID_MAX_W = 45000 W</code>, <code>MAX_DELTA_SOC = 15%</code>), parámetros de red (<code>HOST</code>, <code>CSMS_PORT</code>, <code>MIDDLEWARE_PORT</code>), hiperparámetros del filtro <em>Z-score</em> y la semilla determinística (<code>RANDOM_SEED = 42</code>).</td>
    </tr>
    <tr>
      <td><code>data_generator.py</code></td>
      <td>Sintetiza series temporales de demanda energética con distribución gaussiana bimodal (picos laboral matutino y residencial nocturno) muestreadas cada 15 minutos, acopladas a la evolución física del <em>SoC</em>.</td>
    </tr>
    <tr>
      <td><code>ai_agent.py</code></td>
      <td>Implementa la clase <code>SmartChargingAIAgent</code> con un regresor <code>RandomForestRegressor</code> (60 árboles, profundidad máxima 8) que pronostica <code>P<sub>t+1</sub></code> a partir de <code>[P<sub>t</sub>, P<sub>t-1</sub>, SoC<sub>t</sub>, hora]</code>, junto con un planificador determinístico que escala proporcionalmente la potencia si <code>∑P<sub>pred</sub> &gt; 45 kW</code>.</td>
    </tr>
    <tr>
      <td><code>csms_server.py</code></td>
      <td>Servidor WebSocket asíncrono que procesa el ciclo de vida OCPP 1.6J, consulta al agente de IA en cada <code>MeterValues</code> y registra las métricas de error predictivo y eventos de sobrecarga térmica.</td>
    </tr>
    <tr>
      <td><code>middleware_proxy.py</code></td>
      <td>Proxy inverso WebSocket que intercepta el tráfico entrante, ejecuta la validación en tres niveles, mide la latencia de inspección (<code>ΔRTT</code>) y responde con tramas estándar <code>CALLERROR</code> (<code>[4, UniqueId, "SecurityError", ...]</code>) ante anomalías.</td>
    </tr>
    <tr>
      <td><code>evse_client.py</code></td>
      <td>Emula el comportamiento concurrente de estaciones EVSE legítimas enviando mensajes OCPP 1.6J periódicos y permitiendo el muestreo pasivo de tramas para simular captura en red.</td>
    </tr>
    <tr>
      <td><code>attacker.py</code></td>
      <td>Ejecuta tres vectores de ataque concurrentes: (1) conexión desde un ID no registrado (<code>CP_ROGUE_999</code> con <code>55 kW</code> y <code>SoC = 120%</code>); (2) suplantación de <code>CP_001</code> con picos de <code>28–48 kW</code> y saltos abruptos de <em>SoC</em> (<code>5%</code> a <code>99%</code>); y (3) <em>replay attack</em> reenviando tramas capturadas con su <code>UniqueId</code> original.</td>
    </tr>
    <tr>
      <td><code>run_experiment.py</code></td>
      <td>Orquestador principal que entrena el modelo, ejecuta secuencialmente los escenarios <strong>E1</strong>, <strong>E2</strong> y <strong>E3</strong>, imprime las tablas comparativas en consola y exporta los resultados a <code>Proyecto/Data/</code>.</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>🚀 4. Guía Académica de Ejecución y Reproducibilidad</h2>
<p>
  Todo el experimento ha sido diseñado bajo criterios de <strong>reproducibilidad científica estricta</strong>: mediante la fijación de semillas pseudoaleatorias (<code>RANDOM_SEED = 42</code> en NumPy, Scikit-Learn y generadores estándar), cualquier evaluador obtendrá exactamente las mismas métricas reportadas en el artículo técnico.
</p>

<h3>4.1. Requisitos Previos y Configuración del Entorno</h3>
<p>
  Se requiere <strong>Python 3.10 o superior</strong>. Se recomienda aislar las dependencias mediante un entorno virtual (<code>venv</code>) antes de ejecutar la simulación:
</p>

<p><strong>En Linux / macOS:</strong></p>
<pre><code># 1. Clonar el repositorio e ingresar a la carpeta del proyecto
git clone https://github.com/JuanJoToAl/RedesDeComputadores.git
cd RedesDeComputadores/Proyecto

# 2. Crear y activar el entorno virtual
python3 -m venv venv
source venv/bin/activate

# 3. Instalar las bibliotecas científicas y de red requeridas
pip install numpy pandas scikit-learn websockets matplotlib
</code></pre>

<p><strong>En Windows (PowerShell / CMD):</strong></p>
<pre><code>git clone https://github.com/JuanJoToAl/RedesDeComputadores.git
cd RedesDeComputadores\Proyecto

python -m venv venv
.\venv\Scripts\activate

pip install numpy pandas scikit-learn websockets matplotlib
</code></pre>

<h3>4.2. Ejecución Automatizada y Flujo Interno (<code>run_experiment.py</code>)</h3>
<p>
  Ubíquese en el subdirectorio que contiene los scripts de Python dentro de <code>Proyecto/</code> (el orquestador resuelve automáticamente la ruta relativa <code>../Data</code> para almacenar las salidas) y ejecute:
</p>

<pre><code>python run_experiment.py</code></pre>

<p>
  Al lanzarse, el script coordina de forma completamente autónoma cuatro etapas secuenciales:
</p>

<ol>
  <li>
    <strong>Etapa <code>[1/4]</code> — Entrenamiento y Validación Limpia del Agente de IA:</strong> Genera 20 días sintéticos de operación normal (1920 intervalos de 15 minutos), divide los datos en 70% entrenamiento y 30% validación, y ajusta el bosque aleatorio. En validación limpia el modelo alcanza un error base de <code>MAE = 361.32 W</code> y <code>RMSE = 474.60 W</code>.
  </li>
  <li>
    <strong>Etapa <code>[2/4]</code> — Escenario E1 (Línea Base Normal):</strong> Inicia los servidores WebSocket y conecta simultáneamente las tres estaciones autorizadas (<code>CP_001</code>, <code>CP_002</code>, <code>CP_003</code>) directamente contra el puerto del CSMS (<code>8766</code>) durante 48 pasos (12 horas simuladas) sin interferencias, estableciendo el desempeño de referencia.
  </li>
  <li>
    <strong>Etapa <code>[3/4]</code> — Escenario E2 (Ataque Activo sin Mitigación):</strong> Reinicia el estado del CSMS y ejecuta en paralelo las tres estaciones legítimas junto con <code>attacker.py</code> apuntando directamente al puerto <code>8766</code> (sin filtro). Esto permite observar cómo el envenenamiento de telemetría corrompe las predicciones del agente y provoca sobrecargas en el transformador.
  </li>
  <li>
    <strong>Etapa <code>[4/4]</code> — Escenario E3 (Ataque Mitigado por Middleware):</strong> Redirige todo el tráfico (benigno y malicioso) hacia el puerto del proxy inverso (<code>8765</code>). El <em>middleware</em> filtra las tramas anómalas en tiempo real, reenvía únicamente la telemetría válida al CSMS (<code>8766</code>) y registra la matriz de confusión (<code>TP</code>, <code>FP</code>, <code>TN</code>, <code>FN</code>) y la latencia promedio introducida.
  </li>
</ol>

<h3>4.3. Verificación de Salidas y Artefactos Generados</h3>
<p>
  Al finalizar la ejecución (aproximadamente 3–5 segundos), la terminal mostrará el resumen cuantitativo completo y generará dos archivos en el directorio <code>Proyecto/Data/</code>:
</p>

<ul>
  <li><code>Proyecto/Data/resumen_metricas.csv</code>: Tabla estructurada con el <code>MAE_W</code>, <code>RMSE_W</code> y conteo de <code>Sobrecargas</code> para los escenarios E1, E2 y E3.</li>
  <li><code>Proyecto/Data/comparativa_escenarios.png</code>: Figura de doble panel en alta resolución (300 DPI) que contrasta la degradación/recuperación del error predictivo y los eventos de sobrecarga eléctrica.</li>
</ul>

<pre><code>================ RESULTADOS AGENTE DE IA ================
                           MAE_W   RMSE_W  Sobrecargas
E1_Normal                 554.19   691.87          3.0
E2_Ataque_Sin_Filtro      770.52  1151.86         29.0
E3_Ataque_Con_Middleware  582.04   733.86          3.0

================ DESEMPEÑO DEL MIDDLEWARE ================
TP: 21 | FP: 0 | TN: 141 | FN: 4
Precisión: 100.00% | Sensibilidad (Recall): 84.00% | FPR: 0.00%
Latencia adicional promedio (Delta RTT): 0.095 ms
</code></pre>

<h3>4.4. Protocolo de Captura y Análisis de Paquetes en Wireshark</h3>
<p>
  Para auditar el intercambio de tramas OCPP 1.6J a nivel de transporte y aplicación:
</p>
<ol>
  <li>Abra <strong>Wireshark</strong> y seleccione la interfaz de captura local: <code>Adapter for loopback traffic capture</code> (Windows) o <code>lo</code> (Linux/macOS).</li>
  <li>Aplique el siguiente filtro de visualización antes de iniciar la captura:
    <pre><code>tcp.port == 8765 || tcp.port == 8766</code></pre>
  </li>
  <li>Inicie la captura en Wireshark y ejecute <code>python run_experiment.py</code> en su terminal.</li>
  <li>Utilice filtros específicos para inspeccionar cada fenómeno de red:
    <ul>
      <li><code>websocket</code>: Muestra únicamente las tramas JSON encapsuladas tras el <em>handshake</em> HTTP <code>101 Switching Protocols</code>.</li>
      <li><code>http.request.uri contains "CP_ROGUE"</code>: Localiza el intento de conexión no autorizada del atacante.</li>
      <li><code>websocket.payload.text contains "SecurityError"</code>: Filtra las respuestas de bloqueo emitidas por el <em>middleware</em> en el Escenario E3.</li>
    </ul>
  </li>
</ol>

<h3>4.5. Personalización de Parámetros Experimentales (<code>config.py</code>)</h3>
<p>
  Los investigadores o estudiantes pueden modificar los límites físicos o la sensibilidad del detector editando el archivo <code>config.py</code> sin alterar la lógica del resto del sistema:
</p>

<table>
  <thead>
    <tr>
      <th align="left">Parámetro</th>
      <th align="center">Valor por Defecto</th>
      <th align="left">Efecto en la Simulación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>P_EVSE_MAX_W</code></td>
      <td align="center"><code>22000.0</code></td>
      <td>Potencia máxima admisible por estación individual (22 kW AC).</td>
    </tr>
    <tr>
      <td><code>P_GRID_MAX_W</code></td>
      <td align="center"><code>45000.0</code></td>
      <td>Capacidad térmica agregada del transformador local (45 kW).</td>
    </tr>
    <tr>
      <td><code>Z_THRESHOLD</code></td>
      <td align="center"><code>3.0</code></td>
      <td>Umbral estadístico <code>τ</code> del detector <em>Z-score</em>; valores menores aumentan la sensibilidad pero pueden elevar los falsos positivos.</td>
    </tr>
    <tr>
      <td><code>Z_WINDOW_SIZE</code></td>
      <td align="center"><code>10</code></td>
      <td>Número de lecturas históricas recientes usadas para estimar <code>μ<sub>w</sub></code> y <code>σ<sub>w</sub></code>.</td>
    </tr>
    <tr>
      <td><code>STEPS_PER_SCENARIO</code></td>
      <td align="center"><code>48</code></td>
      <td>Duración de cada escenario experimental (48 intervalos × 15 min = 12 horas simuladas).</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>📊 5. Síntesis de Resultados y Discusión</h2>

<table>
  <thead>
    <tr>
      <th align="left">Escenario Experimental</th>
      <th align="center">MAE (W)</th>
      <th align="center">RMSE (W)</th>
      <th align="center">Sobrecargas (N)</th>
      <th align="left">Interpretación Técnica</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>E1: Línea base normal</strong></td>
      <td align="center">554.19</td>
      <td align="center">691.87</td>
      <td align="center">3</td>
      <td>Error intrínseco del regresor bajo tráfico OCPP legítimo.</td>
    </tr>
    <tr>
      <td><strong>E2: Ataque sin filtro</strong></td>
      <td align="center">770.52</td>
      <td align="center">1151.86</td>
      <td align="center">29</td>
      <td>Degradación del <strong>+66.49%</strong> en RMSE y aumento del <strong>+866.67%</strong> en eventos críticos de sobrecarga.</td>
    </tr>
    <tr>
      <td><strong>E3: Ataque con Middleware</strong></td>
      <td align="center">582.04</td>
      <td align="center">733.86</td>
      <td align="center">3</td>
      <td>Reducción del <strong>36.29%</strong> en RMSE frente a E2 y restauración completa de la estabilidad eléctrica (3 sobrecargas).</td>
    </tr>
  </tbody>
</table>

<div align="center">
  <br>
  <img src="./Proyecto/Data/comparativa_escenarios.png" alt="Comparativa cuantitativa de escenarios E1, E2 y E3" width="88%">
  <p><em>Figura 1. Degradación del error predictivo del agente de IA (MAE y RMSE) e impacto en eventos de sobrecarga eléctrica a través de los escenarios E1, E2 y E3.</em></p>
</div>

<p>
  <strong>Hallazgo clave:</strong> El proxy de validación alcanza un <strong>100.00% de precisión</strong> (<code>0.00%</code> de falsos positivos) y un puntaje <strong>F1 de 91.30%</strong> con una penalización promedio de latencia de apenas <strong>0.095 ms</strong> (despreciable frente al intervalo de muestreo de 15 minutos / 900,000 ms de OCPP). Los 4 falsos negativos registrados corresponden a inyecciones sigilosas dentro de los márgenes físicos permitidos (<code>21.5 kW</code>), cuyo efecto residual resulta inocuo para la estabilidad del transformador.
</p>

<hr>

<h2>📚 6. Material Complementario de la Asignatura</h2>

<details>
  <summary><strong>🛠️ Talleres y Prácticas de Laboratorio (<code>./Talleres</code>)</strong></summary>
  <br>
  <p>
    Contiene los desarrollos prácticos realizados durante el curso en torno a análisis de protocolos, direccionamiento IPv4/IPv6, enrutamiento y captura de tráfico:
  </p>
  <table>
    <thead>
      <tr>
        <th align="left">Directorio</th>
        <th align="left">Descripción</th>
        <th align="center">Enlace</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>Talleres/</code></td>
        <td>Entregables de laboratorio, scripts de prueba y trazas de red analizadas.</td>
        <td align="center"><a href="./Talleres">Explorar carpeta</a></td>
      </tr>
    </tbody>
  </table>
</details>

<br>

<details>
  <summary><strong>📝 Parciales y Evaluaciones (<code>./Parciales</code>)</strong></summary>
  <br>
  <p>
    Recopilación de las soluciones y sustentaciones correspondientes a las evaluaciones parciales de la asignatura:
  </p>
  <table>
    <thead>
      <tr>
        <th align="left">Directorio</th>
        <th align="left">Descripción</th>
        <th align="center">Enlace</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>Parciales/</code></td>
        <td>Soluciones documentadas de los exámenes parciales y ejercicios de diseño de red.</td>
        <td align="center"><a href="./Parciales">Explorar carpeta</a></td>
      </tr>
    </tbody>
  </table>
</details>

<hr>

<h2>📖 7. Referencias Principales</h2>
<ul>
  <li><strong>C. Alcaraz, J. Lopez, and S. Wolthusen</strong>, "OCPP protocol: Security threats and challenges," <em>IEEE Trans. Smart Grid</em>, vol. 8, no. 5, pp. 2452–2459, 2017.</li>
  <li><strong>Z. Garofalaki et al.</strong>, "Electric vehicle charging: A survey on the security issues and challenges of the Open Charge Point Protocol (OCPP)," <em>IEEE Commun. Surveys Tuts.</em>, vol. 24, no. 3, pp. 1504–1533, 2022.</li>
  <li><strong>D. Elmo et al.</strong>, "Disrupting EV charging sessions and gaining remote code execution with DoS, MitM, and code injection exploits using OCPP 1.6," in <em>Proc. IEEE Resilience Week (RWS)</em>, 2023, pp. 1–8.</li>
  <li><strong>H. Jahangir, S. Lakshminarayana, and H. V. Poor</strong>, "Charge manipulation attacks against smart electric vehicle charging stations and deep learning-based detection mechanisms," <em>IEEE Trans. Smart Grid</em>, vol. 15, no. 5, pp. 5182–5194, 2024.</li>
  <li><strong>R. Terruggia et al.</strong>, "Enhancing the detection of cyber-attacks to EV charging infrastructures through AI technologies," <em>Electronics</em>, vol. 14, no. 21, Art. no. 4321, 2025.</li>
  <li><strong>A. B. Rahman et al.</strong>, "Unsupervised detection of SOC spoofing in OCPP 2.0.1 EV charging communication protocol using one-class SVM," <em>Future Internet</em>, vol. 18, no. 1, Art. no. 60, 2026.</li>
  <li><strong>NIST</strong>, "CVE-2026-25192," <em>National Vulnerability Database</em>, Mar. 2026.</li>
</ul>

<hr>

<div align="center">
  <sub><strong>Juan José Tobar Alvarez</strong> · Ingeniería Mecatrónica · Universidad Nacional de Colombia · 2026</sub>
</div>
