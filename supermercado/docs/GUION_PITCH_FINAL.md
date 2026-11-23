# Guion del Pitch Final — JUMBOX (12 minutos · 12 diapositivas)

> Guion pensado para hablarle al jurado **sin leer la pantalla**, sincronizado diapositiva por diapositiva con [`Presentacion_Final_Jumbox_Pitch.pptx`](Presentacion_Final_Jumbox_Pitch.pptx).

---

## Resumen de reparto y tiempos (Total: 12 min)

| Bloque | Diapositivas | Tiempo | Quién habla |
|---|---|---|---|
| **1. Problema y usuario** | Slides 1 y 2 | 1 min | **Yannick Raijman** |
| **2. Avance del 1er parcial al producto** | Slides 3, 4 y 5 | 1,5 min | **Valentino Quigley** |
| **3. Evolución + Demo en vivo (Render)** | Slide 6 + App en vivo | 3,5 min | **Francisco Luzzi** |
| **4. Integraciones y arquitectura** | Slides 7 y 8 | 2,5 min | **Nicolás De Cabo** |
| **5. Competencia y propuesta de valor** | Slides 9 y 10 | 1,5 min | **Valentino Quigley** |
| **6. Modelo económico y cierre** | Slides 11 y 12 | 2 min | **Yannick Raijman** |

*(Tiempo por integrante: Yannick 3 min · Valentino 3 min · Francisco 3,5 min · Nicolás 2,5 min. Dejar 3–5 min extra para preguntas.)*

---

## Bloque 1 — Problema y usuario (`1 min`) · Habla: **Yannick Raijman**

### Slide 1 — Portada y quién es el usuario (`25 seg`)
> *Regla clave: en las slides 1 y 2 **no mencionar Flask ni base de datos**.*

**Qué decir:**
> «Buenas tardes. Somos Yannick, Nicolás, Valentino y Francisco, y hoy les presentamos **Jumbox**.
>
> No lo diseñamos para “todo el mundo”, sino para un usuario bien concreto: **supermercados minoristas y autoservicios de cercanía**, donde conviven tres roles diarios muy distintos: el **cajero** que necesita cobrar rápido, el **operario de depósito** que controla vencimientos y repone la góndola, y el **dueño o administrador** que quiere ver cómo va el local sin estar físicamente ahí.»

### Slide 2 — El problema hoy y el dato real (`35 seg`)
**Qué decir:**
> «¿Qué pasa hoy en estos comercios? Según nuestro benchmarking del sector, un supermercado minorista pierde entre un **12% y un 18% mensual en mercadería perecedera** simplemente porque vence en góndola sin una alerta a tiempo.
>
> Hoy lo intentan resolver con un **sistema viejo instalado en una sola PC**, coordinando envíos a domicilio **por WhatsApp con tarifas a ojo**, y controlando faltantes y compras **en Excel o papel**.
>
> En una frase: hoy pierden margen por vencimientos y ventas a domicilio mal gestionadas. Por eso construimos **Jumbox**, que unifica caja, caducidades, envíos y reposición en dos clics. Le paso la palabra a Valentino para mostrarles cómo pasamos del análisis del primer parcial al producto terminado.»

---

## Bloque 2 — Avance del 1er parcial al producto (`1,5 min`) · Habla: **Valentino Quigley**

### Slide 3 — Trazabilidad del análisis al producto (`30 seg`)
**Qué decir:**
> «Gracias, Yannick. Todo lo que analizamos en el primer parcial está reflejado de punta a punta en el producto terminado.
>
> Los requisitos del **SRS** bajaron a tres roles reales con permisos separados; los **casos de uso** cubren el ciclo completo de venta, envíos, traslados, mermas y proveedores; y del **diagrama E-R** migramos automáticamente las **14 tablas** de `supermercado.sql` conservando los usuarios originales, sumando **4 tablas nuevas** para envíos, pagos a proveedores, Mercado Pago y cotización en dólares, y sacando las fotos que estaban como BLOBs pesados hacia la nube.»

