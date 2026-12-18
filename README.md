# PowerTech

Plataforma web para monitorear y optimizar el consumo eléctrico de edificios de PyMEs, usando sensores IoT, reportes y un asistente con IA (PowerBot).

## Problema y propuesta

Actualmente, las pequeñas y medianas empresas (PyMEs) gestionan la problemática del alto consumo eléctrico de forma reactiva y manual, basando sus decisiones únicamente en la revisión de la facturación mensual sin contar con mecanismos técnicos que permitan optimizar la operación de sistemas críticos como la climatización e iluminación. El origen del "dolor" o insatisfacción principal del cliente radica en la ausencia total de sistemas de medición en tiempo real, lo cual impide identificar de manera precisa los desperdicios operativos, los horarios de máxima demanda y el uso de equipos ineficientes. Ante el incremento sostenido de las tarifas eléctricas en México, esta falta de visibilidad compromete la estabilidad financiera del sector productivo, generando una necesidad crítica por soluciones que permitan intervenir en el consumo antes de que este impacte la rentabilidad operativa. En consecuencia, el beneficio que el usuario desearía obtener es una herramienta accesible que le otorgue control y visibilidad sobre sus flujos energéticos para reducir sus costos de forma proyectada.

Para atender estas necesidades, PowerTech se propone como una solución tecnológica integral consistente en un ecosistema de sensores inteligentes, dispositivos IoT y sistemas de automatización orientados al monitoreo y la optimización del consumo eléctrico en tiempo real. Los atributos clave de esta propuesta, basados en el uso de hardware abierto de bajo costo y el análisis de datos mediante tecnologías emergentes, responden directamente a la necesidad de las PyMEs de contar con tecnología de vanguardia sin inversiones prohibitivas. El beneficio principal es una reducción potencial de entre un 20% y un 30% en el consumo energético de los edificios comerciales, lo que no solo satisface la expectativa económica del cliente al disminuir gastos operativos, sino que también fortalece su cultura de eficiencia y sustentabilidad ambiental.


## Funcionalidades

- **Edificios, salas, dispositivos y sensores**: altas, bajas y consultas de la infraestructura monitoreada.
- **Monitoreo**: consumo mensual, desglose por dispositivo y gráficas históricas por edificio.
- **Recibo estimado de CFE**: cálculo preliminar del recibo para las tarifas de media tensión GDMTH y GDMTO, con las cuotas oficiales en [`frontend/src/utils/reciboCFE.js`](frontend/src/utils/reciboCFE.js). Las tarifas de referencia están en [`docs/Tarifas_GDMTH_GDMTO.pdf`](docs/Tarifas_GDMTH_GDMTO.pdf).
- **Alarmas y notificaciones** de consumo.
- **Reportes** por edificio y sala.
- **PowerBot**: asistente basado en Google Gemini que responde preguntas sobre el consumo con los datos de la base de datos.
- **Usuarios**: registro e inicio de sesión.

## Tecnologías

| Capa | Tecnologías |
|------|-------------|
| Frontend | Vue 3, Vite, Vuetify, Pinia, Vue Router, Chart.js |
| Backend | Node.js, Express 5, mysql2 |
| Base de datos | MySQL (AWS RDS) |
| IA | Google Gemini (`gemini-2.5-flash`) |
| Despliegue | Docker, GitHub Actions, Docker Hub, AWS EC2 |

## Estructura

```
PowerTech/
├── backend/            API REST con Express
│   └── src/
│       ├── app.js          Punto de entrada; también sirve el frontend compilado
│       ├── config/         Conexión a MySQL (AWS RDS)
│       ├── controllers/    Lógica de cada recurso
│       ├── routes/         Definición de endpoints
│       ├── services/       Integración con Gemini (PowerBot)
│       └── database/       Script SQL de la base de datos
├── frontend/           Aplicación Vue 3
│   └── src/
│       ├── views/          Pantallas
│       ├── components/     Componentes reutilizables
│       ├── stores/         Estado global (Pinia)
│       └── utils/          Cálculo del recibo de CFE
├── docs/               Documentación de apoyo
├── Dockerfile          Imagen multi-stage (build de Vue + servidor Express)
└── .github/workflows/  Pipeline de CI/CD
```

## Requisitos

- Node.js 20.19 o superior
- MySQL 8 (local o en AWS RDS)
- Una API key de Google Gemini

## Instalación y ejecución local

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Jesus-Velazquez-mx/PowerTech.git
   cd PowerTech
   ```

2. Crea la base de datos con el script [`backend/src/database/powertech.sql`](backend/src/database/powertech.sql) y ajusta los datos de conexión en [`backend/src/config/connection.js`](backend/src/config/connection.js).

3. Crea el archivo `backend/.env`:

   ```env
   GEMINI_API_KEY=tu_api_key
   PORT=3000
   ```

4. Inicia el backend:

   ```bash
   cd backend
   npm install
   npm run dev
   ```

5. En otra terminal, inicia el frontend:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

   Vite redirige las peticiones de la API a `http://localhost:3000`.

## Docker

```bash
docker build -t powertech .
docker run -d -p 3000:3000 --name powertech powertech
```

La aplicación queda disponible en `http://localhost:3000`.

## Endpoints principales

| Ruta | Descripción |
|------|-------------|
| `/user` | Usuarios y autenticación |
| `/building` | Edificios |
| `/room` | Salas |
| `/device` | Dispositivos |
| `/sensor` | Sensores |
| `/lecturas` | Lecturas de los sensores |
| `/monitoring` | Datos de monitoreo, gráficas y recibo estimado |
| `/alarm` | Alarmas |
| `/report` | Reportes por sala |
| `POST /api/ai/consejo` | Consulta a PowerBot |

## CI/CD

El workflow [`.github/workflows/cicd-package.yml`](.github/workflows/cicd-package.yml) se ejecuta en cada push o pull request a `main`:

1. Instala las dependencias del backend y del frontend.
2. Compila el frontend con Vite.
3. Construye la imagen Docker y la publica en Docker Hub.
4. Se conecta por SSH al servidor EC2 y reemplaza el contenedor con la nueva imagen.
