<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Nueva Estructura del Poder Ejecutivo de Bolivia - LOPE modernizada para el siglo XXI">
  <title>Nueva Estructura del Poder Ejecutivo de Bolivia | LOPE 2025</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      line-height: 1.6;
      color: #333;
      background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
      min-height: 100vh;
    }

    /* Header con efecto parallax */
    header {
      background: linear-gradient(135deg, #314f86 0%, #1c2f49 100%);
      color: #fff;
      padding: 4em 1em;
      text-align: center;
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
      position: relative;
      overflow: hidden;
    }

    header::before {
      content: '';
      position: absolute;
      top: -50%;
      right: -50%;
      width: 200%;
      height: 200%;
      background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
      animation: pulse 15s ease-in-out infinite;
    }

    @keyframes pulse {
      0%, 100% { transform: translate(0, 0) scale(1); }
      50% { transform: translate(-10%, -10%) scale(1.1); }
    }

    header h1 {
      font-size: 2.8em;
      margin-bottom: 0.3em;
      position: relative;
      z-index: 1;
      text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
      animation: fadeInDown 1s ease-out;
    }

    header p {
      font-size: 1.3em;
      position: relative;
      z-index: 1;
      opacity: 0.95;
      animation: fadeInUp 1s ease-out 0.3s both;
    }

    .header-badge {
      display: inline-block;
      background: rgba(255,255,255,0.2);
      padding: 0.5em 1.5em;
      border-radius: 25px;
      margin-top: 1em;
      font-size: 0.9em;
      backdrop-filter: blur(10px);
      animation: fadeInUp 1s ease-out 0.6s both;
    }

    /* Container */
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 1em;
    }

    /* Sections */
    section {
      margin: 2.5em auto;
      background: white;
      padding: 2.5em;
      border-radius: 15px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.08);
      transition: transform 0.3s ease, box-shadow 0.3s ease;
      opacity: 0;
      transform: translateY(30px);
    }

    section.visible {
      opacity: 1;
      transform: translateY(0);
      transition: all 0.6s ease;
    }

    section:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    }

    h2 {
      color: #314f86;
      font-size: 2.2em;
      margin-bottom: 1em;
      padding-bottom: 0.5em;
      border-bottom: 3px solid #314f86;
      position: relative;
    }

    h2::after {
      content: '';
      position: absolute;
      bottom: -3px;
      left: 0;
      width: 60px;
      height: 3px;
      background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
    }

    /* Stats counter */
    .stats-container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1.5em;
      margin: 2em 0;
    }

    .stat-box {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: white;
      padding: 2em;
      border-radius: 15px;
      text-align: center;
      transition: transform 0.3s ease;
    }

    .stat-box:hover {
      transform: scale(1.05);
    }

    .stat-number {
      font-size: 3em;
      font-weight: bold;
      display: block;
      margin-bottom: 0.2em;
    }

    .stat-label {
      font-size: 1em;
      opacity: 0.9;
    }

    /* Ministerios Grid mejorado */
    .ministerios-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 2em;
      margin-top: 2em;
    }

    .ministerio {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: white;
      padding: 2em;
      border-radius: 15px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
      transition: all 0.3s ease;
      cursor: pointer;
      position: relative;
      overflow: hidden;
    }

    .ministerio::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(255,255,255,0.1);
      transform: translateX(-100%);
      transition: transform 0.3s ease;
    }

    .ministerio:hover::before {
      transform: translateX(0);
    }

    .ministerio:hover {
      transform: translateY(-8px) scale(1.02);
      box-shadow: 0 8px 25px rgba(0,0,0,0.2);
    }

    .ministerio-icon {
      font-size: 2.5em;
      margin-bottom: 0.5em;
      display: block;
    }

    .ministerio strong {
      display: block;
      font-size: 1.3em;
      margin-bottom: 0.7em;
      border-bottom: 2px solid rgba(255,255,255,0.3);
      padding-bottom: 0.5em;
      position: relative;
      z-index: 1;
    }

    .ministerio p {
      position: relative;
      z-index: 1;
      line-height: 1.6;
    }

    /* Colores alternados */
    .ministerio:nth-child(1) { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
    .ministerio:nth-child(2) { background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); }
    .ministerio:nth-child(3) { background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); }
    .ministerio:nth-child(4) { background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%); }
    .ministerio:nth-child(5) { background: linear-gradient(135deg, #fa709a 0%, #fee140 100%); }
    .ministerio:nth-child(6) { background: linear-gradient(135deg, #30cfd0 0%, #330867 100%); }

    /* Secciones especiales */
    .why-reform {
      background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
      border-left: 5px solid #fa709a;
    }

    .principios, .modernizacion {
      background: linear-gradient(135deg, #f4f8fb 0%, #e8f4f8 100%);
      border-left: 5px solid #314f86;
    }

    .ventajas {
      background: linear-gradient(135deg, #e0f7fa 0%, #b2ebf2 100%);
      border-left: 5px solid #00acc1;
    }

    /* Lista mejorada */
    ul {
      list-style: none;
      margin-top: 1.5em;
    }

    ul li {
      padding: 1.2em;
      margin-bottom: 1em;
      background: white;
      border-radius: 10px;
      border-left: 5px solid #314f86;
      transition: all 0.3s ease;
      box-shadow: 0 2px 5px rgba(0,0,0,0.05);
    }

    ul li:hover {
      transform: translateX(15px);
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
      border-left-width: 8px;
    }

    ul li::before {
      content: "✓";
      color: #314f86;
      font-weight: bold;
      margin-right: 1em;
      font-size: 1.4em;
      vertical-align: middle;
    }

    /* Timeline */
    .timeline {
      position: relative;
      padding: 2em 0;
    }

    .timeline-item {
      padding: 1.5em;
      background: white;
      border-radius: 10px;
      margin-bottom: 1.5em;
      border-left: 4px solid #667eea;
      box-shadow: 0 3px 10px rgba(0,0,0,0.1);
      transition: all 0.3s ease;
    }

    .timeline-item:hover {
      transform: translateX(10px);
      box-shadow: 0 5px 20px rgba(0,0,0,0.15);
    }

    .timeline-date {
      color: #667eea;
      font-weight: bold;
      margin-bottom: 0.5em;
    }

    /* Footer mejorado */
    footer {
      background: linear-gradient(135deg, #1c2f49 0%, #0a1628 100%);
      color: #fff;
      padding: 3em 1em;
      text-align: center;
      margin-top: 4em;
      box-shadow: 0 -4px 6px rgba(0,0,0,0.1);
    }

    footer p {
      font-size: 1.1em;
      opacity: 0.9;
      margin: 0.5em 0;
    }

    .footer-credits {
      margin-top: 2em;
      padding-top: 2em;
      border-top: 1px solid rgba(255,255,255,0.2);
      font-size: 0.95em;
      opacity: 0.8;
    }

    /* Botón flotante */
    .scroll-top {
      position: fixed;
      bottom: 2em;
      right: 2em;
      width: 50px;
      height: 50px;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: white;
      border: none;
      border-radius: 50%;
      font-size: 1.5em;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
      opacity: 0;
      transition: all 0.3s ease;
      z-index: 1000;
    }

    .scroll-top.visible {
      opacity: 1;
    }

    .scroll-top:hover {
      transform: translateY(-5px);
      box-shadow: 0 6px 20px rgba(0,0,0,0.3);
    }

    /* Botón descargar PDF */
    .download-pdf {
      position: fixed;
      bottom: 2em;
      right: 6em;
      width: 60px;
      height: 60px;
      background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
      color: white;
      border: none;
      border-radius: 50%;
      font-size: 1.8em;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
      transition: all 0.3s ease;
      z-index: 1000;
      animation: fadeInUp 1s ease-out 1s both, pulse-download 2s ease-in-out 3s infinite;
    }

    @keyframes pulse-download {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.1); }
    }

    .download-pdf:hover {
      transform: translateY(-5px) scale(1.15);
      box-shadow: 0 8px 25px rgba(67, 233, 123, 0.4);
    }

    .download-pdf:active {
      transform: translateY(-2px) scale(1.05);
    }

    .download-pdf::after {
      content: 'Descargar Propuesta Completa';
      position: absolute;
      right: 70px;
      top: 50%;
      transform: translateY(-50%);
      background: rgba(0,0,0,0.9);
      color: white;
      padding: 0.5em 1em;
      border-radius: 5px;
      font-size: 0.5em;
      white-space: nowrap;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s ease;
    }

    .download-pdf:hover::after {
      opacity: 1;
    }

    /* Loading overlay para PDF */
    .pdf-loading {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0,0,0,0.8);
      display: none;
      justify-content: center;
      align-items: center;
      z-index: 9999;
    }

    .pdf-loading.active {
      display: flex;
    }

    .pdf-loading-content {
      background: white;
      padding: 2em 3em;
      border-radius: 15px;
      text-align: center;
      box-shadow: 0 10px 40px rgba(0,0,0,0.3);
    }

    .pdf-loading-spinner {
      width: 50px;
      height: 50px;
      border: 5px solid #f3f3f3;
      border-top: 5px solid #667eea;
      border-radius: 50%;
      animation: spin 1s linear infinite;
      margin: 0 auto 1em;
    }

    @keyframes spin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }

    /* Estilos específicos para impresión/PDF */
    @media print {
      body {
        background: white;
      }

      header::before {
        display: none;
      }

      .scroll-top,
      .download-pdf,
      .pdf-loading {
        display: none !important;
      }

      section {
        page-break-inside: avoid;
        break-inside: avoid;
        box-shadow: none;
        border: 1px solid #e0e0e0;
      }

      .ministerio {
        page-break-inside: avoid;
        break-inside: avoid;
      }

      footer {
        page-break-before: always;
      }

      /* Asegurar que los colores se impriman */
      * {
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
        color-adjust: exact;
      }
    }

    /* Animaciones */
    @keyframes fadeInDown {
      from {
        opacity: 0;
        transform: translateY(-30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Responsive */
    @media (max-width: 768px) {
      header h1 {
        font-size: 2em;
      }

      header p {
        font-size: 1.1em;
      }

      h2 {
        font-size: 1.7em;
      }

      section {
        padding: 1.5em;
        margin: 1.5em auto;
      }

      .ministerios-grid {
        grid-template-columns: 1fr;
        gap: 1.5em;
      }

      .stats-container {
        grid-template-columns: 1fr;
      }

      .scroll-top {
        bottom: 1em;
        right: 1em;
        width: 45px;
        height: 45px;
      }

      .download-pdf {
        bottom: 1em;
        right: 5em;
        width: 50px;
        height: 50px;
        font-size: 1.5em;
      }

      .download-pdf::after {
        display: none;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Nueva Estructura del Poder Ejecutivo</h1>
    <p>Adaptando el Estado para el siglo XXI: eficiencia, transparencia e innovación</p>
    <div class="header-badge">LOPE 2025 | Gobierno Digital</div>
  </header>

  <div class="container">
    <section class="stats-container">
      <div class="stat-box">
        <span class="stat-number">6</span>
        <span class="stat-label">Ministerios Estratégicos</span>
      </div>
      <div class="stat-box" style="background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);">
        <span class="stat-number">100%</span>
        <span class="stat-label">Digitalización de Trámites</span>
      </div>
      <div class="stat-box" style="background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);">
        <span class="stat-number">+30%</span>
        <span class="stat-label">Eficiencia Operativa</span>
      </div>
    </section>

    <section class="why-reform">
      <h2>¿Por qué una reforma?</h2>
      <p style="font-size: 1.1em; line-height: 1.8;">La administración pública debe ser ágil, transparente y conectarse de verdad con la ciudadanía. La nueva LOPE moderniza ministerios y promueve el uso de tecnología emergente y participación ciudadana activa. Es momento de construir un Estado del siglo XXI que responda a las necesidades reales de los bolivianos y bolivianas.</p>
    </section>

    <section class="principios">
      <h2>Principios Rectores</h2>
      <ul>
        <li><strong>Eficiencia y optimización de recursos:</strong> Maximizar el uso de recursos públicos eliminando duplicidades</li>
        <li><strong>Transparencia y rendición de cuentas:</strong> Información pública accesible y trazable</li>
        <li><strong>Innovación tecnológica y digitalización:</strong> Transformación digital integral del Estado</li>
        <li><strong>Descentralización efectiva:</strong> Empoderamiento de gobiernos locales y regionales</li>
        <li><strong>Sostenibilidad y equidad:</strong> Desarrollo inclusivo y respetuoso del medio ambiente</li>
      </ul>
    </section>

    <section>
      <h2>Nueva Estructura Gubernamental</h2>
      <p style="margin-bottom: 2em; font-size: 1.1em;">Seis ministerios estratégicos que agrupan competencias complementarias para una gestión más eficiente y coordinada:</p>
      <div class="ministerios-grid">
        <div class="ministerio">
          <span class="ministerio-icon">⚖️</span>
          <strong>Ministerio de Gobierno y Justicia</strong>
          <p>Seguridad ciudadana, administración de justicia, derechos humanos y defensa nacional. Garantizando paz social y protección de derechos fundamentales.</p>
        </div>
        <div class="ministerio">
          <span class="ministerio-icon">💼</span>
          <strong>Economía, Finanzas y Desarrollo Productivo</strong>
          <p>Política macroeconómica, planificación estratégica, incremento productivo y comercio. Motor del crecimiento económico sostenible.</p>
        </div>
        <div class="ministerio">
          <span class="ministerio-icon">🏗️</span>
          <strong>Infraestructura, Obras Públicas y Medio Ambiente</strong>
          <p>Gestión de obras públicas, protección ambiental, energía y recursos naturales. Desarrollo sostenible e infraestructura moderna.</p>
        </div>
        <div class="ministerio">
          <span class="ministerio-icon">🎓</span>
          <strong>Educación, Salud y Cultura</strong>
          <p>Sistema educativo integral, salud pública universal y desarrollo cultural. Formando ciudadanos sanos, educados y con identidad.</p>
        </div>
        <div class="ministerio">
          <span class="ministerio-icon">💡</span>
          <strong>Tecnología, Innovación y Comunicación</strong>
          <p>Transformación digital, innovación tecnológica, conectividad nacional y comunicación estratégica. Bolivia digital y conectada.</p>
        </div>
        <div class="ministerio">
          <span class="ministerio-icon">👥</span>
          <strong>Trabajo, Inclusión Social y Desarrollo Humano</strong>
          <p>Empleo digno, inclusión social, seguridad social y protección de derechos laborales. Construyendo una sociedad más justa.</p>
        </div>
      </div>
    </section>

    <section class="modernizacion">
      <h2>Modernización y Participación Ciudadana</h2>
      <div class="timeline">
        <div class="timeline-item">
          <div class="timeline-date">🔄 Transformación Digital</div>
          <p>Digitalización completa de trámites públicos con plataformas accesibles 24/7</p>
        </div>
        <div class="timeline-item">
          <div class="timeline-date">📚 Capacitación Continua</div>
          <p>Programas de formación digital para funcionarios públicos en tecnologías emergentes</p>
        </div>
        <div class="timeline-item">
          <div class="timeline-date">🗣️ Participación Activa</div>
          <p>Plataformas participativas, audiencias ciudadanas virtuales y presupuestos participativos</p>
        </div>
        <div class="timeline-item">
          <div class="timeline-date">📊 Datos Abiertos</div>
          <p>Portal de transparencia con datos en tiempo real y trazabilidad de procesos</p>
        </div>
      </div>
    </section>

    <section class="ventajas">
      <h2>Beneficios de la Reforma</h2>
      <ul>
        <li><strong>Reducción de burocracia:</strong> Menos pasos, menos tiempo, mayor eficiencia en todos los trámites</li>
        <li><strong>Coordinación estratégica:</strong> Integración efectiva entre áreas complementarias</li>
        <li><strong>Mejor servicio:</strong> Atención centrada en las necesidades reales de la ciudadanía</li>
        <li><strong>Ahorro público:</strong> Optimización de recursos y eliminación de redundancias</li>
        <li><strong>Gobierno accesible:</strong> Servicios públicos disponibles desde cualquier lugar</li>
      </ul>
    </section>
  </div>

  <footer>
    <p><strong>🏛️ Gobierno Digital 2025</strong></p>
    <p>¿Dudas o sugerencias? Revisa los documentos oficiales o contacta la Comisión de Reforma</p>
    <div class="footer-credits">
      <p>MIT Transformación Digital | Marco Mollinedo</p>
      <p>Proyecto desarrollado para promover la modernización del Estado boliviano</p>
    </div>
  </footer>

  <!-- Loading overlay para generar PDF -->
  <div class="pdf-loading" id="pdfLoading" style="display: none;">
    <div class="pdf-loading-content">
      <div class="pdf-loading-spinner"></div>
      <p style="color: #314f86; font-weight: bold; font-size: 1.2em;">Preparando descarga...</p>
      <p style="color: #666; margin-top: 0.5em;">Un momento por favor</p>
    </div>
  </div>

  <button class="scroll-top" onclick="scrollToTop()" title="Volver arriba">↑</button>
  <button class="download-pdf" onclick="downloadPDF()" title="Descargar Propuesta Completa PDF">📄</button>

  <script>
    // Scroll reveal con Intersection Observer
    const observerOptions = {
      threshold: 0.1,
      rootMargin: '0px 0px -50px 0px'
    };

    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
        }
      });
    }, observerOptions);

    document.querySelectorAll('section').forEach(section => {
      observer.observe(section);
    });

    // Botón scroll to top
    const scrollTopBtn = document.querySelector('.scroll-top');

    window.addEventListener('scroll', () => {
      if (window.pageYOffset > 300) {
        scrollTopBtn.classList.add('visible');
      } else {
        scrollTopBtn.classList.remove('visible');
      }
    });

    function scrollToTop() {
      window.scrollTo({
        top: 0,
        behavior: 'smooth'
      });
    }

    // Función para descargar PDF
    function downloadPDF() {
      // URL de descarga directa de Google Drive
      const fileId = '1cArNiQ8i5fwOv4rF6yp9GMZc--vOMmDr';
      const downloadUrl = `https://drive.google.com/uc?export=download&id=${fileId}`;
      
      // Crear enlace temporal y descargar
      const link = document.createElement('a');
      link.href = downloadUrl;
      link.download = 'Propuesta-Reforma-LOPE-Bolivia-2025.pdf';
      link.target = '_blank';
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      
      // Mostrar notificación de éxito
      setTimeout(() => {
        const notification = document.createElement('div');
        notification.style.cssText = `
          position: fixed;
          bottom: 100px;
          right: 20px;
          background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
          color: white;
          padding: 1em 2em;
          border-radius: 10px;
          box-shadow: 0 4px 15px rgba(0,0,0,0.3);
          z-index: 10000;
          animation: slideIn 0.5s ease-out;
          font-weight: bold;
        `;
        notification.innerHTML = '✅ Descarga iniciada - Propuesta LOPE 2025';
        document.body.appendChild(notification);
        
        setTimeout(() => {
          notification.style.animation = 'slideOut 0.5s ease-out';
          setTimeout(() => document.body.removeChild(notification), 500);
        }, 3000);
      }, 300);
    }
    
    // Añadir estilos para las animaciones de notificación
    const style = document.createElement('style');
    style.textContent = `
      @keyframes slideIn {
        from {
          transform: translateX(400px);
          opacity: 0;
        }
        to {
          transform: translateX(0);
          opacity: 1;
        }
      }
      @keyframes slideOut {
        from {
          transform: translateX(0);
          opacity: 1;
        }
        to {
          transform: translateX(400px);
          opacity: 0;
        }
      }
    `;
    document.head.appendChild(style);

    // Animación de números
    function animateNumber(element, target) {
      let current = 0;
      const increment = target / 50;
      const timer = setInterval(() => {
        current += increment;
        if (current >= target) {
          element.textContent = target + (element.textContent.includes('%') ? '%' : '');
          clearInterval(timer);
        } else {
          element.textContent = Math.floor(current) + (element.textContent.includes('%') ? '%' : '');
        }
      }, 30);
    }

    // Activar animación de stats cuando sean visibles
    const statsObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const numbers = entry.target.querySelectorAll('.stat-number');
          numbers.forEach(num => {
            const target = parseInt(num.textContent);
            if (!isNaN(target)) {
              animateNumber(num, target);
            }
          });
          statsObserver.unobserve(entry.target);
        }
      });
    }, { threshold: 0.5 });

    const statsContainer = document.querySelector('.stats-container');
    if (statsContainer) {
      statsObserver.observe(statsContainer);
    }
  </script>
</body>
</html>
