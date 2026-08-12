# ☁️ Nube Serverless AI Agent

[![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)](https://aws.amazon.com/lambda/)
[![Amazon Bedrock](https://img.shields.io/badge/Amazon-Bedrock-232F3E?style=for-the-badge&logo=amazon&logoColor=white)](https://aws.amazon.com/bedrock/)
[![Amazon DynamoDB](https://img.shields.io/badge/Amazon-DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)](https://aws.amazon.com/dynamodb/)
[![Node.js](https://img.shields.io/badge/Node.js-v22.x-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![AWS SAM](https://img.shields.io/badge/AWS-SAM-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/serverless/sam/)
[![License: MIT-0](https://img.shields.io/badge/License-MIT--0-blue.style=for-the-badge)](https://spdx.org/licenses/MIT-0.html)

**Nube Serverless AI Agent** es una arquitectura moderna y 100% *serverless* construida en AWS que implementa un **Agente de Inteligencia Artificial conversacional con capacidades de uso de herramientas (*Tool Use / Function Calling*)** y **respuestas en tiempo real (*Response Streaming*)**.

Desarrollado durante un workshop práctico de AWS, el agente simula a un asistente virtual para la tienda en línea **Nube**, interactuando con catálogos de productos, inventarios y tiempos de envío almacenados en **Amazon DynamoDB** e impulsado por el modelo **Claude 3.5 Haiku** en **Amazon Bedrock**.

---

## 🏛️ Arquitectura del Sistema

```
                                    +------------------------------------------+
                                    |             Amazon Bedrock               |
                                    |  (Claude 3.5 Haiku - LLM Reasoning)      |
                                    +--------------------+---------------------+
                                                         ^
                                                         | (Invoca Modelo /
                                                         |  Decide Herramienta)
                                                         v
+------------------+     HTTP GET/POST     +-------------+--------------+     Scan / Get / Put     +-------------------+
|                  | --------------------> |                            | ---------------------> |                   |
|  Usuario / Web   |                       |  AWS Lambda                |                        |  Amazon DynamoDB  |
|  (chat-page.mjs) | <-------------------- |  (Node.js 22 + ARM64)      | <--------------------- |  (Catalogo +      |
|                  |   Response Streaming  |                            |     Retorna Datos      |   Sesiones)       |
+------------------+   (Transfer-Encoding) +--------------+-------------+                        +-------------------+
                                                          ^
                                                          |
                                           +--------------+--------------+
                                           |    Amazon API Gateway       |
                                           |    (REST API + Streaming)   |
                                           +-----------------------------+
```

### 🔁 Flujo de Operación
1. **Cliente Web:** La interfaz web sirve al usuario (`GET /`) y envía peticiones mediante HTTP POST (`/chat`).
2. **Streaming Serverless:** **AWS API Gateway** y **AWS Lambda** aprovechan la funcionalidad de `HttpResponseStream` (`awslambda.streamifyResponse`) para transmitir respuestas en tiempo real mediante trozos NDJSON.
3. **Razonamiento del Agente:** El SDK de `@strands-agents/sdk` envía el prompt e historial a **Amazon Bedrock**.
4. **Tool Use & Persistencia:** Si la consulta requiere información del catálogo o envíos, el agente decide de forma autónoma invocar funciones (*Tools*) que consultan **Amazon DynamoDB**, además de guardar y cargar el historial de la conversación.

---

## 🚀 Características Principales

- **⚡ Respuestas Ultra-Rápidas con Response Streaming:** El usuario observa el texto token por token a medida que el LLM genera la respuesta, eliminando la espera en pantalla.
- **🛠️ Capacidades Autónomas (Tool Use / Agentic Workflow):**
  - `lookUpProduct`: Busca productos en el catálogo traduciendo dinámicamente la entrada a inglés.
  - `checkStock`: Consulta disponibilidad e inventario en vivo.
  - `checkShipping`: Calcula días de entrega por país de destino.
- **🧠 Memoria Persistente de Sesiones:** Mantiene el contexto de la conversación asociándolo a un `sessionId` en DynamoDB con un TTL automático de 24 horas.
- **💰 100% Serverless & Zero-Cost Idle:** Al usar AWS Lambda y DynamoDB, no hay servidores corriendo permanentemente; el costo de infraestructura en reposo es exactamente $0.

---

## 📂 Estructura del Proyecto

```
.
├── src/
│   ├── agent.mjs        # Lógica del Agente: definición del LLM, herramientas y memoria DynamoDB
│   ├── chat-page.mjs    # Interfaz gráfica (HTML/CSS/JS) para el chat en el navegador
│   └── index.mjs        # Handler principal de la Lambda con soporte de Response Streaming
├── template.yaml        # Infraestructura como Código (IaC) con AWS SAM
├── samconfig.toml       # Configuración de despliegue y desarrollo continuo
├── package.json         # Dependencias de Node.js (AWS SDK v3, Strands Agent SDK, Zod)
└── README.md            # Documentación del proyecto
```

---

## 🛠️ Herramientas Integradas en el Agente

| Herramienta | Descripción | Parámetros |
| :--- | :--- | :--- |
| `lookUpProduct` | Traduce y busca coincidencias de productos en la tienda | `product_name` (string) |
| `checkStock` | Verifica la cantidad disponible en inventario | `product_name` (string) |
| `checkShipping` | Consulta el tiempo aproximado de entrega según el país | `country` (string) |

---

## 💻 Desarrollo Local y Despliegue

### Prerrequisitos
- **Node.js:** v22.x o superior.
- **AWS CLI:** Configurada con credenciales activas (`aws configure`).
- **AWS SAM CLI:** Instalado para compilar y desplegar la infraestructura.

### 1. Clonar el repositorio e instalar dependencias
```bash
git clone https://github.com/Emiliano-M0r3n0/Serverless-agent-AWS
cd Serverless-agent-AWS
npm install
```

### 2. Sincronización en vivo con AWS (Desarrollo)
Gracias al modo `watch` de AWS SAM, cualquier cambio guardado en `src/` se subirá automáticamente a la nube en segundos:
```bash
sam sync --watch
```

### 3. Despliegue de producción
Para desplegar el *stack* completo en tu cuenta de AWS mediante CloudFormation:
```bash
sam build
sam deploy --guided
```

Al finalizar el despliegue, la terminal imprimirá la URL pública en `Outputs`:
```text
Outputs:
ChatPage: https://<api-id>.execute-api.<region>.amazonaws.com/prod/
```

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT-0** (MIT No Attribution). Puedes utilizarlo, modificarlo y redistribuirlo libremente.
