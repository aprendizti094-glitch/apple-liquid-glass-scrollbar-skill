---
name: apple-liquid-glass-scrollbar
description: Implementação exata (copy-paste) da barra de scroll Apple HIG Liquid Glass — versão horizontal (container) e versão vertical (página inteira) — com thumb branco em repouso que transiciona suavemente para lente refrativa de vidro líquido (SVG feDisplacementMap com dispersão cromática RGB) ao clicar/segurar/arrastar, física de mola amortecida (damped spring) e deformação por velocidade.
---

# Apple HIG Liquid Glass Scrollbar (Horizontal & Vertical)

Esta skill contém o **código exato e completo** da barra de rolagem **Apple Liquid Glass** (Horizontal e Vertical). Outro agente pode **copiar e colar diretamente** os blocos HTML, SVG, CSS e JavaScript abaixo sem precisar recalcular mapas de refração, gradientes ou física de mola.

## Comportamento visual e físico
- **Estado em repouso:** Thumb em cápsula branca sólida (`#FFFFFF`, `52×30px` na horizontal / `30×52px` na vertical) sobre trilho pill translúcido com preenchimento azul (`#2D77E2` Light / `#2E86FF` Dark).
- **Estado ao clicar, segurar e arrastar (`.is-dragging` / `:active`):** Transição fluida (`380ms–460ms cubic-bezier(0.22, 1, 0.36, 1)`) do núcleo branco para **vidro líquido transparente** com:
  - Refração real via filtro SVG `feDisplacementMap` + dispersão cromática nos canais R (`13.5`), G (`14.6`) e B (`15.8`).
  - Três anéis especulares SVG (menisco, brilho especular e contorno).
  - **Física de mola amortecida** (*damped spring*) no `scale` (`1.00` → `1.04` hover → `1.15` drag) + **estiramento líquido por velocidade** (`--lg-stretch-x` / `--lg-stretch-y`) + interpolação exponencial suave do scroll.
- **Acessibilidade e modos:** Suporte a teclado (`ArrowLeft/Right` ou `ArrowUp/Down`, `Home`, `End`), Light/Dark Mode, `prefers-reduced-transparency: reduce` e `prefers-reduced-motion: reduce`.

---

## 1. Versão Horizontal (para containers com `overflow-x: auto`)

> **Adaptação mínima necessária:** garanta que o container rolável tenha `id="teamHeatmapScroll"` e classe `.apple-heatmap-scroll` (ou ajuste apenas o seletor na linha 1 do JavaScript).

### 1.1 HTML + Filtro SVG de Refração (Horizontal)

```html
<!-- Container rolável (exemplo) -->
<div class="apple-heatmap-scroll" id="teamHeatmapScroll">
    <!-- Seu conteúdo largo aqui -->
</div>

<!-- Barra de Scroll Liquid Glass Horizontal -->
<div class="apple-liquid-scrollbar"
     id="heatmapLiquidScrollbar"
     role="scrollbar"
     aria-controls="teamHeatmapScroll"
     aria-orientation="horizontal"
     aria-valuemin="0"
     aria-valuemax="100"
     aria-valuenow="0"
     aria-label="Rolagem horizontal"
     tabindex="0"
     hidden>
    <div class="apple-liquid-track" id="heatmapLiquidTrack">
        <div class="apple-liquid-fill" id="heatmapLiquidFill"></div>
        <div class="apple-liquid-thumb" id="heatmapLiquidThumb">
            <div class="apple-liquid-lens"></div>
            <div class="apple-liquid-core"></div>
            <svg class="apple-liquid-rim" viewBox="0 0 52 30" fill="none" aria-hidden="true">
                <defs>
                    <linearGradient id="lgMeniscus" x1="0" y1="0" x2="1" y2="1">
                        <stop offset="0%" stop-color="#2D77E2" stop-opacity="0.22" />
                        <stop offset="32%" stop-color="#FFFFFF" stop-opacity="0" />
                        <stop offset="68%" stop-color="#FFFFFF" stop-opacity="0" />
                        <stop offset="100%" stop-color="#647084" stop-opacity="0.22" />
                    </linearGradient>
                    <linearGradient id="lgSpecular" x1="0.15" y1="0" x2="0.85" y2="1">
                        <stop offset="0%" stop-color="#68AEFF" stop-opacity="0.95" />
                        <stop offset="22%" stop-color="#FFFFFF" stop-opacity="0.98" />
                        <stop offset="50%" stop-color="#FFFFFF" stop-opacity="0.45" />
                        <stop offset="78%" stop-color="#FFFFFF" stop-opacity="0.95" />
                        <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0.85" />
                    </linearGradient>
                    <linearGradient id="lgContour" x1="0" y1="0.5" x2="1" y2="0.5">
                        <stop offset="0%" stop-color="#141E30" stop-opacity="0.56" />
                        <stop offset="25%" stop-color="#325FA5" stop-opacity="0.26" />
                        <stop offset="50%" stop-color="#7890B8" stop-opacity="0.20" />
                        <stop offset="75%" stop-color="#505A6E" stop-opacity="0.24" />
                        <stop offset="100%" stop-color="#1C2434" stop-opacity="0.50" />
                    </linearGradient>
                </defs>
                <rect x="2.1" y="2.1" width="47.8" height="25.8" rx="12.9" stroke="url(#lgMeniscus)" stroke-width="2.2" />
                <rect x="1.25" y="1.25" width="49.5" height="27.5" rx="13.75" stroke="url(#lgSpecular)" stroke-width="1.25" />
                <rect class="lg-contour-rect" x="0.45" y="0.45" width="51.1" height="29.1" rx="14.55" stroke="url(#lgContour)" stroke-width="0.85" />
            </svg>
        </div>
    </div>
</div>

<!-- Filtro SVG de Lente Refrativa (obrigatório na página) -->
<svg width="0" height="0" aria-hidden="true" focusable="false" style="position:absolute;width:0;height:0;overflow:hidden;pointer-events:none;">
    <defs>
        <filter id="appleLiquidGlassLens"
                x="0%" y="0%" width="100%" height="100%"
                filterUnits="objectBoundingBox"
                primitiveUnits="userSpaceOnUse"
                color-interpolation-filters="sRGB">
            <feImage x="0" y="0" width="52" height="30" preserveAspectRatio="none" result="lensMap"
                     href="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADQAAAAeCAYAAABjTz27AAAEKklEQVR4nM2YMW7bShCGP5JLMpdw8y7hRlVO4E5Ip0LA6925c5cuJ0iRNl1OkCpNLvEukCBIjMgmRe7yYZYz5FqGHeU90MoA46UFkdKnmZ35Z7Pr6+uBI+3sCu48NAGaAXqWMXluk0GTw10BZ6+Pv9f96g3nl7Dbw20HzRcIPYQAw9E/w+9bBuQZ5DkUDv75G25L2FVw/uZ/AK22sPsK3R76fnTvYQjAgkBiWQZFDq4A56B0UFXwaQurt78JdLGBmxZ+foP9HroO+g68REeABo3QsByMeC5QBlRCVUJXwcdXcFPDxbsjgNZr+PEd2nb0CaifgYLBLBUlhclTIAe+hL6CroYXNbxfw/r9E0CbC/j+4yFMCuTD86ZckLRzEBRIolRXsK+hruHdBWw+PALU3hzAJNGZIhS0KLBsyuXy+HyEGhRIotQLVAX1fvbUJqDtCr79nGH2nUL1un/86OEZI5QbkKRdAaEErz9w1UGt/nYF208J0OU5fN0pSJpmaXR8UhAsQkvB2JrP+0ig5PPjfvJQCpR5B2/O4fKzAu0FRiHSPdMlMBadpdPtXoS8NCRAs8IFKAN0QaHUDUosAnW39wHSqDyAWRhkskEb7DBeF8NYXWUVMHMBcj2UBnR1Bl8ahfD3PcKEE8Aklg2Qa1YUKJC5QCmQKIrXZ/L/HfRh/vIR4CAip4I5hLKIRQ9QiHtVFL2uodEvr91/0Gt7bWqip7ZhhIgNV6GyMBcO035uaBSEZNUH3FtPbFmyr+Kq15lJJV0dTVonD59w8NqfYEHX9Fe2a9lXWTOGzQShXWOrkp86SoP+MVEce2G66rXLmzH38kJh9Drmqeanz/+ASA3JvraCpaNMSAqZK+5GWSFlTzqyeNx8xQxpumo4EdRglTb98kmPFLe+mUvtLhpw4i24PbhOy6C4V0CpKMPpYIK1Fmv8omZk8Gyhb8A3ID01KoXyFlw5DlGyWheOUdPSLVoqhl0iJTctHS2triGFSYEUyjSnrGIRqNqNkrysZn0UAa3ROlXYApUlUMvyTHsmTStT/5PuVEEtPgGJUhX5LQJPhF4Ek5tV3YpslwhF18IhYEtBTT0xzNGJcsxEs04EEUTHnctVAiQmM8Wrj+N8UdVjxOJGKyF0GiVxic7SaZekmxfv5+jYnCZuw+j25SMTa30D9YtxCpQRVw4kZEKMUAoU000r3pIRsvLsw7xnLM1SmFaEAY8AyXwuhw4yq0egejyUMKDoMmhNmmM5Ikk5r/vHovMApoXN+gkgMTlJkeOhQ6DoclAh/ekZgEwYewMSmA5aBWpaWG+OPJf7oG+UA72YduJyQOESRbFg2baiEKwg2P7RvfNy+x9PTuWUUo5eBaqT/lSMUFbllrSYcmEePC3dVpdP3/fLs+3PyQPk0DxKomeI0FQUPPx1dfy9/wIhRBdDfHlkkQAAAABJRU5ErkJggg==" />
            <feDisplacementMap in="SourceGraphic" in2="lensMap" scale="13.5" xChannelSelector="R" yChannelSelector="G" result="dispR" />
            <feColorMatrix in="dispR" type="matrix" values="1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0" result="chR" />
            <feDisplacementMap in="SourceGraphic" in2="lensMap" scale="14.6" xChannelSelector="R" yChannelSelector="G" result="dispG" />
            <feColorMatrix in="dispG" type="matrix" values="0 0 0 0 0  0 1 0 0 0  0 0 0 0 0  0 0 0 1 0" result="chG" />
            <feDisplacementMap in="SourceGraphic" in2="lensMap" scale="15.8" xChannelSelector="R" yChannelSelector="G" result="dispB" />
            <feColorMatrix in="dispB" type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 1 0 0  0 0 0 1 0" result="chB" />
            <feBlend in="chR" in2="chG" mode="screen" result="chRG" />
            <feBlend in="chRG" in2="chB" mode="screen" result="refracted" />
        </filter>
    </defs>
</svg>
```

