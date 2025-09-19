# Terminología Esencial en Ciberseguridad

## Conceptos Fundamentales

### Hack Value
Valor o interés que un objetivo representa para un atacante, basado en la información sensible, recursos o acceso que podría obtener.

### Target Evaluation
Proceso de evaluación y análisis de un objetivo para identificar sus puntos débiles, vulnerabilidades y posibles vectores de ataque.

### Exploit
Código o técnica específica que aprovecha una vulnerabilidad o fallo en un sistema, aplicación o protocolo para obtener acceso no autorizado o realizar acciones maliciosas.

### Zero-Day Attack
Ataque que aprovecha una vulnerabilidad desconocida para el vendor o desarrollador, para la cual no existe parche o solución disponible al momento del ataque.

### Vulnerability
Debilidad o fallo en el diseño, implementación, operación o control interno de un sistema que puede ser explotado para violar la política de seguridad.

### Daisy Chaining
Técnica utilizada por atacantes para cubrir sus huellas y dificultar el rastreo, consistente en conectarse a través de múltiples sistemas comprometidos.

---

## Principios de Seguridad

### Tríada de la Seguridad (CIA)
- **Confidencialidad**: Protección de datos contra divulgación no autorizada
- **Integridad**: Garantía de que la información no ha sido alterada indebidamente
- **Disponibilidad**: Asegurar que los sistemas y datos estén accesibles cuando se necesiten

### Tres Estados de la Información
1. **Reposo**: Información almacenada (discos duros, bases de datos, etc.)
2. **Uso**: Información siendo procesada o manipulada
3. **Transmisión**: Información en tránsito a través de la red

### No Repudio
Capacidad de asegurar que una parte no pueda negar la autenticidad de su firma en un documento o la ejecución de una transacción. El **MFA (Multi-Factor Authentication)** es una medida que contribuye a este principio.

### Triángulo de la Usabilidad
Equilibrio necesario entre tres aspectos críticos:
- **Usabilidad**: Facilidad de uso del sistema
- **Funcionalidad**: Capacidades y características del sistema
- **Seguridad**: Medidas de protección implementadas

---

## Vectores y Amenazas

### Vectores de Ataque
Escenarios donde la información está expuesta:
- Atacantes internos
- Malware
- Software no actualizado
- Burneds (¿Bots/Redes zombi?)
- Aplicaciones de red
- Políticas de seguridad deficientes
- Dispositivos móviles
- Hacktivistas

### Threats (Amenazas)
Categorías principales de amenazas:
- **Amenazas naturales**: Desastres naturales, condiciones climáticas
- **Amenazas de seguridad física**: Acceso físico no autorizado, robos
- **Amenazas humanas**: Acciones malintencionadas o negligentes de personas

---

## Hacking vs Ethical Hacking

### Diferencias Clave
- **Hacking Ético**: Objetivo de proteger sistemas, identificar vulnerabilidades con autorización
- **Hacking Malicioso**: Vulnerar sistemas sin autorización con intenciones dañinas

### Efectos del Hacking Malicioso
- Compromiso de información confidencial
- Pérdida de clientes y reputación
- Pérdidas financieras directas e indirectas
- Impacto legal y regulatorio

---

## Tipos de Hackers

### Clasificación por Intención y Métodos
- **Sombrero Negro**: Realizan actividades maliciosas, rompen sistemas con intención dañina
- **Sombrero Blanco**: Contraparte ética, identifican vulnerabilidades para solucionarlas
- **Sombrero Gris**: Operan en terreno intermedio, a veces sin autorización pero sin daño intencional

### Clasificación por Motivación y Enfoque
- **Suicide Hacker**: No les importa ser detectados, actúan sin preocuparse por las consecuencias
- **Script Kiddies**: Nivel básico, utilizan herramientas y scripts creados por otros
- **Spy Hackers**: Espías cibernéticos, objetivo principal es robar información confidencial
- **Ciberterroristas**: Atacan infraestructura crítica (hospitales, servicios esenciales)
- **Hackers Patrocinados**: Trabajan para gobiernos u organizaciones con agendas específicas

### Hacktivismo
Uso de técnicas de hacking para promover agendas políticas o sociales, generalmente atacando sitios gubernamentales de bajo nivel o buscando humillar a figuras específicas.

---

## Fases del Hacking

### 1. Fase de Reconocimiento
Recolección de información disponible públicamente sobre el objetivo (OSINT - Open Source Intelligence).

### 2. Escaneo
Extracción de información técnica específica del sistema objetivo, identificación de servicios, puertos y vulnerabilidades.

### 3. Acceso a Sistemas
Ejecución del ataque para ganar acceso al sistema. Si el sistema comprometido permite conexión a otros sistemas, se puede realizar **pivoting** para expandir el acceso.

### 4. Mantenimiento de Acceso
Esfuerzos para mantener la presencia en el sistema comprometido, instalando backdoors, rootkits u otros mecanismos de persistencia.

### 5. Cubrir Huellas
Eliminación de evidencias, modificación de logs y ocultamiento de actividades para evitar la detección y el rastreo.