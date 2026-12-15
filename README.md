# IA para pymes en español · Automatización con n8n y cálculo del ROI

Recursos prácticos de **Matias Montico · [Impulso Pymes IA](https://impulsopymesia.com/?utm_source=github&utm_medium=referral&utm_campaign=recursos_ia_pymes&utm_content=readme_inicio)** para decidir qué proceso conviene mejorar primero y cómo comprobar si el cambio funcionó.

[Cinco plantillas n8n](#cinco-plantillas-de-n8n-para-pymes) · **[Calcular el ROI en el navegador](https://matiasconsultor.github.io/recursos-ia-pymes/)** · [Hacer el laboratorio de presupuestos](#laboratorio-abierto-de-ia-para-pymes) · [Descargar el flujo de n8n](https://raw.githubusercontent.com/MatiasConsultor/recursos-ia-pymes/main/flujo-consultas-pyme-n8n.json)

## Calculadoras de inventario y rentabilidad

Probá los ejemplos desde el navegador, sin registro. Los datos se calculan en tu dispositivo.

- **[Calcular stock y reposición](https://matiasconsultor.github.io/recursos-ia-pymes/stock.html)**. ¿Por qué pueden faltar dos unidades aunque la regla de compra sugiera pedir cero? Cambiá los días de venta antes de la entrega y compará el resultado con el [flujo de reposición](reposicion.json).
- **[Calcular margen por pedido y precio mínimo](https://matiasconsultor.github.io/recursos-ia-pymes/margen-pedido.html)**. Probá cuánto tenés que cobrar para conservar un 10 % de margen con 54 € de costes. Añadí una comisión del 5 % y observá cómo cambia el precio objetivo. Incluye una [plantilla básica de n8n](margen.json).

## Diagnóstico, automatización y ROI

| Recurso | Qué resuelve | Versión web |
| --- | --- | --- |
| [Checklist de madurez digital](checklist-madurez-digital.md) | Evalúa 25 prácticas en cinco áreas y elige un objetivo de mejora. | [Diagnóstico interactivo](https://impulsopymesia.com/recursos/checklist-madurez-digital/?utm_source=github&utm_medium=referral&utm_campaign=recursos_ia_pymes&utm_content=readme_checklist-madurez-digital) |
| [Matriz para priorizar procesos](priorizar-procesos.md) | Ordena tareas según las horas que pueden liberarse, el esfuerzo y las condiciones para empezar. | [Recursos y guías para pymes](https://impulsopymesia.com/recursos/?utm_source=github&utm_medium=referral&utm_campaign=recursos_ia_pymes&utm_content=readme_recursos) |
| [Calculadora de ROI de IA](index.html) | Distingue el valor del tiempo aprovechado del ahorro real de caja. | [Calculadora y metodología](https://impulsopymesia.com/recursos/calculadora-roi-ia/?utm_source=github&utm_medium=referral&utm_campaign=recursos_ia_pymes&utm_content=readme_calculadora-roi-ia) |
| [Flujo de consultas para n8n](flujo-consultas-pyme-n8n.json) | Clasifica consultas y prepara borradores para que el equipo los revise. | [Plantilla y guía de configuración](https://impulsopymesia.com/recursos/plantilla-n8n-pymes/?utm_source=github&utm_medium=referral&utm_campaign=recursos_ia_pymes&utm_content=readme_plantilla-n8n-pymes) |

Empezá con el checklist. Después compará dos o tres tareas en la matriz y pasá la candidata por la calculadora. Medí durante una semana el tiempo por tarea, incluida la revisión, para sustituir los supuestos por datos propios.

## Cinco plantillas de n8n para pymes

Cada flujo funciona con datos ficticios y arranque manual. Abrí el JSON, pulsá **Download raw file** y en n8n elegí **Import from File → Execute workflow**. Revisá la salida del último nodo. Para probar con otros valores, editá las filas de **Datos ficticios**. Usá números sin símbolos de moneda y una misma moneda por lote.

| Plantilla | Qué comprueba | Salida del ejemplo |
| --- | --- | --- |
| [Reposición de inventario](reposicion.json) | Suma stock y entradas pendientes. Si el total baja del mínimo, calcula cuánto pedir para llegar al objetivo. | A necesita 20 unidades y B ninguna. |
| [Control de cobros](cobros.json) | Resta lo pagado y marca saldos vencidos o pagos en exceso. Usá días negativos antes del vencimiento. | F1 tiene 120 pendientes de revisión y F2 está cerrada. |
| [Seguimiento comercial](presupuestos.json) | Selecciona presupuestos abiertos con cinco o más días sin respuesta. | Solo P1 requiere seguimiento. |
| [Margen por pedido](margen.json) | Descuenta coste y envío de la venta y divide el margen por la venta. | V1 deja un 30 % y V2 pierde un 8 %. |
| [Prioridad de incidencias](incidencias.json) | Un bloqueo es urgente. Sin bloqueo, a partir de 24 horas la prioridad es alta. | T1 urgente, T2 alta y T3 normal. |

Son ejemplos locales sin credenciales ni envíos. Probamos la lógica JavaScript con 11 registros ficticios y entradas incompletas. Antes de conectarlos a una fuente real, verificá los campos y las salidas en tu versión de n8n.

## Laboratorio abierto de IA para pymes

**[Descargar la versión v1.0 y ver la guía de uso](https://github.com/MatiasConsultor/recursos-ia-pymes/releases/tag/v1.0)**

**¿Compensa preparar presupuestos con IA?** En diez casos ficticios, el trabajo baja de 120 a 73 minutos contando revisión y correcciones. Con 40 presupuestos mensuales se liberan unas 3 horas y 8 minutos. Si la herramienta cuesta 35 € al mes y ningún gasto desaparece, la caja empeora en 35 € al mes.

- **Para practicar en 35 minutos**, abrí el [ejercicio con resultados](<ejercicios/automatizar-presupuestos/README.md>) y los [diez casos en CSV](ejercicios/automatizar-presupuestos/casos.csv). Repetí el cálculo con la mitad de pedidos. ¿Seguirías pagando la herramienta?
- **Para impartir una clase de 45 minutos**, usá la [guía docente](ejercicios/automatizar-presupuestos/guia-docente.md), la [rúbrica](ejercicios/automatizar-presupuestos/rubrica.md) y la [ficha de revisión](ejercicios/automatizar-presupuestos/revision-docente.md). Solo necesitás una hoja de cálculo o papel y lápiz.

Los [materiales del laboratorio](ejercicios/automatizar-presupuestos/LICENSE.md) se pueden adaptar con atribución (CC BY 4.0). Si probaste el ejercicio, [contanos qué instrucción cambiarías](https://github.com/MatiasConsultor/recursos-ia-pymes/issues/new?title=Revisi%C3%B3n%20del%20laboratorio) sin incluir datos de clientes.

## Calculadora: cómo usarla

**[Probar la calculadora en el navegador](https://matiasconsultor.github.io/recursos-ia-pymes/)**

Descargá el repositorio y abrí `index.html` en tu navegador. No necesita conexión, registro ni claves. Los datos del cálculo no se transmiten ni se guardan.

El ejemplo precargado parte de una persona, 4 horas semanales, una reducción del 50 %, un aprovechamiento del 75 %, un valor de 24 €/h, costes de 35 €/mes y una implantación de 270 €. Sin gastos evitados, el resultado da **8,7 h/mes liberadas**, **156 €/mes de capacidad aprovechada** y **−35 €/mes de caja**. El valor de esas horas no se suma al ahorro de caja.

Para comprobar el ejemplo y los casos límite, ejecutá `node --test test-roi.cjs` con Node.js 18 o posterior.

## Plantilla n8n: cómo usarla

1. Descargá el JSON e importalo con **Workflows → Import from File**. El flujo queda desactivado.
2. Configurá las credenciales en n8n y corregí los marcadores de la hoja y del destinatario interno. No guardes las claves en el archivo.
3. Ejecutá una consulta ficticia. Revisá el borrador, el registro y la notificación antes de activar el webhook. Probá por separado una salida inválida y un fallo de la llamada HTTP.
4. Antes de usar datos reales, revisá el contenido del formulario. El flujo envía al modelo solo el texto de la consulta, sin los campos de nombre, correo ni teléfono. El texto libre todavía puede contener datos personales. El aviso va al equipo para revisión.

**Prueba en n8n 2.49.7 (26/11/2026):** el webhook respondió HTTP 200 en tres escenarios con datos ficticios. Con una salida válida se generó el borrador; una salida inválida o un HTTP 503 del proveedor pasaron a revisión manual sin borrador. Se verificaron el registro y el aviso con servicios simulados.

Antes de usarla en producción, verificá los nodos de Google Sheets, Gmail y el proveedor de IA con credenciales y datos de prueba. La plantilla se distribuye desactivada y sin credenciales.

## Aplicarlo en tu empresa

Si querés practicar con tareas de tu equipo, consultá la [formación en IA para empresas](https://impulsopymesia.com/formacion-ia-empresas/?utm_source=github&utm_medium=referral&utm_campaign=recursos_ia_pymes&utm_content=readme_formacion-ia-empresas). Si necesitás elegir qué proceso automatizar y medir el resultado, revisá la [consultoría de transformación digital para pymes](https://impulsopymesia.com/consultor-transformacion-digital-pymes/?utm_source=github&utm_medium=referral&utm_campaign=recursos_ia_pymes&utm_content=readme_consultor-transformacion-digital-pymes).

Material de trabajo para pymes y autónomos. Al citarlo, acreditá a **Impulso Pymes IA** y enlazá el recurso correspondiente.