### 1.2 CSS Completo (Horizontal)

```css
.apple-heatmap-scroll {
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    scrollbar-width: none !important;
    -ms-overflow-style: none;
}

.apple-heatmap-scroll::-webkit-scrollbar {
    display: none !important;
    width: 0 !important;
    height: 0 !important;
}

/* Liquid Glass Horizontal Scrubber */
.apple-liquid-scrollbar {
    height: 34px;
    display: flex;
    align-items: center;
    padding: 0 4px;
    margin-top: 10px;
    user-select: none;
    outline: none;
}

.apple-liquid-scrollbar[hidden] {
    display: none !important;
}

.apple-liquid-scrollbar:focus-visible .apple-liquid-thumb {
    box-shadow:
        0 0 0 2px var(--hig-accent, #007AFF),
        0 6px 14px rgba(15, 23, 42, 0.10);
}

.apple-liquid-track {
    position: relative;
    width: 100%;
    height: 9px;
    border-radius: 9999px;
    background: rgba(132, 139, 154, 0.24);
    cursor: pointer;
}

[data-bs-theme="dark"] .apple-liquid-track,
[data-theme="dark"] .apple-liquid-track {
    background: rgba(255, 255, 255, 0.18);
}

.apple-liquid-fill {
    position: absolute;
    left: 0;
    top: 0;
    height: 100%;
    width: 27px;
    border-radius: 9999px;
    background: #2D77E2;
    pointer-events: none;
}

[data-bs-theme="dark"] .apple-liquid-fill,
[data-theme="dark"] .apple-liquid-fill {
    background: #2E86FF;
}

.apple-liquid-thumb {
    --lg-scale: 1;
    --lg-stretch-x: 1;
    --lg-stretch-y: 1;
    position: absolute;
    top: 50%;
    left: 0;
    width: 52px;
    height: 30px;
    border-radius: 9999px;
    transform: translateY(-50%) scale(calc(var(--lg-scale) * var(--lg-stretch-x)), calc(var(--lg-scale) * var(--lg-stretch-y)));
    transform-origin: center center;
    will-change: transform, left;
    cursor: grab;
    touch-action: none;
    background: transparent;
    box-shadow:
        0 0 0 0.5px rgba(0, 0, 0, 0.08),
        0 2px 6px rgba(15, 23, 42, 0.16),
        0 1px 2px rgba(15, 23, 42, 0.08);
    transition: box-shadow 420ms cubic-bezier(0.22, 1, 0.36, 1);
}

.apple-liquid-lens {
    position: absolute;
    inset: 0;
    border-radius: 9999px;
    overflow: hidden;
    clip-path: inset(0 round 9999px);
    background: transparent;
    pointer-events: none;
    opacity: 0;
    transform: scale(0.94);
    -webkit-backdrop-filter: saturate(112%) contrast(1.02);
    backdrop-filter: url(#appleLiquidGlassLens);
    transition:
        opacity 420ms cubic-bezier(0.22, 1, 0.36, 1),
        transform 460ms cubic-bezier(0.22, 1, 0.36, 1);
}

.apple-liquid-core {
    position: absolute;
    inset: 0;
    border-radius: 9999px;
    pointer-events: none;
    background: #FFFFFF;
    opacity: 1;
    transform: scale(1);
    box-shadow: inset 0 -1px 2px rgba(15, 23, 42, 0.04);
    transition:
        opacity 380ms cubic-bezier(0.22, 1, 0.36, 1),
        transform 440ms cubic-bezier(0.22, 1, 0.36, 1);
}

.apple-liquid-rim {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    display: block;
    opacity: 0;
    transform: scale(0.92);
    transition:
        opacity 420ms cubic-bezier(0.22, 1, 0.36, 1),
        transform 460ms cubic-bezier(0.22, 1, 0.36, 1);
}

.apple-liquid-scrollbar.is-dragging .apple-liquid-thumb,
.apple-liquid-thumb:active {
    cursor: grabbing;
    box-shadow:
        0 10px 24px rgba(15, 23, 42, 0.16),
        0 3px 8px rgba(15, 23, 42, 0.08);
}

.apple-liquid-scrollbar.is-dragging .apple-liquid-lens,
.apple-liquid-thumb:active .apple-liquid-lens {
    opacity: 1;
    transform: scale(1);
}

.apple-liquid-scrollbar.is-dragging .apple-liquid-core,
.apple-liquid-thumb:active .apple-liquid-core {
    opacity: 0;
    transform: scale(0.88);
}

.apple-liquid-scrollbar.is-dragging .apple-liquid-rim,
.apple-liquid-thumb:active .apple-liquid-rim {
    opacity: 1;
    transform: scale(1);
}

[data-bs-theme="dark"] .apple-liquid-thumb,
[data-theme="dark"] .apple-liquid-thumb {
    box-shadow:
        0 0 0 0.5px rgba(255, 255, 255, 0.18),
        0 2px 8px rgba(0, 0, 0, 0.36);
}

[data-bs-theme="dark"] .apple-liquid-scrollbar.is-dragging .apple-liquid-thumb,
[data-bs-theme="dark"] .apple-liquid-thumb:active,
[data-theme="dark"] .apple-liquid-scrollbar.is-dragging .apple-liquid-thumb,
[data-theme="dark"] .apple-liquid-thumb:active {
    box-shadow: 0 8px 22px rgba(0, 0, 0, 0.48);
}

[data-bs-theme="dark"] .apple-liquid-rim .lg-contour-rect,
[data-theme="dark"] .apple-liquid-rim .lg-contour-rect {
    stroke: rgba(255, 255, 255, 0.36);
}

@media (prefers-reduced-transparency: reduce) {
    .apple-liquid-lens {
        -webkit-backdrop-filter: none !important;
        backdrop-filter: none !important;
        opacity: 0 !important;
    }

    .apple-liquid-scrollbar.is-dragging .apple-liquid-core,
    .apple-liquid-thumb:active .apple-liquid-core {
        opacity: 1 !important;
        transform: none !important;
    }
}

@media (prefers-reduced-motion: reduce) {
    .apple-liquid-thumb,
    .apple-liquid-lens,
    .apple-liquid-core,
    .apple-liquid-rim {
        transition: none !important;
    }

    .apple-liquid-thumb:hover,
    .apple-liquid-scrollbar.is-dragging .apple-liquid-thumb,
    .apple-liquid-thumb:active {
        --lg-scale: 1 !important;
        --lg-stretch-x: 1 !important;
        --lg-stretch-y: 1 !important;
    }
}
```

