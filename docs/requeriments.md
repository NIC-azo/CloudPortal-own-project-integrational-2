# **1. Evaluación de CloudInventory**

Nivel 1 — Base completada

Revisé el README público de [CloudInventory](https://github.com/NIC-azo/CloudInventory?utm_source=chatgpt.com).

Tu README documenta correctamente varios fundamentos que necesitábamos:

| Área                    | Lo que documentaste                                     |
| ----------------------- | ------------------------------------------------------- |
| Infraestructura         | Backend y PostgreSQL en contenedores independientes     |
| Networking              | Red Docker Bridge y resolución de `db:5432`             |
| Persistencia            | Volumen `postgres_data`                                 |
| Disponibilidad          | Healthcheck de PostgreSQL                               |
| Desarrollo              | Docker Compose Watch y `tsx watch`                      |
| Base de datos           | PostgreSQL y Prisma con adaptador `pg`                  |
| Validación              | Zod, schemas y middlewares                              |
| Arquitectura backend    | Rutas, controladores, modelos y utilidades              |
| Configuración           | Variables de entorno y archivos de configuración        |
| Resolución de problemas | Registro de errores de Prisma, Node, pnpm, Docker y TLS |

También documentaste la responsabilidad de `prisma.singleton.ts`, `server.ts`, `products.schema.ts`, los controladores y los modelos. Esto coincide con el objetivo de aprender a construir cada archivo según una responsabilidad real.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



Tus seis pruebas compartidas demuestran resultados importantes: validación de entradas, inserción, unicidad del SKU, validación UUID, consulta individual y desactivación lógica.

**Tres detalles que conviene completar en la documentación de CloudInventory:**

1. El README incluye RF-03 (actualización) y RF-06 (healthcheck), pero no aparecen entre las seis evidencias que compartiste. Agrega sus resultados si todavía no están documentados.
2. Añade una prueba de consulta general y una de persistencia después de reiniciar los contenedores.
3. Como mejora posterior, puedes devolver HTTP `409 Conflict` cuando el SKU ya existe, en lugar de `400 Bad Request`. No impide avanzar.

No considero necesario detener el aprendizaje para perfeccionar esos detalles, siempre que las funcionalidades correspondientes estén implementadas.

**Mi decisión: sí, pasamos al Nivel 2.**

Y mantendremos CloudInventory como referencia de tu backend. No vamos a reconstruirlo innecesariamente.

# **ENUNCIADO INTEGRADOR N.º 02**

NIVEL 2 · INICIAL — INTEGRACIÓN FULL STACK

# **CloudPortal**

**Desarrollo de una plataforma de inventario multiplataforma con acceso Web y Móvil, API REST centralizada e infraestructura contenedorizada.**

[Storagemagus | iPhone, iPad, Android & Web Inventory App](https://images.openai.com/static-rsc-4/HLwNUq7JOyxM43d-5PYbTZEXktbMKEW-DAO3Ji_MqjBmKXpdzELB14GjoBMzXg9A6ivjmLG_3qorZXPXK8ct65CW_ZOkIH5l4Uq7Knc-KWJOA2U88WKq_LCihw9nFAdMeQzAGXEOmYjva9jbcbU0EltmGd6n2wzQCIjEIgX1E7A?purpose=inline)

[storagemagus.com](https://storagemagus.com/?utm_source=chatgpt.com)

React + TypeScript

React Native + Expo

Express

PostgreSQL

Docker

Proyecto individual · Continuación de CloudInventory · Simulación de arquitectura cloud local.

## **1. Objetivo de la práctica**

Una empresa distribuidora ha implementado un servicio centralizado de inventario mediante una API REST y una base de datos PostgreSQL.

Aunque el backend permite administrar los productos, los empleados necesitan acceder al inventario desde diferentes dispositivos.

La gerencia ha solicitado desarrollar dos interfaces independientes:

- Una aplicación web para los empleados que trabajan desde computadoras.
- Una aplicación móvil para empleados que consultan o actualizan el inventario desde sus dispositivos Android.

Ambas aplicaciones deberán comunicarse con el mismo backend y utilizar una única fuente de información.

La organización desea evitar que cada plataforma tenga su propia base de datos o implemente por separado las reglas de negocio.

La infraestructura del backend y PostgreSQL deberá continuar utilizando Docker. La aplicación web también deberá contar con un entorno contenedorizado para su desarrollo.

La aplicación móvil utilizará inicialmente el entorno de desarrollo de Expo en el equipo anfitrión, comunicándose con el backend mediante la red local.

**El objetivo principal es construir dos clientes diferentes que consuman un mismo servicio centralizado, comprendiendo cómo funciona la comunicación entre ellos.**

## **2. Escenario operativo**

La empresa dispone de los siguientes recursos:

| Recurso                  | Función                                          |
| ------------------------ | ------------------------------------------------ |
| Computadora del empleado | Acceso al inventario mediante navegador          |
| Dispositivo Android      | Acceso al inventario mediante aplicación móvil   |
| Backend centralizado     | Procesamiento de solicitudes y reglas de negocio |
| PostgreSQL               | Persistencia de productos                        |
| Docker Compose           | Ejecución y conexión de servicios                |
| Red local                | Comunicación entre dispositivos y backend        |

El empleado podrá comenzar una operación desde la computadora y continuar consultando sus resultados desde el dispositivo móvil.

Por ejemplo:

1. Un empleado registra una laptop desde el navegador.
2. El backend recibe la solicitud.
3. Valida la información.
4. Prisma almacena el registro en PostgreSQL.
5. Otro empleado abre la aplicación móvil.
6. La aplicación móvil solicita los productos al mismo backend.
7. La laptop aparece en el catálogo.

No se permite implementar una base de datos independiente para la aplicación móvil.

## **3. Requerimientos funcionales**

Se utilizará la API que desarrollaste en CloudInventory, conservando inicialmente sus contratos y comportamientos.

**RF-01. Consulta de productos**

Ambas aplicaciones deberán mostrar los productos activos registrados en PostgreSQL.

**RF-02. Consulta individual**

El empleado podrá seleccionar un producto y visualizar sus características.

**RF-03. Registro**

Desde las interfaces web y móvil se podrán registrar nuevos productos.

**RF-04. Actualización**

El empleado podrá modificar la información de un producto existente.

**RF-05. Desactivación**

Se permitirá desactivar un producto mediante una acción confirmada por el empleado.

**RF-06. Validación**

Las interfaces deberán validar los datos antes de enviarlos al backend, proporcionando mensajes comprensibles.

El backend continuará siendo responsable de validar los datos recibidos. La validación del cliente no sustituye a la validación del servidor.

**RF-07. Estados de las interfaces**

Ambas aplicaciones deberán representar correctamente:

- Cargando información.
- Información disponible.
- Catálogo vacío.
- Error de comunicación.
- Operación exitosa.
- Datos inválidos.
- Backend no disponible.

**RF-08. Sincronización entre plataformas**

Los cambios realizados desde una plataforma deberán poder consultarse desde la otra mediante solicitudes al backend.

No se requiere sincronización en tiempo real mediante WebSocket. La actualización puede realizarse mediante nuevas consultas o mecanismos de refetch.

## **4. Arquitectura requerida**

La empresa establece que los clientes deben permanecer desacoplados del backend.

**Aplicación Web**

React + Vite

Windows / Navegador

**Aplicación Móvil**

React Native + Expo

Android

**API REST centralizada**

Node.js + Express + TypeScript

HTTP / JSON

**PostgreSQL**

Prisma + persistencia relacional

Los dos clientes consumen la misma API y los mismos datos. No se establece comunicación directa entre ellos.

### **Restricciones de implementación**

- El backend y PostgreSQL estarán dentro de Docker.
- El frontend web estará dentro de Docker.
- Expo y Metro permanecerán inicialmente fuera de Docker, ejecutándose en Windows.
- El backend será accesible desde la computadora anfitriona y desde la red local para las pruebas móviles.
- No se deberán duplicar reglas de negocio en las aplicaciones cliente.

## **5. Fases técnicas**

### **Fase 1. Análisis de arquitectura y comunicación**

Antes de desarrollar las interfaces, debes investigar cómo se realizará la comunicación entre los clientes y el backend.

Debes identificar:

1. Qué significa que una aplicación cliente consuma una API REST.
que el usuario realize peticiones por medio de un url pueda comunicarse al servidor con un endpoint por medio de el protocolo https (aunque en este caso al estar en local procederemos con http)
2. Qué función cumple HTTP en las solicitudes.
http son el protocolo que el servidor interpreta para realizar una accion 
3. Cómo se utiliza JSON para intercambiar información.
JavaScript Object Notation se usa tanto en la peticion como en la respuesta del servidor, en la peticion cuando por ejemplo se solicita una peticion POST (para registrar algo o un login) se envia el metodo junto con el body (que es donde va los datos con formato JSON, por ejemplo {id":1,"name":"Product1","price":100}) y en la respuesta se envia el codigo de respuesta (puede ser tanto un numero code 200 que indique que la respuesta fue exitosa o de 400 a + que indica que algo salio mal tanto en la solicitud como/o en la respuesta ... ejemplo: {"status": 400, "message": "solicitud exitosa"})
4. Qué significa una URL base.
Uniform resource locator (localizador de recursos uniforme) es un elemento usado por todo el internet para encontrar un recurso especifico (pagina web, una imagen, un repositorio de codigo). uniform sigue un estandar en todo el mundo para que cualquier recurso pueda entenderlo (http://dominio.com), resource es el objetivo final que se quiere conseguir (.com para pagina web, .html para un archivo, .git para un repositorio, .jpg para una imagen, etc) y Locator es la url en si porque presenta las instrucciones para llegar al recurso.
5. Qué diferencia existe entre `localhost`, una IP LAN y un hostname de Docker.
localhost indica "este pc/este host" osea que las apps se conectaran en la red de "esta pc/host"; una ip lan es un identificador de red que se le asigna a un dispositivo por medio de DHCP y permite que ese dispositivo acceda a internet o intercambie informacion con otro que esta en la misma red que el dispositivo y por ultimo el hostname de Docker es un identificador de red que permite que acceda a internet o intercambie informacion con otro host con nombre por medio de (cada uno "localhost, ip lan y hostname de Docker" tienen un protocolo tcp para intercambiar informacion).
6. Qué es CORS y por qué interviene cuando el navegador consume una API de otro origen.
Cross-Origin-Resource-Sharing es un mecanismo de seguridad que interviene en la identificacion del origen que solicita informacion y es implementado por el navegador, en otras palabras interviene en la transferencia de informacion identificando que el dominio (origen de la peticion) haya sido "autorizado" por el servidor para aceptar solicitudes, si no las rechaza.
7. Por qué una aplicación móvil y un navegador pueden tener diferentes restricciones de comunicación.

navegador: 
    - descarga codigo javascript de terceros y los ejecuta cuando se ingresa a la web
    - para que no se ejecute codigo malicioso cuando se realize ese proceso, el navegador restringe usando un "sandbox".
    - en navegador existe el CORS (Cross Origin Resource Sharing) sirve para que el servidor "confie" en el cliente (origen) si no bloquea las peticiones de aquel origen que no confia.
    - el navegador envia automaticamente cookies guardadas de un dominio cada vez que el cliente hace una peticion a tal sitio. es comodo pero abre la puerta a ataques como CSRF obligando a poner reglas estrictas sobre que sitios pueden comunicarse entre si.

movil:
    - ya que la aplicacion a sido pasada por google play store (donde se revisa el codigo para encontrar errores o problemas de seguridad) se asume que la app tiene permiso explicito para hablar con su propio servidor (backend que este viviendo en el propio app o aplicacion en local) o con servicios externos sin poner en riesgo otras aplicaciones del cliente movil origin (similar con navegador).
    - en movil no existe CORS al no haber un dominio de origen, por lo que como se explico sobre la seguridad en movil, esta puede realizar peticiones HTTP directas al servidor y el sistema operativo no las bloquea.
    - en movil no depende de cookies automaticas del sistema, normalmente guarda un token (como jwt) en el almacenamiento seguro del telefono y lo envia manualmente en la cabecera (Authorization: Bearer ---) de cada peticion.
    - aunque no hay CORS en movil (tanto ANDROID como IOS) bloquean por defecto peticiones sin encriptar (http://) para evitar que roben datos en redes wi-fi publicas.
    - las apps moviles pueden implementar ssl (verificar que el certificado del servidor sea exactamente el esperado) para evitar que alguien intercepte el trafico de la app usando herramientas de espionaje. 

**Caso obligatorio de análisis:**

Considera estos tres destinos:

| Cliente                   | Destino de la API                   |
| ------------------------- | ----------------------------------- |
| Navegador Windows         | `http://localhost:3000/api`         |
| Emulador Android estándar | `http://10.0.2.2:3000/api`          |
| Teléfono Android físico   | `http://IP_LAN_DE_WINDOWS:3000/api` |

Debes investigar por qué no se utiliza la misma dirección en los tres casos.

• Navegador Windows (localhost): El navegador y el servidor corren en la misma máquina, por lo que Windows apunta hacia sí mismo y encuentra el puerto 3000.
• Emulador Android (10.0.2.2): Al ser una máquina virtual aislada, su localhost apunta al propio emulador. Android reserva la IP especial 10.0.2.2 como puente de red para apuntar al localhost de la PC anfitriona (Windows).
• Teléfono Android físico (IP_LAN_DE_WINDOWS): Es un dispositivo externo independiente. Para alcanzar el servidor, necesita conectarse a la misma red Wi-Fi (LAN) y usar la IP local asignada a Windows por el router (ej. 192.168.1.X).

También debes comprobar que el backend esté escuchando de forma que pueda recibir conexiones externas al contenedor y que Docker publique correctamente el puerto.

**Entregables:** diagrama de comunicación y tabla de configuración de red.

### **Fase 2. Diseño del contrato de API**

Antes de desarrollar las interfaces, documenta las operaciones que expondrá el backend.

Utiliza los endpoints existentes de CloudInventory:

| Operación                 | Método | Endpoint                           |
| ------------------------- | ------ | ---------------------------------- |
| Obtener productos activos | GET    | `/api/products/`                   |
| Consultar producto        | GET    | `/api/products/:id_product`        |
| Registrar producto        | POST   | `/api/products/create`             |
| Actualizar producto       | PUT    | `/api/products/update/:id_product` |
| Desactivar producto       | DELETE | `/api/products/delete/:id_product` |

Para cada operación identifica:

- URL completa.
- Método HTTP.
- Parámetros necesarios.
- Cuerpo de la petición, cuando corresponda.
- Respuesta JSON.
- Código HTTP.
- Posibles errores.
- Comportamiento esperado del cliente.

No cambies las rutas existentes simplemente porque prefieras otro estilo de API. El propósito es aprender a integrar clientes con un contrato ya implementado.

**Entregable:** documentación `api-contract.md`.

### **Fase 3. Preparación del entorno Full Stack**

La empresa exige mantener una estructura de desarrollo organizada.

Se incorporarán las siguientes tecnologías:

**Frontend Web**

- React.
- TypeScript.
- Vite.
- Tailwind CSS.
- Axios.
- TanStack Query.
- Zod.
- Lucide React.
- React Hook Form, si resulta conveniente para gestionar los formularios.

**Aplicación móvil**

- React Native.
- Expo.
- TypeScript.
- Axios.
- TanStack Query.
- Zod.
- Navegación mediante Expo Router o React Navigation, previa evaluación.

**Backend**

Se reutilizará el backend de CloudInventory, con las modificaciones de integración que realmente sean necesarias.

**Infraestructura**

- Docker Desktop.
- Docker Compose.
- Dockerfiles independientes para backend y frontend.
- Volumen PostgreSQL.
- Redes Docker.
- Compose Watch.

No se exige que todas las bibliotecas tengan que instalarse desde el primer día. Cada una deberá justificarse antes de incorporarse.

### **Fase 4. Desarrollo de la aplicación web**

Se debe construir una interfaz que permita administrar el inventario.

Pantallas obligatorias:

1. Catálogo de productos.
2. Formulario de registro.
3. Formulario de edición.
4. Detalle del producto.
5. Confirmación de desactivación.

[Catalog Management designs, themes, templates and downloadable graphic elements on Dribbble](https://images.openai.com/static-rsc-4/6o1BsoKCrJ_hOZcD0FhNXjl8Pm3BrtQ5rSYEdKdo_obl5vdfp_1ws7TSPrMlhGZKWoYWMiL_dZHmUVSJYDGlgCKaHnZamXmnSWFq92BgeidhkqB9mqVn7KXRmbBa1fGq358FX1jP6GrsmLYWA7X_flcNNzi806hIs5Edl7XC3Rw?purpose=inline)

[Sellora - Add New Product Marketplace Dashboard Saas by Ahmad Faizien for OnPoint Studio  on Dribbble](https://images.openai.com/static-rsc-4/tQdVB-Tj6Al_LouR12i3n0s03e6HLIAHJff_m13MP-yMsTW8r84ErNd_WmWW-m6J7LajSjtigNOIt6GZLV-XXJFtoZ1FHXHoLuh_g4F2VPWR9XrW6uSz5majwsEHtdxUOuXdlp-056ivLLWBDbD7JeE7gBvmZfOBFpZdByvW6I8?purpose=inline)

[Ecomiq - Add Product Variants for SaaS E-Commerce by Bagus Fikri for Fikri Studio on Dribbble](https://images.openai.com/static-rsc-4/8svnd7bEurGOmm0a-ywS3Vdb0giiFaLUe0lWyWpkOJtvs7gJBTW1KtWJCOhyD6CdDuJs2PxttWgjFWUdGS5QrfTGpk6-ZSFsbhr4X2lshVe3lJHrKq5uD5XdWqvKuRHLDJ0qzJzpp39juT9YROkSkydKt_DhdUO0qRYcLBfNz48?purpose=inline)

12

La aplicación deberá:

- Consumir la API mediante Axios.
- Mantener la URL del backend en una variable de entorno `VITE_API_BASE_URL`.
- Utilizar TanStack Query para las operaciones de consulta y mutación.
- Invalidar o actualizar las consultas correspondientes después de las modificaciones.
- Utilizar Zod para validar los datos de los formularios.
- Aplicar estilos con Tailwind CSS.
- Mostrar estados de carga, error y éxito.
- Permitir buscar productos mediante su nombre o SKU.

**Requisito de arquitectura:** la configuración de Axios debe estar centralizada; no se deben construir URLs completas manualmente en cada componente.

### **Fase 5. Desarrollo de la aplicación móvil**

Se debe construir una aplicación Android que permita administrar el mismo inventario.

Pantallas obligatorias:

1. Catálogo.
2. Detalle del producto.
3. Registro de producto.
4. Edición.
5. Confirmación de desactivación.

[Ai inventory app design by lazy kar for LazyInterface UI UX Team on Dribbble](https://images.openai.com/static-rsc-4/TwN8HdGIrUHukW0H68L8lqUyG76tv7E1IzOWT5a_16IJWyg2lTa3r048xyJlRwba3p6ofv0bYKfkFvJGoKfvotTEsUn6ea2PLGGujbDURHH11oR3ILm1cSxMoqaxzLDpgT8gU0z4AtHAaNVJQBtiAcpNtJYTwmySorpYKyIV0bI?purpose=inline)

[Warehouse Inventory Management Software](https://images.openai.com/static-rsc-4/U6tyZS15draRYItJVkegBvQOX2eHcDeLhsha3irKAQHH4X38OAZuAt7UbCsuEV94ex31Ly9ygZ4FwV-RI756u74qf9rx95OEXRFdBTFr5KnEaP--2hmisiqOWbusFiotQGJqAa02-afOfWyWivd8qyQFE2RECdNwFAEvdRpsMr0?purpose=inline)

[Venda e faça gestão de estoque pelo seu celular](https://images.openai.com/static-rsc-4/RGwDmolw3Iw7OElGGjo_qaDY28n6VbHZHIJiOOzp-lfY5zHxXdETtr9mw0QBB_MK3KUnwGLqmHLXJAN9BjBy-rHI5B9Z_M5qgyUCk76MhhGyA1gfExQZjTanA6HPTwzf5r3Rt8wbyOq-vFTPJYKC5hpp5fR8a630PBItTRW87vI?purpose=inline)

9

La aplicación deberá utilizar:

- React Native.
- Expo.
- TypeScript.
- Axios.
- TanStack Query.
- Zod.

Se deberá investigar cómo configurar el destino de la API sin escribir direcciones IP directamente en los componentes.

En particular, se deberá utilizar la variable pública de configuración de Expo correspondiente, por ejemplo `EXPO_PUBLIC_API_BASE_URL`.

La aplicación tendrá que conectarse desde:

- El emulador Android.
- Un teléfono físico conectado a la misma red Wi-Fi, cuando sea posible.

**Entregable:** APK de prueba o ejecución documentada en Expo, junto con capturas de las pantallas principales.

### **Fase 6. Integración de los tres entornos**

En esta fase se comprobará que el mismo backend sirve a diferentes clientes.

Escenarios obligatorios:

| Prueba | Acción                          | Resultado esperado                                      |
| ------ | ------------------------------- | ------------------------------------------------------- |
| 1      | Registrar una laptop desde Web  | Se guarda en PostgreSQL                                 |
| 2      | Consultar desde Mobile          | Aparece la laptop                                       |
| 3      | Modificar su stock desde Mobile | Se actualiza en PostgreSQL                              |
| 4      | Consultar desde Web             | Aparece el stock actualizado                            |
| 5      | Desactivar desde Web            | El producto deja de aparecer en ambos catálogos activos |
| 6      | Enviar datos inválidos          | El backend rechaza la operación                         |
| 7      | Desconectar el backend          | Ambos clientes muestran un error comprensible           |
| 8      | Reiniciar los servicios Docker  | Los datos siguen disponibles                            |

También se debe comprobar el comportamiento de CORS en el navegador y distinguirlo de las conexiones nativas de React Native.

### **Fase 7. Dockerización y configuración final**

El proyecto deberá ejecutar los servicios web mediante Docker Compose.

Estructura orientativa:

```
CloudPortal/
│
├── backend/
│   ├── src/
│   ├── prisma/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── package.json
│
├── mobile/
│   ├── src/
│   ├── app.json
│   └── package.json
│
├── compose.yaml
├── .env.example
├── .gitignore
│
└── docs/
    ├── architecture.md
    ├── api-contract.md
    ├── communication.md
    └── aws-comparison.md
```

La estructura es orientativa: tendrás que justificarla conforme a las responsabilidades reales.

Los servicios Docker deberán incluir:

- Backend.
- Frontend.
- PostgreSQL.

Expo permanecerá en el host.

El entorno web debe mantener sincronización de cambios mediante Compose Watch, evitando que cada modificación requiera reconstruir toda la imagen.

También deberás configurar adecuadamente las variables de entorno de cada plataforma, sin exponer secretos.

### **Fase 8. Comparación con AWS**

El informe deberá responder:

1. ¿Cómo se comunicarían las aplicaciones web y móviles con un backend desplegado en AWS?
2. ¿Qué cambia cuando el backend deja de estar en `localhost` y utiliza un dominio público?
3. ¿Qué responsabilidad desempeñaría EC2 o ECS?
4. ¿Por qué PostgreSQL podría trasladarse a RDS?
5. ¿Qué función tendrían VPC y Security Groups?
6. ¿Por qué HTTPS es necesario para una aplicación accesible desde Internet?
7. ¿Qué diferencias existen entre CORS, autenticación y autorización?
8. ¿Por qué las aplicaciones móviles necesitan una dirección de backend accesible desde su dispositivo y no el hostname interno de Docker?

**No necesitas desplegar servicios AWS reales en esta fase.** La finalidad es entender la arquitectura y su correspondencia cloud.

## **6. Criterios de aceptación**

## **Evaluación del proyecto**

| Área                       | Peso     |
| -------------------------- | -------- |
| Diseño y documentación     | 15%      |
| Integración API – Web      | 20%      |
| Integración API – Móvil    | 20%      |
| Networking y configuración | 20%      |
| Docker y persistencia      | 15%      |
| Pruebas y análisis AWS     | 10%      |
| **Total**                  | **100%** |

Para aprobar el proyecto deberán funcionar las operaciones principales en ambas plataformas, y deberá demostrarse que los cambios se almacenan en una única base de datos.

## **7. Restricciones**

Para evitar incrementar demasiado la dificultad, quedan fuera de esta práctica:

- Autenticación y JWT.
- Roles y permisos.
- MinIO y almacenamiento de objetos.
- Redis.
- Mensajería.
- Balanceadores de carga.
- Kubernetes.
- Alta disponibilidad multizona.
- CI/CD.
- Despliegue AWS real.

Los incorporaremos cuando sus conceptos sean el objetivo de los próximos ejercicios.

# **8. Cómo comenzaremos a resolver CloudPortal**

No empezaremos instalando React y Expo de inmediato.

Primero quiero que realices el análisis de la Fase 1 y la Fase 2. Después podremos decidir qué modificaciones necesita el backend y qué archivos nuevos justifican las dos interfaces.

La primera actividad será elaborar este mapa:

**Actividad inicial — Comunicación multiplataforma**

Completa conceptualmente los siguientes escenarios:

**Escenario A: Web**

El navegador solicita `/api/products/` al backend. ¿Qué dirección utiliza y qué mecanismos intervienen para que la solicitud llegue a Express?

**Escenario B: Móvil**

El teléfono Android solicita los mismos productos. ¿Cómo encuentra el backend que está ejecutándose dentro de Docker en otra computadora?

**Escenario C: Persistencia**

El empleado modifica el stock desde el móvil. ¿Qué componentes intervienen para que el navegador pueda consultar posteriormente el mismo valor actualizado?

**Escenario D: Error**

El backend se encuentra detenido, pero las dos interfaces permanecen abiertas. ¿Qué debería suceder en cada aplicación y qué información debe proporcionar al usuario?

Tu primera entrega será un `docs/communication.md` con estos cuatro escenarios, un diagrama de secuencia y una matriz de conexiones.

**No tienes que conocer todas las respuestas todavía.** Precisamente esa será nuestra primera investigación: identificar qué necesitas aprender antes de configurar el sistema.

Cuando completes esa fase, revisaremos el diseño antes de pasar a construir los archivos.

Así CloudPortal no será solamente otro CRUD: será tu primer ejercicio donde comprenderás cómo una misma infraestructura backend proporciona servicios a diferentes ecosistemas, web y móvil.