### Slide 4 — Antes / Después: Dashboard Principal (`30 seg`)
**Qué decir:**
> «Acá se ve el salto del **mockup del primer parcial** a la **captura real de Jumbox funcionando**. En vez de dejar un tablero genérico igual para todos, descomprimimos el inicio y lo adaptamos por rol: el administrador ve accesos rápidos y alertas críticas, el cajero ve solo ventas y productos más vendidos, y el operario ve stock y vencimientos.»

### Slide 5 — Antes / Después: Caja POS y Delivery (`30 seg`)
**Qué decir:**
> «Lo mismo en la **Caja POS**. En el mockup teníamos una tarifa fija simulada; hoy en el producto real el cajero escanea o elige productos con fotos servidas desde la nube, el sistema **bloquea automáticamente los vencidos**, calcula el envío real y lo suma al total, ofrece conversión opcional a dólares y cobra directo con Mercado Pago.
>
> Ahora Francisco les cuenta qué ajustamos en el camino y lo vemos funcionando en vivo.»

---

## Bloque 3 — Qué cambió + Demo en vivo (`3,5 min`) · Habla: **Francisco Luzzi**

### Slide 6 — Qué cambió y por qué (`30 seg`)
**Qué decir:**
> «Antes de pasar a la app, tres decisiones clave de evolución:
> - **Mantuvimos** el núcleo del negocio: doble stock (depósito y góndola), semáforo a 7 días, puntos y deudas con proveedores.
> - **Modificamos** la plataforma de Java Swing a web modular con AWS S3, Google Auth, Geoapify y Mercado Pago.
> - Y **descartamos Open Food Facts** porque traía productos extranjeros y el súper carga su propio catálogo y fotos en S3. Para una **v2** dejamos migrar de SQLite a **Supabase** para persistencia permanente en Render y el manejo de múltiples **lotes FEFO**.
>
> Vamos a la demo en vivo en Render.»

### Demo en vivo en Render (`3 min` — un solo recorrido feliz)

> **Preparación 5 min antes:** tener abierta la URL de Render en una **ventana de incógnito**, tarjeta de prueba a mano (`5031 7557 3453 0604` · CVV `123` · `11/30` · titular `APRO` · DNI `12345678` · comprador `test_user_652089629429375203@testuser.com`) y un video Plan B de 2 min por si falla internet.

1. **Paso 1 — Login con Google y roles (`30 seg`):**
   - *Acción:* Mostrar `/login`, entrar con Google (o cuenta demo) y señalar el panel del rol.
   - *Qué decir:* «Acá entra **Google OAuth**: en un clic el empleado inicia sesión sin crear contraseñas nuevas; si es nuevo, el sistema le pide elegir si es Operario o Cajero y adapta todo el menú a su puesto.»

2. **Paso 2 — Caja POS + Geoapify + DolarAPI + Mercado Pago (`1 min 15 seg`):**
   - *Acción:* Ir a **Caja** (`/pos/`), agregar 2 productos (mostrar que el vencido está bloqueado), tildar **Enviar a domicilio**, escribir `Av. Cabildo 1540, CABA` y tocar **Calcular**. Tildar brevemente **Ver conversión en USD**, elegir **Mercado Pago**, emitir ticket y tocar **Pagar con Mercado Pago** (pagar con `APRO` y volver al ticket).
   - *Qué decir:* «Acá entran tres integraciones juntas: **Geoapify** calcula la distancia en auto y **suma el envío al total del ticket**; si el cliente pregunta en dólares, tildamos este check y **DolarAPI** consulta bajo demanda; y al cobrar con **Mercado Pago**, el estado **Pagado (acreditado)** no sale de la URL sino de una verificación del servidor contra la API.»

3. **Paso 3 — Stock con AWS S3 privado (`40 seg`):**
   - *Acción:* Ir a **Inventario** (`/stock/`), abrir una foto de producto en pestaña nueva (se ve con `X-Amz-Signature`), borrar todo desde el `?` y recargar para mostrar **`403 AccessDenied`**. Mostrar rápido **Envíos** (`/envios/`) con el mapa cargado.
   - *Qué decir:* «Acá entra **AWS S3**: las fotos no se pierden cuando Render redeploya y el bucket es **100% privado** —con firma carga, sin firma AWS devuelve 403—. Y en Envíos el mapa se sirve por proxy sin exponer nuestra API key.»