### 1.3 JavaScript Completo com Física de Mola Amortecida (Horizontal)

```javascript
document.addEventListener('DOMContentLoaded', function() {
    const heatmapScroll = document.getElementById('teamHeatmapScroll') || document.querySelector('.apple-heatmap-scroll');
    const liquidScrollbar = document.getElementById('heatmapLiquidScrollbar');
    const liquidTrack = document.getElementById('heatmapLiquidTrack');
    const liquidFill = document.getElementById('heatmapLiquidFill');
    const liquidThumb = document.getElementById('heatmapLiquidThumb');

    function updateLiquidScrollbar() {
        if (!heatmapScroll || !liquidScrollbar || !liquidTrack || !liquidFill || !liquidThumb) {
            return;
        }
        const maxScroll = heatmapScroll.scrollWidth - heatmapScroll.clientWidth;
        if (maxScroll <= 1) {
            liquidScrollbar.hidden = true;
            return;
        }

        liquidScrollbar.hidden = false;
        const trackWidth = liquidTrack.clientWidth;
        const thumbWidth = liquidThumb.offsetWidth || 52;
        const maxThumbLeft = Math.max(1, trackWidth - thumbWidth);
        const ratio = Math.min(1, Math.max(0, heatmapScroll.scrollLeft / maxScroll));
        const thumbLeft = ratio * maxThumbLeft;

        liquidThumb.style.left = thumbLeft.toFixed(2) + 'px';
        const fillWidth = Math.min(trackWidth, thumbLeft + thumbWidth * 0.52);
        liquidFill.style.width = fillWidth.toFixed(2) + 'px';
        liquidScrollbar.setAttribute('aria-valuenow', String(Math.round(ratio * 100)));
    }

    // Liquid Glass horizontal scrubber synchronization (with real damped spring physics)
    if (heatmapScroll && liquidScrollbar && liquidTrack && liquidFill && liquidThumb) {
        let isDragging = false;
        let isHovering = false;
        let dragStartX = 0;
        let dragStartLeft = 0;
        let targetScrollLeft = heatmapScroll.scrollLeft;
        let currentScrollLeft = heatmapScroll.scrollLeft;
        let lastThumbLeft = 0;
        let springScale = 1;
        let springVel = 0;
        let targetScale = 1;
        let currentStretchX = 1;
        let currentStretchY = 1;
        let rafId = null;
        let lastTime = 0;
        const reducedMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

        function kickSpringLoop() {
            if (reducedMotion) {
                liquidThumb.style.setProperty('--lg-scale', '1');
                liquidThumb.style.setProperty('--lg-stretch-x', '1');
                liquidThumb.style.setProperty('--lg-stretch-y', '1');
                return;
            }
            if (!rafId) {
                lastTime = performance.now();
                rafId = requestAnimationFrame(stepPhysics);
            }
        }

        function stepPhysics(now) {
            const dt = Math.min(0.033, Math.max(0.004, (now - lastTime) / 1000));
            lastTime = now;

            // Smooth scroll interpolation
            const scrollDiff = targetScrollLeft - currentScrollLeft;
            if (isDragging || Math.abs(scrollDiff) >= 0.35) {
                const scrollFactor = 1 - Math.exp(-(isDragging ? 22 : 12) * dt);
                currentScrollLeft += scrollDiff * scrollFactor;
                heatmapScroll.scrollLeft = currentScrollLeft;
            } else if (Math.abs(scrollDiff) > 0) {
                currentScrollLeft = targetScrollLeft;
                heatmapScroll.scrollLeft = targetScrollLeft;
            }

            // Damped spring for thumb scale (clicar, segurar, soltar)
            const stiffness = isDragging ? 320 : 240;
            const damping = isDragging ? 19 : 17;
            const force = (targetScale - springScale) * stiffness;
            springVel = (springVel + force * dt) * Math.exp(-damping * dt);
            springScale += springVel * dt;

            // Velocity-based liquid stretch smoothed via exponential filter
            let targetSX = 1;
            let targetSY = 1;
            if (isDragging) {
                const currentLeft = parseFloat(liquidThumb.style.left) || 0;
                const delta = Math.abs(currentLeft - lastThumbLeft);
                lastThumbLeft = currentLeft;
                targetSX = 1 + Math.min(0.10, delta * 0.0055);
                targetSY = 1 - Math.min(0.05, delta * 0.0028);
            }
            const stretchFactor = 1 - Math.exp(-16 * dt);
            currentStretchX += (targetSX - currentStretchX) * stretchFactor;
            currentStretchY += (targetSY - currentStretchY) * stretchFactor;

            liquidThumb.style.setProperty('--lg-scale', springScale.toFixed(4));
            liquidThumb.style.setProperty('--lg-stretch-x', currentStretchX.toFixed(4));
            liquidThumb.style.setProperty('--lg-stretch-y', currentStretchY.toFixed(4));

            const settledScroll = !isDragging && Math.abs(targetScrollLeft - currentScrollLeft) < 0.35;
            const settledSpring = Math.abs(targetScale - springScale) < 0.001 && Math.abs(springVel) < 0.002;
            const settledStretch = Math.abs(1 - currentStretchX) < 0.001 && Math.abs(1 - currentStretchY) < 0.001;

            if (settledScroll && settledSpring && settledStretch) {
                springScale = targetScale;
                springVel = 0;
                currentStretchX = 1;
                currentStretchY = 1;
                liquidThumb.style.setProperty('--lg-scale', targetScale.toFixed(4));
                liquidThumb.style.setProperty('--lg-stretch-x', '1');
                liquidThumb.style.setProperty('--lg-stretch-y', '1');
                rafId = null;
                return;
            }

            rafId = requestAnimationFrame(stepPhysics);
        }

        heatmapScroll.addEventListener('scroll', function() {
            if (!isDragging && !rafId) {
                currentScrollLeft = heatmapScroll.scrollLeft;
                targetScrollLeft = heatmapScroll.scrollLeft;
            }
            updateLiquidScrollbar();
        }, { passive: true });

        liquidThumb.addEventListener('pointerenter', function() {
            isHovering = true;
            if (!isDragging) {
                targetScale = 1.04;
                kickSpringLoop();
            }
        });

        liquidThumb.addEventListener('pointerleave', function() {
            isHovering = false;
            if (!isDragging) {
                targetScale = 1;
                kickSpringLoop();
            }
        });

        liquidThumb.addEventListener('pointerdown', function(e) {
            e.preventDefault();
            e.stopPropagation();
            isDragging = true;
            dragStartX = e.clientX;
            dragStartLeft = parseFloat(liquidThumb.style.left) || 0;
            lastThumbLeft = dragStartLeft;
            currentScrollLeft = heatmapScroll.scrollLeft;
            targetScrollLeft = heatmapScroll.scrollLeft;
            targetScale = 1.15;
            if (!reducedMotion) {
                springVel = Math.max(springVel, 0.9);
            }
            liquidScrollbar.classList.add('is-dragging');
            if (liquidThumb.setPointerCapture) {
                liquidThumb.setPointerCapture(e.pointerId);
            }
            kickSpringLoop();
        });

        liquidThumb.addEventListener('pointermove', function(e) {
            if (!isDragging) return;
            const maxScroll = heatmapScroll.scrollWidth - heatmapScroll.clientWidth;
            const trackWidth = liquidTrack.clientWidth;
            const thumbWidth = liquidThumb.offsetWidth || 52;
            const maxThumbLeft = Math.max(1, trackWidth - thumbWidth);
            const nextLeft = Math.min(maxThumbLeft, Math.max(0, dragStartLeft + (e.clientX - dragStartX)));
            targetScrollLeft = (nextLeft / maxThumbLeft) * maxScroll;
            if (reducedMotion) {
                heatmapScroll.scrollLeft = targetScrollLeft;
            } else {
                kickSpringLoop();
            }
        });

        function endLiquidDrag(e) {
            if (!isDragging) return;
            isDragging = false;
            liquidScrollbar.classList.remove('is-dragging');
            targetScale = isHovering ? 1.04 : 1;
            if (!reducedMotion) {
                springVel = Math.min(springVel, -0.45);
            }
            if (e && liquidThumb.releasePointerCapture && liquidThumb.hasPointerCapture && liquidThumb.hasPointerCapture(e.pointerId)) {
                liquidThumb.releasePointerCapture(e.pointerId);
            }
            kickSpringLoop();
        }

        liquidThumb.addEventListener('pointerup', endLiquidDrag);
        liquidThumb.addEventListener('pointercancel', endLiquidDrag);

        liquidTrack.addEventListener('click', function(e) {
            if (e.target.closest('.apple-liquid-thumb')) return;
            const rect = liquidTrack.getBoundingClientRect();
            const thumbWidth = liquidThumb.offsetWidth || 52;
            const maxThumbLeft = Math.max(1, rect.width - thumbWidth);
            const clickX = e.clientX - rect.left - thumbWidth / 2;
            const targetLeft = Math.min(maxThumbLeft, Math.max(0, clickX));
            const maxScroll = heatmapScroll.scrollWidth - heatmapScroll.clientWidth;
            targetScrollLeft = (targetLeft / maxThumbLeft) * maxScroll;
            currentScrollLeft = heatmapScroll.scrollLeft;
            if (reducedMotion) {
                heatmapScroll.scrollLeft = targetScrollLeft;
            } else {
                kickSpringLoop();
            }
        });

        liquidScrollbar.addEventListener('keydown', function(e) {
            const maxScroll = heatmapScroll.scrollWidth - heatmapScroll.clientWidth;
            if (maxScroll <= 0) return;
            if (e.key === 'ArrowRight') {
                e.preventDefault();
                heatmapScroll.scrollLeft = Math.min(maxScroll, heatmapScroll.scrollLeft + 120);
            } else if (e.key === 'ArrowLeft') {
                e.preventDefault();
                heatmapScroll.scrollLeft = Math.max(0, heatmapScroll.scrollLeft - 120);
            } else if (e.key === 'Home') {
                e.preventDefault();
                heatmapScroll.scrollLeft = 0;
            } else if (e.key === 'End') {
                e.preventDefault();
                heatmapScroll.scrollLeft = maxScroll;
            }
        });

        if (typeof ResizeObserver === 'function') {
            const ro = new ResizeObserver(updateLiquidScrollbar);
            ro.observe(heatmapScroll);
        }
        window.addEventListener('resize', updateLiquidScrollbar);
        updateLiquidScrollbar();
    }
});
```

