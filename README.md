<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Días Diners Club | Esta Navidad tú también estás en la lista</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Cormorant Garamond (Editorial Luxury) & Plus Jakarta Sans (Modern Clean) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400;1,600&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    colors: {
                        diners: {
                            navy: '#0A1628',
                            deep: '#050C17',
                            gold: '#D4AF37',
                            goldLight: '#F3E5AB',
                            goldDark: '#AA821C',
                            cream: '#FAF8F5',
                            sand: '#F2ECE1',
                            burgundy: '#5C1A24',
                            emerald: '#12382B'
                        }
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                        'shimmer': 'shimmer 2.5s linear infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-10px)' },
                        },
                        shimmer: {
                            '0%': { backgroundPosition: '-200% 0' },
                            '100%': { backgroundPosition: '200% 0' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Estilos personalizados para texturas sutiles y detalles editoriales */
        body {
            background-color: #FAF8F5;
            color: #0A1628;
            overflow-x: hidden;
        }

        .gold-gradient-text {
            background: linear-gradient(135deg, #D4AF37 0%, #F3E5AB 50%, #AA821C 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .gold-border-glow {
            box-shadow: 0 0 25px rgba(212, 175, 55, 0.15);
        }

        /* Estilo de papel de lista navideña */
        .paper-list {
            background-color: #FFFFFF;
            background-image: repeating-linear-gradient(
                transparent,
                transparent 39px,
                #E8E2D7 40px
            );
            line-height: 40px;
        }

        /* Animación de tachado suave */
        .strike-animate {
            position: relative;
            display: inline-block;
        }
        .strike-animate::after {
            content: '';
            position: absolute;
            left: 0;
            top: 52%;
            width: 100%;
            height: 1.5px;
            background: #AA821C;
            transform: scaleX(0);
            transform-origin: left;
            transition: transform 0.6s ease;
        }
        .strike-animate.checked::after {
            transform: scaleX(1);
        }

        /* Ocultar scrollbar en carrusel horizontal */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-diners-gold selection:text-diners-navy">

    <!-- Notificación Toast Flotante (Reemplazo elegante para alerts) -->
    <div id="toast-container" class="fixed bottom-6 right-6 z-50 flex flex-col gap-3 pointer-events-none"></div>

    <!-- ========================================== -->
    <!-- NAVBAR PREMIUM                             -->
    <!-- ========================================== -->
    <header id="navbar" class="fixed top-0 w-full z-40 transition-all duration-300 bg-diners-navy/95 backdrop-blur-md border-b border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- Logo Diners Club -->
                <a href="#" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-full border border-diners-gold/60 flex items-center justify-center bg-diners-deep group-hover:border-diners-gold transition-colors">
                        <i class="fa-solid fa-globe text-diners-gold text-lg"></i>
                    </div>
                    <div class="flex flex-col">
                        <span class="text-white font-serif text-xl tracking-wider font-semibold leading-none">DINERS CLUB</span>
                        <span class="text-diners-gold text-[10px] tracking-[0.25em] uppercase mt-1">Ecuador • Días Diners</span>
                    </div>
                </a>

                <!-- Navegación Desktop -->
                <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-300">
                    <a href="#manifiesto" class="hover:text-diners-gold transition-colors">El Mensaje</a>
                    <a href="#tu-lista" class="hover:text-diners-gold transition-colors flex items-center gap-1.5">
                        <span>Tu Lista Navideña</span>
                        <span id="nav-list-badge" class="bg-diners-gold text-diners-navy text-xs font-bold px-2 py-0.5 rounded-full">1</span>
                    </a>
                    <a href="#beneficios" class="hover:text-diners-gold transition-colors">Experiencias y Beneficios</a>
                    <a href="#como-funciona" class="hover:text-diners-gold transition-colors">Privilegios</a>
                </nav>

                <!-- CTA Header -->
                <div class="flex items-center gap-3">
                    <a href="#tu-lista" class="hidden sm:inline-flex items-center gap-2 bg-gradient-to-r from-diners-gold to-diners-goldDark text-diners-navy font-semibold text-xs sm:text-sm px-5 py-2.5 rounded-full hover:brightness-110 transition-all shadow-lg shadow-diners-gold/20">
                        <i class="fa-solid fa-feather-pointed"></i>
                        <span>Inclúyete en la lista</span>
                    </a>
                    <!-- Botón Menú Móvil -->
                    <button id="mobile-menu-btn" class="md:hidden text-white p-2 rounded-lg hover:bg-white/10" aria-label="Abrir menú">
                        <i class="fa-solid fa-bars text-xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Menú Móvil Desplegable -->
        <div id="mobile-menu" class="hidden md:hidden bg-diners-deep border-b border-white/10 px-6 py-5 space-y-4">
            <a href="#manifiesto" class="block text-gray-200 hover:text-diners-gold py-1">El Mensaje</a>
            <a href="#tu-lista" class="block text-gray-200 hover:text-diners-gold py-1">Tu Lista Navideña</a>
            <a href="#beneficios" class="block text-gray-200 hover:text-diners-gold py-1">Experiencias y Beneficios</a>
            <a href="#como-funciona" class="block text-gray-200 hover:text-diners-gold py-1">Privilegios del Socio</a>
            <a href="#tu-lista" class="block text-center bg-diners-gold text-diners-navy font-semibold py-3 rounded-full mt-2">
                Agregar mi nombre a la lista
            </a>
        </div>
    </header>

    <!-- ========================================== -->
    <!-- HERO SECTION: BIG IDEA                     -->
    <!-- ========================================== -->
    <section class="relative min-h-screen flex items-center pt-24 pb-16 bg-diners-navy overflow-hidden">
        <!-- Fondo Decorativo con Imagen Editorial + Gradiente -->
        <div class="absolute inset-0 z-0">
            <img 
                src="https://images.unsplash.com/photo-1543589077-47d81606c1bf?auto=format&fit=crop&w=1920&q=80" 
                alt="Ambiente cálido navideño" 
                onerror="this.style.display='none'"
                class="w-full h-full object-cover opacity-25 mix-blend-luminosity scale-105"
            >
            <div class="absolute inset-0 bg-gradient-to-r from-diners-deep via-diners-navy/95 to-diners-navy/75"></div>
            <div class="absolute inset-0 bg-gradient-to-t from-diners-deep via-transparent to-diners-deep/60"></div>
        </div>

        <!-- Partículas / Destellos Dorados Sutiles -->
        <div class="absolute top-1/4 right-1/4 w-72 h-72 bg-diners-gold/10 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute bottom-1/4 left-10 w-96 h-96 bg-diners-burgundy/20 rounded-full blur-3xl pointer-events-none"></div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Columna Izquierda: Narrativa y Big Idea -->
                <div class="lg:col-span-7 text-left space-y-6">
                    <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/5 border border-diners-gold/40 text-diners-goldLight text-xs tracking-widest uppercase">
                        <i class="fa-solid fa-sparkles text-diners-gold"></i>
                        <span>Edición Especial Navidad • Días Diners</span>
                    </div>

                    <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl text-white font-semibold leading-[1.08] tracking-tight">
                        Esta Navidad <br>
                        <span class="italic font-normal gold-gradient-text">tú también estás en la lista.</span>
                    </h1>

                    <p class="text-lg sm:text-xl text-gray-300 font-light max-w-2xl leading-relaxed">
                        Hacemos espacio para los sueños de quienes amamos, mientras los nuestros siguen esperando. <strong class="text-white font-medium">Que esta Navidad no te olvides de ti.</strong>
                    </p>

                    <div class="pt-2 flex flex-col sm:flex-row gap-4">
                        <a href="#tu-lista" class="inline-flex items-center justify-center gap-3 bg-diners-gold text-diners-navy font-semibold px-8 py-4 rounded-full hover:bg-diners-goldLight transition-all shadow-xl shadow-diners-gold/20 text-base">
                            <span>Escribir mi deseo en la lista</span>
                            <i class="fa-solid fa-arrow-right"></i>
                        </a>
                        <a href="#beneficios" class="inline-flex items-center justify-center gap-3 bg-white/5 hover:bg-white/10 text-white border border-white/20 px-8 py-4 rounded-full transition-all text-base">
                            <span>Explorar Días Diners</span>
                        </a>
                    </div>

                    <!-- Dato / Insight de confianza -->
                    <div class="pt-6 border-t border-white/10 grid grid-cols-3 gap-4 max-w-lg">
                        <div>
                            <p class="font-serif text-2xl sm:text-3xl text-diners-gold font-semibold">Hasta 24</p>
                            <p class="text-xs text-gray-400">Meses sin intereses</p>
                        </div>
                        <div>
                            <p class="font-serif text-2xl sm:text-3xl text-diners-gold font-semibold">+150</p>
                            <p class="text-xs text-gray-400">Comercios y experiencias</p>
                        </div>
                        <div>
                            <p class="font-serif text-2xl sm:text-3xl text-diners-gold font-semibold">Para ti</p>
                            <p class="text-xs text-gray-400">Y quienes más amas</p>
                        </div>
                    </div>
                </div>

                <!-- Columna Derecha: Visual Conceptual de La Lista Navideña -->
                <div class="lg:col-span-5">
                    <div class="relative mx-auto max-w-md animate-float">
                        <!-- Sello dorado superior -->
                        <div class="absolute -top-5 -right-4 z-20 w-20 h-20 rounded-full bg-gradient-to-br from-diners-gold to-diners-goldDark flex flex-col items-center justify-center text-diners-navy shadow-2xl border-2 border-diners-goldLight rotate-12">
                            <span class="text-[10px] font-bold uppercase tracking-wider">Días</span>
                            <span class="font-serif text-lg font-bold leading-none">Diners</span>
                        </div>

                        <!-- Tarjeta tipo Carta / Lista Navideña -->
                        <div class="bg-diners-cream rounded-2xl p-6 sm:p-8 shadow-2xl border border-diners-gold/30 text-diners-navy">
                            <div class="flex items-center justify-between border-b border-diners-navy/10 pb-4 mb-4">
                                <div>
                                    <p class="text-[11px] uppercase tracking-[0.2em] text-diners-goldDark font-semibold">Lista de Navidad 2026</p>
                                    <h3 class="font-serif text-2xl font-bold text-diners-navy">Mis Regalos y Planes</h3>
                                </div>
                                <i class="fa-solid fa-gift text-diners-goldDark text-xl"></i>
                            </div>

                            <!-- Ítems de la lista -->
                            <ul class="space-y-3.5 text-sm sm:text-base">
                                <li class="flex items-center justify-between text-gray-500">
                                    <span class="flex items-center gap-3">
                                        <i class="fa-solid fa-circle-check text-diners-emerald"></i>
                                        <span class="line-through">Bicicleta para Mateo</span>
                                    </span>
                                    <span class="text-xs bg-gray-200/70 px-2 py-0.5 rounded text-gray-600">Listo</span>
                                </li>
                                <li class="flex items-center justify-between text-gray-500">
                                    <span class="flex items-center gap-3">
                                        <i class="fa-solid fa-circle-check text-diners-emerald"></i>
                                        <span class="line-through">Regalo sorpresa para mamá</span>
                                    </span>
                                    <span class="text-xs bg-gray-200/70 px-2 py-0.5 rounded text-gray-600">Listo</span>
                                </li>
                                <li class="flex items-center justify-between text-gray-500">
                                    <span class="flex items-center gap-3">
                                        <i class="fa-solid fa-circle-check text-diners-emerald"></i>
                                        <span class="line-through">Cena de Nochebuena en familia</span>
                                    </span>
                                    <span class="text-xs bg-gray-200/70 px-2 py-0.5 rounded text-gray-600">Listo</span>
                                </li>
                                
                                <!-- El ítem protagonista: TÚ -->
                                <li class="mt-4 pt-3 border-t-2 border-dashed border-diners-gold/50">
                                    <div class="bg-diners-gold/15 border border-diners-gold rounded-xl p-3.5 flex items-center justify-between">
                                        <div class="flex items-center gap-3">
                                            <span class="w-6 h-6 rounded-full bg-diners-gold text-diners-navy flex items-center justify-center text-xs font-bold">
                                                <i class="fa-solid fa-star"></i>
                                            </span>
                                            <div>
                                                <p class="font-bold text-diners-navy text-sm sm:text-base">Para mí: Ese gusto que postergué</p>
                                                <p class="text-xs text-diners-goldDark font-medium">¡Hoy sí está en la lista!</p>
                                            </div>
                                        </div>
                                        <a href="#tu-lista" class="text-xs font-bold underline text-diners-navy hover:text-diners-goldDark">
                                            Elegir →
                                        </a>
                                    </div>
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- MANIFIESTO / INSIGHT EMOCIONAL             -->
    <!-- ========================================== -->
    <section id="manifiesto" class="py-20 sm:py-28 bg-diners-cream relative overflow-hidden">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <span class="text-xs uppercase tracking-[0.25em] text-diners-goldDark font-bold">Nuestra Verdad Navideña</span>
            
            <blockquote class="mt-6 font-serif text-3xl sm:text-5xl text-diners-navy font-normal leading-snug">
                “Durante diciembre nos convertimos en los arquitectos de la felicidad de todos: buscamos el juguete perfecto, el detalle exacto, la cena inolvidable… <span class="italic text-diners-goldDark font-semibold">y dejamos nuestros propios deseos para enero.</span>”
            </blockquote>

            <div class="w-24 h-0.5 bg-diners-gold mx-auto my-8"></div>

            <p class="text-base sm:text-lg text-gray-600 max-w-3xl mx-auto leading-relaxed">
                En <strong>Días Diners</strong> creemos que regalar y compartir es la esencia de estas fechas, pero disfrutar de lo que te apasiona también es parte de celebrar. Por eso, este año transformamos nuestros beneficios en una invitación directa: <strong>agrega tu nombre a la lista</strong> y date el permiso de vivir esa experiencia o tener ese detalle que llevas meses posponiendo.
            </p>

            <!-- 3 Pilares del Framing -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-14 text-left">
                <div class="bg-white p-7 rounded-2xl shadow-sm border border-diners-sand hover:border-diners-gold/50 transition-all">
                    <div class="w-12 h-12 rounded-xl bg-diners-navy text-diners-gold flex items-center justify-center mb-5 text-xl">
                        <i class="fa-solid fa-heart"></i>
                    </div>
                    <h3 class="font-serif text-2xl font-bold text-diners-navy mb-2">Para quienes amas</h3>
                    <p class="text-sm text-gray-600 leading-relaxed">
                        Sorprende a tus hijos, pareja y familia con los mejores beneficios, diferidos y cortesías en las marcas favoritas del país.
                    </p>
                </div>

                <div class="bg-diners-navy p-7 rounded-2xl shadow-xl border border-diners-gold/40 text-white transform md:-translate-y-2">
                    <div class="w-12 h-12 rounded-xl bg-diners-gold text-diners-navy flex items-center justify-center mb-5 text-xl">
                        <i class="fa-solid fa-crown"></i>
                    </div>
                    <h3 class="font-serif text-2xl font-bold text-diners-goldLight mb-2">Para ti mismo</h3>
                    <p class="text-sm text-gray-300 leading-relaxed">
                        Ese reloj, una escapada de fin de semana, tecnología o una cena de autor. Usa tus Días Diners para regalarte lo que tú también mereces.
                    </p>
                </div>

                <div class="bg-white p-7 rounded-2xl shadow-sm border border-diners-sand hover:border-diners-gold/50 transition-all">
                    <div class="w-12 h-12 rounded-xl bg-diners-navy text-diners-gold flex items-center justify-center mb-5 text-xl">
                        <i class="fa-solid fa-champagne-glasses"></i>
                    </div>
                    <h3 class="font-serif text-2xl font-bold text-diners-navy mb-2">Para vivir juntos</h3>
                    <p class="text-sm text-gray-600 leading-relaxed">
                        Más allá de los objetos, crea recuerdos inolvidables con experiencias gastronómicas, viajes y bienestar compartido.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- EXPERIENCIA INTERACTIVA: TU LISTA NAVIDEÑA -->
    <!-- ========================================== -->
    <section id="tu-lista" class="py-20 sm:py-28 bg-diners-sand/60 border-y border-diners-gold/20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-14">
                <span class="inline-block px-3 py-1 rounded-full bg-diners-navy text-diners-gold text-xs font-semibold uppercase tracking-widest mb-3">
                    Activación Interactiva
                </span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-diners-navy">
                    Esta Navidad, tú también eres parte de la lista
                </h2>
                <p class="mt-4 text-gray-600 text-base sm:text-lg">
                    Personaliza tu lista navideña: anota lo que vas a regalar a tu familia y <strong>asegúrate de incluir al menos un deseo exclusivo para ti</strong>. Descubre los beneficios Días Diners ideales para cumplir ambos.
                </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                
                <!-- Panel Izquierdo: Formulario para construir la lista -->
                <div class="lg:col-span-5 bg-white rounded-3xl p-6 sm:p-8 shadow-lg border border-gray-100">
                    <h3 class="font-serif text-2xl font-bold text-diners-navy mb-1">1. Personaliza tu lista</h3>
                    <p class="text-xs text-gray-500 mb-6">Empieza poniendo tu nombre para que no vuelvas a quedar fuera.</p>

                    <div class="space-y-5">
                        <!-- Nombre del Socio -->
                        <div>
                            <label for="socio-name" class="block text-xs font-bold uppercase tracking-wider text-diners-navy mb-2">
                                Tu Nombre (Socio Diners)
                            </label>
                            <div class="relative">
                                <span class="absolute inset-y-0 left-0 pl-3.5 flex items-center text-diners-goldDark">
                                    <i class="fa-solid fa-user-tie"></i>
                                </span>
                                <input 
                                    type="text" 
                                    id="socio-name" 
                                    placeholder="Ej. Andrés o Carolina" 
                                    class="w-full pl-10 pr-4 py-3 rounded-xl border border-gray-200 focus:border-diners-gold focus:ring-2 focus:ring-diners-gold/20 outline-none text-sm transition-all"
                                >
                            </div>
                        </div>

                        <!-- Selector de Tipo de Deseo -->
                        <div>
                            <label class="block text-xs font-bold uppercase tracking-wider text-diners-navy mb-2">
                                ¿Para quién es este deseo?
                            </label>
                            <div class="grid grid-cols-2 gap-3">
                                <button type="button" id="btn-type-me" onclick="setWishTarget('me')" class="py-2.5 px-3 rounded-xl border-2 border-diners-gold bg-diners-gold/10 text-diners-navy font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition-all">
                                    <i class="fa-solid fa-star text-diners-goldDark"></i>
                                    <span>Para Mí (Mi gusto)</span>
                                </button>
                                <button type="button" id="btn-type-family" onclick="setWishTarget('family')" class="py-2.5 px-3 rounded-xl border border-gray-200 bg-white text-gray-600 font-medium text-xs sm:text-sm flex items-center justify-center gap-2 hover:bg-gray-50 transition-all">
                                    <i class="fa-solid fa-gift text-gray-400"></i>
                                    <span>Para Seres Queridos</span>
                                </button>
                            </div>
                        </div>

                        <!-- Input de Deseo -->
                        <div>
                            <label for="wish-input" class="block text-xs font-bold uppercase tracking-wider text-diners-navy mb-2">
                                ¿Qué deseas agregar a la lista?
                            </label>
                            <div class="flex gap-2">
                                <input 
                                    type="text" 
                                    id="wish-input" 
                                    placeholder="Ej. Un reloj clásico, escapada a la playa..." 
                                    class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-diners-gold focus:ring-2 focus:ring-diners-gold/20 outline-none text-sm"
                                >
                                <button 
                                    type="button" 
                                    onclick="addWishItem()" 
                                    class="bg-diners-navy hover:bg-diners-deep text-diners-gold font-semibold px-5 py-3 rounded-xl transition-colors flex-shrink-0"
                                    title="Agregar a la lista"
                                >
                                    <i class="fa-solid fa-plus"></i>
                                </button>
                            </div>
                        </div>

                        <!-- Sugerencias rápidas "Para Mí" -->
                        <div class="pt-2">
                            <p class="text-xs font-semibold text-gray-500 mb-2.5">Ideas rápidas para consentirte (clic para añadir):</p>
                            <div class="flex flex-wrap gap-2">
                                <button type="button" onclick="quickAddMe('Cena gourmet para dos en restaurante de autor', 'Gastronomía')" class="text-xs bg-diners-cream hover:bg-diners-gold/20 text-diners-navy border border-diners-gold/40 px-3 py-1.5 rounded-full transition-colors">
                                    + Cena de autor
                                </button>
                                <button type="button" onclick="quickAddMe('Fin de semana de spa y descanso', 'Viajes y Bienestar')" class="text-xs bg-diners-cream hover:bg-diners-gold/20 text-diners-navy border border-diners-gold/40 px-3 py-1.5 rounded-full transition-colors">
                                    + Escapada & Spa
                                </button>
                                <button type="button" onclick="quickAddMe('Renovar mi reloj o fragancia favorita', 'Moda y Estilo')" class="text-xs bg-diners-cream hover:bg-diners-gold/20 text-diners-navy border border-diners-gold/40 px-3 py-1.5 rounded-full transition-colors">
                                    + Reloj / Fragancia
                                </button>
                                <button type="button" onclick="quickAddMe('Audífonos noise-cancelling o gadget personal', 'Tecnología')" class="text-xs bg-diners-cream hover:bg-diners-gold/20 text-diners-navy border border-diners-gold/40 px-3 py-1.5 rounded-full transition-colors">
                                    + Gadget personal
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Panel Derecho: Vista Previa de La Lista Navideña Oficial -->
                <div class="lg:col-span-7">
                    <div class="bg-white rounded-3xl shadow-2xl border border-diners-gold/40 overflow-hidden">
                        <!-- Cabecera estilo Tarjeta Diners -->
                        <div class="bg-diners-navy px-6 sm:px-8 py-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div>
                                <div class="flex items-center gap-2 text-diners-gold text-xs uppercase tracking-widest font-semibold">
                                    <i class="fa-solid fa-globe"></i>
                                    <span>Días Diners Club • Navidad 2026</span>
                                </div>
                                <h3 id="list-header-title" class="font-serif text-2xl sm:text-3xl text-white font-semibold mt-1">
                                    Lista Navideña de <span id="display-socio-name" class="text-diners-gold italic">Ti</span>
                                </h3>
                            </div>
                            <div class="flex items-center gap-2">
                                <span id="me-counter-pill" class="px-3.5 py-1.5 rounded-full bg-diners-gold/20 border border-diners-gold text-diners-goldLight text-xs font-semibold">
                                    <i class="fa-solid fa-star mr-1"></i> <span id="me-count">1</span> deseo para ti
                                </span>
                            </div>
                        </div>

                        <!-- Cuerpo de la Lista con líneas editoriales -->
                        <div class="p-6 sm:p-8 paper-list min-h-[320px]">
                            <ul id="wishlist-items-container" class="space-y-3">
                                <!-- Renderizado dinámicamente por JS -->
                            </ul>
                        </div>

                        <!-- Barra inferior de acciones de la lista -->
                        <div class="bg-diners-cream px-6 sm:px-8 py-4 border-t border-gray-200 flex flex-col sm:flex-row items-center justify-between gap-4">
                            <p class="text-xs text-gray-600 text-center sm:text-left">
                                <i class="fa-solid fa-sparkles text-diners-goldDark mr-1"></i>
                                Todos los ítems aplican a beneficios exclusivos <strong>Días Diners</strong>.
                            </p>
                            <div class="flex items-center gap-3 w-full sm:w-auto justify-center">
                                <button type="button" onclick="copyWishlistToClipboard()" class="inline-flex items-center gap-2 bg-diners-navy hover:bg-diners-deep text-white text-xs font-semibold px-4 py-2.5 rounded-full transition-all">
                                    <i class="fa-regular fa-copy"></i>
                                    <span>Copiar mi lista</span>
                                </button>
                                <a href="#beneficios" class="inline-flex items-center gap-2 bg-diners-gold hover:bg-diners-goldDark text-diners-navy text-xs font-bold px-4 py-2.5 rounded-full transition-all">
                                    <span>Ver beneficios</span>
                                    <i class="fa-solid fa-arrow-down"></i>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- CATÁLOGO DE BENEFICIOS DÍAS DINERS         -->
    <!-- ========================================== -->
    <section id="beneficios" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
                <div>
                    <span class="text-xs uppercase tracking-[0.25em] text-diners-goldDark font-bold">Beneficios & Experiencias</span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold text-diners-navy mt-2">
                        Oportunidades para regalar <br class="hidden sm:block"> y para regalarte
                    </h2>
                </div>

                <!-- Filtros por Enfoque (Para Ti vs Para Familia vs Todos) -->
                <div class="flex flex-wrap gap-2 bg-diners-cream p-1.5 rounded-full border border-diners-sand self-start">
                    <button onclick="filterBenefits('all')" data-filter="all" class="filter-btn active px-4 py-2 rounded-full text-xs sm:text-sm font-semibold bg-diners-navy text-white transition-all">
                        Todos
                    </button>
                    <button onclick="filterBenefits('para-ti')" data-filter="para-ti" class="filter-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold text-diners-navy hover:bg-white transition-all">
                        <i class="fa-solid fa-star text-diners-goldDark mr-1"></i> Gustos Para Ti
                    </button>
                    <button onclick="filterBenefits('familia')" data-filter="familia" class="filter-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold text-diners-navy hover:bg-white transition-all">
                        <i class="fa-solid fa-gift text-diners-burgundy mr-1"></i> Para Compartir
                    </button>
                </div>
            </div>

            <!-- Grid de Tarjetas de Beneficios -->
            <div id="benefits-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Generado dinámicamente por JS -->
            </div>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- PRIVILEGIOS DEL SOCIO DINERS               -->
    <!-- ========================================== -->
    <section id="como-funciona" class="py-20 bg-diners-navy text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <div class="lg:col-span-5 space-y-6">
                    <span class="text-xs uppercase tracking-[0.25em] text-diners-gold font-bold">Tu Tarjeta, Tu Privilegio</span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-semibold leading-tight">
                        Disfruta hoy sin descuidar tus planes
                    </h2>
                    <p class="text-gray-300 text-base leading-relaxed">
                        Con tus tarjetas <strong>Diners Club</strong> y <strong>Discover</strong>, hacer espacio para tus gustos es sencillo y transparente. Aprovecha condiciones exclusivas diseñadas para que tu única preocupación sea disfrutar.
                    </p>

                    <div class="space-y-4 pt-2">
                        <div class="flex items-start gap-4">
                            <div class="w-10 h-10 rounded-full bg-diners-gold/20 border border-diners-gold flex items-center justify-center flex-shrink-0 text-diners-gold font-bold">1</div>
                            <div>
                                <h4 class="font-semibold text-white">Diferidos hasta 24 meses sin intereses</h4>
                                <p class="text-sm text-gray-400">Planifica tus compras navideñas y tus gustos personales con total comodidad.</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-4">
                            <div class="w-10 h-10 rounded-full bg-diners-gold/20 border border-diners-gold flex items-center justify-center flex-shrink-0 text-diners-gold font-bold">2</div>
                            <div>
                                <h4 class="font-semibold text-white">Acumulación Doble de Millas ClubMiles</h4>
                                <p class="text-sm text-gray-400">Cada deseo cumplido hoy te acerca a tu próximo viaje soñado.</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-4">
                            <div class="w-10 h-10 rounded-full bg-diners-gold/20 border border-diners-gold flex items-center justify-center flex-shrink-0 text-diners-gold font-bold">3</div>
                            <div>
                                <h4 class="font-semibold text-white">Cortesías y Experiencias VIP</h4>
                                <p class="text-sm text-gray-400">Acceso prioritario a eventos, catas, salas VIP y descuentos directos al pagar.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Tarjeta Visual Diners Club 3D CSS -->
                <div class="lg:col-span-7 flex justify-center">
                    <div class="w-full max-w-md aspect-[1.586/1] rounded-3xl bg-gradient-to-br from-[#162844] via-[#0B172A] to-[#040911] p-7 sm:p-9 border border-diners-gold/50 shadow-2xl relative overflow-hidden flex flex-col justify-between group hover:scale-[1.02] transition-transform duration-500">
                        <!-- Reflejo metálico -->
                        <div class="absolute -inset-full top-0 block h-full w-1/2 -skew-x-12 bg-gradient-to-r from-transparent via-white/10 to-transparent group-hover:animate-shimmer"></div>
                        
                        <div class="flex justify-between items-start relative z-10">
                            <div class="flex items-center gap-3">
                                <div class="w-11 h-11 rounded-full border border-diners-gold/70 flex items-center justify-center">
                                    <i class="fa-solid fa-globe text-diners-gold text-xl"></i>
                                </div>
                                <div>
                                    <p class="font-serif text-xl tracking-widest text-white font-semibold">DINERS CLUB</p>
                                    <p class="text-[10px] tracking-[0.3em] text-diners-gold uppercase">International</p>
                                </div>
                            </div>
                            <i class="fa-solid fa-wifi rotate-90 text-gray-400 text-lg"></i>
                        </div>

                        <div class="relative z-10 my-auto">
                            <!-- Chip EMV -->
                            <div class="w-12 h-9 rounded-md bg-gradient-to-tr from-diners-goldDark via-diners-goldLight to-diners-gold opacity-90 mb-4 border border-yellow-200/40"></div>
                            <p class="font-mono text-lg sm:text-xl tracking-[0.22em] text-gray-200">
                                3654 •••• •••• 2026
                            </p>
                        </div>

                        <div class="flex justify-between items-end relative z-10">
                            <div>
                                <p class="text-[9px] uppercase tracking-widest text-gray-400">Socio Titular</p>
                                <p id="card-holder-name" class="font-serif text-lg tracking-wider text-diners-goldLight uppercase">TÚ TAMBIÉN ERES PARTE</p>
                            </div>
                            <div class="text-right">
                                <span class="text-xs font-serif italic text-diners-gold">Días Diners</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- FOOTER                                     -->
    <!-- ========================================== -->
    <footer class="bg-diners-deep text-gray-400 py-14 border-t border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-center gap-8 pb-10 border-b border-white/10">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full border border-diners-gold/50 flex items-center justify-center">
                        <i class="fa-solid fa-globe text-diners-gold"></i>
                    </div>
                    <div>
                        <span class="text-white font-serif text-lg tracking-wider font-semibold">DINERS CLUB ECUADOR</span>
                        <p class="text-xs text-diners-gold">Que esta Navidad no te olvides de ti.</p>
                    </div>
                </div>

                <div class="flex flex-wrap justify-center gap-6 text-xs sm:text-sm">
                    <a href="#manifiesto" class="hover:text-diners-gold transition-colors">Manifiesto</a>
                    <a href="#tu-lista" class="hover:text-diners-gold transition-colors">Mi Lista Navideña</a>
                    <a href="#beneficios" class="hover:text-diners-gold transition-colors">Comercios Participantes</a>
                    <a href="#como-funciona" class="hover:text-diners-gold transition-colors">Términos y Condiciones</a>
                </div>
            </div>

            <div class="pt-8 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs text-gray-500">
                <p>© 2026 Diners Club del Ecuador S.A. Sociedad Financiera. Todos los derechos reservados.</p>
                <p>Aplican condiciones y restricciones según establecimiento participante en Días Diners.</p>
            </div>
        </div>
    </footer>

    <!-- ========================================== -->
    <!-- MODAL DE DETALLE DE BENEFICIO              -->
    <!-- ========================================== -->
    <div id="benefit-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-diners-deep/80 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl border border-diners-gold/30 transform transition-all">
            <div class="relative h-48 bg-diners-navy">
                <img id="modal-img" src="" alt="Detalle beneficio" class="w-full h-full object-cover opacity-80">
                <button onclick="closeModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-diners-navy/80 text-white hover:bg-diners-gold hover:text-diners-navy flex items-center justify-center transition-colors">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <div class="absolute bottom-4 left-6">
                    <span id="modal-badge" class="px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider bg-diners-gold text-diners-navy"></span>
                </div>
            </div>
            <div class="p-6 sm:p-8">
                <p id="modal-category" class="text-xs font-bold uppercase tracking-widest text-diners-goldDark"></p>
                <h3 id="modal-title" class="font-serif text-2xl sm:text-3xl font-bold text-diners-navy mt-1"></h3>
                <p id="modal-desc" class="text-sm text-gray-600 mt-3 leading-relaxed"></p>
                
                <div class="mt-5 p-4 rounded-2xl bg-diners-cream border border-diners-sand space-y-2">
                    <div class="flex items-center justify-between text-xs">
                        <span class="text-gray-500">Beneficio Días Diners:</span>
                        <span id="modal-perk" class="font-bold text-diners-navy"></span>
                    </div>
                    <div class="flex items-center justify-between text-xs">
                        <span class="text-gray-500">Vigencia:</span>
                        <span class="font-medium text-gray-700">Diciembre 2026 • Quito, Guayaquil y Cuenca</span>
                    </div>
                </div>

                <div class="mt-6 flex flex-col sm:flex-row gap-3">
                    <button id="modal-add-btn" class="flex-1 bg-diners-navy hover:bg-diners-deep text-diners-gold font-semibold py-3.5 px-5 rounded-full text-sm transition-all flex items-center justify-center gap-2">
                        <i class="fa-solid fa-plus"></i>
                        <span>Agregar a mi Lista Navideña</span>
                    </button>
                    <button onclick="closeModal()" class="py-3.5 px-5 rounded-full border border-gray-200 text-gray-600 hover:bg-gray-50 text-sm font-medium">
                        Cerrar
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- JAVASCRIPT DE INTERACTIVIDAD               -->
    <!-- ========================================== -->
    <script>
        // --- 1. ESTADO DE LA APLICACIÓN ---
        let currentWishTarget = 'me'; // 'me' (Para mí) o 'family' (Para seres queridos)
        
        // Lista inicial precargada para ilustrar el insight: hay cosas para la familia, y un espacio protagonista para el socio
        let wishlist = [
            {
                id: 1,
                text: 'Regalo navideño para los niños',
                target: 'family',
                completed: true
            },
            {
                id: 2,
                text: 'Detalle especial para mi pareja',
                target: 'family',
                completed: false
            },
            {
                id: 3,
                text: 'Una tarde de spa y cena de autor solo para mí',
                target: 'me',
                completed: false
            }
        ];

        // Catálogo de Beneficios Días Diners (Enfoque dual: Para Ti + Para Compartir)
        const benefitsData = [
            {
                id: 'b1',
                title: 'Alta Relojería & Joyería de Autor',
                category: 'Estilo Personal',
                focus: 'para-ti',
                focusLabel: 'Para Ti',
                perk: '20% de descuento + 12 meses sin intereses',
                description: 'Ese reloj clásico o pieza atemporal que llevas todo el año admirando. Aprovecha Días Diners para celebrar tus propios logros.',
                image: 'https://images.unsplash.com/photo-1523170335258-f5ed11844a49?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 'b2',
                title: 'Escapada Boutique & Wellness Spa',
                category: 'Viajes y Bienestar',
                focus: 'para-ti',
                focusLabel: 'Para Ti',
                perk: 'Segunda noche cortesía + Masaje de bienvenida',
                description: 'Regálate una pausa antes o después del ajetreo decembrino en haciendas patrimoniales y resorts de descanso en Ecuador.',
                image: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 'b3',
                title: 'Gastronomía de Autor & Maridaje',
                category: 'Experiencias',
                focus: 'para-ti',
                focusLabel: 'Para Ti & Pareja',
                perk: '25% de descuento en menú degustación',
                description: 'Disfruta de los mejores restaurantes de Quito, Guayaquil y Cuenca sin esperar una ocasión especial: la ocasión eres tú.',
                image: 'https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 'b4',
                title: 'Tecnología & Audio Premium',
                category: 'Innovación',
                focus: 'para-ti',
                focusLabel: 'Para Ti',
                perk: 'Hasta 24 meses sin intereses + Doble ClubMiles',
                description: 'Desde audífonos con cancelación de ruido hasta cámaras o laptops de última generación para tus proyectos personales.',
                image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 'b5',
                title: 'Juguetería & Aventura Infantil',
                category: 'Familia',
                focus: 'familia',
                focusLabel: 'Para tus Hijos',
                perk: '30% de descuento + 6 meses sin intereses',
                description: 'Haz realidad la carta de Navidad de los más pequeños con beneficios exclusivos en las principales jugueterías del país.',
                image: 'https://images.unsplash.com/photo-1515488042361-ee00e0ddd4e4?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 'b6',
                title: 'Hogar, Mesa & Bodega Navideña',
                category: 'Celebración',
                focus: 'familia',
                focusLabel: 'Para Compartir',
                perk: '20% de descuento en vinos, licores y decoración',
                description: 'Prepara una cena inolvidable en casa con selección de cavas internacionales y detalles para recibir a quienes más quieres.',
                image: 'https://images.unsplash.com/photo-1510812431401-41d2bd2722f3?auto=format&fit=crop&w=800&q=80'
            }
        ];

        // --- 2. INICIALIZACIÓN ---
        document.addEventListener('DOMContentLoaded', () => {
            renderWishlist();
            renderBenefits('all');
            setupEventListeners();
        });

        function setupEventListeners() {
            // Menú móvil
            const mobileBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            mobileBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });

            // Actualización en vivo del nombre del socio
            const nameInput = document.getElementById('socio-name');
            nameInput.addEventListener('input', (e) => {
                const val = e.target.value.trim();
                const displaySpan = document.getElementById('display-socio-name');
                const cardHolder = document.getElementById('card-holder-name');
                
                if (val.length > 0) {
                    displaySpan.textContent = val;
                    cardHolder.textContent = val.toUpperCase();
                } else {
                    displaySpan.textContent = 'Ti';
                    cardHolder.textContent = 'TÚ TAMBIÉN ERES PARTE';
                }
            });

            // Permitir Enter en el input de deseo
            const wishInput = document.getElementById('wish-input');
            wishInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    e.preventDefault();
                    addWishItem();
                }
            });
        }

        // --- 3. LÓGICA DE LA LISTA NAVIDEÑA INTERACTIVA ---
        function setWishTarget(target) {
            currentWishTarget = target;
            const btnMe = document.getElementById('btn-type-me');
            const btnFamily = document.getElementById('btn-type-family');
            const wishInput = document.getElementById('wish-input');

            if (target === 'me') {
                btnMe.className = 'py-2.5 px-3 rounded-xl border-2 border-diners-gold bg-diners-gold/10 text-diners-navy font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition-all';
                btnFamily.className = 'py-2.5 px-3 rounded-xl border border-gray-200 bg-white text-gray-600 font-medium text-xs sm:text-sm flex items-center justify-center gap-2 hover:bg-gray-50 transition-all';
                wishInput.placeholder = 'Ej. Un reloj clásico, escapada a la playa...';
            } else {
                btnFamily.className = 'py-2.5 px-3 rounded-xl border-2 border-diners-navy bg-diners-navy/5 text-diners-navy font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition-all';
                btnMe.className = 'py-2.5 px-3 rounded-xl border border-gray-200 bg-white text-gray-600 font-medium text-xs sm:text-sm flex items-center justify-center gap-2 hover:bg-gray-50 transition-all';
                wishInput.placeholder = 'Ej. Bicicleta para mi hijo, cena familiar...';
            }
        }

        function addWishItem() {
            const input = document.getElementById('wish-input');
            const text = input.value.trim();

            if (!text) {
                showToast('Escribe primero un deseo o regalo para agregarlo a tu lista.', 'warning');
                input.focus();
                return;
            }

            const newItem = {
                id: Date.now(),
                text: text,
                target: currentWishTarget,
                completed: false
            };

            wishlist.push(newItem);
            input.value = '';
            renderWishlist();

            if (currentWishTarget === 'me') {
                showToast('¡Excelente! Agregaste un deseo exclusivo para ti a la lista.', 'gold');
            } else {
                showToast('Regalo agregado a tu lista navideña.', 'info');
            }
        }

        function quickAddMe(text, category) {
            const exists = wishlist.some(item => item.text === text);
            if (exists) {
                showToast('Este deseo ya forma parte de tu lista.', 'info');
                return;
            }

            wishlist.push({
                id: Date.now(),
                text: text,
                target: 'me',
                completed: false
            });

            renderWishlist();
            showToast(`¡Agregado para ti! (${category})`, 'gold');
        }

        function toggleWishComplete(id) {
            wishlist = wishlist.map(item => 
                item.id === id ? { ...item, completed: !item.completed } : item
            );
            renderWishlist();
        }

        function deleteWishItem(id) {
            wishlist = wishlist.filter(item => item.id !== id);
            renderWishlist();
        }

        function renderWishlist() {
            const container = document.getElementById('wishlist-items-container');
            const meCountSpan = document.getElementById('me-count');
            const navBadge = document.getElementById('nav-list-badge');

            const meItemsCount = wishlist.filter(i => i.target === 'me').length;
            meCountSpan.textContent = meItemsCount;
            navBadge.textContent = meItemsCount;

            if (wishlist.length === 0) {
                container.innerHTML = `
                    <li class="text-center py-10 text-gray-500 text-sm">
                        Tu lista está vacía. ¡Empieza agregando un deseo para ti!
                    </li>
                `;
                return;
            }

            // Ordenar para que los deseos "Para Mí" destaquen visualmente
            container.innerHTML = wishlist.map(item => {
                const isMe = item.target === 'me';
                return `
                    <li class="flex items-center justify-between gap-3 p-3 rounded-xl transition-all ${
                        isMe 
                        ? 'bg-diners-gold/15 border border-diners-gold/60 shadow-sm' 
                        : 'bg-white/80 border border-gray-200/80'
                    }">
                        <button type="button" onclick="toggleWishComplete(${item.id})" class="flex items-center gap-3 text-left flex-1 group">
                            <span class="w-6 h-6 rounded-full flex items-center justify-center flex-shrink-0 transition-colors ${
                                item.completed 
                                ? 'bg-diners-emerald text-white' 
                                : (isMe ? 'border-2 border-diners-goldDark text-diners-goldDark' : 'border border-gray-300 text-transparent group-hover:border-diners-navy')
                            }">
                                <i class="fa-solid fa-check text-xs"></i>
                            </span>
                            <span class="text-sm sm:text-base font-medium ${item.completed ? 'line-through text-gray-400' : 'text-diners-navy'}">
                                ${escapeHTML(item.text)}
                            </span>
                        </button>

                        <div class="flex items-center gap-2 flex-shrink-0">
                            ${isMe 
                                ? `<span class="px-2.5 py-0.5 rounded-full bg-diners-navy text-diners-gold text-[10px] font-bold uppercase tracking-wider flex items-center gap-1">
                                     <i class="fa-solid fa-star text-[9px]"></i> Para Mí
                                   </span>`
                                : `<span class="px-2.5 py-0.5 rounded-full bg-gray-100 text-gray-600 text-[10px] font-semibold uppercase tracking-wider">
                                     Familia
                                   </span>`
                            }
                            <button type="button" onclick="deleteWishItem(${item.id})" class="text-gray-400 hover:text-red-600 p-1.5 transition-colors" title="Eliminar">
                                <i class="fa-solid fa-trash-can text-xs"></i>
                            </button>
                        </div>
                    </li>
                `;
            }).join('');
        }

        function copyWishlistToClipboard() {
            const socioName = document.getElementById('socio-name').value.trim() || 'Mi Lista';
            let textToCopy = `✨ Lista Navideña Días Diners (${socioName}) ✨\n"Que esta Navidad no te olvides de ti"\n\n`;
            
            wishlist.forEach(item => {
                const tag = item.target === 'me' ? '⭐ [PARA MÍ]' : '🎁 [FAMILIA]';
                const check = item.completed ? '✅' : '⬜';
                textToCopy += `${check} ${tag} ${item.text}\n`;
            });

            textToCopy += `\nDescubre tus beneficios en Días Diners Club Ecuador.`;

            // Uso de textarea temporal + document.execCommand('copy') para compatibilidad garantizada en iframes
            const tempTextArea = document.createElement('textarea');
            tempTextArea.value = textToCopy;
            document.body.appendChild(tempTextArea);
            tempTextArea.select();
            try {
                document.execCommand('copy');
                showToast('¡Lista copiada! Compártela o guárdala para tus compras Días Diners.', 'gold');
            } catch (err) {
                showToast('No se pudo copiar automáticamente.', 'warning');
            }
            document.body.removeChild(tempTextArea);
        }

        // --- 4. CATÁLOGO DE BENEFICIOS Y MODAL ---
        function renderBenefits(filter) {
            const grid = document.getElementById('benefits-grid');
            const filtered = filter === 'all' 
                ? benefitsData 
                : benefitsData.filter(b => b.focus === filter);

            grid.innerHTML = filtered.map(item => `
                <article class="group bg-diners-cream rounded-3xl overflow-hidden border border-diners-sand hover:border-diners-gold/60 shadow-sm hover:shadow-xl transition-all duration-300 flex flex-col">
                    <div class="relative h-56 overflow-hidden bg-diners-navy">
                        <img 
                            src="${item.image}" 
                            alt="${item.title}" 
                            onerror="this.src='https://placehold.co/800x500/0A1628/D4AF37?text=Dias+Diners+Club'"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                        >
                        <div class="absolute inset-0 bg-gradient-to-t from-diners-navy/80 via-transparent to-transparent"></div>
                        <span class="absolute top-4 left-4 px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider ${
                            item.focus === 'para-ti' 
                            ? 'bg-diners-gold text-diners-navy' 
                            : 'bg-diners-navy/90 text-white border border-white/20'
                        }">
                            ${item.focus === 'para-ti' ? '<i class="fa-solid fa-star mr-1"></i>' : '<i class="fa-solid fa-gift mr-1"></i>'}
                            ${item.focusLabel}
                        </span>
                        <span class="absolute bottom-3 left-4 text-xs font-medium text-diners-goldLight">
                            ${item.category}
                        </span>
                    </div>

                    <div class="p-6 flex-1 flex flex-col justify-between">
                        <div>
                            <h3 class="font-serif text-2xl font-bold text-diners-navy group-hover:text-diners-goldDark transition-colors">
                                ${item.title}
                            </h3>
                            <p class="text-sm text-gray-600 mt-2 leading-relaxed">
                                ${item.description}
                            </p>
                        </div>

                        <div class="mt-6 pt-4 border-t border-diners-sand">
                            <p class="text-xs font-bold text-diners-navy mb-4 flex items-center gap-2">
                                <i class="fa-solid fa-tag text-diners-goldDark"></i>
                                <span>${item.perk}</span>
                            </p>
                            <div class="flex items-center gap-2">
                                <button onclick="openBenefitModal('${item.id}')" class="flex-1 bg-diners-navy hover:bg-diners-deep text-white text-xs font-semibold py-3 px-4 rounded-full transition-colors">
                                    Ver detalle
                                </button>
                                <button onclick="addBenefitToWishlist('${item.id}')" class="w-10 h-10 rounded-full border border-diners-gold text-diners-navy hover:bg-diners-gold transition-colors flex items-center justify-center" title="Agregar a mi lista">
                                    <i class="fa-solid fa-plus"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function filterBenefits(filter) {
            document.querySelectorAll('.filter-btn').forEach(btn => {
                if (btn.dataset.filter === filter) {
                    btn.className = 'filter-btn active px-4 py-2 rounded-full text-xs sm:text-sm font-semibold bg-diners-navy text-white transition-all';
                } else {
                    btn.className = 'filter-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold text-diners-navy hover:bg-white transition-all';
                }
            });
            renderBenefits(filter);
        }

        function openBenefitModal(id) {
            const item = benefitsData.find(b => b.id === id);
            if (!item) return;

            document.getElementById('modal-img').src = item.image;
            document.getElementById('modal-badge').textContent = item.focusLabel;
            document.getElementById('modal-category').textContent = item.category;
            document.getElementById('modal-title').textContent = item.title;
            document.getElementById('modal-desc').textContent = item.description;
            document.getElementById('modal-perk').textContent = item.perk;

            const addBtn = document.getElementById('modal-add-btn');
            addBtn.onclick = () => {
                addBenefitToWishlist(item.id);
                closeModal();
            };

            const modal = document.getElementById('benefit-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal() {
            const modal = document.getElementById('benefit-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function addBenefitToWishlist(id) {
            const item = benefitsData.find(b => b.id === id);
            if (!item) return;

            const target = item.focus === 'para-ti' ? 'me' : 'family';
            wishlist.push({
                id: Date.now(),
                text: `${item.title} (${item.perk})`,
                target: target,
                completed: false
            });

            renderWishlist();
            showToast(`"${item.title}" se añadió a tu Lista Navideña.`, 'gold');
        }

        // --- 5. SISTEMA DE NOTIFICACIONES TOAST ---
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            
            const styles = type === 'gold' 
                ? 'bg-diners-navy text-white border-l-4 border-diners-gold' 
                : (type === 'warning' ? 'bg-diners-burgundy text-white border-l-4 border-diners-gold' : 'bg-diners-navy text-white border-l-4 border-white');

            toast.className = `${styles} px-5 py-3.5 rounded-xl shadow-2xl text-xs sm:text-sm font-medium flex items-center gap-3 pointer-events-auto transform transition-all duration-300 translate-y-2 opacity-0 max-w-sm`;
            toast.innerHTML = `
                <i class="fa-solid ${type === 'gold' ? 'fa-star text-diners-gold' : 'fa-circle-info text-diners-gold'}"></i>
                <span>${message}</span>
            `;

            container.appendChild(toast);

            // Animación entrada
            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            // Auto eliminar
            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        function escapeHTML(str) {
            return str.replace(/[&<>'"]/g, tag => ({
                '&': '&amp;',
                '<': '&lt;',
                '>': '&gt;',
                "'": '&#39;',
                '"': '&quot;'
            }[tag]));
        }
    </script>
</body>
</html>
