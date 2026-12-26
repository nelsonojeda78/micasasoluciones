# Mi Casa Soluciones

**Soluciones integrales para tu hogar** · La Libertad – Salinas, Santa Elena, Ecuador

Conjunto de herramientas digitales **gratuitas y sin conexión** para cotizar, controlar la obra,
calcular materiales y levantar precios de mercado en obras de construcción, remodelación y
mantenimiento. Pensadas para maestros, contratistas y técnicos que trabajan desde el teléfono, en la
obra, y necesitan vender, ejecutar y cobrar con orden.

---

## Las herramientas

| Herramienta | Qué hace |
|---|---|
| 🏠 **Inicio** (`index.html`) | Pantalla de entrada con el acceso a las cinco aplicaciones |
| 📄 **Cotizador** (`cotizador.html`) | Cotiza en minutos y envía por **WhatsApp** o **PDF**. Catálogo de **305 partidas** (42 técnicas por etapa), selector por etapa y subcapítulo que bloquea duplicados, medidas de volumen m³ con espesor, desglose de **material + mano de obra + servicios de terceros + gestión y garantía**, **lista automática de materiales por etapa**, lista de "incluye" y "no incluye", IVA, anticipo y **plazo estimado de obra** con imprevistos |
| 🏗️ **Gestión de obra** (`obras.html`) | Controla la obra **después de contratarla**: etapas (excavación, cimentación, estructura, mampostería, acabados), avance con fotos, **caja independiente por obra**, ingresos y gastos, **subcontratos a precio cerrado**, contratos con **firmas autenticadas ante notario** y **acta de entrega final**. Agrega las partidas que faltan **desde el catálogo del Cotizador** (con buscador y filtro por etapa, sin permitir duplicados), calcula la **lista de materiales por etapa** y los costos con terceros. Cada viernes genera el **informe para el cliente** (PDF o WhatsApp) en versión cliente o interna |
| 🧮 **Calculadora de materiales** (`calculadora_materiales.html`) | 24 actividades en 6 rubros: obra gris, acabados, carpintería, **Metal**, instalaciones y herramientas. Calcula cuánto comprar antes de empezar y envía cada cálculo al Cotizador con la partida del catálogo equivalente (precio total, receta, mano de obra, terceros e incluye/no incluye). Los envíos se acumulan en un borrador que se conserva al cambiar de herramienta; **Eléctrico integra la canalización**, los diámetros muestran mm y pulgadas, y los accesorios de agua y desagüe se separan por diámetro |
| ✂️ **Despiece y corte** (`despiece_melamina.html`) | Optimiza el corte de tableros de melamina: reparte las piezas con el menor sobrante |
| 📊 **Precios de mercado** (`encuesta_precios.html`) | Encuesta telefónica a proveedores, con análisis por **mediana** y exportación a Excel |