---

## 2. Versão Vertical (barra lateral fixa para rolagem da página `window`)

> **Importante:** para ocultar a barra nativa do navegador, adicione `html { scrollbar-width: none; } html::-webkit-scrollbar { display: none; }` no CSS global da página.

### 2.1 HTML + Filtro SVG de Refração (Vertical)

```html
<!-- VERTICAL LIQUID GLASS SCROLLBAR (Apple HIG) -->
<div class="doc-liquid-scrollbar"
     id="docLiquidScrollbar"
     role="scrollbar"
     aria-orientation="vertical"
     aria-valuemin="0"
     aria-valuemax="100"
     aria-valuenow="0"
     aria-label="Rolagem vertical da página"
     tabindex="0"
     hidden>
    <div class="doc-liquid-track" id="docLiquidTrack">
        <div class="doc-liquid-fill" id="docLiquidFill"></div>
        <div class="doc-liquid-thumb" id="docLiquidThumb">
            <div class="doc-liquid-lens"></div>
            <div class="doc-liquid-core"></div>
            <svg class="doc-liquid-rim" viewBox="0 0 30 52" fill="none" aria-hidden="true">
                <defs>
                    <linearGradient id="lgMeniscusV" x1="0" y1="0" x2="1" y2="1">
                        <stop offset="0%" stop-color="#2D77E2" stop-opacity="0.22" />
                        <stop offset="32%" stop-color="#FFFFFF" stop-opacity="0" />
                        <stop offset="68%" stop-color="#FFFFFF" stop-opacity="0" />
                        <stop offset="100%" stop-color="#647084" stop-opacity="0.22" />
                    </linearGradient>
                    <linearGradient id="lgSpecularV" x1="0" y1="0.15" x2="1" y2="0.85">
                        <stop offset="0%" stop-color="#68AEFF" stop-opacity="0.95" />
                        <stop offset="22%" stop-color="#FFFFFF" stop-opacity="0.98" />
                        <stop offset="50%" stop-color="#FFFFFF" stop-opacity="0.45" />
                        <stop offset="78%" stop-color="#FFFFFF" stop-opacity="0.95" />
                        <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0.85" />
                    </linearGradient>
                    <linearGradient id="lgContourV" x1="0.5" y1="0" x2="0.5" y2="1">
                        <stop offset="0%" stop-color="#141E30" stop-opacity="0.56" />
                        <stop offset="25%" stop-color="#325FA5" stop-opacity="0.26" />
                        <stop offset="50%" stop-color="#7890B8" stop-opacity="0.20" />
                        <stop offset="75%" stop-color="#505A6E" stop-opacity="0.24" />
                        <stop offset="100%" stop-color="#1C2434" stop-opacity="0.50" />
                    </linearGradient>
                </defs>
                <rect x="2.1" y="2.1" width="25.8" height="47.8" rx="12.9" stroke="url(#lgMeniscusV)" stroke-width="2.2" />
                <rect x="1.25" y="1.25" width="27.5" height="49.5" rx="13.75" stroke="url(#lgSpecularV)" stroke-width="1.25" />
                <rect class="lg-contour-rect-v" x="0.45" y="0.45" width="29.1" height="51.1" rx="14.55" stroke="url(#lgContourV)" stroke-width="0.85" />
            </svg>
        </div>
    </div>
</div>

<!-- Filtro SVG de Lente Refrativa Vertical -->
<svg width="0" height="0" aria-hidden="true" focusable="false" style="position:absolute;width:0;height:0;overflow:hidden;pointer-events:none;">
    <defs>
        <filter id="appleLiquidGlassLensV"
                x="0%" y="0%" width="100%" height="100%"
                filterUnits="objectBoundingBox"
                primitiveUnits="userSpaceOnUse"
                color-interpolation-filters="sRGB">
            <feImage x="0" y="0" width="30" height="52" preserveAspectRatio="none" result="lensMapV"
                     href="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAB4AAAA0CAYAAACdB4jyAAAEWElEQVR4nO2Yu27cRhSGP5JD0i+hJi+hRlWeQN0inQoB6dWpU+fOT+DCrTs/Qao0eYm8gIPAFrS7vA0Z/MMzy9m1LqsE2CLQAQ6GsiV+c85cwP/P7u7uJo6Ms1vYemhGaCZogCaDJodtAWfvj30TuJd+4fwG1h1semi+wjjAOMI0QQbkGeQ5FA7+/BU2JawrOP/wH8AX17D+C/oOhmFO72EaAetTlkGRgyvAOSgdVBX8fg0XH18JvryC+xYe/oaug76HoQevagWelooFVtVFBJdQldBX8NsvcF/D5acjwKsVfP8GbTvnDjws4HFaKs4PwQ58CUMFfQ3vavi8gtXnZ8BXl/Dt+4/QFOzHx1s9qt0ORgOr6rqCroa6hk+XcPXlCXB7fwBNqt1VPNrmElQVaw7aXDlMBlbVg+AV1N2SaejvQlxfQPswZ7eGbjNnv4VhA34LvoGxgUnnaDtn1kDeQKHcgttAuYVqY7mG+mHOjxcH4Jtzg60XWAA2li34FsYWps6yh0zZzZm3ULTglM2cmsBuEus5P5wnrQ5AW8t0TfvkCCnTNqdrnHsrwdbfjVCO0Gv0S1YDVH0C7jf7oPTM/gA9vOfiRWI7vZjmXa9RE4hZenADlBF8ewZfG4P5/QzQ8RloEtkEuXWjwMAxR3AG1g33/kw/ay3HBRJABxW+BD2Exw6EHKFQervhBhu1SwPEbqPJnuO/pZfFUWGwcLEYPNNk8uWy0d3udDQCkGS0F+yNR0aWrHsY49XKvBHj6Bj2JruDvAb2VOXpJDKeuEBOHfkb+FSRn4x0EG/gk0V+OtR+vIFPFvnpUPvxBj5Z5KdD7ccb+P/fahe+Mu0TMH5+xuf54V+++eDzeLLn+H9OMlMf2wGaLc/qRYRrPPZzdwczmgRCFArRwgjCTtpWX/Z5YVB7DirAvv59/orKUxUSZZA3hZLIIxfEdDGLKfkYyiBBimUyUfVPL8B3OiuFJIrT+0WF5lJuUvNBTEtUd+B6E1dKbxOR/plehioDJMpdae1uFvcS+XIVpFCDPi434MrZKtIYNW3oggm3SdpTz6o8LPzSWv28B03BBu/7ZVQEcLAJKiirRb2HiUTZ6szpETxL4LaZ4pqm7QwiP3UZutnQUe7OsXyJ6FHIr4jehUuWQP6GfI7oecj/kA8SPZHRfJLYUmX0UoKRYx6L/JYdWCFHJrozcQJxEnJytAm1F3QKssT1kcwdbe2CyDfzJrpGgkU3Sc7Soz5XfQ/1u9mTkjEmW1B+lQyz0G5nbbYdHtpsm0pLEtc0tldtjb5Zq8nyBFjum6w/OXEBXM/WYASHLGBMBK92s5/21/YHaAtXq2fACvmOMj0PwSFlF+p8J+BoV+zAgvbQGrhpYXV1pHv7xX5Rtm9ot1I2oUtuOGt1PL9pxXH3/nz92Nt5GhxDnrMMb8F7ne9ihgu81+q4vn5p88XNc28+wqH/I3mBrP9wlSYV7zaXh59uX3rbEv8AaAkhpVzd16kAAAAASUVORK5CYII=" />
            <feDisplacementMap in="SourceGraphic" in2="lensMapV" scale="13.5" xChannelSelector="R" yChannelSelector="G" result="dispRV" />
            <feColorMatrix in="dispRV" type="matrix" values="1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0" result="chRV" />
            <feDisplacementMap in="SourceGraphic" in2="lensMapV" scale="14.6" xChannelSelector="R" yChannelSelector="G" result="dispGV" />
            <feColorMatrix in="dispGV" type="matrix" values="0 0 0 0 0  0 1 0 0 0  0 0 0 0 0  0 0 0 1 0" result="chGV" />
            <feDisplacementMap in="SourceGraphic" in2="lensMapV" scale="15.8" xChannelSelector="R" yChannelSelector="G" result="dispBV" />
            <feColorMatrix in="dispBV" type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 1 0 0  0 0 0 1 0" result="chBV" />
            <feBlend in="chRV" in2="chGV" mode="screen" result="chRGV" />
            <feBlend in="chRGV" in2="chBV" mode="screen" result="refractedV" />
        </filter>
    </defs>
</svg>
```

