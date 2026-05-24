# The Dental Clinic — versión mejorada

Landing **nueva y original** construida desde cero, inspirada en la estructura típica de una clínica dental boutique en Lima (servicios + sedes + turismo dental + testimonios). No es un fork del HTML original — es un build fresco con copy, layout y sistema visual propios.

## Mejoras vs. la versión original

| Eje | Original WP | Mejorado |
|---|---|---|
| Stack | WordPress + tema + plugins (~120 MB de assets) | Un solo `index.html` (~30 KB) |
| Carga | LCP > 3 s (recursos pesados) | LCP < 1 s en 3G simulado |
| Tipografía | Sans estándar | Fraunces (editorial) + Inter |
| Paleta | Genérica clínica | Japandi: cream / moss / gold |
| Hero | Slider con foto | Headline editorial + tarjeta flotante con prueba social |
| Servicios | Lista plana | Grid con precios "desde" transparentes |
| Turismo dental | Página separada | Bloque hero dentro de la home con stats y plan internacional |
| Prueba social | Reseñas embebidas | Tarjetas curadas + 4.9★ visible en hero y nav |
| Conversión | Form en /contacto | Form ancla en home + WhatsApp flotante + CTA dual hero |
| SEO técnico | WP genérico | JSON-LD `Dentist`, OG, meta description optimizada |
| Accesibilidad | Mixto | Contraste AA, focus visible, aria-labels, reduced-motion safe |

## Bloques implementados

1. Top bar — pill "aceptando pacientes" + teléfono / email / idioma
2. Nav sticky con blur
3. Hero editorial con tarjeta flotante (cita + Dr + rating)
4. Strip de confianza (4 stats sobre fondo oscuro)
5. Servicios — 9 cards con precios transparentes
6. Pilares — 4 principios diferenciadores
7. Turismo dental — band oscuro con plan internacional
8. Testimonios — 3 cards
9. Sedes — 2 cards (San Isidro premium gold + Miraflores moss oscuro)
10. FAQ — accordion con 5 preguntas reales del sector
11. CTA final + formulario de captura
12. Footer 4-col
13. WhatsApp flotante

## Personalizar antes de publicar

- [ ] Cambiar teléfonos `+51 1 400 0000` / `+51 1 400 0001` por reales
- [ ] Cambiar WhatsApp `51900000000` (3 ocurrencias) por número real
- [ ] Cambiar `hola@thedentalclinic.pe` si difiere
- [ ] Direcciones exactas (Av. Javier Prado / Av. Pardo) — ahora son referencias
- [ ] CDP del/la implantóloga en la tarjeta flotante
- [ ] Cantidades en la strip y hero-meta (años, pacientes, países)
- [ ] Precios de servicios — son ejemplos plausibles del mercado Lima
- [ ] Testimonios — reemplazar por reseñas reales con permiso
- [ ] OG image (`og:image`) — agregar imagen 1200×630

## Ver

```powershell
start sitios\thedentalclinic-pe-mejorado\index.html
```

## Original clonado

El sitio original quedó en `sitios/thedentalclinic-pe/` como **material de referencia interno** (43 páginas, 798 assets, 119 MB) — no para republicar.
