#  Proyecto ATtiny85: Prueba de Concepto con Ejecución Automatizada

##  Descripción del Proyecto

Este proyecto utiliza un microcontrolador **ATtiny85** para realizar una prueba de concepto de ejecución automatizada en sistemas Windows. Originalmente concebido para la extracción de archivos, el proyecto se adaptó a una implementación más simple pero efectiva: la reproducción automática de un video de YouTube al conectar el dispositivo.

##  Objetivo

Demostrar las capacidades de automatización del ATtiny85 simulando un teclado USB que ejecuta comandos predefinidos en el sistema objetivo.

---

##  Configuración del Entorno

### 1. Instalación de Arduino IDE
Descarga e instala la última versión de Arduino IDE desde el [sitio oficial](https://www.arduino.cc/en/software).

### 2. Configuración de URLs Adicionales
Agrega la siguiente URL en las preferencias de Arduino IDE para acceder a las placas especializadas:

**Archivo → Preferencias → Gestor de URLs Adicionales de Tarjetas**
```
https://raw.githubusercontent.com/digistump/arduino-boards-index/master/package_digistump_index.json
```

![Configuración de URLs](https://github.com/user-attachments/assets/a3be2e25-7713-4cc0-b2dc-a1b0a436a487)

### 3. Instalación de Drivers y Placas
Desde el Gestor de Placas, instala los drivers específicos para ATtiny85:

**Herramientas → Placa → Gestor de Placas...**
- Busca: "Digistump AVR Boards"
- Instala: "Digistump AVR Boards by Digistump"

![Instalación de drivers](https://github.com/user-attachments/assets/5817fd2d-b00b-41c0-80c4-b01b16c47b90)

### 4. Verificación de Dispositivos
En el Administrador de dispositivos de Windows, verifica que la placa sea detectada correctamente:

![Verificación en Administrador de dispositivos](https://github.com/user-attachments/assets/110b93f8-aa73-48fb-be9d-af7b634ad4ff)

---

##  Configuración de la Placa

### Selección de Placa y Procesador
En Arduino IDE, configura los siguientes parámetros:

**Herramientas → Placa**
- Placa: "Digispark (Default - 16.5mhz)"
- Procesador: "ATtiny85"

![Selección de placa](https://github.com/user-attachments/assets/7d6e66e9-c3f2-4c2b-b14e-97515251f77c)

**Herramientas → Programador**
- Programador: "Micronucleus"

![Selección de programador](https://github.com/user-attachments/assets/9cbcea45-8ed5-4c9a-a26a-97515251f77c)

---

##  Implementación del Código

### Código Principal
```cpp
#include "DigiKeyboard.h"

void setup() {
    DigiKeyboard.delay(2000);
    DigiKeyboard.sendKeyStroke(KEY_R, MOD_GUI_LEFT);
    DigiKeyboard.delay(500);
    DigiKeyboard.print("cmd /c start https://youtu.be/Fo89b8ZAIE4?si=og6pp-9A7aQOHgnb");
    DigiKeyboard.sendKeyStroke(KEY_ENTER);
    DigiKeyboard.delay(1000);
}

void loop() {
    // Ejecución única
}
```

###  Funcionamiento del Código
1. **Espera inicial** (2000ms) para reconocimiento del dispositivo
2. **Ejecuta Win + R** para abrir el diálogo de ejecución
3. **Ingresa comando** para abrir el navegador con URL específica
4. **Presiona Enter** para ejecutar el comando
5. **Finaliza ejecución** (el loop permanece vacío)

![Implementación del código](https://github.com/user-attachments/assets/04f0ee87-9d36-4e44-888b-2acbd51629e7)

---

##  Consideraciones Éticas y de Seguridad

Este proyecto es una **prueba de concepto educativa** destinada únicamente para:
- Investigación en seguridad informática
- Aprendizaje sobre dispositivos HID
- Desarrollo de contramedidas de seguridad

**Nota importante:** Siempre obtén el consentimiento explícito del propietario del equipo antes de realizar cualquier prueba.

---

##  Próximos Pasos

Para expandir este proyecto se podría:
1. Implementar múltiples comandos secuenciales
2. Agregar condicionales basados en el sistema operativo
3. Desarrollar payloads más complejos
4. Mejorar la stealth del dispositivo

---
![WhatsApp Image 2025-09-19 at 1 03 26 PM](https://github.com/user-attachments/assets/6db84ff0-2ba2-4bd4-a68f-bfba1b8d2998)


**Documentación creada para fines educativos - Septiembre 2025**