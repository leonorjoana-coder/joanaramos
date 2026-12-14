<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Convite Especial</title>
    <!-- Carregando Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Carregando fonte Google Fonts (Plus Jakarta Sans) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap" rel="stylesheet">
    <!-- Biblioteca de Confetes Geométricos -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.2/dist/confetti.browser.min.js"></script>

    <style>
        /* Estilos base e prevenção de rolagem indesejada no iPhone */
        * {
            font-family: 'Plus Jakarta Sans', sans-serif;
            -webkit-tap-highlight-color: transparent;
            user-select: none;
            -webkit-user-select: none;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100dvh; /* Altura dinâmica ideal para Safari iOS */
            overflow: hidden;
            touch-action: manipulation;
        }

        /* Animação suave de fundo */
        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .romantic-bg {
            background: linear-gradient(-45deg, #ffe4e6, #fecdd3, #fbcfe8, #fda4af);
            background-size: 400% 400%;
            animation: gradientBG 12s ease infinite;
        }

        /* Efeito Glassmorphism */
        .glass-card {
            background: rgba(255, 255, 255, 0.82);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.95);
            box-shadow: 0 20px 40px -15px rgba(225, 29, 72, 0.2);
        }

        /* Animação de pulso suave para o ícone central */
        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            25% { transform: scale(1.1); }
            45% { transform: scale(0.98); }
            65% { transform: scale(1.06); }
        }

        .animate-heartbeat {
            animation: heartbeat 2s infinite ease-in-out;
        }

        /* Partículas geométricas flutuantes no fundo */
        @keyframes floatUp {
            0% {
                transform: translateY(100vh) scale(0.6) rotate(0deg);
                opacity: 0;
            }
            20% {
                opacity: 0.45;
            }
            80% {
                opacity: 0.45;
            }
            100% {
                transform: translateY(-15vh) scale(1.1) rotate(180deg);
                opacity: 0;
            }
        }

        .floating-particle {
            position: fixed;
            bottom: -10vh;
            pointer-events: none;
            z-index: 1;
            animation: floatUp linear forwards;
        }

        /* Transição suave quando o botão NÃO foge */
        #btn-nao {
            transition: left 0.25s cubic-bezier(0.34, 1.56, 0.64, 1), 
                        top 0.25s cubic-bezier(0.34, 1.56, 0.64, 1),
                        transform 0.2s ease;
        }
    </style>
