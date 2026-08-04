# Pontevedra Hoy — Planificación

## Objetivo

Una página de un solo vistazo para **hoy en Pontevedra**: clima, agenda y un recorrido propuesto, sin dashboard ni ruido.

## Público

Residentes y visitantes que quieren saber **qué hacer hoy** en la Boa Vila, especialmente en agosto (Jazz & Blues → Festas da Peregrina).

## Propuesta de valor

Abrir la página y en el primer viewport entender: *dónde estás, qué día es, y por qué merece la pena salir*.

## Contenido del día (martes 4 ago 2026)

### Tiempo (AEMET)

| Franja | Condición |
|--------|-----------|
| Madrugada → 12:00 | Cubierto con lluvia débil |
| Mediodía → tarde | Nubes con lluvia escasa (~0,3–0,1 l/m²) |
| Final del día | Mejora hacia despejado |
| Temp. | Máx. ~25 °C · Mín. ~18 °C |
| Viento | Flojo del SO |

**Implicación para el plan:** mañana cubierta / café y casco histórico; tarde mejora; noche ideal para el concierto al aire libre.

### Agenda confirmada

**XXXII Festival Internacional de Jazz e Blues** (3–7 ago) · Praza da Ferrería · gratuito

| Hora | Qué |
|------|-----|
| 12:30 | Pasacalle Brass Atlantic Street Band |
| 20:00 | Pasacalle Brass Atlantic Street Band |
| 22:30 | Concierto **Juzz** (jazz-rock / psicodelia gallega) |

**Horizonte cercano:** Festas da Peregrina 7–17 ago · eclipse solar casi total 12 ago (19:33–21:23).

### Itinerario propuesto

1. **09:30–11:30** — Café y paseo por el casco (Praza da Ferrería → Santa María → Lérez) con paraguas ligero.
2. **12:30** — Pillar el pasacalle de Brass Atlantic.
3. **13:30–16:00** — Comida y siesta / museo (Museo de Pontevedra) mientras llovizna.
4. **17:00–19:30** — Alameda, Puente del Burgo y ribera cuando aclare.
5. **20:00** — Segundo pasacalle.
6. **22:30** — Concierto de Juzz en A Ferrería.

## Arquitectura de la página

Una composición, no un panel de widgets.

| Sección | Función | Contenido |
|---------|---------|-----------|
| Hero | Marca + promesa | «Pontevedra Hoy» + una frase + CTA al plan |
| Tiempo | Un dato útil | Resumen AEMET del día |
| Plan | Recorrido | 6 momentos del día |
| Noche | Evento ancla | Juzz 22:30 |
| Mañana | Anticipo | Peregrina + eclipse |

## Dirección visual

- **Marca primero:** «Pontevedra Hoy» como señal hero, no solo nav.
- **Atmósfera atlántica:** verdes de ría, granito húmedo, bruma; sin púrpura ni cream/terracotta genéricos.
- **Tipografía:** display serif expresiva + sans limpia (no Inter/Roboto/system).
- **Hero full-bleed:** imagen/atmósfera a borde; sin tarjetas ni chips flotantes.
- **Motion:** entrada del brand, revelado del plan, pulso suave del CTA.

## Stack (v1)

HTML + CSS + JS estático. Sin backend. Datos del día embebidos (actualizables a mano o luego vía API).

## Fuera de alcance (v1)

Auth, mapa interactivo, scraping en vivo, PWA, multi-ciudad.

## Criterios de éxito

- En móvil se entiende el día en &lt; 10 s.
- El brand sigue siendo legible si quitas la nav.
- El plan encaja con lluvia mañana + noche de jazz.