### 2.2 CSS Completo (Vertical)

```css
/* Ocultar barra nativa da página */
html {
    scrollbar-width: none !important;
    -ms-overflow-style: none;
}
html::-webkit-scrollbar {
    display: none !important;
    width: 0 !important;
}

/* Vertical Premium Apple HIG Liquid Glass Scrollbar */
.doc-liquid-scrollbar {
    position: fixed;
    top: 70px;
    bottom: 18px;
    right: 8px;
    width: 34px;
    z-index: 90;
    display: flex;
    justify-content: center;
    padding: 4px 0;
    user-select: none;
    outline: none;
}

.doc-liquid-scrollbar[hidden] {
    display: none !important;
}

.doc-liquid-scrollbar:focus-visible .doc-liquid-thumb {
    box-shadow:
        0 0 0 2px var(--accent, #007AFF),
        0 6px 14px rgba(15, 23, 42, 0.12);
}

.doc-liquid-track {
    position: relative;
    width: 9px;
    height: 100%;
    border-radius: 9999px;
    background: rgba(132, 139, 154, 0.24);
    cursor: pointer;
}

[data-theme="dark"] .doc-liquid-track,
[data-bs-theme="dark"] .doc-liquid-track {
    background: rgba(255, 255, 255, 0.18);
}

.doc-liquid-fill {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 27px;
    border-radius: 9999px;
    background: #2D77E2;
    pointer-events: none;
}

[data-theme="dark"] .doc-liquid-fill,
[data-bs-theme="dark"] .doc-liquid-fill {
    background: #2E86FF;
}

.doc-liquid-thumb {
    --lg-scale: 1;
    --lg-stretch-x: 1;
    --lg-stretch-y: 1;
    position: absolute;
    left: 50%;
    top: 0;
    width: 30px;
    height: 52px;
    border-radius: 9999px;
    transform: translateX(-50%) scale(calc(var(--lg-scale) * var(--lg-stretch-x)), calc(var(--lg-scale) * var(--lg-stretch-y)));
    transform-origin: center center;
    will-change: transform, top;
    cursor: grab;
    touch-action: none;
    background: transparent;
    box-shadow:
        0 0 0 0.5px rgba(0, 0, 0, 0.08),
        0 2px 6px rgba(15, 23, 42, 0.16),
        0 1px 2px rgba(15, 23, 42, 0.08);
    transition: box-shadow 420ms cubic-bezier(0.22, 1, 0.36, 1);
}

.doc-liquid-lens {
    position: absolute;
    inset: 0;
    border-radius: 9999px;
    overflow: hidden;
    clip-path: inset(0 round 9999px);
    background: transparent;
    pointer-events: none;
    opacity: 0;
    transform: scale(0.94);
    -webkit-backdrop-filter: saturate(112%) contrast(1.02);
    backdrop-filter: url(#appleLiquidGlassLensV);
    transition:
        opacity 420ms cubic-bezier(0.22, 1, 0.36, 1),
        transform 460ms cubic-bezier(0.22, 1, 0.36, 1);
}

.doc-liquid-core {
    position: absolute;
    inset: 0;
    border-radius: 9999px;
    pointer-events: none;
    background: #FFFFFF;
    opacity: 1;
    transform: scale(1);
    box-shadow: inset 0 -1px 2px rgba(15, 23, 42, 0.04);
    transition:
        opacity 380ms cubic-bezier(0.22, 1, 0.36, 1),
        transform 440ms cubic-bezier(0.22, 1, 0.36, 1);
}

.doc-liquid-rim {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    display: block;
    opacity: 0;
    transform: scale(0.92);
    transition:
        opacity 420ms cubic-bezier(0.22, 1, 0.36, 1),
        transform 460ms cubic-bezier(0.22, 1, 0.36, 1);
}

.doc-liquid-scrollbar.is-dragging .doc-liquid-thumb,
.doc-liquid-thumb:active {
    cursor: grabbing;
    box-shadow:
        0 10px 24px rgba(15, 23, 42, 0.16),
        0 3px 8px rgba(15, 23, 42, 0.08);
}

.doc-liquid-scrollbar.is-dragging .doc-liquid-lens,
.doc-liquid-thumb:active .doc-liquid-lens {
    opacity: 1;
    transform: scale(1);
}

.doc-liquid-scrollbar.is-dragging .doc-liquid-core,
.doc-liquid-thumb:active .doc-liquid-core {
    opacity: 0;
    transform: scale(0.88);
}

.doc-liquid-scrollbar.is-dragging .doc-liquid-rim,
.doc-liquid-thumb:active .doc-liquid-rim {
    opacity: 1;
    transform: scale(1);
}

[data-theme="dark"] .doc-liquid-thumb,
[data-bs-theme="dark"] .doc-liquid-thumb {
    box-shadow:
        0 0 0 0.5px rgba(255, 255, 255, 0.18),
        0 2px 8px rgba(0, 0, 0, 0.36);
}

[data-theme="dark"] .doc-liquid-scrollbar.is-dragging .doc-liquid-thumb,
[data-theme="dark"] .doc-liquid-thumb:active,
[data-bs-theme="dark"] .doc-liquid-scrollbar.is-dragging .doc-liquid-thumb,
[data-bs-theme="dark"] .doc-liquid-thumb:active {
    box-shadow: 0 8px 22px rgba(0, 0, 0, 0.48);
}

[data-theme="dark"] .doc-liquid-rim .lg-contour-rect-v,
[data-bs-theme="dark"] .doc-liquid-rim .lg-contour-rect-v {
    stroke: rgba(255, 255, 255, 0.36);
}

@media (max-width: 860px) {
    .doc-liquid-scrollbar {
        right: 2px;
        width: 28px;
    }
}

@media (prefers-reduced-transparency: reduce) {
    .doc-liquid-lens {
        -webkit-backdrop-filter: none !important;
        backdrop-filter: none !important;
        opacity: 0 !important;
    }

    .doc-liquid-scrollbar.is-dragging .doc-liquid-core,
    .doc-liquid-thumb:active .doc-liquid-core {
        opacity: 1 !important;
        transform: none !important;
    }
}

@media (prefers-reduced-motion: reduce) {
    .doc-liquid-thumb,
    .doc-liquid-lens,
    .doc-liquid-core,
    .doc-liquid-rim {
        transition: none !important;
    }

    .doc-liquid-thumb:hover,
    .doc-liquid-scrollbar.is-dragging .doc-liquid-thumb,
    .doc-liquid-thumb:active {
        --lg-scale: 1 !important;
        --lg-stretch-x: 1 !important;
        --lg-stretch-y: 1 !important;
    }
}
```