4. **Paso 4 — IA de Reposición (`35 seg`):**
   - *Acción:* Ir a **Reposición** (`/ia/reposicion`), mostrar el dictamen, el acceso directo **Ir a Mermas** para vencidos y el botón **Emitir Pedido Automático** en 1 clic.
   - *Qué decir:* «Por último, **IA de Reposición**: el sistema cruza ventas de 30 días, stock mínimo y vencimientos, redacta el dictamen priorizado y nos permite emitir el pedido al proveedor en **un solo clic**. Ahora Nicolás les explica el impacto y cómo está integrado todo esto por detrás.»

---

## Bloque 4 — Integraciones y arquitectura (`2,5 min`) · Habla: **Nicolás De Cabo**

### Slide 7 — Antes vs. Después: qué mejora cada integración (`1 min 15 seg`)
**Qué decir:**
> «Más allá de la demo, nos interesaba medir qué le ahorra realmente cada integración al usuario:
> - Con **Google OAuth**, el alta baja de **4 pasos a 1 solo clic**.
> - Con **AWS S3 privado**, pasamos de BLOBs locales o discos efímeros a **cero archivos perdidos** entre deploys.
> - Con **IA Local (Qwen2.5)**, revisar vencimientos y faltantes en Excel pasaba de **30 minutos a 10 segundos**, y además agregamos un validador para que el modelo nunca invente cifras.
> - Y combinando **Geoapify, Mercado Pago y DolarAPI**, una venta completa con delivery y cobro verificado se cierra en **menos de 25 segundos**.»

### Slide 8 — Cómo está integrado: arquitectura (`1 min 15 seg`)
**Qué decir:**
> «¿Cómo está armado esto por dentro? Usamos **Flask con Application Factory** dividido en **8 Blueprints** independientes y flujo unidireccional (`routes → services → models → extensions`).
>
> El navegador **nunca** ve ninguna credencial: las claves viven en `.env` y Render, los mapas salen por una ruta proxy (`/envios/mapa.png`) y Mercado Pago se consulta siempre desde el servidor (`GET /v1/orders/{id}`).
>
> Además, como Render Free tiene 512 MB de RAM, la IA corre como *singleton* en local y activa automáticamente un **fallback determinístico** en Render para que la pantalla nunca se caiga. Todo esto está respaldado por el comando `flask --app run s3-check` (**5/5 OK**) y **101 tests automatizados en Pytest**.
>
> Sigue Valentino con la competencia y nuestra propuesta de valor.»

---

## Bloque 5 — Competencia y propuesta de valor (`1,5 min`) · Habla: **Valentino Quigley**

### Slide 9 — Frente a la competencia (`45 seg`)
**Qué decir:**
> «En nuestro benchmarking comparamos Jumbox con **Loyverse POS**, **Odoo POS** y la alternativa real de muchos comercios: **Excel o un sistema local**.
>
> Reconocemos lo que hacen bien: **Loyverse** es excelente en agilidad móvil y **Odoo** es un ERP completísimo. Pero Loyverse te cobra add-ons aparte para empleados e inventario avanzado y no trae vencimientos nativos; y Odoo requiere consultores para configurarlo. Ahí es donde **Jumbox gana**: trae caducidades, S3, ruteo, Mercado Pago e IA listos desde el día uno.»

### Slide 10 — Posicionamiento y cómo resolvemos al cliente (`45 seg`)
**Qué decir:**
> «En el mapa de posicionamiento ocupamos el hueco que queda vacío: **alta especialización en supermercados minoristas** con **baja complejidad y costo accesible**, apuntando a un nicho claro de **1 a 10 sucursales**.
>
> Cada dolor concreto tiene una respuesta directa: mercadería vencida → bloqueo en caja y baja en 1 clic; envíos sin tarifa → Geoapify lo suma al ticket; compras a ojo → Qwen arma el pedido al proveedor. Cierra Yannick con los números y el modelo económico.»

