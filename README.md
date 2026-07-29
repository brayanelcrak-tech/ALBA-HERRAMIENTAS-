# ALBA-HERRAMIENTAS-
Herramientas para tus necesidades 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ALBA HERRAMIENTAS</title>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- QRCode.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js">
    </script>
    <!-- html2pdf -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js">
    </script>
    
    <!-- ========== GOOGLE PUBLISHER TAG (GPT) ========== -->
    <script async src="https://securepubads.g.doubleclick.net/tag/js/gpt.js"></script>
    <script>
        window.googletag = window.googletag || { cmd: [] };
        // Define los slots de anuncios (uno por sección)
        googletag.cmd.push(function() {
            // Slot 1: WhatsApp
            window.adSlotWhatsapp = googletag.defineSlot('/1234567890, ca-pub-123456789', [300, 250], 'div-ad-whatsapp')
                .addService(googletag.pubads());
            // Slot 2: PDF
            window.adSlotPdf = googletag.defineSlot('/1234567890, ca-pub-123456789', [300, 250], 'div-ad-pdf')
                .addService(googletag.pubads());
            // Slot 3: Edad
            window.adSlotEdad = googletag.defineSlot('/1234567890, ca-pub-123456789', [300, 250], 'div-ad-edad')
                .addService(googletag.pubads());
            // Slot 4: Google
            window.adSlotGoogle = googletag.defineSlot('/1234567890, ca-pub-123456789', [300, 250], 'div-ad-google')
                .addService(googletag.pubads());
            googletag.pubads().enableSingleRequest();
            googletag.enableServices();
        });
    </script>
    <!-- ================================================= -->

    <style>
        /* (Aquí va TODO el CSS que ya tenías, sin cambios) */
        * { margin:0; padding:0; box-sizing:border-box; font-family:'Segoe UI', Roboto, sans-serif; }
        body { transition: background-color 0.5s ease; background-color: #f5f7fa; min-height:100vh; display:flex; flex-direction:column; }
        nav { position:sticky; top:0; z-index:100; background:rgba(255,255,255,0.78); backdrop-filter:blur(14px); padding:10px 28px; display:flex; flex-wrap:wrap; align-items:center; justify-content:center; gap:8px 24px; border-bottom:1px solid rgba(255,255,255,0.5); }
        nav .brand { display:flex; align-items:center; gap:10px; font-weight:700; font-size:1.3rem; color:#0a2b1e; margin-right:auto; }
        .logo-svg { width:34px; height:34px; background:#25D366; border-radius:50%; display:flex; align-items:center; justify-content:center; box-shadow:0 4px 10px rgba(37,211,102,0.25); }
        .logo-svg svg { width:22px; height:22px; fill:white; }
        nav a { text-decoration:none; color:#1e293b; font-weight:500; font-size:0.9rem; padding:6px 16px; border-radius:40px; transition:all 0.2s; display:inline-flex; align-items:center; gap:8px; }
        nav a i { font-size:1rem; color:#25D366; }
        nav a:hover { background:rgba(37,211,102,0.1); color:#0a2b1e; }
        .container { max-width:1100px; margin:0 auto; padding:32px 20px 60px; width:100%; flex:1; }
        .section { background:rgba(255,255,255,0.6); backdrop-filter:blur(8px); border-radius:40px; padding:40px 36px; margin-bottom:48px; box-shadow:0 16px 48px rgba(0,0,0,0.03); border:1px solid rgba(255,255,255,0.6); transition:transform 0.25s, box-shadow 0.25s; position:relative; overflow:hidden; }
        .section::before { content:''; position:absolute; top:-50%; right:-20%; width:300px; height:300px; background:radial-gradient(circle, rgba(37,211,102,0.04) 0%, transparent 70%); border-radius:50%; pointer-events:none; }
        .section:hover { transform:translateY(-4px); box-shadow:0 24px 60px rgba(0,0,0,0.06); }
        .section-header { display:flex; align-items:center; gap:18px; margin-bottom:20px; }
        .section-header .icon-circle { width:64px; height:64px; border-radius:50%; display:flex; align-items:center; justify-content:center; font-size:2rem; color:white; flex-shrink:0; box-shadow:0 8px 20px rgba(0,0,0,0.06); }
        .icon-whatsapp { background:linear-gradient(135deg, #25D366, #128C7E); }
        .icon-pdf { background:linear-gradient(135deg, #f44336, #b71c1c); }
        .icon-edad { background:linear-gradient(135deg, #FFB300, #F57C00); }
        .icon-google { background:linear-gradient(135deg, #4285F4, #0d47a1); }
        .section h2 { font-size:1.9rem; font-weight:600; color:#0b2a1e; margin:0; }
        .section p { color:#2d3e3a; font-size:1rem; line-height:1.6; margin-bottom:24px; }
        input[type="text"], input[type="number"], input[type="date"], input[type="file"] { width:100%; max-width:400px; padding:14px 20px; border:1.5px solid rgba(0,0,0,0.06); border-radius:60px; font-size:1rem; background:rgba(255,255,255,0.7); backdrop-filter:blur(4px); outline:none; transition:0.25s; margin-right:12px; margin-bottom:12px; color:#1a2e27; }
        input:focus { border-color:#25D366; box-shadow:0 0 0 4px rgba(37,211,102,0.12); background:white; }
        .btn { background:#25D366; border:none; padding:14px 32px; border-radius:60px; color:white; font-weight:600; font-size:1rem; cursor:pointer; transition:all 0.2s; display:inline-flex; align-items:center; gap:12px; box-shadow:0 6px 18px rgba(37,211,102,0.25); border:1px solid rgba(255,255,255,0.2); }
        .btn:hover { transform:scale(1.02); background:#1fa855; box-shadow:0 10px 28px rgba(37,211,102,0.35); }
        .btn-google { background:#4285F4; box-shadow:0 6px 18px rgba(66,133,244,0.3); }
        .btn-google:hover { background:#3367d6; }
        .flex-row { display:flex; flex-wrap:wrap; align-items:center; gap:12px; }
        .result-box { margin-top:28px; padding:22px 28px; background:rgba(255,255,255,0.6); border-radius:28px; border:1px solid rgba(255,255,255,0.7); word-break:break-all; }
        .result-box a { color:#1a7a44; font-weight:600; text-decoration:none; border-bottom:2px solid transparent; transition:0.15s; }
        .result-box a:hover { border-bottom-color:#25D366; }
        #qrcode { display:inline-block; background:white; padding:12px; border-radius:24px; box-shadow:0 8px 24px rgba(0,0,0,0.04); }
        #qrcode img { display:block; }
        .file-preview { margin:16px 0; max-width:100%; }
        .file-preview img { max-width:200px; max-height:200px; border-radius:20px; border:1px solid rgba(0,0,0,0.04); }
        .file-preview .text-content { background:rgba(255,255,255,0.5); padding:16px; border-radius:16px; white-space:pre-wrap; max-height:200px; overflow-y:auto; font-size:0.9rem; }
        .edad-resultado { font-size:1.4rem; font-weight:600; color:#0b2a1e; }
        .edad-resultado span { color:#25D366; }
        .section-icon-bg { position:absolute; right:20px; bottom:20px; font-size:6rem; opacity:0.06; pointer-events:none; }
        footer { text-align:center; padding:28px 20px; color:#5a6e68; font-size:0.9rem; border-top:1px solid rgba(255,255,255,0.3); background:rgba(255,255,255,0.2); backdrop-filter:blur(4px); margin-top:auto; }
        /* Contenedor de anuncio */
        .ad-container { margin: 20px 0 0 0; padding: 12px; background: rgba(255,255,255,0.4); border-radius: 20px; text-align: center; border: 1px dashed rgba(0,0,0,0.08); }
        .ad-container div { margin: 0 auto; }
        @media (max-width:640px) { nav { padding:10px 16px; gap:6px; } nav .brand { font-size:1rem; margin-right:0; width:100%; justify-content:center; margin-bottom:6px; } .section { padding:28px 18px; } .section h2 { font-size:1.5rem; } .section-header .icon-circle { width:50px; height:50px; font-size:1.5rem; } input { max-width:100%; } .btn { width:100%; justify-content:center; } .flex-row { flex-direction:column; align-items:stretch; } .section-icon-bg { font-size:4rem; } }
        html { scroll-behavior:smooth; }
        .bg-whatsapp { background:linear-gradient(145deg, #e6f7ee, #d4f0e0); }
        .bg-pdf { background:linear-gradient(145deg, #f0f4ff, #e3eaff); }
        .bg-edad { background:linear-gradient(145deg, #fdf6e3, #faeed6); }
        .bg-google { background:linear-gradient(145deg, #f0f8ff, #dceaf5); }
    </style>
</head>
<body>

<nav>
    <div class="brand">
        <span class="logo-svg">
            <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm1-13h-2v6l5.25 3.15L17 12.23l-4-2.37V7z"/>
            </svg>
        </span>
        ALBA HERRAMIENTAS
    </div>
    <a href="#whatsapp"><i class="fab fa-whatsapp"></i> WhatsApp</a>
    <a href="#pdf"><i class="fas fa-file-pdf"></i> PDF</a>
    <a href="#edad"><i class="fas fa-calendar-alt"></i> Edad</a>
    <a href="#google"><i class="fas fa-mobile-alt"></i> Buscar</a>
</nav>

<div class="container">

    <!-- ===== SECCIÓN WHATSAPP ===== -->
    <section id="whatsapp" class="section bg-whatsapp">
        <div class="section-icon-bg"><i class="fab fa-whatsapp"></i></div>
        <div class="section-header">
            <div class="icon-circle icon-whatsapp"><i class="fab fa-whatsapp"></i></div>
            <h2>Enlace y QR de WhatsApp</h2>
        </div>
        <p>Ingresa tu número y genera enlace + código QR.</p>
        <div class="flex-row">
            <input type="text" id="whatsappNumber" placeholder="Ej: 521234567890" value="521234567890">
            <button class="btn" id="generateWhatsAppBtn"><i class="fab fa-whatsapp"></i> Generar</button>
        </div>
        <div class="result-box" id="whatsappResult" style="display: none;">
            <p><i class="fas fa-link"></i> <strong>Enlace:</strong><br><a href="#" id="whatsappLink" target="_blank">Abrir chat</a></p>
            <p><i class="fas fa-qrcode"></i> <strong>Código QR:</strong></p>
            <div id="qrcode"></div>
            <!-- ANUNCIO WHATSAPP -->
            <div class="ad-container">
                <div id="div-ad-whatsapp" style="min-width:300px; min-height:250px;"></div>
            </div>
        </div>
    </section>

    <!-- ===== SECCIÓN PDF ===== -->
    <section id="pdf" class="section bg-pdf">
        <div class="section-icon-bg"><i class="fas fa-file-pdf"></i></div>
        <div class="section-header">
            <div class="icon-circle icon-pdf"><i class="fas fa-file-pdf"></i></div>
            <h2>Convertir a PDF</h2>
        </div>
        <p>Sube imagen o texto y conviértelo a PDF.</p>
        <div class="flex-row">
            <input type="file" id="fileInput" accept="image/*,text/plain,.txt">
            <button class="btn" id="convertToPdfBtn"><i class="fas fa-file-pdf"></i> Convertir a PDF</button>
        </div>
        <div class="file-preview" id="filePreview"></div>
        <div id="pdfResult" style="margin-top: 12px;"></div>
        <!-- ANUNCIO PDF -->
        <div class="ad-container" id="pdfAdContainer" style="display:none;">
            <div id="div-ad-pdf" style="min-width:300px; min-height:250px;"></div>
        </div>
    </section>

    <!-- ===== SECCIÓN EDAD ===== -->
    <section id="edad" class="section bg-edad">
        <div class="section-icon-bg"><i class="fas fa-calendar-alt"></i></div>
        <div class="section-header">
            <div class="icon-circle icon-edad"><i class="fas fa-calendar-alt"></i></div>
            <h2>Calculadora de edad</h2>
        </div>
        <p>Introduce tu fecha de nacimiento.</p>
        <div class="flex-row">
            <input type="date" id="birthdate" value="2000-01-01">
            <button class="btn" id="calcAgeBtn"><i class="fas fa-calculator"></i> Calcular edad</button>
        </div>
        <div class="result-box" id="ageResult">
            <div class="edad-resultado">Edad: <span id="ageYears">--</span> años, <span id="ageMonths">--</span> meses y <span id="ageDays">--</span> días</div>
            <!-- ANUNCIO EDAD -->
            <div class="ad-container">
                <div id="div-ad-edad" style="min-width:300px; min-height:250px;"></div>
            </div>
        </div>
    </section>

    <!-- ===== SECCIÓN GOOGLE ===== -->
    <section id="google" class="section bg-google">
        <div class="section-icon-bg"><i class="fas fa-mobile-alt"></i></div>
        <div class="section-header">
            <div class="icon-circle icon-google"><i class="fas fa-search-location"></i></div>
            <h2>Buscar mi teléfono</h2>
        </div>
        <p>Localiza tu celular con la herramienta oficial de Google.</p>
        <a href="https://www.google.com/url?q=https://myaccount.google.com/intro/find-your-phone%3Fhl%3Des&sa=U&sqi=2&ved=2ahUKEwi84OyajveVAxX61skDHX9QA0YQFnoECA8QAQ&usg=AOvVaw1kUmPKE-CKfyXMnxG3R7Qh"
        target="_blank" rel="noopener noreferrer" class="btn btn-google" id="googleFindBtn" style="text-decoration:none; display:inline-flex;">
        <i class="fas fa-search-location"></i> Buscar mi teléfono
    </a>
    <!-- ANUNCIO GOOGLE -->
    <div class="ad-container" id="googleAdContainer" style="display:none;">
        <div id="div-ad-google" style="min-width:300px; min-height:250px;"></div>
    </div>
</section>

</div>

<footer>
    <i class="fab fa-whatsapp" style="color:#25D366;"></i> · ALBA HERRAMIENTAS · <i class="fas fa-heart" style="color:#25D366;"></i> · Anuncios por función
</footer>

<script>
    (function() {
        'use strict';

        // ---- CAMBIO DE COLOR EN SCROLL ----
        const colors = ['#f5f7fa','#e8f5e9','#e3f2fd','#fff8e1','#f3e5f5'];
        function updateBackground() {
            let scrollY = window.scrollY || window.pageYOffset;
            const docHeight = document.documentElement.scrollHeight - window.innerHeight;
            if (docHeight <= 0) return;
            const progress = Math.min(scrollY / docHeight, 1);
            const index = Math.floor(progress * (colors.length - 1));
            const nextIndex = Math.min(index + 1, colors.length - 1);
            const frac = (progress * (colors.length - 1)) - index;
            const color1 = colors[index], color2 = colors[nextIndex];
            document.body.style.background = `linear-gradient(135deg, ${color1} 0%, ${color2} 100%)`;
        }
        window.addEventListener('scroll', updateBackground);
        window.addEventListener('resize', updateBackground);
        setTimeout(updateBackground, 50);

        // ---- FUNCIÓN PARA REFRESCAR ANUNCIOS (GPT) ----
        function refreshAds(slot) {
            if (window.googletag && window.googletag.pubads) {
                window.googletag.cmd.push(function() {
                    window.googletag.pubads().refresh([slot]);
                });
            }
        }

        // ============================================================
        // 1. WHATSAPP
        // ============================================================
        const whatsappInput = document.getElementById('whatsappNumber');
        const generateBtn = document.getElementById('generateWhatsAppBtn');
        const whatsappResult = document.getElementById('whatsappResult');
        const whatsappLink = document.getElementById('whatsappLink');
        const qrContainer = document.getElementById('qrcode');

        function generateWhatsApp() {
            let number = whatsappInput.value.trim().replace(/\D/g, '');
            if (number.length < 8) { alert('Número inválido.'); return; }
            const url = `https://wa.me/${number}`;
            whatsappLink.href = url;
            whatsappLink.textContent = url;
            qrContainer.innerHTML = '';
            new QRCode(qrContainer, { text: url, width: 180, height: 180, colorDark: '#0b2a1e', colorLight: '#ffffff', correctLevel: QRCode.CorrectLevel.H });
            whatsappResult.style.display = 'block';
            // Refrescar anuncio de WhatsApp
            refreshAds(window.adSlotWhatsapp);
        }
        generateBtn.addEventListener('click', generateWhatsApp);
        whatsappInput.addEventListener('keyup', (e) => { if (e.key === 'Enter') generateWhatsApp(); });

        // ============================================================
        // 2. PDF
        // ============================================================
        const fileInput = document.getElementById('fileInput');
        const convertBtn = document.getElementById('convertToPdfBtn');
        const filePreview = document.getElementById('filePreview');
        const pdfResult = document.getElementById('pdfResult');
        const pdfAdContainer = document.getElementById('pdfAdContainer');
        let currentFileData = null;

        fileInput.addEventListener('change', function(e) {
            const file = this.files[0];
            if (!file) { filePreview.innerHTML = ''; currentFileData = null; pdfAdContainer.style.display = 'none'; return; }
            const reader = new FileReader();
            reader.onload = function(ev) {
                const content = ev.target.result;
                currentFileData = { file, content };
                let previewHtml = '';
                if (file.type.startsWith('image/')) {
                    previewHtml = `<img src="${content}" alt="Vista previa">`;
                } else if (file.type === 'text/plain' || file.name.endsWith('.txt')) {
                    const text = atob(content.split(',')[1] || content);
                    previewHtml = `<div class="text-content">${escapeHtml(text.substring(0, 3000))}${text.length > 3000 ? '…' : ''}</div>`;
                } else {
                    previewHtml = `<p>Archivo: <strong>${file.name}</strong> (${(file.size/1024).toFixed(1)} KB)</p>`;
                }
                filePreview.innerHTML = previewHtml;
                pdfAdContainer.style.display = 'block';
                refreshAds(window.adSlotPdf); // mostrar anuncio al subir
            };
            reader.readAsDataURL(file);
        });

        function escapeHtml(str) {
            const div = document.createElement('div');
            div.textContent = str;
            return div.innerHTML;
        }

        convertBtn.addEventListener('click', function() {
            if (!currentFileData) { alert('Sube un archivo primero.'); return; }
            const { file, content } = currentFileData;
            const tempDiv = document.createElement('div');
            tempDiv.style.padding = '20px';
            tempDiv.style.fontFamily = 'Segoe UI, sans-serif';
            tempDiv.style.background = 'white';
            tempDiv.style.color = '#0b2a1e';
            if (file.type.startsWith('image/')) {
                tempDiv.innerHTML = `<img src="${content}" style="max-width:100%; height:auto;">`;
            } else if (file.type === 'text/plain' || file.name.endsWith('.txt')) {
                const text = atob(content.split(',')[1] || content);
                tempDiv.innerHTML = `<pre style="white-space:pre-wrap;font-size:14px;">${escapeHtml(text)}</pre>`;
            } else {
                tempDiv.innerHTML = `<p>Contenido: ${file.name} (${(file.size/1024).toFixed(1)} KB)</p>`;
            }
            tempDiv.style.position = 'fixed';
            tempDiv.style.left = '-9999px';
            tempDiv.style.top = '0';
            document.body.appendChild(tempDiv);

            const opt = {
                margin: 0.5,
                filename: `${file.name.replace(/\.[^.]+$/, '')}.pdf`,
                image: { type: 'jpeg', quality: 0.98 },
                html2canvas: { scale: 2, useCORS: true },
                jsPDF: { unit: 'in', format: 'a4', orientation: 'portrait' }
            };
            html2pdf().set(opt).from(tempDiv).save().then(() => {
                pdfResult.innerHTML = `<p style="color:#1a7a44;"><i class="fas fa-check-circle"></i> PDF generado.</p>`;
                document.body.removeChild(tempDiv);
                // Refrescar anuncio de PDF al convertir
                refreshAds(window.adSlotPdf);
            }).catch(err => {
                pdfResult.innerHTML = `<p style="color:#b00020;"><i class="fas fa-exclamation-circle"></i> Error: ${err.message}</p>`;
                document.body.removeChild(tempDiv);
            });
        });

        // ============================================================
        // 3. EDAD
        // ============================================================
        const birthdateInput = document.getElementById('birthdate');
        const calcAgeBtn = document.getElementById('calcAgeBtn');
        const ageYears = document.getElementById('ageYears');
        const ageMonths = document.getElementById('ageMonths');
        const ageDays = document.getElementById('ageDays');

        function calculateAge() {
            const birthDate = new Date(birthdateInput.value);
            if (isNaN(birthDate.getTime())) { alert('Fecha inválida.'); return; }
            const now = new Date();
            let years = now.getFullYear() - birthDate.getFullYear();
            let months = now.getMonth() - birthDate.getMonth();
            let days = now.getDate() - birthDate.getDate();
            if (days < 0) { months--; const prevMonthDate = new Date(now.getFullYear(), now.getMonth(), 0); days += prevMonthDate.getDate(); }
            if (months < 0) { years--; months += 12; }
            ageYears.textContent = years;
            ageMonths.textContent = months;
            ageDays.textContent = days;
            // Refrescar anuncio de Edad
            refreshAds(window.adSlotEdad);
        }
        calcAgeBtn.addEventListener('click', calculateAge);
        birthdateInput.addEventListener('keyup', (e) => { if (e.key === 'Enter') calculateAge(); });
        setTimeout(calculateAge, 100);

        // ============================================================
        // 4. GOOGLE (Buscar teléfono)
        // ============================================================
        const googleBtn = document.getElementById('googleFindBtn');
        const googleAdContainer = document.getElementById('googleAdContainer');
        googleBtn.addEventListener('click', function() {
            // Mostrar el contenedor de anuncio y refrescar
            googleAdContainer.style.display = 'block';
            refreshAds(window.adSlotGoogle);
        });

        // ============================================================
        // INICIALIZAR WHATSAPP Y MOSTRAR ANUNCIO
        // ============================================================
        setTimeout(() => {
            generateWhatsApp();
            // También forzamos el anuncio de edad al cargar
            setTimeout(() => refreshAds(window.adSlotEdad), 500);
        }, 300);

    })();
</script>
</body>
</html>