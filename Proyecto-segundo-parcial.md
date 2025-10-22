# 📡 Sistema IoT de Detección de Movimiento con ESP32 y WhatsApp

## 🧩 Descripción general

Este proyecto implementa un sistema de seguridad basado en ESP32 que detecta movimiento mediante un sensor PIR, activa una alarma sonora (buzzer) y envía notificaciones automáticas vía WhatsApp utilizando un bot construido con `whatsapp-web.js` y Node.js.

---

## 🛠️ Componentes del sistema

### 🔌 Hardware
- ESP32 Dev Module
- Sensor PIR (detección de movimiento)
- Buzzer activo
- Cable USB de datos
- Fuente de alimentación (opcional)

### 🧠 Software
- Arduino IDE con soporte para ESP32
- Node.js (v18+ recomendado)
- Librerías:
  - `whatsapp-web.js`
  - `express`
  - `qrcode-terminal`
  - `fs`

---

## 🔧 Flujo de funcionamiento

```mermaid
graph TD
A[Sensor PIR detecta movimiento] --> B[ESP32 activa buzzer]
B --> C[ESP32 envía POST a servidor Node.js]
C --> D[Bot WhatsApp recibe datos]
D --> E[Envía mensaje al número configurado]
E --> F[Registra evento en log.txt]
```

---

## ⚙️ Configuración paso a paso

### 1. Configurar el bot de WhatsApp

Instala las dependencias:

```bash
npm install whatsapp-web.js express qrcode-terminal
```

#### index.js (resumen funcional)

```js
const { Client } = require('whatsapp-web.js');
const express = require('express');
const fs = require('fs');
const qrcode = require('qrcode-terminal');

const client = new Client();
const app = express();
app.use(express.json());

const estadoSensor = {
  numeroDestino: '521XXXXXXXXXX@c.us', // Número en formato internacional
  log: [],
  sensorID: 'PIR_Cancun_01',
  ubicacion: 'Cancún, QR',
  activo: true
};

client.on('qr', qr => qrcode.generate(qr, { small: true }));
client.on('ready', () => console.log('✅ Bot de WhatsApp listo'));
client.initialize();

app.post('/movimiento', (req, res) => {
  const { mensaje, hora, sensor, ubicacion } = req.body;
  const texto = `${mensaje}\n🕒 ${hora}\n📍 ${ubicacion}\n🔧 Sensor: ${sensor}`;
  estadoSensor.log.push(texto);
  fs.appendFileSync('log.txt', texto + '\n');
  client.sendMessage(estadoSensor.numeroDestino, texto);
  res.send('📤 Mensaje enviado por WhatsApp');
});

app.listen(3000, () => console.log('🌐 Servidor escuchando en puerto 3000'));
```

---

### 2. Configurar el ESP32

#### Código Arduino (resumen funcional)

```cpp
#include <WiFi.h>
#include <HTTPClient.h>

const int pirPin = 17;
const int buzzerPin = 12;
const char* ssid = "TU_SSID";
const char* password = "TU_PASSWORD";
const char* serverURL = "http://192.168.1.99:3000/movimiento";

void setup() {
  Serial.begin(115200);
  pinMode(pirPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
  digitalWrite(buzzerPin, HIGH);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) delay(500);
  Serial.println("✅ Wi-Fi conectado");
}

void loop() {
  bool motion = digitalRead(pirPin);
  if (motion) {
    digitalWrite(buzzerPin, LOW);
    delay(5000);
    digitalWrite(buzzerPin, HIGH);
    HTTPClient http;
    http.begin(serverURL);
    http.addHeader("Content-Type", "application/json");
    String mensaje = "{\"mensaje\":\"🚨 Movimiento detectado\",\"hora\":\"" + String(millis()/1000) + "s\",\"sensor\":\"PIR_Cancun_01\",\"ubicacion\":\"Cancún, QR\"}";
    int code = http.POST(mensaje);
    Serial.println(code > 0 ? "✅ Evento enviado al bot" : "❌ Error al enviar");
    http.end();
  } else {
    digitalWrite(buzzerPin, HIGH);
    Serial.println("Sin movimiento");
  }
  delay(1000);
}
```

---

## 📁 Archivos generados

- `log.txt`: Registro plano de eventos con timestamp
- `index.js`: Servidor Node.js + bot WhatsApp
- Sketch ESP32: Código cargado desde Arduino IDE

---

## 🧠 Recomendaciones

- Asegúrate de que el ESP32 y el servidor estén en la misma red local
- Usa números en formato internacional con `@c.us`
- El número destino debe haber iniciado conversación con el bot
- Puedes escalar el sistema con múltiples sensores o visualización web

---

## 📌 Créditos y autoría

Proyecto desarrollado por **Fredy**  
Ubicación: Cancún, México  
Integración técnica: ESP32 + Node.js + WhatsApp Web API  
Documentación generada con apoyo de Copilot