---

## Bloque 6 — Modelo económico y cierre (`2 min`) · Habla: **Yannick Raijman**

### Slide 11 — Modelo económico: las 4 preguntas y los números (`1 min 15 seg`)
**Qué decir:**
> «Para responder la pregunta clave del negocio —si alguien pagaría por esto— vamos a los cuatro puntos concretos:
> - **¿Quién paga?** El supermercado minorista o cadena regional, por cada sucursal activa.
> - **¿Cuánto y cada cuánto?** Un plan SaaS Pyme de **USD 25 por mes por sucursal** —o un plan corporativo llave en mano con soporte SLA de USD 350/mes como detallamos en el informe de rentabilidad—.
> - **¿Por qué pagaría?** Porque evitar aunque sea una parte de ese **12% a 18%** de pérdida mensual en perecederos paga varias veces el abono.
> - **¿Cómo cobra la competencia?** Loyverse supera los **USD 39/mes** apenas sumás empleados e inventario, y Odoo suma consultoría en dólares.
>
> Del lado de costos, operar toda nuestra nube con hosting, Supabase Pro, AWS S3 y dominio cuesta **USD 37 fijos por mes**. Con apenas **2 sucursales pagas** cubrimos el 100% de la infraestructura, y en el plan corporativo proyectamos un **ROI del 58,4%** con recupero en el **Mes 4**.»

### Slide 12 — Resultados, próximos pasos y cierre (`45 seg`)
**Qué decir:**
> «En resumen: hoy tenemos **Jumbox desplegado en Render**, con **5 integraciones funcionando**, **101 tests pasando** y desafíos reales resueltos como el bucket S3 privado con firma `s3v4`, la IA adaptada a 512 MB de RAM y la validación servidor-a-servidor de Mercado Pago.
>
> El próximo paso en **v2** —conectado directamente con el plan pago— es migrar la base a **Supabase (PostgreSQL)** para persistencia permanente en nube, sumar **lotes múltiples FEFO** e **impresión térmica ESC/POS con webhooks**.
>
> Todo el código, el `README`, `requirements.txt` y el informe técnico en PDF están listos en el repositorio. Con Jumbox, un supermercado minorista pasa de planillas y pérdidas por vencimiento a operar en la nube en un día. ¡Muchas gracias, quedamos atentos a sus preguntas!»

---

## Banco rápido de respuestas para el jurado (`3–5 min`)

| Si preguntan... | Quién responde | Respuesta en 2 frases |
|---|---|---|
| **¿Por qué Flask y no otro framework?** | Nicolás | Por la consigna de cátedra y porque con Application Factory y 8 Blueprints logramos separación limpia (`routes → services → models → extensions`) sin sobrecarga, totalmente testeable (`101 tests`). |
| **¿Cómo evitan que la IA invente stock o precios?** | Nicolás | Python calcula cantidades y costos exactos en `inventario.py`; `Qwen2.5` solo redacta el dictamen y pasa por `_es_respuesta_precisa()`. Si alucina o en Render falta RAM, entra el fallback determinístico. |
| **¿Qué pasa con SQLite si Render reinicia?** | Valentino | En Render Free el disco es efímero y se re-siembra desde `seed.json`, pero las fotos y comprobantes **no se pierden** porque viven en AWS S3 privado (`jumbox`). En v2 basta configurar `DATABASE_URL` hacia Supabase/PostgreSQL. |
| **¿Cómo prueban que las API keys no se filtran?** | Francisco / Nicolás | Todas las keys están en `.env`/Render. En Envíos el navegador llama a `/envios/mapa.png` (proxy de Flask) y en Mercado Pago el token `Bearer` solo sale del backend; los tests verifican que ni ante errores de red aparezca una key en pantalla. |
| **¿De dónde salen los números del modelo económico?** | Yannick | Los costos cloud se relevaron de Render, Supabase y AWS S3 `sa-east-1` (`< USD 0,10/mes` para 300 archivos); los precios y el ROI del `58,4%` salen de nuestro Benchmarking y Plan de Rentabilidad del 1er parcial. |