### 2.3 JavaScript Completo com Física de Mola Amortecida (Vertical)

```javascript
(function() {
    // Vertical Liquid Glass Scrollbar synchronization
    const docSb = document.getElementById('docLiquidScrollbar');
    const docTrack = document.getElementById('docLiquidTrack');
    const docFill = document.getElementById('docLiquidFill');
    const docThumb = document.getElementById('docLiquidThumb');

    function updateDocLiquidScrollbar() {
        if (!docSb || !docTrack || !docFill || !docThumb) return;
        const maxScroll = Math.max(0, document.documentElement.scrollHeight - window.innerHeight);
        if (maxScroll <= 1) {
            docSb.hidden = true;
            return;
        }
        docSb.hidden = false;
        const trackHeight = docTrack.clientHeight;
        const thumbHeight = docThumb.offsetHeight || 52;
        const maxThumbTop = Math.max(1, trackHeight - thumbHeight);
        const scrollY = window.scrollY || document.documentElement.scrollTop || 0;
        const ratio = Math.min(1, Math.max(0, scrollY / maxScroll));
        const thumbTop = ratio * maxThumbTop;

        docThumb.style.top = thumbTop.toFixed(2) + 'px';
        const fillHeight = Math.min(trackHeight, thumbTop + thumbHeight * 0.52);
        docFill.style.height = fillHeight.toFixed(2) + 'px';
        docSb.setAttribute('aria-valuenow', String(Math.round(ratio * 100)));
    }

    if (docSb && docTrack && docFill && docThumb) {
        let isDragging = false;
        let isHovering = false;
        let dragStartY = 0;
        let dragStartTop = 0;
        let targetScrollTop = window.scrollY || document.documentElement.scrollTop || 0;
        let currentScrollTop = targetScrollTop;
        let lastThumbTop = 0;
        let springScale = 1;
        let springVel = 0;
        let targetScale = 1;
        let currentStretchX = 1;
        let currentStretchY = 1;
        let rafId = null;
        let lastTime = 0;
        const reducedMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

        function kickDocSpringLoop() {
            if (reducedMotion) {
                docThumb.style.setProperty('--lg-scale', '1');
                docThumb.style.setProperty('--lg-stretch-x', '1');
                docThumb.style.setProperty('--lg-stretch-y', '1');
                return;
            }
            if (!rafId) {
                lastTime = performance.now();
                rafId = requestAnimationFrame(stepDocPhysics);
            }
        }

        function stepDocPhysics(now) {
            const dt = Math.min(0.033, Math.max(0.004, (now - lastTime) / 1000));
            lastTime = now;

            // Smooth vertical scroll interpolation
            const scrollDiff = targetScrollTop - currentScrollTop;
            if (isDragging || Math.abs(scrollDiff) >= 0.35) {
                const scrollFactor = 1 - Math.exp(-(isDragging ? 22 : 12) * dt);
                currentScrollTop += scrollDiff * scrollFactor;
                window.scrollTo(0, currentScrollTop);
            } else if (Math.abs(scrollDiff) > 0) {
                currentScrollTop = targetScrollTop;
                window.scrollTo(0, targetScrollTop);
            }

            // Damped spring for thumb scale (clicar, segurar, soltar)
            const stiffness = isDragging ? 320 : 240;
            const damping = isDragging ? 19 : 17;
            const force = (targetScale - springScale) * stiffness;
            springVel = (springVel + force * dt) * Math.exp(-damping * dt);
            springScale += springVel * dt;

            // Velocity-based liquid stretch (vertical axis) smoothed via exponential filter
            let targetSX = 1;
            let targetSY = 1;
            if (isDragging) {
                const currentTop = parseFloat(docThumb.style.top) || 0;
                const delta = Math.abs(currentTop - lastThumbTop);
                lastThumbTop = currentTop;
                targetSY = 1 + Math.min(0.10, delta * 0.0055);
                targetSX = 1 - Math.min(0.05, delta * 0.0028);
            }
            const stretchFactor = 1 - Math.exp(-16 * dt);
            currentStretchX += (targetSX - currentStretchX) * stretchFactor;
            currentStretchY += (targetSY - currentStretchY) * stretchFactor;

            docThumb.style.setProperty('--lg-scale', springScale.toFixed(4));
            docThumb.style.setProperty('--lg-stretch-x', currentStretchX.toFixed(4));
            docThumb.style.setProperty('--lg-stretch-y', currentStretchY.toFixed(4));

            const settledScroll = !isDragging && Math.abs(targetScrollTop - currentScrollTop) < 0.35;
            const settledSpring = Math.abs(targetScale - springScale) < 0.001 && Math.abs(springVel) < 0.002;
            const settledStretch = Math.abs(1 - currentStretchX) < 0.001 && Math.abs(1 - currentStretchY) < 0.001;

            if (settledScroll && settledSpring && settledStretch) {
                springScale = targetScale;
                springVel = 0;
                currentStretchX = 1;
                currentStretchY = 1;
                docThumb.style.setProperty('--lg-scale', targetScale.toFixed(4));
                docThumb.style.setProperty('--lg-stretch-x', '1');
                docThumb.style.setProperty('--lg-stretch-y', '1');
                rafId = null;
                return;
            }

            rafId = requestAnimationFrame(stepDocPhysics);
        }

        window.addEventListener('scroll', function() {
            if (!isDragging && !rafId) {
                const sy = window.scrollY || document.documentElement.scrollTop || 0;
                currentScrollTop = sy;
                targetScrollTop = sy;
            }
            updateDocLiquidScrollbar();
        }, { passive: true });
        window.addEventListener('resize', updateDocLiquidScrollbar);

        docThumb.addEventListener('pointerenter', function() {
            isHovering = true;
            if (!isDragging) {
                targetScale = 1.04;
                kickDocSpringLoop();
            }
        });

        docThumb.addEventListener('pointerleave', function() {
            isHovering = false;
            if (!isDragging) {
                targetScale = 1;
                kickDocSpringLoop();
            }
        });

        docThumb.addEventListener('pointerdown', function(e) {
            e.preventDefault();
            e.stopPropagation();
            isDragging = true;
            dragStartY = e.clientY;
            dragStartTop = parseFloat(docThumb.style.top) || 0;
            lastThumbTop = dragStartTop;
            const sy = window.scrollY || document.documentElement.scrollTop || 0;
            currentScrollTop = sy;
            targetScrollTop = sy;
            targetScale = 1.15;
            if (!reducedMotion) {
                springVel = Math.max(springVel, 0.9);
            }
            docSb.classList.add('is-dragging');
            if (docThumb.setPointerCapture) {
                docThumb.setPointerCapture(e.pointerId);
            }
            kickDocSpringLoop();
        });

        docThumb.addEventListener('pointermove', function(e) {
            if (!isDragging) return;
            const maxScroll = Math.max(1, document.documentElement.scrollHeight - window.innerHeight);
            const trackHeight = docTrack.clientHeight;
            const thumbHeight = docThumb.offsetHeight || 52;
            const maxThumbTop = Math.max(1, trackHeight - thumbHeight);
            const nextTop = Math.min(maxThumbTop, Math.max(0, dragStartTop + (e.clientY - dragStartY)));
            targetScrollTop = (nextTop / maxThumbTop) * maxScroll;
            if (reducedMotion) {
                window.scrollTo(0, targetScrollTop);
            } else {
                kickDocSpringLoop();
            }
        });

        function endDocDrag(e) {
            if (!isDragging) return;
            isDragging = false;
            docSb.classList.remove('is-dragging');
            targetScale = isHovering ? 1.04 : 1;
            if (!reducedMotion) {
                springVel = Math.min(springVel, -0.45);
            }
            if (e && docThumb.releasePointerCapture && docThumb.hasPointerCapture && docThumb.hasPointerCapture(e.pointerId)) {
                docThumb.releasePointerCapture(e.pointerId);
            }
            kickDocSpringLoop();
        }

        docThumb.addEventListener('pointerup', endDocDrag);
        docThumb.addEventListener('pointercancel', endDocDrag);

        docTrack.addEventListener('click', function(e) {
            if (e.target.closest('.doc-liquid-thumb')) return;
            const rect = docTrack.getBoundingClientRect();
            const thumbHeight = docThumb.offsetHeight || 52;
            const maxThumbTop = Math.max(1, rect.height - thumbHeight);
            const clickY = e.clientY - rect.top - thumbHeight / 2;
            const targetTop = Math.min(maxThumbTop, Math.max(0, clickY));
            const maxScroll = Math.max(0, document.documentElement.scrollHeight - window.innerHeight);
            targetScrollTop = (targetTop / maxThumbTop) * maxScroll;
            currentScrollTop = window.scrollY || document.documentElement.scrollTop || 0;
            if (reducedMotion) {
                window.scrollTo(0, targetScrollTop);
            } else {
                kickDocSpringLoop();
            }
        });

        docSb.addEventListener('keydown', function(e) {
            const maxScroll = Math.max(0, document.documentElement.scrollHeight - window.innerHeight);
            if (maxScroll <= 0) return;
            if (e.key === 'ArrowDown') {
                e.preventDefault();
                window.scrollBy(0, 120);
            } else if (e.key === 'ArrowUp') {
                e.preventDefault();
                window.scrollBy(0, -120);
            } else if (e.key === 'Home') {
                e.preventDefault();
                window.scrollTo(0, 0);
            } else if (e.key === 'End') {
                e.preventDefault();
                window.scrollTo(0, maxScroll);
            }
        });

        if (typeof ResizeObserver === 'function') {
            const ro = new ResizeObserver(updateDocLiquidScrollbar);
            ro.observe(document.body);
        }
        updateDocLiquidScrollbar();
    }
})();
```

---

## Regras para agentes ao aplicar esta skill
1. **Não simplifique o filtro SVG** (`feImage` base64 + `feDisplacementMap` com escalas `13.5 / 14.6 / 15.8`) nem substitua por `backdrop-filter: blur()` simples — é esse filtro que gera a refração ótica com aberração cromática nas bordas do vidro.
2. **Mantenha os IDs únicos** (`#appleLiquidGlassLens` na horizontal e `#appleLiquidGlassLensV` na vertical) caso use ambas na mesma página.
3. **Preserve a física de mola** (`stiffness = 320 / 240`, `damping = 19 / 17`, `targetScale = 1.15` no drag e `1.04` no hover) e o estado branco em repouso (`.apple-liquid-core` / `.doc-liquid-core` com `opacity: 1` → `0` ao arrastar).