</head>
<body class="romantic-bg flex items-center justify-center p-5 relative">

    <!-- Container de partículas geométricas decorativas -->
    <div id="particles-container" class="fixed inset-0 pointer-events-none overflow-hidden z-0"></div>

    <!-- TELA 1: O CONVITE -->
    <main id="invite-card" class="glass-card relative z-10 w-full max-w-sm rounded-3xl p-7 text-center transition-all duration-500">
        <!-- Ícone Vetorial Minimalista -->
        <div class="w-20 h-20 mx-auto mb-5 bg-rose-100 rounded-full flex items-center justify-center shadow-inner animate-heartbeat text-rose-600">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-9 h-9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M8 22h8"></path>
                <path d="M12 15v7"></path>
                <path d="M12 15a5 5 0 0 0 5-5c0-2-.5-4-2-8H9c-1.5 4-2 6-2 8a5 5 0 0 0 5 5Z"></path>
            </svg>
        </div>

        <!-- Etiqueta e Título -->
        <span class="inline-block px-3.5 py-1 mb-3 text-xs font-bold tracking-wider text-rose-600 uppercase bg-rose-100/90 rounded-full">
            Convite Oficial
        </span>
        
        <h1 class="text-2xl sm:text-3xl font-extrabold text-slate-800 leading-tight mb-3">
            Vamos sair para jantar hoje?
        </h1>

        <p id="subtitle-text" class="text-sm sm:text-base text-slate-600 mb-8 min-h-[44px] flex items-center justify-center transition-all duration-300">
            Prometo que vai ser uma noite incrível.
        </p>

        <!-- Área dos Botões -->
        <div id="buttons-wrapper" class="flex items-center justify-center gap-4 min-h-[56px]">
            <!-- Botão SIM -->
            <button id="btn-sim" type="button"
                class="px-8 py-3.5 bg-gradient-to-r from-rose-500 to-pink-600 hover:from-rose-600 hover:to-pink-700 active:scale-95 text-white font-bold text-lg rounded-2xl shadow-lg shadow-rose-500/30 transition-all duration-200 cursor-pointer z-20">
                Sim
            </button>

            <!-- Botão NÃO (Fugitivo) -->
            <button id="btn-nao" type="button"
                class="px-7 py-3.5 bg-white/95 text-slate-600 font-semibold text-base rounded-2xl border border-slate-200 shadow-sm cursor-pointer z-30">
                Não
            </button>
        </div>
    </main>

    <!-- TELA 2: CONFIRMAÇÃO (Oculta inicialmente) -->
    <section id="success-card" class="glass-card hidden relative z-20 w-full max-w-sm rounded-3xl p-7 text-center transform scale-95 opacity-0 transition-all duration-500">
        <div class="w-20 h-20 mx-auto mb-5 bg-gradient-to-tr from-rose-500 to-pink-500 rounded-full flex items-center justify-center shadow-lg shadow-rose-500/30 animate-heartbeat text-white">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-10 h-10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <polyline points="20 6 9 17 4 12"></polyline>
            </svg>
        </div>

        <h2 class="text-lg sm:text-xl font-extrabold text-slate-800 mb-5 leading-snug">
            Combinado! Esteja linda às 20 hrs, eu faço a reserva!
        </h2>

        <div class="inline-flex items-center gap-2 px-4 py-2 mb-6 bg-rose-50/90 rounded-2xl border border-rose-100 text-rose-700 text-sm font-semibold">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <circle cx="12" cy="12" r="10"></circle>
                <polyline points="12 6 12 12 16 14"></polyline>
            </svg>
            <span>Hoje às 20:00</span>
        </div>

        <!-- Botões de Ação Pós-Aceite -->
        <div class="flex flex-col gap-3">
            <a href="https://wa.me/?text=Aceito%20o%20convite!%20Estarei%20pronta%20%C3%A0s%2020%20hrs."
               target="_blank" rel="noopener noreferrer"
               class="w-full py-3.5 px-5 bg-gradient-to-r from-emerald-500 to-green-600 hover:from-emerald-600 hover:to-green-700 active:scale-95 text-white font-bold text-base rounded-2xl shadow-md shadow-emerald-500/25 transition-all flex items-center justify-center gap-2">
                <span>Avisar no WhatsApp</span>
            </a>

            <button id="btn-calendar" type="button"
                class="w-full py-3 px-5 bg-white/90 hover:bg-white active:scale-95 text-slate-700 font-semibold text-sm rounded-2xl border border-rose-200/80 shadow-sm transition-all flex items-center justify-center gap-2 cursor-pointer">
                <span>Adicionar ao Calendário</span>
            </button>
        </div>
    </section>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const btnSim = document.getElementById('btn-sim');
            const btnNao = document.getElementById('btn-nao');
            const btnCalendar = document.getElementById('btn-calendar');
            const subtitleText = document.getElementById('subtitle-text');
            const inviteCard = document.getElementById('invite-card');
            const successCard = document.getElementById('success-card');
            const particlesContainer = document.getElementById('particles-container');

            let dodgeCount = 0;
            let simScale = 1;
            let isDetached = false;

            // Frases divertidas sem emojis para tentativas de clicar em "Não"
            const playfulSubtitles = [
                "Ops, botão errado.",
                "Tem certeza? O jantar vai ser especial.",
                "Tente o outro botão.",
                "Hoje não tem essa opção.",
                "Olha como o botão Sim está ficando melhor.",
                "Não tem escapatória hoje.",
                "Erro: opção inválida."
            ];

            const playfulButtonLabels = [
                "Não",
                "Tem certeza?",
                "Ops, botão errado",
                "Tente o outro",
                "Opção indisponível",
                "Clique no Sim",
                "Impossível"
            ];

            // Move o botão "Não" para uma posição aleatória segura dentro da tela do celular
            function dodgeButton(e) {
                if (e) {
                    e.preventDefault();
                    e.stopPropagation();
                }

                // Desanexa o botão do card para flutuar livremente pela tela
                if (!isDetached) {
                    const rect = btnNao.getBoundingClientRect();
                    btnNao.style.position = 'fixed';
                    btnNao.style.left = `${rect.left}px`;
                    btnNao.style.top = `${rect.top}px`;
                    btnNao.style.margin = '0';
                    document.body.appendChild(btnNao);
                    isDetached = true;
                }

                // Atualiza o texto do botão e do subtítulo
                const subtitleIndex = dodgeCount % playfulSubtitles.length;
                const labelIndex = (dodgeCount + 1) % playfulButtonLabels.length;
                subtitleText.textContent = playfulSubtitles[subtitleIndex];
                btnNao.textContent = playfulButtonLabels[labelIndex];

                // Calcula limites seguros da viewport (margem de 24px)
                const padding = 24;
                const viewportWidth = window.innerWidth;
                const viewportHeight = window.innerHeight;
                const btnRect = btnNao.getBoundingClientRect();
                const btnWidth = btnRect.width || 110;
                const btnHeight = btnRect.height || 48;

                const maxX = Math.max(padding, viewportWidth - btnWidth - padding);
                const maxY = Math.max(padding, viewportHeight - btnHeight - padding);

                let newX, newY;
                let attempts = 0;
                const currentX = parseFloat(btnNao.style.left) || 0;
                const currentY = parseFloat(btnNao.style.top) || 0;

                // Garante que o salto seja perceptível
                do {
                    newX = Math.floor(Math.random() * (maxX - padding + 1)) + padding;
                    newY = Math.floor(Math.random() * (maxY - padding + 1)) + padding;
                    attempts++;
                } while (
                    Math.hypot(newX - currentX, newY - currentY) < 90 &&
                    attempts < 15
                );

                btnNao.style.left = `${newX}px`;
                btnNao.style.top = `${newY}px`;

                // Aumenta sutilmente o botão "Sim" a cada tentativa
                dodgeCount++;
                simScale = Math.min(1.45, 1 + dodgeCount * 0.06);
                btnSim.style.transform = `scale(${simScale})`;
            }

            // Eventos para toque (iPhone/Mobile) e clique (Desktop)
            btnNao.addEventListener('touchstart', dodgeButton, { passive: false });
            btnNao.addEventListener('click', dodgeButton);
            btnNao.addEventListener('mouseover', () => {
                if (window.matchMedia('(pointer: fine)').matches) {
                    dodgeButton();
                }
            });

            // Cria partículas geométricas puras em CSS
            function createGeometricParticle() {
                const particle = document.createElement('div');
                particle.classList.add('floating-particle');

                const size = Math.floor(Math.random() * 12) + 8;
                const isCircle = Math.random() > 0.5;
                const colors = ['bg-rose-400/40', 'bg-pink-400/40', 'bg-white/60', 'bg-rose-300/50'];
                const randomColor = colors[Math.floor(Math.random() * colors.length)];

                particle.classList.add(randomColor);
                particle.style.width = `${size}px`;
                particle.style.height = `${size}px`;
                particle.style.borderRadius = isCircle ? '9999px' : '4px';
                particle.style.left = `${Math.random() * 100}vw`;
                particle.style.animationDuration = `${Math.random() * 4 + 5}s`;

                particlesContainer.appendChild(particle);

                setTimeout(() => {
                    particle.remove();
                }, 9000);
            }

            // Inicia partículas geométricas suaves
            setInterval(createGeometricParticle, 750);

            // Dispara confetes geométricos ao aceitar o convite
            function launchCelebrationConfetti() {
                if (typeof confetti !== 'function') return;

                const colors = ['#e11d48', '#fb7185', '#f43f5e', '#fda4af', '#ffffff'];
                confetti({
                    particleCount: 70,
                    spread: 70,
                    origin: { y: 0.6 },
                    colors: colors,
                    shapes: ['circle', 'square']
                });

                setTimeout(() => {
                    confetti({
                        particleCount: 45,
                        angle: 60,
                        spread: 55,
                        origin: { x: 0 },
                        colors: colors,
                        shapes: ['circle', 'square']
                    });
                    confetti({
                        particleCount: 45,
                        angle: 120,
                        spread: 55,
                        origin: { x: 1 },
                        colors: colors,
                        shapes: ['circle', 'square']
                    });
                }, 250);
            }

            // Ação ao clicar em "Sim"
            btnSim.addEventListener('click', () => {
                // Remove o botão "Não" caso esteja flutuando na tela
                if (btnNao && btnNao.parentNode) {
                    btnNao.style.display = 'none';
                }

                // Oculta o card inicial e mostra a tela de confirmação
                inviteCard.classList.add('opacity-0', 'scale-95');
                setTimeout(() => {
                    inviteCard.classList.add('hidden');
                    successCard.classList.remove('hidden');

                    requestAnimationFrame(() => {
                        successCard.classList.remove('opacity-0', 'scale-95');
                        successCard.classList.add('opacity-100', 'scale-100');
                    });

                    launchCelebrationConfetti();
                }, 280);
            });

            // Gera arquivo .ics funcional para o Calendário do iPhone (hoje às 20:00)
            btnCalendar.addEventListener('click', () => {
                const now = new Date();
                const year = now.getFullYear();
                const month = String(now.getMonth() + 1).padStart(2, '0');
                const day = String(now.getDate()).padStart(2, '0');
                const dateStr = `${year}${month}${day}`;

                const icsContent = [
                    'BEGIN:VCALENDAR',
                    'VERSION:2.0',
                    'PRODID:-//Convite Jantar//PT-BR',
                    'BEGIN:VEVENT',
                    `UID:jantar-${dateStr}-${Date.now()}@convite.app`,
                    `DTSTAMP:${dateStr}T120000`,
                    `DTSTART:${dateStr}T200000`,
                    `DTEND:${dateStr}T223000`,
                    'SUMMARY:Jantar hoje',
                    'DESCRIPTION:Esteja linda às 20 hrs, eu faço a reserva!',
                    'END:VEVENT',
                    'END:VCALENDAR'
                ].join('\r\n');

                const blob = new Blob([icsContent], { type: 'text/calendar;charset=utf-8' });
                const url = URL.createObjectURL(blob);
                const link = document.createElement('a');
                link.href = url;
                link.setAttribute('download', 'jantar-hoje-20h.ics');
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                URL.revokeObjectURL(url);
            });
        });
    </script>
</body>
</html>