> El catálogo del cotizador incluye **305 partidas**: las **263 comerciales** por rubro (agua, luz,
> metal, diseño, madera, color, gypsum, albañilería con **concreto armado**, materiales, mano de obra
> y servicios) y **42 partidas técnicas de obra** por etapa, más **64 recetas de materiales**. Hay
> **107 materiales** con precio de referencia del mercado ecuatoriano.
>
> **v1.4.1:** el selector bloquea dos veces la misma partida del catálogo con una alerta; los desagües
> y las acometidas de agua y luz están en CIMENTACIÓN; las medidas de m³ piden largo, ancho y espesor.
>
> **v1.4.2:** la obra de ejemplo *Casa modelo 96 m² (ejemplo en ejecución)* usa 35 partidas técnicas
> del catálogo con sus recetas, materiales por etapa, instalaciones tempranas, costos de terceros y
> mampostería subcontratada. Se puede editar o usar como guía para una obra propia. Si ya tenías
> cargado el ejemplo anterior, la app ofrece reemplazarlo con confirmación.
>
> **v1.4.3:** el rubro Mi Casa Metal de la calculadora pasa a llamarse **Metal**; la calculadora envía
> la partida del catálogo equivalente con su precio y receta, suma los cálculos en una sola cotización
> en borrador y muestra una memoria temporal; las actividades sin equivalente no se envían y explican el
> motivo. El plan comercial del kit de lanzamiento quedó actualizado en la documentación.
>
> **v1.4.4:** corrige el cálculo de Acero. Los valores de los menús con comillas (3/8") perdían la comilla y devolvían 0; ahora se escapan bien, calculan el peso y se envían como ALB-12. Cálculo de materiales v2.1.
>
> **v1.4.5:** Acero muestra mm y su equivalente en pulgadas; Gypsum muestra la separación en metros y pulgadas; Melamina tiene 7 tableros comerciales en orden; agua y desagüe detallan accesorios por diámetro; y **Eléctrico integra Canalización** (24 actividades: 21 con partida y 3 sin partida). Cálculo de materiales v2.2.

---

## Qué lo hace distinto

- **De la cotización a la entrega.** El Cotizador vende; **Gestión de obra** convierte esa cotización
  guardada en un proyecto con etapas, presupuesto por etapa, contratos y control semanal. Desde cada
  cotización guardada hay un botón **🏗️ Gestionar obra**.
- **Cada etapa con su plata.** Un problema en una etapa no se come la ganancia de toda la obra: cada
  etapa tiene valor, costo, avance, gasto real y utilidad. La cartera avisa si una obra está usando
  dinero de otra y permite registrar transferencias entre obras.
- **El cliente deja de perseguirte.** El **informe del viernes** muestra avance por etapa, fotos y
  valores; la versión para el cliente no enseña los costos internos ni la utilidad.
- **Cotización transparente por componentes**: el cliente ve cuánto es material, cuánto mano de
  obra, cuánto **servicios de terceros** (cuando la partida los usa) y cuánto gestión y garantía. Así se
  vende por *resultados* y no por "precio por hora".
- **Presupuesto técnico por etapas y lista de compras automática:** las partidas se agrupan como en la
  obra (excavación, cimentación, estructura, mampostería, acabados), el PDF imprime subtotales por etapa
  y un anexo opcional con los materiales. En Gestión de obra, la lista de materiales se calcula por
  etapa a partir de las recetas y se puede imprimir o enviar por WhatsApp. El selector marca las
  partidas que ya están y bloquea el segundo intento con una alerta.
- **Con base normativa ecuatoriana**: las partidas de estructura metálica citan la **NEC-SE-AC**,
  **NEC-SE-DS** y **AWS D1.1**; las de concreto armado citan la **NEC-SE-HM**, el **ACI 318** y la
  **NEC-SE-GC**. La soldadura se ofrece con soldador calificado y la garantía escrita de **12 meses**
  en mano de obra.
- **Funciona sin internet**: cada aplicación es un solo archivo que se instala en el teléfono como
  cualquier app (PWA) y guarda los datos en el propio dispositivo.
- **Los datos son del maestro**: clientes, cotizaciones y precios quedan guardados en su teléfono,
  con respaldo exportable en un solo toque (JSON y CSV en Gestión de obra).

---

## Cómo usarlo

1. Abre **<https://nelsonojeda78.github.io/micasasoluciones/>** desde el teléfono o la computadora.
2. Pulsa la herramienta que necesitas.
3. Para usarla **sin internet**, usa "Agregar a la pantalla de inicio" del navegador: cada
   herramienta queda instalada con su propio ícono.

**Flujo recomendado:** cotiza y guarda en el Cotizador → pulsa **Gestionar obra** → revisa las etapas,
agrega las partidas que falten desde el catálogo y revisa la **lista de materiales** → registra ingresos
y gastos → cada viernes crea el **informe** con fotos → al terminar, registra el **acta de entrega final**
y marca la obra como entregada. Respalda en **Datos** una vez por semana.

---

## Cómo publicarlo en tu propia cuenta (gratis)

Todo el sistema son **archivos estáticos**: no necesita servidor ni base de datos.

**Opción A — GitHub Pages (dirección estable para siempre):**

1. Haz un *fork* de este repositorio.
2. Ve a **Settings → Pages** y publica la rama `main` desde la carpeta raíz.
3. En unos minutos tu sistema queda en `https://TUUSUARIO.github.io/micasasoluciones/`.

**Opción B — Netlify Drop (la más rápida):**

1. Entra a <https://app.netlify.com/drop>.
2. Arrastra **todos los archivos de este repositorio** (o la carpeta `sistema/` completa) a la zona que indica la página.
3. Netlify te da una dirección al instante.

> Los archivos van **todos juntos en la misma carpeta**, con el nombre exacto y sin subcarpetas.

---

## Estructura del repositorio

```
index.html                   # pantalla de entrada (launcher)
cotizador.html               # Cotizador
obras.html                   # Gestión de obra (nueva)
calculadora_materiales.html
despiece_melamina.html
encuesta_precios.html
sw.js                        # service worker (permite usarlas sin internet; caché v8)
manifest.webmanifest         # lanzador
manifest-cotizador.webmanifest, manifest-obras.webmanifest, ...
icono-*.png                  # íconos de cada herramienta (incluye icono-obras-192/512.png)
README.md
```

---

## Pruebas

El sistema trae pruebas automáticas que se ejecutan con Node.js, sin internet. Las pruebas viven en
el proyecto de trabajo (`Plan_Mi_Casa_Soluciones/_herramientas/pruebas/`) y leen los archivos de la
carpeta `sistema/`.

```
cd Plan_Mi_Casa_Soluciones
node _herramientas/pruebas/test_cotizador.js
node _herramientas/pruebas/test_calculadora.js
node _herramientas/pruebas/test_despiece.js
node _herramientas/pruebas/test_encuesta.js
node _herramientas/pruebas/test_obras.js
node _herramientas/pruebas/test_catalogo_tecnico.js
node _herramientas/pruebas/revisar_aplicaciones.js
node _herramientas/pruebas/probar_obras_navegador.js    # necesita Edge o Chrome
node _herramientas/pruebas/probar_catalogo_tecnico_navegador.js    # necesita Edge o Chrome
```

**Total: 714 comprobaciones de lógica y cálculo** (190 cotizador · 183 calculadora · 68 despiece ·
78 encuesta · 144 Gestión de obra · 51 catálogo técnico), **318 referencias de cableado** en las seis
páginas y **131 comprobaciones en navegador real** (72 Gestión de obra + 59 catálogo/materiales/calculadora), todas
en verde.

---

## Advertencias

- Los contratos, subcontratos y actas que genera la app son **modelos orientativos**: revísalos con
  un abogado y fírmalos (con autenticación ante notario cuando corresponda).
- Los datos se guardan **solo en el dispositivo**. Si no se exporta el respaldo y se pierde el
  teléfono, se pierde la información.
- La aplicación no hace diseño estructural ni eléctrico; no reemplaza la contabilidad ni la
  asesoría tributaria.

---

## Contacto

- **WhatsApp:** [+593 96 330 3081](https://wa.me/593963303081)
- **Correo:** nelsonojedablog@gmail.com
- **Zona:** La Libertad – Salinas, Santa Elena, Ecuador

*Gasfitería · Electricidad · Soldadura y estructura metálica · Remodelación · Pintura · Gypsum ·
Carpintería · Concreto armado*
