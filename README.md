[codigo.txt](https://github.com/user-attachments/files/30951395/codigo.txt)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spelling Bee - Colegio Mis Monachos</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        bee: {
                            yellow: '#FFC800',
                            gold: '#E5A900',
                            dark: '#1E1E24',
                            amber: '#FFA000',
                            light: '#FFF9E6',
                            accent: '#FF7A00'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Fredoka', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        .gradient-bee {
            background: linear-gradient(135deg, #FFC800 0%, #FF9100 100%);
        }
        .pattern-bg {
            background-color: #fffdf5;
            background-image: radial-gradient(#ffe58f 1.5px, transparent 1.5px);
            background-size: 24px 24px;
        }
        .tab-active {
            border-bottom: 4px solid #1E1E24;
            color: #1E1E24;
            font-weight: 700;
            background-color: #FFC800;
        }
    </style>
</head>
<body class="pattern-bg text-slate-800 font-sans min-h-screen flex flex-col">

    <!-- Header Banner -->
    <header class="gradient-bee text-slate-900 shadow-lg sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
            <div class="flex flex-col md:flex-row items-center justify-between gap-4">
                <div class="flex items-center space-x-3 text-center md:text-left">
                    <img src="https://i.ibb.co/sdjSZxgc/Image-1.png" alt="Logo Colegio Mis Monachos" class="w-12 h-12 object-cover rounded-2xl shadow-md border-2 border-slate-900/20 bg-slate-900" onerror="this.onerror=null; this.outerHTML='<div class=\'bg-slate-900 text-yellow-400 p-3 rounded-2xl shadow-inner text-2xl font-bold\'><i class=\'fa-solid fa-bee\'></i></div>';">
                    <div>
                        <span class="bg-slate-900/10 text-slate-900 text-xs uppercase px-2.5 py-0.5 rounded-full font-bold tracking-wider">Neiva, Huila</span>
                        <h1 class="text-2xl sm:text-3xl font-heading font-black tracking-tight leading-none text-slate-900">
                            PROYECTO SPELLING BEE
                        </h1>
                        <p class="text-sm font-semibold text-slate-800">COLEGIO MIS MONACHOS</p>
                    </div>
                </div>
                <div class="flex items-center gap-3">
                    <a href="#inscripciones" onclick="switchTab('inscripciones')" class="bg-slate-900 hover:bg-slate-800 text-yellow-400 font-bold px-5 py-2.5 rounded-xl shadow-md hover:shadow-lg transition flex items-center gap-2 transform hover:-translate-y-0.5 text-sm">
                        <i class="fa-solid fa-paper-plane"></i>
                        <span>Inscribir Colegio</span>
                    </a>
                </div>
            </div>
        </div>

        <!-- Navigation Bar -->
        <nav class="bg-slate-900 text-white shadow-inner overflow-x-auto">
            <div class="max-w-7xl mx-auto flex space-x-1 px-4 min-w-max">
                <button onclick="switchTab('inicio')" id="tab-inicio" class="tab-btn px-4 py-3 text-sm font-medium flex items-center gap-2 hover:bg-slate-800 transition rounded-t-lg">
                    <i class="fa-solid fa-house"></i> Inicio
                </button>
                <button onclick="switchTab('reglas')" id="tab-reglas" class="tab-btn px-4 py-3 text-sm font-medium flex items-center gap-2 hover:bg-slate-800 transition rounded-t-lg">
                    <i class="fa-solid fa-scroll"></i> Reglas del Concurso
                </button>
                <button onclick="switchTab('catA')" id="tab-catA" class="tab-btn px-4 py-3 text-sm font-medium flex items-center gap-2 hover:bg-slate-800 transition rounded-t-lg">
                    <i class="fa-solid fa-child"></i> Palabras Cat. A (1º-2º)
                </button>
                <button onclick="switchTab('catB')" id="tab-catB" class="tab-btn px-4 py-3 text-sm font-medium flex items-center gap-2 hover:bg-slate-800 transition rounded-t-lg">
                    <i class="fa-solid fa-graduation-cap"></i> Palabras Cat. B (3º-5º)
                </button>
                <button onclick="switchTab('audio')" id="tab-audio" class="tab-btn px-4 py-3 text-sm font-medium flex items-center gap-2 hover:bg-slate-800 transition rounded-t-lg">
                    <i class="fa-solid fa-volume-high"></i> Pronunciación Audio
                </button>
                <button onclick="switchTab('cronograma')" id="tab-cronograma" class="tab-btn px-4 py-3 text-sm font-medium flex items-center gap-2 hover:bg-slate-800 transition rounded-t-lg">
                    <i class="fa-solid fa-calendar-days"></i> Cronograma & Premios
                </button>
                <button onclick="switchTab('inscripciones')" id="tab-inscripciones" class="tab-btn px-4 py-3 text-sm font-medium flex items-center gap-2 hover:bg-slate-800 transition rounded-t-lg">
                    <i class="fa-solid fa-school"></i> Inscripción Colegios
                </button>
            </div>
        </nav>
    </header>

    <!-- Main Content Area -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex-grow w-full">

        <!-- SECTION 1: INICIO -->
        <section id="sec-inicio" class="tab-content block space-y-8">
            <!-- Hero Banner Intro with 9:16 Video Player -->
            <div class="bg-gradient-to-r from-amber-500 to-yellow-400 rounded-3xl p-6 md:p-10 shadow-xl text-slate-900 relative overflow-hidden">
                <div class="relative z-10 grid lg:grid-cols-12 gap-8 items-center">
                    
                    <!-- Text Info Column -->
                    <div class="lg:col-span-7 space-y-4">
                        <span class="bg-slate-900 text-yellow-300 text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider inline-block">
                            Presentado por: Oscar Carvajal Muñoz
                        </span>
                        <h2 class="text-3xl md:text-5xl font-heading font-extrabold tracking-tight">
                            Concurso Intercolegial de Deletreo en Inglés 🐝
                        </h2>
                        <p class="text-base md:text-xl font-medium text-slate-900/90">
                            Una estrategia lúdico-pedagógica para fortalecer la competencia ortográfica, auditiva y oral en nuestros estudiantes de primaria.
                        </p>
                        <div class="flex flex-wrap gap-4 pt-2">
                            <button onclick="switchTab('inscripciones')" class="bg-slate-900 hover:bg-slate-800 text-white font-bold px-6 py-3 rounded-2xl shadow-lg hover:shadow-xl transition flex items-center gap-2">
                                <i class="fa-solid fa-pen-to-square"></i> Inscribir Mi Colegio
                            </button>
                            <button onclick="switchTab('reglas')" class="bg-white/90 hover:bg-white text-slate-900 font-bold px-6 py-3 rounded-2xl shadow transition flex items-center gap-2">
                                <i class="fa-solid fa-book-open"></i> Ver Reglamento
                            </button>
                        </div>
                    </div>

                    <!-- 9:16 Vertical Video Container Column -->
                    <div class="lg:col-span-5 flex justify-center">
                        <div class="w-full max-w-[280px] sm:max-w-[320px] bg-slate-900 rounded-[2.5rem] p-3 shadow-2xl border-4 border-slate-900 ring-4 ring-yellow-300/40 relative">
                            <!-- Notch / Speaker header detail -->
                            <div class="w-24 h-4 bg-slate-900 rounded-b-xl mx-auto mb-2 flex justify-center items-center gap-1">
                                <div class="w-2 h-2 rounded-full bg-slate-700"></div>
                                <div class="w-8 h-1 rounded-full bg-slate-700"></div>
                            </div>
                            
                            <!-- 9:16 Video Screen -->
                            <div class="relative aspect-[9/16] bg-slate-800 rounded-[2rem] overflow-hidden flex flex-col justify-center items-center text-center p-4 group">
                                
                                <!-- Video Element Placeholder (Sustituye 'src' con la URL de tu video) -->
                                <video id="promo-video" class="w-full h-full object-cover hidden" controls playsinline>
                                    <source src="" type="video/mp4">
                                    Tu navegador no soporta el formato de video.
                                </video>

                                <!-- Interactive Placeholder Overlay when video is not set -->
                                <div id="video-placeholder-ui" class="flex flex-col items-center justify-center space-y-3 z-10">
                                    <div class="w-16 h-16 rounded-full bg-yellow-400 text-slate-900 flex items-center justify-center text-2xl font-bold shadow-lg transform group-hover:scale-110 transition duration-300">
                                        <i class="fa-solid fa-play ml-1"></i>
                                    </div>
                                    <span class="bg-slate-900/80 text-yellow-300 text-xs font-bold px-3 py-1 rounded-full border border-yellow-400/30">
                                        Formato 9:16 (Vertical)
                                    </span>
                                    <p class="text-xs text-slate-300 px-4 font-medium leading-snug">
                                        Espacio listo para subir tu video promocional o Reel del evento
                                    </p>
                                    <button onclick="document.getElementById('video-file-input').click()" class="mt-2 text-[11px] bg-yellow-400 hover:bg-yellow-300 text-slate-900 font-bold px-3 py-1.5 rounded-xl transition flex items-center gap-1">
                                        <i class="fa-solid fa-upload"></i> Probar video local
                                    </button>
                                </div>

                                <!-- Background decorative gradient -->
                                <div class="absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-900/60 to-slate-800 pointer-events-none"></div>
                            </div>
                            
                            <!-- Hidden input for quick testing -->
                            <input type="file" id="video-file-input" accept="video/*" class="hidden" onchange="previewUploadedVideo(event)">
                        </div>
                    </div>

                </div>
                <div class="absolute -right-8 -bottom-8 opacity-10 text-slate-900 text-9xl pointer-events-none hidden lg:block">
                    <i class="fa-solid fa-bee"></i>
                </div>
            </div>

            <!-- Intro Grid -->
            <div class="grid md:grid-cols-2 gap-6">
                <!-- Introduccion Card -->
                <div class="bg-white p-6 md:p-8 rounded-3xl shadow-sm border border-slate-200">
                    <div class="w-12 h-12 bg-amber-100 text-amber-600 rounded-2xl flex items-center justify-center text-xl font-bold mb-4">
                        <i class="fa-solid fa-lightbulb"></i>
                    </div>
                    <h3 class="text-xl font-heading font-bold text-slate-900 mb-3">Introducción</h3>
                    <p class="text-slate-600 leading-relaxed text-sm md:text-base">
                        El aprendizaje del idioma inglés se ha convertido en una herramienta indispensable en el contexto educativo global. En el colegio <strong>MIS MONACHOS</strong> de Neiva, Huila, se reconoce la importancia de fortalecer las habilidades lingüísticas de los estudiantes desde los primeros grados. En este sentido, se propone la implementación del proyecto <strong>Spelling Bee</strong>, un concurso de deletreo en inglés que promueve el desarrollo de la competencia ortográfica, auditiva y oral del idioma, incentivando además la sana competencia, el trabajo en equipo y la confianza en sí mismos.
                    </p>
                </div>

                <!-- Justificacion Card -->
                <div class="bg-white p-6 md:p-8 rounded-3xl shadow-sm border border-slate-200">
                    <div class="w-12 h-12 bg-yellow-100 text-yellow-700 rounded-2xl flex items-center justify-center text-xl font-bold mb-4">
                        <i class="fa-solid fa-bullseye"></i>
                    </div>
                    <h3 class="text-xl font-heading font-bold text-slate-900 mb-3">Justificación</h3>
                    <p class="text-slate-600 leading-relaxed text-sm md:text-base">
                        El proyecto Spelling Bee surge como una estrategia lúdico-pedagógica para motivar el aprendizaje del inglés en los estudiantes de primaria. A través de este concurso se busca enriquecer el vocabulario, mejorar la pronunciación, fomentar el interés por el idioma extranjero y fortalecer el proceso de enseñanza-aprendizaje desde un enfoque participativo. Además, se promueve la exposición oral de los estudiantes en un segundo idioma, favoreciendo su desarrollo cognitivo y comunicativo.
                    </p>
                </div>
            </div>

            <!-- Objetivos -->
            <div class="bg-white p-6 md:p-8 rounded-3xl shadow-sm border border-slate-200">
                <h3 class="text-2xl font-heading font-bold text-slate-900 mb-6 flex items-center gap-3">
                    <i class="fa-solid fa-flag-checkered text-amber-500"></i> Objetivos del Proyecto
                </h3>
                <div class="grid md:grid-cols-2 gap-6">
                    <div class="bg-amber-50/70 p-5 rounded-2xl border border-amber-200">
                        <h4 class="font-bold text-amber-900 mb-2 flex items-center gap-2">
                            <i class="fa-solid fa-star text-amber-600"></i> Objetivo General
                        </h4>
                        <p class="text-slate-700 text-sm leading-relaxed">
                            Desarrollar competencias lingüísticas en inglés mediante la implementación de un concurso de deletreo (Spelling Bee) dirigido a estudiantes de los grados 1º a 5º.
                        </p>
                    </div>
                    <div class="bg-slate-50 p-5 rounded-2xl border border-slate-200">
                        <h4 class="font-bold text-slate-900 mb-2 flex items-center gap-2">
                            <i class="fa-solid fa-list-check text-slate-600"></i> Objetivos Específicos
                        </h4>
                        <ul class="space-y-2 text-sm text-slate-600 list-disc list-inside">
                            <li>Promover la práctica del deletreo en inglés de manera lúdica y motivadora.</li>
                            <li>Fomentar el aprendizaje del vocabulario en inglés correspondiente al nivel académico de los estudiantes.</li>
                            <li>Estimular la seguridad y expresión oral en público.</li>
                            <li>Incentivar la sana competencia y el trabajo colaborativo.</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: REGLAS DEL CONCURSO -->
        <section id="sec-reglas" class="tab-content hidden space-y-8">
            <div class="bg-slate-900 text-white rounded-3xl p-6 md:p-8 shadow-xl">
                <h2 class="text-3xl font-heading font-bold text-yellow-400 mb-2">Reglas Generales del Concurso</h2>
                <p class="text-slate-300 text-sm md:text-base">
                    Estructura del concurso por categorías y metodología oficial de evaluación.
                </p>
            </div>

            <!-- Categorías Breakdown -->
            <div class="grid lg:grid-cols-2 gap-8">
                <!-- CATEGORIA A -->
                <div class="bg-white rounded-3xl p-6 md:p-8 border-2 border-amber-300 shadow-md flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <span class="bg-amber-100 text-amber-800 text-xs font-bold px-3 py-1 rounded-full uppercase">Categoría A</span>
                            <span class="text-slate-500 text-sm font-semibold"><i class="fa-solid fa-user-graduate"></i> 1º y 2º Grado</span>
                        </div>
                        <h3 class="text-2xl font-heading font-bold text-slate-900 mb-4">Etapas Categoría A</h3>
                        
                        <div class="space-y-4">
                            <!-- Fase 1 -->
                            <div class="p-4 bg-amber-50/60 rounded-2xl border border-amber-100">
                                <h4 class="font-bold text-amber-900 text-sm flex items-center gap-2">
                                    <span class="bg-amber-400 text-slate-900 w-6 h-6 rounded-full inline-flex items-center justify-center text-xs">1</span>
                                    FASE 1: Equipos & Deletreo con Imagen
                                </h4>
                                <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                    Todos los participantes de los colegios serán divididos en 5 grupos (números iguales por grupo). Saldrán a concursar en la primera etapa para obtener puntos para sus equipos. Los estudiantes observarán en pantalla una imagen que representa una de las palabras del listado. Cada estudiante participante tendrá una abeja en su mano y si sabe la respuesta la levantará y podrá deletrear la palabra correspondiente. Pasan a la siguiente ronda los <strong>dos equipos con mayor número de palabras/puntos</strong>.
                                </p>
                            </div>

                            <!-- Fase 2 -->
                            <div class="p-4 bg-slate-50 rounded-2xl border border-slate-200">
                                <h4 class="font-bold text-slate-900 text-sm flex items-center gap-2">
                                    <span class="bg-slate-300 text-slate-800 w-6 h-6 rounded-full inline-flex items-center justify-center text-xs">2</span>
                                    FASE 2: Individual Método SANDWICH
                                </h4>
                                <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                    Los estudiantes que avanzan a esta fase participarán de manera individual. Cada estudiante tendrá 2 palabras que el jurado le dirá y deberá deletrearlas bajo el <strong>método SANDWICH</strong> (Decir la palabra, deletrear la palabra y volver a decir la palabra).
                                </p>
                                <p class="text-xs font-semibold text-amber-700 mt-2 bg-amber-100/50 p-2 rounded-lg">
                                    <i class="fa-solid fa-triangle-exclamation"></i> Importante: Los jurados tendrán en cuenta la pronunciación correcta, el deletreo correcto y la metodología SANDWICH.
                                </p>
                            </div>

                            <!-- Fase Final -->
                            <div class="p-4 bg-yellow-100/80 rounded-2xl border border-yellow-300">
                                <h4 class="font-bold text-yellow-900 text-sm flex items-center gap-2">
                                    <i class="fa-solid fa-trophy text-amber-600"></i> FASE FINAL
                                </h4>
                                <p class="text-xs text-slate-700 mt-2 leading-relaxed">
                                    Cada estudiante tendrá 3 palabras que el jurado le dirá y deberá deletrearlas bajo el método SANDWICH. Ganará el concurso el estudiante con menos errores en esta fase y será elegido por el jurado.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- CATEGORIA B -->
                <div class="bg-white rounded-3xl p-6 md:p-8 border-2 border-slate-800 shadow-md flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-6">
                            <span class="bg-slate-900 text-yellow-400 text-xs font-bold px-3 py-1 rounded-full uppercase">Categoría B</span>
                            <span class="text-slate-500 text-sm font-semibold"><i class="fa-solid fa-user-graduate"></i> 3º, 4º y 5º Grado</span>
                        </div>
                        <h3 class="text-2xl font-heading font-bold text-slate-900 mb-4">Etapas Categoría B</h3>
                        
                        <div class="space-y-4">
                            <!-- Fase 1 -->
                            <div class="p-4 bg-slate-50 rounded-2xl border border-slate-200">
                                <h4 class="font-bold text-slate-900 text-sm flex items-center gap-2">
                                    <span class="bg-slate-800 text-white w-6 h-6 rounded-full inline-flex items-center justify-center text-xs">1</span>
                                    FASE 1: Sopa de Letras en Equipo
                                </h4>
                                <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                    Divididos en 5 grupos iguales. A cada grupo se le dará una sopa de letras diferente con las palabras del listado. En trabajo en equipo deberán encontrar la totalidad de las palabras asignadas. Avanzan a la siguiente fase los <strong>3 primeros equipos</strong> en encontrar las palabras correctamente.
                                </p>
                            </div>

                            <!-- Fase 2 -->
                            <div class="p-4 bg-slate-50 rounded-2xl border border-slate-200">
                                <h4 class="font-bold text-slate-900 text-sm flex items-center gap-2">
                                    <span class="bg-slate-800 text-white w-6 h-6 rounded-full inline-flex items-center justify-center text-xs">2</span>
                                    FASE 2: Deletreo SANDWICH Individual
                                </h4>
                                <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                    Participación individual. 2 palabras dictadas por el jurado bajo el método SANDWICH. El jurado evaluará pronunciación, deletreo y estructura SANDWICH.
                                </p>
                            </div>

                            <!-- Fase 3 -->
                            <div class="p-4 bg-slate-50 rounded-2xl border border-slate-200">
                                <h4 class="font-bold text-slate-900 text-sm flex items-center gap-2">
                                    <span class="bg-slate-800 text-white w-6 h-6 rounded-full inline-flex items-center justify-center text-xs">3</span>
                                    FASE 3: Oraciones Digitales (KAHOOT)
                                </h4>
                                <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                    Empleo de palabras en oraciones reales. A través de KAHOOT, completarán oraciones con la palabra adecuada. La herramienta califica velocidad y exactitud. Pasarán a la fase final los <strong>3 estudiantes con mejor resultado</strong>.
                                </p>
                            </div>

                            <!-- Fase Final -->
                            <div class="p-4 bg-yellow-100/80 rounded-2xl border border-yellow-300">
                                <h4 class="font-bold text-yellow-900 text-sm flex items-center gap-2">
                                    <i class="fa-solid fa-trophy text-amber-600"></i> FASE FINAL
                                </h4>
                                <p class="text-xs text-slate-700 mt-2 leading-relaxed">
                                    Cada estudiante tendrá 4 palabras: deletreará 2 palabras dictadas por el jurado (método SANDWICH) y para las otras 2 palabras, el jurado las deletreará y el estudiante deberá pronunciar la palabra correcta.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- CONSIDERACIONES IMPORTANTES -->
            <div class="bg-gradient-to-br from-amber-500 to-yellow-500 text-slate-900 rounded-3xl p-6 md:p-8 shadow-md">
                <h3 class="text-2xl font-heading font-bold mb-4 flex items-center gap-3">
                    <i class="fa-solid fa-triangle-exclamation"></i> CONSIDERACIONES IMPORTANTES
                </h3>
                <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4 text-sm font-medium">
                    <div class="bg-white/90 p-4 rounded-2xl shadow-sm">
                        <span class="text-amber-700 font-bold block mb-1">Repetición</span>
                        El estudiante podrá solicitar que se repita la palabra <strong>SOLO UNA VEZ</strong>.
                    </div>
                    <div class="bg-white/90 p-4 rounded-2xl shadow-sm">
                        <span class="text-amber-700 font-bold block mb-1">Método SANDWICH</span>
                        Pronunciar la palabra ➔ Deletrear la palabra ➔ Volver a pronunciar la palabra.
                    </div>
                    <div class="bg-white/90 p-4 rounded-2xl shadow-sm">
                        <span class="text-amber-700 font-bold block mb-1">Tiempo Límite</span>
                        En la etapa de SPELLING cada estudiante tendrá <strong>15 segundos</strong> para responder.
                    </div>
                    <div class="bg-white/90 p-4 rounded-2xl shadow-sm">
                        <span class="text-amber-700 font-bold block mb-1">Criterio Ganador</span>
                        El estudiante que cometa menos errores en la ronda final será el ganador.
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 3: PALABRAS CATEGORIA A -->
        <section id="sec-catA" class="tab-content hidden space-y-6">
            <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 bg-white p-6 rounded-3xl border border-slate-200 shadow-sm">
                <div>
                    <span class="bg-amber-100 text-amber-800 text-xs font-bold px-3 py-1 rounded-full uppercase">Grados 1º y 2º</span>
                    <h2 class="text-3xl font-heading font-bold text-slate-900 mt-1">Listado Categoría A (50 palabras)</h2>
                    <p class="text-sm text-slate-500">Haz clic en el icono de audio para escuchar la pronunciación en inglés.</p>
                </div>
                <div class="w-full sm:w-72">
                    <div class="relative">
                        <input type="text" id="search-catA" onkeyup="filterWords('catA')" placeholder="Buscar palabra..." class="w-full pl-10 pr-4 py-2.5 bg-slate-100 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-amber-400">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-3.5 text-slate-400"></i>
                    </div>
                </div>
            </div>

            <!-- Grid Words Cat A -->
            <div id="grid-catA" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-3">
                <!-- JS dynamic generation -->
            </div>
        </section>

        <!-- SECTION 4: PALABRAS CATEGORIA B -->
        <section id="sec-catB" class="tab-content hidden space-y-6">
            <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 bg-white p-6 rounded-3xl border border-slate-200 shadow-sm">
                <div>
                    <span class="bg-slate-900 text-yellow-400 text-xs font-bold px-3 py-1 rounded-full uppercase">Grados 3º, 4º y 5º</span>
                    <h2 class="text-3xl font-heading font-bold text-slate-900 mt-1">Listado Categoría B (85 palabras)</h2>
                    <p class="text-sm text-slate-500">Haz clic en el icono de audio para escuchar la pronunciación en inglés.</p>
                </div>
                <div class="w-full sm:w-72">
                    <div class="relative">
                        <input type="text" id="search-catB" onkeyup="filterWords('catB')" placeholder="Buscar palabra..." class="w-full pl-10 pr-4 py-2.5 bg-slate-100 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-amber-400">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-3.5 text-slate-400"></i>
                    </div>
                </div>
            </div>

            <!-- Grid Words Cat B -->
            <div id="grid-catB" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-3">
                <!-- JS dynamic generation -->
            </div>
        </section>

        <!-- SECTION 5: PRONUNCIACION & AUDIO INTERACTIVO -->
        <section id="sec-audio" class="tab-content hidden space-y-8">
            <div class="bg-gradient-to-r from-slate-900 via-slate-800 to-amber-900 text-white p-8 rounded-3xl shadow-xl text-center space-y-4">
                <span class="bg-amber-400 text-slate-900 text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wide">Módulo Práctico</span>
                <h2 class="text-3xl sm:text-4xl font-heading font-black text-yellow-400">Herramienta de Pronunciación & Deletreo</h2>
                <p class="max-w-2xl mx-auto text-slate-300 text-sm sm:text-base">
                    Practica la pronunciación exacta de cualquier palabra del concurso y aprende a aplicar correctamente la regla del método <strong>SANDWICH</strong>.
                </p>
            </div>

            <!-- Interactive Practice Player -->
            <div class="max-w-2xl mx-auto bg-white p-8 rounded-3xl border border-slate-200 shadow-lg text-center space-y-6">
                <div class="space-y-2">
                    <label class="block text-xs font-bold uppercase text-slate-400 tracking-wider">Selecciona una Categoría y Palabra</label>
                    <div class="flex gap-2">
                        <select id="practice-cat" onchange="updatePracticeWords()" class="p-3 bg-slate-100 rounded-xl text-sm font-medium border-0 focus:ring-2 focus:ring-amber-400">
                            <option value="A">Categoría A (1º y 2º)</option>
                            <option value="B">Categoría B (3º, 4º y 5º)</option>
                        </select>
                        <select id="practice-word" class="p-3 bg-slate-100 rounded-xl text-sm font-medium border-0 focus:ring-2 focus:ring-amber-400 flex-grow">
                            <!-- JS filled -->
                        </select>
                    </div>
                </div>

                <div class="py-6 bg-amber-50 rounded-2xl border border-amber-200 space-y-3">
                    <div id="display-word" class="text-4xl sm:text-5xl font-heading font-black text-slate-900 capitalize tracking-wide">
                        ---
                    </div>
                    <div id="display-spelling" class="text-lg font-mono font-bold text-amber-700 tracking-widest uppercase">
                        - - -
                    </div>
                </div>

                <!-- Controls -->
                <div class="flex flex-wrap justify-center gap-4">
                    <button onclick="playAudioCurrentWord()" class="bg-amber-400 hover:bg-amber-500 text-slate-900 font-bold px-6 py-3 rounded-xl shadow-md transition flex items-center gap-2">
                        <i class="fa-solid fa-volume-high text-lg"></i> Pronunciar Palabra
                    </button>
                    <button onclick="playSandwichMethod()" class="bg-slate-900 hover:bg-slate-800 text-yellow-400 font-bold px-6 py-3 rounded-xl shadow-md transition flex items-center gap-2">
                        <i class="fa-solid fa-layer-group"></i> Simular Método SANDWICH
                    </button>
                </div>

                <div class="text-left bg-slate-50 p-4 rounded-xl border border-slate-200 text-xs text-slate-600 space-y-1">
                    <div class="font-bold text-slate-800 mb-1"><i class="fa-solid fa-info-circle text-amber-500"></i> ¿Cómo funciona el Método SANDWICH?</div>
                    <p>1. Pronuncias la palabra (ej: "Cat")</p>
                    <p>2. Deletreas letra por letra en inglés (ej: "C - A - T")</p>
                    <p>3. Vuelves a pronunciar la palabra (ej: "Cat")</p>
                </div>
            </div>
        </section>

        <!-- SECTION 6: CRONOGRAMA & PREMIOS -->
        <section id="sec-cronograma" class="tab-content hidden space-y-8">
            <div class="bg-white p-6 md:p-8 rounded-3xl border border-slate-200 shadow-sm space-y-6">
                <h2 class="text-3xl font-heading font-bold text-slate-900 flex items-center gap-3">
                    <i class="fa-solid fa-calendar-alt text-amber-500"></i> Cronograma del Evento
                </h2>

                <div class="relative border-l-4 border-amber-400 ml-4 space-y-8 pl-6 py-2">
                    <!-- Phase 1 -->
                    <div class="relative">
                        <div class="absolute -left-[35px] top-0 bg-amber-400 text-slate-900 font-bold w-8 h-8 rounded-full flex items-center justify-center text-sm shadow">
                            1
                        </div>
                        <span class="text-xs font-bold text-amber-600 uppercase tracking-wider">10 de Agosto</span>
                        <h3 class="text-lg font-bold text-slate-900">Fase 1: Convocatoria e Invitaciones</h3>
                        <p class="text-sm text-slate-600">Entrega de cartas de invitación a los colegios participantes, envío de listas de palabras oficiales y sesiones de práctica.</p>
                    </div>

                    <!-- Phase 2 -->
                    <div class="relative">
                        <div class="absolute -left-[35px] top-0 bg-slate-800 text-white font-bold w-8 h-8 rounded-full flex items-center justify-center text-sm shadow">
                            2
                        </div>
                        <span class="text-xs font-bold text-slate-500 uppercase tracking-wider">27 y 28 de Agosto</span>
                        <h3 class="text-lg font-bold text-slate-900">Fase 2: Validación de Colegios</h3>
                        <p class="text-sm text-slate-600">Confirmación final de los colegios e inscripción de los delegados estudiantiles por categoría.</p>
                    </div>

                    <!-- Gran Final -->
                    <div class="relative">
                        <div class="absolute -left-[35px] top-0 bg-yellow-500 text-slate-900 font-bold w-8 h-8 rounded-full flex items-center justify-center text-sm shadow">
                            ★
                        </div>
                        <span class="text-xs font-bold text-yellow-600 uppercase tracking-wider">10 de Septiembre</span>
                        <h3 class="text-xl font-heading font-extrabold text-slate-900">GRAN FINAL SPELLING BEE</h3>
                        <p class="text-sm text-slate-600">Evento presencial con competencias de ambas categorías, jueces oficiales y entrega de premios.</p>
                        <div class="mt-2 inline-flex items-center gap-2 bg-slate-100 text-slate-700 text-xs px-3 py-1.5 rounded-lg border border-slate-300">
                            <i class="fa-solid fa-location-dot text-amber-600"></i> Lugar: Por definir (Neiva, Huila)
                        </div>
                    </div>
                </div>
            </div>

            <!-- Premiacion y Actividades Adicionales -->
            <div class="grid md:grid-cols-2 gap-6">
                <!-- Premios -->
                <div class="bg-gradient-to-br from-slate-900 to-slate-800 text-white p-6 md:p-8 rounded-3xl shadow-md space-y-4">
                    <h3 class="text-2xl font-heading font-bold text-yellow-400 flex items-center gap-2">
                        <i class="fa-solid fa-award"></i> Premiación & Reconocimientos
                    </h3>
                    <ul class="space-y-3 text-sm">
                        <li class="flex items-start gap-3 bg-slate-800/80 p-3 rounded-xl border border-slate-700">
                            <i class="fa-solid fa-trophy text-yellow-400 mt-0.5"></i>
                            <div>
                                <strong class="block text-white">Ganadores por Categoría</strong>
                                Reconocimiento especial y premio principal para el 1er Puesto de la Categoría A y Categoría B.
                            </div>
                        </li>
                        <li class="flex items-start gap-3 bg-slate-800/80 p-3 rounded-xl border border-slate-700">
                            <i class="fa-solid fa-camera text-yellow-400 mt-0.5"></i>
                            <div>
                                <strong class="block text-white">Concurso Fotográfico</strong>
                                Premio sorpresa para el ganador del concurso fotográfico oficial del evento.
                            </div>
                        </li>
                        <li class="flex items-start gap-3 bg-slate-800/80 p-3 rounded-xl border border-slate-700">
                            <i class="fa-solid fa-gamepad text-yellow-400 mt-0.5"></i>
                            <div>
                                <strong class="block text-white">Actividad de Vocabulario Básico</strong>
                                Premio sorpresa para los participantes destacados en dinámicas lúdicas.
                            </div>
                        </li>
                    </ul>
                </div>

                <!-- Actividades Adicionales -->
                <div class="bg-amber-50 p-6 md:p-8 rounded-3xl border border-amber-200 shadow-sm space-y-4">
                    <h3 class="text-2xl font-heading font-bold text-amber-900 flex items-center gap-2">
                        <i class="fa-solid fa-puzzle-piece text-amber-600"></i> Actividades Adicionales
                    </h3>
                    <p class="text-sm text-slate-700 leading-relaxed">
                        Durante la jornada del evento realizaremos actividades de integración y agilidad mental para el público y acompañantes:
                    </p>
                    <div class="bg-white p-4 rounded-2xl border border-amber-200 flex items-center gap-4">
                        <div class="w-12 h-12 bg-purple-600 text-white rounded-xl flex items-center justify-center font-bold text-xl">
                            K!
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-900 text-sm">Desafíos en Kahoot / Quizizz</h4>
                            <p class="text-xs text-slate-500">Trivia en tiempo real sobre vocabulario básico en inglés para todos los colegios asistentes.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 7: INSCRIPCION COLEGIOS (GOOGLE FORMS LINK + COLEGIOS REGISTRADOS) -->
        <section id="sec-inscripciones" class="tab-content hidden space-y-8">
            <!-- Form Callout -->
            <div class="bg-gradient-to-r from-yellow-400 via-amber-400 to-amber-500 text-slate-900 p-8 rounded-3xl shadow-xl flex flex-col md:flex-row items-center justify-between gap-6">
                <div class="space-y-2 text-center md:text-left">
                    <span class="bg-slate-900 text-yellow-300 text-xs font-bold px-3 py-1 rounded-full uppercase">Formulario Oficial</span>
                    <h2 class="text-3xl font-heading font-black">Inscripción de Participantes por Colegio</h2>
                    <p class="text-sm md:text-base text-slate-900/90 font-medium max-w-xl">
                        Haz clic en el botón para dirigirte al Google Form oficial de inscripción de colegios participantes.
                    </p>
                </div>
                <a href="https://docs.google.com/forms/d/e/1FAIpQLSenuPSqeKtA2t_CISV55UV29uyE8CIakimM9QgyZvK0gbd9Qg/viewform?usp=publish-editor" target="_blank" rel="noopener noreferrer" class="bg-slate-900 hover:bg-slate-800 text-yellow-400 font-extrabold text-base px-8 py-4 rounded-2xl shadow-lg hover:shadow-2xl transition flex items-center gap-3 transform hover:-translate-y-1 whitespace-nowrap">
                    <span>Ir al Google Form</span>
                    <i class="fa-solid fa-arrow-up-right-from-square"></i>
                </a>
            </div>

            <!-- Listado de Colegios Participantes (Placeholders Colegios) -->
            <div class="bg-white p-6 md:p-8 rounded-3xl border border-slate-200 shadow-sm space-y-6">
                <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                    <div>
                        <h3 class="text-2xl font-heading font-bold text-slate-900">Colegios Inscritos</h3>
                        <p class="text-sm text-slate-500">Listado preliminar de instituciones participantes (Actualizado periódicamente).</p>
                    </div>
                    <button onclick="addColegioModal()" class="bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold px-4 py-2 rounded-xl transition flex items-center gap-2">
                        <i class="fa-solid fa-plus"></i> Registrar Simulación
                    </button>
                </div>

                <!-- Lista Colegios Grid -->
                <div id="colegios-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4">
                    <!-- Dynamic schools list -->
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white border-t border-slate-800 mt-12 py-8">
        <div class="max-w-7xl mx-auto px-4 text-center space-y-3 text-xs text-slate-400">
            <p class="font-bold text-slate-300 text-sm">PROYECTO SPELLING BEE – COLEGIO MIS MONACHOS</p>
            <p>Neiva, Huila &bull; Presentado por: Oscar Carvajal Muñoz</p>
            <p class="text-slate-500">&copy; 2026 Colegio Mis Monachos. Todos los derechos reservados.</p>
        </div>
    </footer>

    <script>
        // DATA: Categoría A - 50 Palabras
        const wordsCatA = [
            "cat", "dog", "sun", "moon", "star", "fish", "bird", "duck", "cow", "pig",
            "book", "pen", "bag", "desk", "chair", "table", "door", "window", "apple", "banana",
            "orange", "grape", "milk", "bread", "cake", "water", "red", "blue", "green", "yellow",
            "black", "white", "pink", "one", "two", "three", "four", "five", "mother", "father",
            "sister", "brother", "house", "school", "teacher", "friend", "happy", "smile", "ball", "kite"
        ];

        // DATA: Categoría B - 85 Palabras
        const wordsCatB = [
            "adventure", "alphabet", "ambulance", "apartment", "astronaut", "butterfly", "calculator", "cafeteria", "calendar", "camera",
            "carnival", "cauliflower", "clown", "chocolate", "classroom", "computer", "cucumber", "crocodile", "dictionary", "dinosaur",
            "electricity", "elephant", "elevator", "engineer", "envelope", "exercise", "February", "firefighter", "footballer", "geography",
            "hamburger", "helicopter", "happy", "history", "holiday", "hospital", "important", "information", "internet", "kangaroo",
            "kite", "laboratory", "lemonade", "library", "magazine", "macaroni", "mathematics", "microphone", "motorcycle", "musician",
            "newspaper", "octopus", "orange", "orchestra", "pineapple", "photograph", "photographer", "potato", "president", "princess",
            "rain", "sandwich", "scientist", "secretary", "spaghetti", "strawberry", "supermarket", "television", "thermometer", "tomorrow",
            "umbrella", "university", "vacation", "veterinarian", "volcano", "watermelon", "wonderful", "yesterday", "zoo", "encyclopedia"
        ];

        // DATA: Initial Colegios List
        let colegiosList = [
            { id: 1, name: "Colegio Mis Monachos (Anfitrión)", city: "Neiva", status: "Confirmado" },
            { id: 2, name: "Colegio 1", city: "Neiva", status: "Inscrito" },
            { id: 3, name: "Colegio 2", city: "Neiva", status: "Inscrito" },
            { id: 4, name: "Colegio 3", city: "Neiva", status: "En validación" },
            { id: 5, name: "Colegio 4", city: "Neiva", status: "Pendiente" },
            { id: 6, name: "Colegio 5", city: "Neiva", status: "Pendiente" }
        ];

        // Speech Synthesis
        function speakWord(word) {
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel(); // Stop current speech
                const utterance = new SpeechSynthesisUtterance(word);
                utterance.lang = 'en-US';
                utterance.rate = 0.85;
                window.speechSynthesis.speak(utterance);
            } else {
                alert('Tu navegador no soporta reproducción de voz.');
            }
        }

        // Tab Switching Logic
        function switchTab(tabId) {
            // Hide all tab contents
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('block'));

            // Deactivate all tab buttons
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('tab-active');
            });

            // Show selected tab
            const targetSec = document.getElementById('sec-' + tabId);
            if (targetSec) {
                targetSec.classList.remove('hidden');
                targetSec.classList.add('block');
            }

            // Activate target tab button
            const targetBtn = document.getElementById('tab-' + tabId);
            if (targetBtn) {
                targetBtn.classList.add('tab-active');
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Render Words Cards
        function renderWordGrid(containerId, words, categoryTag) {
            const container = document.getElementById(containerId);
            container.innerHTML = '';

            words.forEach((word, index) => {
                const card = document.createElement('div');
                card.className = "bg-white p-3 rounded-2xl border border-slate-200 hover:border-amber-400 hover:shadow-md transition flex items-center justify-between group";
                card.setAttribute('data-word', word.toLowerCase());

                card.innerHTML = `
                    <div class="flex items-center gap-2 overflow-hidden">
                        <span class="text-xs font-mono font-bold text-slate-400 w-5">${index + 1}.</span>
                        <span class="font-heading font-bold text-slate-800 capitalize truncate">${word}</span>
                    </div>
                    <button onclick="speakWord('${word}')" class="w-8 h-8 rounded-xl bg-amber-100 hover:bg-amber-400 text-amber-800 hover:text-slate-900 transition flex items-center justify-center flex-shrink-0" title="Escuchar pronunciación">
                        <i class="fa-solid fa-volume-high text-xs"></i>
                    </button>
                `;
                container.appendChild(card);
            });
        }

        // Filter Words function
        function filterWords(cat) {
            const query = document.getElementById(`search-${cat}`).value.toLowerCase();
            const grid = document.getElementById(`grid-${cat}`);
            const cards = grid.children;

            for (let card of cards) {
                const word = card.getAttribute('data-word');
                if (word.includes(query)) {
                    card.style.display = 'flex';
                } else {
                    card.style.display = 'none';
                }
            }
        }

        // Render Colegios
        function renderColegios() {
            const container = document.getElementById('colegios-grid');
            container.innerHTML = '';

            colegiosList.forEach(col => {
                const badgeColor = col.status === 'Confirmado' ? 'bg-green-100 text-green-800' :
                                  col.status === 'Inscrito' ? 'bg-amber-100 text-amber-800' : 'bg-slate-100 text-slate-600';

                const div = document.createElement('div');
                div.className = "bg-slate-50 p-4 rounded-2xl border border-slate-200 flex items-center justify-between";
                div.innerHTML = `
                    <div class="flex items-center space-x-3">
                        <div class="w-10 h-10 rounded-xl bg-amber-400 text-slate-900 font-bold flex items-center justify-center text-sm">
                            <i class="fa-solid fa-school"></i>
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-900 text-sm">${col.name}</h4>
                            <p class="text-xs text-slate-500">${col.city}</p>
                        </div>
                    </div>
                    <span class="text-xs font-semibold px-2.5 py-1 rounded-full ${badgeColor}">
                        ${col.status}
                    </span>
                `;
                container.appendChild(div);
            });
        }

        function addColegioModal() {
            const name = prompt("Ingrese el nombre del nuevo colegio:");
            if (name && name.trim() !== "") {
                const nextNum = colegiosList.length;
                colegiosList.push({
                    id: Date.now(),
                    name: name.trim(),
                    city: "Neiva",
                    status: "Inscrito"
                });
                renderColegios();
            }
        }

        // Interactive Audio Player Setup
        function updatePracticeWords() {
            const cat = document.getElementById('practice-cat').value;
            const select = document.getElementById('practice-word');
            select.innerHTML = '';

            const list = cat === 'A' ? wordsCatA : wordsCatB;
            list.forEach(w => {
                const opt = document.createElement('option');
                opt.value = w;
                opt.textContent = w.charAt(0).toUpperCase() + w.slice(1);
                select.appendChild(opt);
            });

            updateDisplayWord();
        }

        function updateDisplayWord() {
            const word = document.getElementById('practice-word').value || 'cat';
            document.getElementById('display-word').textContent = word;
            document.getElementById('display-spelling').textContent = word.toUpperCase().split('').join(' - ');
        }

        function playAudioCurrentWord() {
            const word = document.getElementById('practice-word').value;
            if (word) {
                speakWord(word);
            }
        }

        function playSandwichMethod() {
            const word = document.getElementById('practice-word').value;
            if (!word) return;

            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel();
                
                // Step 1: Word
                const ut1 = new SpeechSynthesisUtterance(word);
                ut1.lang = 'en-US';

                // Step 2: Spell letters
                const letters = word.toUpperCase().split('').join(', ');
                const ut2 = new SpeechSynthesisUtterance(letters);
                ut2.lang = 'en-US';
                ut2.rate = 0.7;

                // Step 3: Word again
                const ut3 = new SpeechSynthesisUtterance(word);
                ut3.lang = 'en-US';

                window.speechSynthesis.speak(ut1);
                window.speechSynthesis.speak(ut2);
                window.speechSynthesis.speak(ut3);
            }
        }

        // Initialization
        window.onload = function() {
            switchTab('inicio');
            renderWordGrid('grid-catA', wordsCatA, 'A');
            renderWordGrid('grid-catB', wordsCatB, 'B');
            renderColegios();

            updatePracticeWords();
            document.getElementById('practice-word').addEventListener('change', updateDisplayWord);
        };

        // Function to preview uploaded video locally
        function previewUploadedVideo(event) {
            const file = event.target.files[0];
            if (file) {
                const videoEl = document.getElementById('promo-video');
                const placeholderUi = document.getElementById('video-placeholder-ui');
                videoEl.src = URL.createObjectURL(file);
                videoEl.classList.remove('hidden');
                placeholderUi.classList.add('hidden');
                videoEl.play();
            }
        }
    </script>
</body>
</html>
