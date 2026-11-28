# NEXUS TIC | Centro de control — Práctica 3.5

**Monitor web académico con métricas de AWS y notificaciones WebSocket en tiempo real.**

**Autor:** Milton Juarez Austria  
**Institución:** Tecnológico Nacional de México  
**Carrera:** Ingeniería en Tecnologías de la Información y Comunicaciones  
**Año:** 2026

## Enlaces

- **Monitor publicado:** https://miltonja12.github.io/nexus-tic-monitor-3-5/
- **Repositorio del Monitor:** https://github.com/miltonJA12/nexus-tic-monitor-3-5
- **Chat relacionado:** https://miltonja12.github.io/plataforma-conversacional-3-5/
- **Repositorio principal del Chat y backend:** https://github.com/miltonJA12/plataforma-conversacional-3-5

## ¿Qué desarrollamos?

Un panel de monitoreo independiente que permite observar la actividad de una plataforma conversacional con inteligencia artificial. La información es consultada desde **Amazon RDS MySQL** mediante **AWS Lambda Python y API Gateway HTTP**. Además, el navegador mantiene una conexión **WebSocket** para recibir notificaciones y actualizar las métricas.

## Componentes del dashboard

- Contadores de conversaciones, mensajes, temas y actividad reciente.
- Distribución de conversaciones por categoría.
- Estado de conexión con API Gateway, datos del backend y WebSockets.
- Histórico de conversaciones ficticias procedentes de la base de datos.
- Actualización manual y actualización tras eventos WebSocket.
- Interfaz adaptable a computadora y celular.

## Tecnologías

HTML5, CSS3 y JavaScript; GitHub Pages; AWS Lambda Python; Amazon API Gateway HTTP y WebSocket; Amazon RDS MySQL; integración con n8n y OpenAI desde la plataforma Chat.

## Estructura

```text
index.html             Estructura y vista principal
css/style.css          Estilos base
css/nexus-theme.css    Identidad de marca NEXUS TIC
css/nexus-premium.css  Refinamiento visual, responsivo y pie de página
js/app.js              Consumo REST y WebSocket (sin credenciales privadas)
favicon.svg            Identidad de la aplicación
.nojekyll              Compatibilidad con GitHub Pages
README.md              Información del proyecto
```

## Arquitectura

```text
Chat → n8n → AWS Lambda → RDS MySQL
                ↓
             Evento WSS
                ↓
Monitor ← API Gateway WebSocket
Monitor → API Gateway HTTP → Lambda → estadísticas de RDS
```

## Seguridad y alcance

La aplicación es **una demostración académica pública**, sin autenticación de visitantes. Solo debe contener información ficticia. Las claves de MySQL, OpenAI y `X-Lab-Key` permanecen del lado servidor y nunca deben introducirse en el HTML o JavaScript. No es adecuada para procesar datos personales ni para uso productivo sin medidas de acceso adicionales.

## Créditos

**Milton Juarez Austria**  
Ingeniería en Tecnologías de la Información y Comunicaciones  
**Tecnológico Nacional de México · 2026**
