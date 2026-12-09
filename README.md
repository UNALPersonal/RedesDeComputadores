<div align="center">
  <h1>🌐 Redes de Computadores</h1>
  <p>
    <strong>Universidad Nacional de Colombia</strong> · Sede Bogotá<br>
    Programa de Ingeniería Mecatrónica · Repositorio Académico
  </p>
  <p>
    <a href="https://github.com/JuanJoToAl">
      <img src="https://img.shields.io/badge/Autor-Juan_José_Tobar_Alvarez-1f425f?style=for-the-badge&logo=github" alt="Autor">
    </a>
    <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/Protocolo-OCPP_1.6J_%2F_WebSocket-009688?style=for-the-badge" alt="OCPP 1.6J">
    <img src="https://img.shields.io/badge/IA-Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-Learn">
    <img src="https://img.shields.io/badge/Análisis-Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark">
  </p>
</div>

<hr>

<h2>📂 Estructura del Repositorio</h2>
<p>
  Este repositorio centraliza el material desarrollado durante el semestre en la asignatura <strong>Redes de Computadores</strong>, organizado en tres directorios principales:
</p>

<table>
  <thead>
    <tr>
      <th align="left">Directorio</th>
      <th align="left">Contenido</th>
      <th align="center">Acceso</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>📁 Proyecto/</code></td>
      <td><strong>Proyecto Semestral:</strong> Simulación OCPP 1.6J sobre WebSockets, explotación de vulnerabilidades (<code>CVE-2026-25192</code>), <em>middleware</em> de filtrado y evaluación sobre un agente predictivo de IA.</td>
      <td align="center"><a href="./Proyecto">Abrir carpeta</a></td>
    </tr>
    <tr>
      <td><code>📁 Talleres/</code></td>
      <td>Prácticas de laboratorio, análisis de protocolos, direccionamiento IP y capturas de tráfico de red.</td>
      <td align="center"><a href="./Talleres">Abrir carpeta</a></td>
    </tr>
    <tr>
      <td><code>📁 Parciales/</code></td>
      <td>Desarrollo de evaluaciones teórico-prácticas, ejercicios de diseño de red y soluciones documentadas.</td>
      <td align="center"><a href="./Parciales">Abrir carpeta</a></td>
    </tr>
  </tbody>
</table>

<hr>

<h2>⚡ Proyecto Semestral: Vulnerabilidades de Red en Sistemas de Carga de Vehículos Eléctricos Gestionados por IA</h2>

<p>
  El protocolo <strong>OCPP 1.6J</strong> (<em>Open Charge Point Protocol</em>) sobre WebSockets carece de cifrado TLS obligatorio en múltiples despliegues comerciales, exponiendo el canal entre las estaciones de carga (<strong>EVSE</strong>) y el sistema central de gestión (<strong>CSMS</strong>) a ataques de suplantación, inyección de telemetría (<code>CVE-2026-25192</code>) y repetición de tramas (<em>replay attacks</em>).
</p>
<p>
  Este proyecto implementa un entorno reproducible en Python que cuantifica cómo la telemetría maliciosa degrada las decisiones de despacho energético de un agente de Inteligencia Artificial, y demuestra su mitigación mediante un <strong>proxy inverso explicable de tres niveles</strong> en capa de aplicación.
</p>

<h3>🏗️ Arquitectura y Módulos del Sistema (<code>Proyecto/</code>)</h3>

<table>
  <thead>
    <tr>
      <th align="left">Componente / Archivo</th>
      <th align="left">Rol en la Arquitectura</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>config.py</code></td>
      <td>Parámetros globales de red (puertos <code>8765</code> y <code>8766</code>), lista blanca de estaciones (<code>CP_001</code>–<code>CP_003</code>), límites físicos del transformador (<code>45 kW</code>) y umbrales estadísticos (<code>τ = 3.0</code>).</td>
    </tr>
    <tr>
      <td><code>data_generator.py</code></td>
      <td>Generador de perfiles sintéticos bimodales de demanda energética y evolución del Estado de Carga (<em>SoC</em>) en intervalos de 15 minutos.</td>
    </tr>
    <tr>
      <td><code>evse_client.py</code></td>
      <td>Cliente simulador de estaciones de carga bajo el ciclo completo OCPP 1.6J (<code>BootNotification</code>, <code>StatusNotification</code>, <code>StartTransaction</code>, <code>MeterValues</code>, <code>StopTransaction</code>).</td>
    </tr>
    <tr>
      <td><code>attacker.py</code></td>
      <td>Nodo adversario que ejecuta suplantación de identidad (<code>CP_ROGUE_999</code>), inyección de picos de potencia/SoC y <em>replay attacks</em> reutilizando <code>UniqueId</code> capturados.</td>
    </tr>
    <tr>
      <td><code>middleware_proxy.py</code></td>
      <td>Proxy inverso WebSocket con validación secuencial: <strong>(1)</strong> esquema JSON, lista blanca y unicidad de <code>UniqueId</code>; <strong>(2)</strong> invariantes físicos (<code>P</code>, <code>SoC</code>, <code>ΔSoC</code>); <strong>(3)</strong> filtro estadístico <em>Z-score</em> móvil sobre <code>ΔP</code>.</td>
    </tr>
    <tr>
      <td><code>ai_agent.py</code></td>
      <td>Regresor supervisado (<code>RandomForestRegressor</code>) para pronóstico de demanda a corto plazo acoplado a un despachador restringido por capacidad térmica.</td>
    </tr>
    <tr>
      <td><code>csms_server.py</code></td>
      <td>Servidor central CSMS sobre WebSockets integrado con el agente predictivo y registro de métricas operativas.</td>
    </tr>
    <tr>
      <td><code>run_experiment.py</code></td>
      <td>Orquestador automatizado de los escenarios experimentales <strong>E1</strong>, <strong>E2</strong> y <strong>E3</strong>, exportación de métricas CSV y generación de gráficas en <code>Proyecto/Data/</code>.</td>
    </tr>
  </tbody>
