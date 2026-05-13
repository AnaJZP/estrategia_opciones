# Estrategias con Opciones Financieras

**SEPI · ESE · EARF — IPN Escuela Superior de Economía**  
*Ana Lorena Jiménez Preciado*

---

Dashboard interactivo para el análisis de estrategias con opciones financieras usando el modelo **Black-Scholes-Merton**. Desarrollado para el curso *Derivados Estructurados con Trading en Python*.

🔗 **[Ver la aplicación en vivo](https://anajzp.github.io/estrategia_opciones/)**

---

## Contenido

| Módulo | Estrategias |
|--------|-------------|
| **Básicas** | Long Call, Short Call, Long Put, Short Put |
| **Spreads Verticales** | Bull Call Spread, Bear Put Spread, Bull Put Spread, Bear Call Spread |
| **Volatilidad** | Long Straddle, Short Straddle, Long Strangle, Short Strangle |
| **Complejas** | Long Butterfly, Short Butterfly, Iron Condor, Covered Call, Protective Put |
| **Dashboard** | Comparativa simultánea de las 17 estrategias |
| **Selector** | Árbol de decisión por visión de mercado |

## Funcionalidades

- **Parámetros ajustables en tiempo real** — Precio spot S₀, hasta 3 strikes, volatilidad σ, tiempo T y tasa libre de riesgo r
- **Gráfica P&L al vencimiento** con zonas de ganancia/pérdida
- **Theta decay** — evolución del valor en 5 momentos del tiempo
- **5 Griegas calculadas** (Δ, Γ, Θ, ν, ρ) con interpretación contextual por estrategia
- **Perfil de Delta y Gamma** vs precio del subyacente
- **Dashboard global** con las 17 estrategias superpuestas
- **Árbol de decisión** para selección de estrategia según visión de mercado

## Motor de cálculo

Todas las primas y griegas se calculan con el modelo **Black-Scholes-Merton**:

```
C = S₀·N(d₁) − K·e^(−rT)·N(d₂)
P = K·e^(−rT)·N(−d₂) − S₀·N(−d₁)

d₁ = [ln(S₀/K) + (r + σ²/2)·T] / (σ√T)
d₂ = d₁ − σ√T
```

## Uso local

El archivo `index.html` es completamente autocontenido — basta abrirlo en un navegador.

```bash
git clone https://github.com/AnaJZP/estrategia_opciones.git
cd estrategia_opciones
open index.html   # macOS
# o simplemente arrastra el archivo a tu navegador
```

## GitHub Pages

Para publicar la app, activa GitHub Pages en **Settings → Pages → Source: main / root**.  
La URL será: `https://anajzp.github.io/estrategia_opciones/`

---

## Referencias

- Hull, J.C. *Options, Futures, and Other Derivatives* (11ª ed.)
- Natenberg, S. *Option Volatility and Pricing*
- Black, F. & Scholes, M. (1973). *The Pricing of Options and Corporate Liabilities*
