# Praxis · plantillas editables (PowerPoint / Google Slides)

Úsalas cuando la marca es **Praxis** y la presentación es **editable**. Hay dos plantillas, hechas sobre presentaciones reales de Praxis (con los datos del cliente ya cambiados por marcadores):

| Plantilla | Archivo (`praxis/templates/editables/`) | Úsala para | Vista previa (`praxis/ejemplos/`) |
|---|---|---|---|
| **Account review** (estado de la cuenta) | `praxis-account-review.pptx` · 12 diapositivas · fondo navy y naranja | Revisión de cuenta con un cliente actual: dónde estamos, oportunidades, interlocutores, plan de acción | `Praxis_AccountReview.png` |
| **Propuesta técnica** | `praxis-propuesta-tecnica.pptx` · 17 diapositivas · fondo blanco con arcos | Propuestas de staffing, servicios especializados, AMS, respuesta a RFP (parte técnica) | `Praxis_PropuestaTecnica.png` |
| **Propuesta comercial** | `praxis-propuesta-comercial.pptx` · 6 diapositivas · mismo estilo que la técnica | Condiciones comerciales, SLA, autorización/firma de la propuesta | `Praxis_PropuestaComercial.png` |

Técnica y comercial son la misma plantilla de propuesta en dos partes. Si piden "una propuesta" sin más, haz la técnica y pregunta en una línea si también necesitan la comercial.

## Qué trae cada diapositiva

**Account review**
1. Portada: periodo, título, 4 cifras de la cuenta (proveedor, frentes, países, interlocutores)
2. Quiénes somos: especialidades + 6 cifras de Praxis
3. La cuenta hoy: cifra grande + 4 indicadores
4. Mapa de oportunidades: 4 columnas (frente · interlocutores · tema)
5. Expansión por países + propuesta de valor
6. Reporting: tabla interlocutor · estado · próximo paso
7. Foco del trimestre (diapositiva naranja de impacto)
8. La demanda en cifras: 4 cifras + perfiles por activar
9. Señales del cliente: lo que escuchamos (5 filas)
10. Plan de acción: 4 pasos
11. Coordinación global por país
12. Próximo hito (cierre navy)

**Propuesta técnica**
1. Portada ("Preparada para" + logo del cliente)
2. Propuesta de valor (cifras de Praxis)
3. Nuestra esencia
4. Nuestros servicios (líneas, soluciones, productos)
5. Por qué servicios especializados (3 tarjetas)
6. Modelo de servicios especializados
7. Proceso de reclutamiento (6 etapas)
8. Nuestra especialización
9. Beneficios del modelo
10. Entendimiento de la demanda
11. Catálogo de perfiles (tablas)
12. Premisas de la RFP
13. Niveles de servicio (SLA)
14. Recursos humanos
15. Por qué Praxis
16. Nuestros clientes (muro de logos)
17. Contacto

**Propuesta comercial**
1. Portada · 2. Estructura del rate card · 3. Condiciones del proveedor (9 puntos) · 4. Niveles de servicio y condiciones contractuales (tabla) · 5. Autorización de la propuesta (firmas) · 6. Contacto

## Cómo llenarla

1. Copia el `.pptx` a la carpeta de trabajo. **No lo rehagas desde cero**: el diseño, los arcos, la ciudad y los logos de Praxis ya están.
2. Carga la skill `pptx` y edita con `python-pptx`: cambia el texto **run por run** (`run.text = …`) para conservar fuentes, tamaños y colores. No borres y recrees cuadros de texto.
3. Quita las diapositivas que no apliquen y duplica las que necesites repetir. Mantén la portada, el cierre/contacto y el orden.
4. **Logo del cliente:** cada `LOGO CLIENTE` es una imagen de marcador. Reemplázala por el logo real (PNG transparente) cambiando el contenido de esa imagen, así conserva tamaño y posición. Si no tienes el logo, deja el nombre del cliente en texto y dilo al entregar.
5. **Marcadores que siempre hay que cambiar:** `[Cliente]`, `[CLIENTE]`, `Nombre Apellido`, `Nº 000000`, `[rango]`, `+00 00 0000-0000`, `nombre@praxis.pro`, `[archivo del cliente].xlsx`. Al terminar, busca que no quede ninguno.
6. **Todo el contenido de ejemplo se reemplaza.** Los temas (Murex, CIB, rate card DWS/SAP, CLT/PJ, IPCA…) vienen de las presentaciones originales: no los dejes si no aplican a este cliente.
7. **Idioma:** la del cliente. La propuesta viene en portugués de Brasil y el account review en español; traduce todo el texto si el cliente es de otro país.
8. **Cifras de Praxis** (30 años, 10+ países, 1.300+ colaboradores, 190+ aliados, 15+ especialidades, 3 fábricas de software): úsalas solo como vienen y no inventes otras. Precios, plazos y SLA salen siempre del usuario.

## Entrega

- `.pptx` con nombre `Praxis_<Cliente>_<pieza>.pptx`, más un PDF para revisar (`soffice --headless --convert-to pdf`). Mira el PDF antes de entregar: textos que se salen, marcadores que quedaron, logos.
- **Google Slides:** si el conector de Drive está conectado, sube el `.pptx` y conviértelo a Slides (carga antes la skill `google-workspace`). Si no, entrega el `.pptx` y di en una línea que se abre en Slides subiéndolo a Drive.
