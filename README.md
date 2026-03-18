# 🌤️ Bot de Clima para Telegram con n8n

> Un agente de inteligencia artificial que responde consultas meteorológicas directamente en Telegram, usando coordenadas reales y datos en vivo de Open-Meteo.

---

## 📋 Tabla de Contenidos

- [¿Qué hace este bot?](#-qué-hace-este-bot)
- [Arquitectura del flujo](#-arquitectura-del-flujo)
- [Nodos del flujo](#-nodos-del-flujo)
- [Requisitos previos](#-requisitos-previos)
- [Configuración paso a paso](#-configuración-paso-a-paso)
- [Ciudades colombianas soportadas](#-ciudades-colombianas-soportadas)
- [Ejemplo de uso](#-ejemplo-de-uso)
- [Personalización](#-personalización)

---

## 🤖 ¿Qué hace este bot?

El usuario escribe una ciudad en Telegram (por ejemplo: *"¿Cómo está el clima en Bucaramanga?"*) y el bot:

1. Recibe el mensaje vía webhook de Telegram.
2. Identifica la ciudad mencionada.
3. Llama a la API gratuita de [Open-Meteo](https://open-meteo.com/) con las coordenadas correctas.
4. Interpreta los datos meteorológicos con un modelo de IA.
5. Responde con un mensaje amigable y formateado directamente en el chat de Telegram.

---

## 🏗️ Arquitectura del flujo

```
[Telegram Trigger] 
       ↓
[Set: chatInput]
       ↓
[AI Agent]  ←──── [LLM: Ollama / Gemini]
       ↓                ↑
[consultar_clima]  ─────┘  (herramienta HTTP)
       ↓
[Telegram: Enviar respuesta]
```

---

## 🧩 Nodos del flujo

### 1. `Obtener mensaje de Telegram` — *Trigger*
- **Tipo:** `Telegram Trigger`
- **Función:** Escucha mensajes entrantes al bot de Telegram en tiempo real mediante webhook.
- **Evento:** `message` (mensajes de texto del usuario)

---

### 2. `Editar el mensaje a chatInput` — *Set*
- **Tipo:** `Set`
- **Función:** Extrae el texto del mensaje de Telegram y lo renombra como `chatInput` para que el agente lo procese correctamente.
- **Mapeo:** `chatInput` ← `$json.message.text`

---

### 3. `AI Agent` — *Agente IA*
- **Tipo:** `@n8n/n8n-nodes-langchain.agent`
- **Función:** Cerebro del bot. Recibe el mensaje del usuario, determina las coordenadas de la ciudad, llama a la herramienta del clima y genera la respuesta final formateada para Telegram.
- **System Prompt configurado con:**
  - Tabla de ciudades colombianas y sus coordenadas
  - Reglas estrictas para pasar parámetros numéricos a la herramienta
  - Formato de respuesta con emojis y negritas para Telegram
  - Traducción de códigos meteorológicos a lenguaje natural

> ⚠️ **Regla crítica del agente:** `latitude` y `longitude` deben ser **siempre números decimales puros**. Enviar texto (como el nombre de una ciudad) causará errores en la API.

---

### 4. `consultar_clima` — *Herramienta HTTP*
- **Tipo:** `n8n-nodes-base.httpRequestTool`
- **API:** `https://api.open-meteo.com/v1/forecast`
- **Función:** Consulta el clima actual usando coordenadas geográficas.
- **Parámetros enviados:**

| Parámetro | Valor | Descripción |
|---|---|---|
| `latitude` | Número decimal (ej: `7.1254`) | Latitud de la ciudad |
| `longitude` | Número decimal (ej: `-73.1198`) | Longitud de la ciudad |
| `current_weather` | `true` | Solicita el clima actual |

- **Respuesta:** JSON con temperatura, velocidad del viento, código de clima y hora.

---

### 5. `Ollama Cerebro` — *Modelo de lenguaje (local)*
- **Tipo:** `lmChatOllama`
- **Modelo:** `llama3.1:latest`
- **Función:** Modelo LLM local (requiere Ollama instalado). Se conecta al agente como cerebro principal.

> 💡 También hay un nodo `Google Gemini Chat Model` disponible como alternativa en la nube. Solo uno debe estar activo a la vez.

---

### 6. `Google Gemini Chat Model` — *Modelo de lenguaje (nube)*
- **Tipo:** `lmChatGoogleGemini`
- **Función:** Alternativa a Ollama usando la API de Google Gemini. Útil si no se tiene Ollama instalado localmente.

---

### 7. `Enviar Respuesta del bot` — *Telegram Send*
- **Tipo:** `Telegram`
- **Función:** Envía el mensaje generado por el agente de vuelta al chat de Telegram del usuario.
- **Chat ID:** Configurado con el ID del chat destino.
- **Texto:** `$json.output` (salida del agente)

---

## ✅ Requisitos previos

| Requisito | Descripción |
|---|---|
| **n8n** | Instancia activa (self-hosted o cloud) |
| **Bot de Telegram** | Creado con [@BotFather](https://t.me/botfather) |
| **Ollama** *(opcional)* | Instalado localmente con el modelo `llama3.1` descargado |
| **Google Gemini API** *(opcional)* | Clave de API de Google AI Studio |
| **Credenciales configuradas en n8n** | `telegramApi`, `ollamaApi`, `googlePalmApi` |

---

## ⚙️ Configuración paso a paso

### Paso 1: Importar el flujo
1. Abre n8n y ve a **Workflows → Import**.
2. Carga el archivo JSON de este proyecto.

### Paso 2: Configurar las credenciales de Telegram
1. Crea tu bot en Telegram con [@BotFather](https://t.me/botfather) y obtén el **token**.
2. En n8n, edita los nodos `Obtener mensaje de Telegram` y `Enviar Respuesta del bot`.
3. Agrega la credencial `telegramApi` con tu token.

### Paso 3: Elegir el modelo de lenguaje

**Opción A — Ollama (local):**
- Instala [Ollama](https://ollama.com/) y descarga el modelo: `ollama pull llama3.1`
- Configura la credencial `ollamaApi` en n8n con la URL de tu instancia (por defecto: `http://localhost:11434`).
- Asegúrate de que el nodo `Ollama Cerebro` esté conectado al `AI Agent`.

**Opción B — Google Gemini (nube):**
- Obtén una API Key en [Google AI Studio](https://aistudio.google.com/).
- Configura la credencial `googlePalmApi` en n8n.
- Conecta el nodo `Google Gemini Chat Model` al `AI Agent` (y desconecta el de Ollama).

### Paso 4: Configurar el Chat ID de destino
1. Busca el Chat ID de tu usuario de Telegram (puedes usar [@userinfobot](https://t.me/userinfobot)).
2. En el nodo `Enviar Respuesta del bot`, actualiza el campo `chatId` con tu ID.

### Paso 5: Activar el flujo
- Haz clic en el botón **Activate** del flujo.
- ¡Escríbele a tu bot en Telegram y pruébalo!

---

## 🗺️ Ciudades colombianas soportadas

El agente tiene precargadas las coordenadas de las siguientes ciudades:

| Ciudad | Latitud | Longitud |
|---|---|---|
| Girón | 7.0625 | -73.1624 |
| Bucaramanga | 7.1254 | -73.1198 |
| Bogotá | 4.7110 | -74.0721 |
| Medellín | 6.2442 | -75.5812 |
| Cali | 3.4516 | -76.5320 |
| Barranquilla | 10.9639 | -74.7964 |
| Cúcuta | 7.8939 | -72.5078 |
| Cartagena | 10.3910 | -75.4794 |

> 💡 El agente también puede deducir coordenadas de otras ciudades del mundo no listadas aquí, gracias al conocimiento del LLM.

---

## 💬 Ejemplo de uso

**Usuario en Telegram:**
> ¿Cómo está el clima en Medellín?

**Respuesta del bot:**
> 🌤️ ¡Buenas tardes desde Medellín!
>
> ☀️ El cielo está **parcialmente nublado** con una temperatura de **🌡️ 22.4°C**.
> 🌬️ El viento sopla a **14 km/h**.
>
> ¡Disfruta tu día, que el clima está perfecto para salir! 😊

---

## 🛠️ Personalización

- **Agregar ciudades:** Edita el `systemMessage` del nodo `AI Agent` y añade más entradas a la tabla de coordenadas.
- **Cambiar el tono del bot:** Modifica las instrucciones de personalidad en el `systemMessage`.
- **Agregar más datos del clima:** En el nodo `consultar_clima`, agrega parámetros extra de Open-Meteo (como `hourly`, `daily`, etc.) y actualiza el prompt para interpretarlos.
- **Soporte multilingüe:** Ajusta el `systemMessage` para responder en inglés u otros idiomas según el idioma del usuario.

---

## 📄 Licencia

Este flujo es de uso libre. Puedes adaptarlo y distribuirlo según tus necesidades.
