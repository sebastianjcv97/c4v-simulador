# 📱 Simulador de WhatsApp — C4V (actividad A2)

> **Qué es:** una página que se ve como WhatsApp, con **botones de eventos** para recorrer todo el viaje del cliente **sin conectar ninguna API**. Sirve para validar los flujos con Martin y el equipo antes de construir el backbone real.
> Parte de [PLAN_WHATSAPP.md](../../PLAN_WHATSAPP.md) · v1 · 2026-07-02.

## ▶️ Cómo usarlo
Abre `index.html` en cualquier navegador (doble clic). No necesita servidor ni internet — es un solo archivo autocontenido (el logo va embebido en base64).

## 🖥️ Qué muestra (3 paneles)
| Panel | Para qué |
|---|---|
| **Eventos** (izq.) | Los botones que disparan cada momento del viaje |
| **Teléfono** (centro) | Lo que ve el cliente en su WhatsApp |
| **Detrás de escena** (der.) | Lo que pasa en el sistema: **Odoo → n8n → WhatsApp**, paso a paso |

El panel de **Detrás de escena** es la clave: demuestra que **el teléfono debe estar registrado en Odoo** para que el cliente reciba sus credenciales y cualquier notificación.

## 🎬 Eventos disponibles
**Compra e inscripción**
- `🛒 Compra confirmada` — Odoo busca el teléfono → lo encuentra → asigna Nº de serie → n8n dispara → llega la bienvenida con **"tu número es tu llave"** + guía de preinstalación en PDF.
- `⚠️ Compra · tel. NO registrado` — **el caso de error**: el teléfono no está en Odoo → la secuencia se detiene y el asesor debe registrarlo. Demuestra por qué el dato en Odoo es crítico.
- `⚡ Prepara tu espacio` — guía de eléctrico, pozo a tierra y ambiente.

**Certificado y entrega**
- `✅ Máquina certificada` — llega el **certificado digital en PDF** con su Nº de serie.
- `🚚 Despachada` · `📦 Entregada · primer corte`

**Soporte**
- `🆘 Cliente pide ayuda (IA)` — el cliente escribe → **CeVi** lo reconoce por su teléfono, ve su máquina y su serie, e intenta resolver → si no resuelve, **crea ticket #1042 en Odoo**.
- `👩‍💼 Derivar a un asesor` — handoff con resumen: el cliente **no repite nada**.
- `🎫 Ticket resuelto` — notificación de cierre + encuesta de 1 toque.

**Retención**
- `🔔 Recordatorio de mantenimiento` · `💼 Bolsa de Trabajos` (difusión "responde TOMAR").

## 📝 Notas
- **Todo el copy sale de documentos reales** del programa: [SECUENCIA_BIENVENIDA.md](../../P1-plataforma-postventa/comunicaciones/SECUENCIA_BIENVENIDA.md) (P1) y [PLAN_COMUNICACION.md](../../P2-certificado-calidad-c4v/PLAN_COMUNICACION.md) (P2).
- **Es honesto:** la banda amarilla avisa que es una simulación y que no se envía nada real (regla del audit Rams: nada de falsos "✅ enviado").
- **Datos de ejemplo:** María Quispe · +51 987 654 321 · C4V PRO 6040 · serie `C4V-6040-PE-00123` (de `herramientas/qr/series.txt`).
- **Sin nombres internos:** se usa "un asesor del equipo C4V" — así la pieza es compartible sin exponer al personal.
- **Marca oficial:** negro #141414 + rojo #F9020B + Roboto/Roboto Slab, con el wordmark real ([BRANDING.md](../../BRANDING.md)).
- ⚠️ Usa el formato de serie `C4V-6040-PE-00123`; hay un **conflicto de formato** pendiente de decidir (ver A5).

## ✅ Verificado
Flujos probados con Playwright: compra → certificado → soporte con IA → guía → ticket #1042 → caso de teléfono no registrado. **Sin errores de JS**; logo real cargando; responsive en móvil (los 3 paneles se apilan).

## ⏭️ Si se quiere publicar
Hoy es **local**. Publicarlo en GitHub Pages lo dejaría **público**, y el panel "Detrás de escena" expone el funcionamiento interno (Odoo, n8n, plantillas). Si se publica, conviene **quitar ese panel** o usar repo privado. Decisión pendiente de Sebastián.
