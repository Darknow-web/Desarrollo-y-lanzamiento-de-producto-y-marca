# AndiBite · Presentación animada de la feria

**En línea:** https://andibite-feria.cingacordova.workers.dev (se puede abrir una lámina directa con `#n`, por ejemplo `…/#47` abre «Síguenos»).

**Sin internet:** descomprime `AndiBite - Presentacion animada.zip` y abre `index.html` con Chrome o Edge. Todo va dentro (letras, imágenes y QR).

## Teclas

| Tecla | Qué hace |
|---|---|
| → · Espacio · Enter · clic | Siguiente lámina |
| ← · Retroceso | Lámina anterior |
| F | Pantalla completa |
| P | +1 en «Probaron» |
| N | +1 en «La notaron» |
| Mayús+P · Mayús+N | −1 |
| H | Muestra u oculta esta ayuda en pantalla |
| Ctrl+Alt+0 | Pone el contador en cero |

El contador se guarda en el navegador: no se borra al cambiar de lámina ni al recargar. Se ve en la lámina 30 y en la 47.

## Las 47 láminas, en 5 partes

1. **Ade** (1-7): el problema que escuchamos. Portada, cultura, la lonchera vuelve llena, cómo investigamos, nadie la notó, el valor al conocerlo y el live del focus.
2. **Patty** (8-17): para quién y qué creamos. Público, Rodrigo, producto, sabores, marca, app, mapa del plan, FODA, cruces y estructura.
3. **Angie** (18-25): cómo crecemos y cómo llega a la lonchera. Ansoff, BCG, el mercado y el clima, objetivos SMART por P, precio, canales, distribución y centro comercial.
4. **Diana** (26-34): la campaña. «¿La notaste?», por qué funciona, tres actos, cuatro etapas, contador, creadores, redes, KPIs y CAC, LTV y NPS.
5. **Carlos** (35-47): los números y la invitación. Marketing, demanda, ventas mes a mes, más colegios, equilibrio, ROI, trámites, financiamiento, ciclo de vida, productos nuevos, responsabilidad social, cierre y «Síguenos» (se queda en pantalla en el stand).

## Cambiar los links de los QR

Abre `config.js` y reemplaza los links de Instagram y TikTok. Si un link queda vacío, la tarjeta dice «QR pronto».

## Para quien edita

`fuente.html` es la fuente; `node build.mjs <carpeta-capturas> [pdf]` arma `index.html` (inserta el mapa de `peru.json`), toma capturas y exporta el PDF. Publicar: desde `despliegue/`, `node subir.mjs && npx wrangler deploy`.
