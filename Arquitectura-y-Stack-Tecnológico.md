# Arquitectura y Stack Tecnológico

## Descripción general
EcoShield360 es una aplicación móvil avanzada que integra múltiples tecnologías para monitoreo ambiental en América Latina y el Caribe.

## Diagrama conceptual del sistema
# <img width="2840" height="452" alt="Untitled diagram _ Mermaid Chart-2025-07-29-214431" src="https://github.com/user-attachments/assets/4086f89d-4d2f-4fd6-84f5-976448b520bd" />
## Componentes Clave

- **Frontend**: React Native con librerías para mapas, gráficos y animación (Victory Native, Lottie).
- **Backend**: FastAPI con procesamiento satelital (Sentinelsat, OpenEO), manejo geoespacial (GeoPandas, Rasterio), ML (TensorFlow, PyTorch).
- **Base de datos**: PostgreSQL con extensión PostGIS para datos espaciales.
- **Notificaciones**: Firebase Cloud Messaging para push, Twilio para SMS/WhatsApp.
- **Gestión estado y autenticación**: React Query, Firebase Auth/Auth0.
- **Testing & DevOps**: Pytest, Jest, Detox, Docker.

## Decisiones técnicas importantes

- Arquitectura monolítica para backend para agilidad en hackathon.
- Prioridad en escalabilidad y experiencia móvil.
- Uso intensivo de datos satelitales oficiales para robustez y cumplimiento con Copernicus.