</table>

<h3>📊 Resultados Experimentales</h3>

<p>
  Las pruebas se ejecutaron sobre 3 estaciones simultáneas durante 48 intervalos de 15 minutos (12 horas simuladas) bajo tres escenarios controlados:
</p>

<table>
  <thead>
    <tr>
      <th align="left">Escenario Experimental</th>
      <th align="center">MAE (W)</th>
      <th align="center">RMSE (W)</th>
      <th align="center">Eventos de Sobrecarga</th>
      <th align="left">Comportamiento Observado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>E1: Línea base normal</strong></td>
      <td align="center">554.19</td>
      <td align="center">691.87</td>
      <td align="center">3</td>
      <td>Operación nominal sin perturbaciones en el canal OCPP.</td>
    </tr>
    <tr>
      <td><strong>E2: Ataque sin filtro</strong></td>
      <td align="center">770.52</td>
      <td align="center">1151.86</td>
      <td align="center">29</td>
      <td>Incremento del <strong>66.49%</strong> en RMSE y disparo crítico de sobrecargas (+866.67%).</td>
    </tr>
    <tr>
      <td><strong>E3: Ataque con Middleware</strong></td>
      <td align="center">582.04</td>
      <td align="center">733.86</td>
      <td align="center">3</td>
      <td>Recuperación total de estabilidad operativa y retorno a la línea base.</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th align="center">Precisión</th>
      <th align="center">Sensibilidad (Recall)</th>
      <th align="center">Puntaje F1</th>
      <th align="center">Tasa de Falsos Positivos (FPR)</th>
      <th align="center">Latencia Adicional (ΔRTT)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>100.00%</strong></td>
      <td align="center">84.00%</td>
      <td align="center">91.30%</td>
      <td align="center"><strong>0.00%</strong></td>
      <td align="center"><strong>0.095 ms</strong></td>
    </tr>
  </tbody>
</table>

<div align="center">
  <br>
  <img src="./Proyecto/Data/comparativa_escenarios.png" alt="Comparativa de Escenarios E1, E2 y E3" width="85%">
  <p><em>Comparación del error de predicción (MAE/RMSE) y eventos de sobrecarga en los escenarios E1, E2 y E3.</em></p>
</div>

<h3>🚀 Ejecución y Captura de Tráfico</h3>

<p><strong>1. Instalar dependencias de Python:</strong></p>
<pre><code>pip install numpy pandas scikit-learn websockets matplotlib</code></pre>

<p><strong>2. Ejecutar la simulación completa (Escenarios E1, E2 y E3):</strong></p>
<pre><code>python run_experiment.py</code></pre>
<p><em>Nota: Ejecutar desde la carpeta donde se alojan los scripts dentro de <code>Proyecto/</code>. Los resultados y gráficas se guardarán automáticamente en <code>Proyecto/Data/</code>.</em></p>

<p><strong>3. Inspección en Wireshark (Interfaz Loopback / <code>127.0.0.1</code>):</strong></p>
<pre><code>tcp.port == 8765 || tcp.port == 8766</code></pre>

<hr>

<h2>📚 Material Complementario de la Asignatura</h2>

<details>
  <summary><strong>🛠️ Talleres y Prácticas de Laboratorio (<code>./Talleres</code>)</strong></summary>
  <br>
  <table>
    <thead>
      <tr>
        <th align="left">Carpeta / Entrega</th>
        <th align="left">Temática Abordada</th>
        <th align="center">Enlace</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>Talleres/</code></td>
        <td>Análisis de capas TCP/IP, configuración de red, simulaciones y capturas de paquetes.</td>
        <td align="center"><a href="./Talleres">Ver archivos</a></td>
      </tr>
    </tbody>
  </table>
</details>

<br>

<details>
  <summary><strong>📝 Parciales y Evaluaciones (<code>./Parciales</code>)</strong></summary>
  <br>
  <table>
    <thead>
      <tr>
        <th align="left">Carpeta / Entrega</th>
        <th align="left">Descripción</th>
        <th align="center">Enlace</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>Parciales/</code></td>
        <td>Soluciones y desarrollos correspondientes a los exámenes parciales del curso.</td>
        <td align="center"><a href="./Parciales">Ver archivos</a></td>
      </tr>
    </tbody>
  </table>
</details>

<hr>

<div align="center">
  <sub>Desarrollado por <strong>Juan José Tobar Alvarez</strong> · Universidad Nacional de Colombia · 2026</sub>
</div>
