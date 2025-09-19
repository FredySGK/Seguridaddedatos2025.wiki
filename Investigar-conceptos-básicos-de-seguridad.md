Claro, aquí tienes la bitácora con un formato más formal y con las fuentes correspondientes.

***

# Bitácora de Seguridad: Conceptos Básicos

**Fecha:** 20 de septiembre de 2025
**Tema:** Fundamentos de la Seguridad de la Información
**Objetivo:** Investigar y definir los conceptos clave de la ciberseguridad.

---

## 1. La Tríada CIA (CID)

La Tríada CIA es el modelo fundamental de la seguridad de la información. Representa los tres objetivos principales que se deben proteger.

| Concepto | Definición |
| :--- | :--- |
| **Confidencialidad** | Garantizar que la información solo sea accesible para personas o sistemas autorizados. Se implementa mediante cifrado, controles de acceso y políticas estrictas. |
| **Integridad** | Asegurar que la información no sea alterada de manera no autorizada durante su almacenamiento o transmisión. Se protege con hashes, firmas digitales y controles de versiones. |
| **Disponibilidad** | Garantizar que los sistemas y los datos estén accesibles y operativos cuando sean requeridos por los usuarios autorizados. Se asegura con redundancia, backups y planes de recuperación. |

**Fuente:** National Institute of Standards and Technology (NIST). *Information Security*. https://csrc.nist.gov/glossary/term/confidentiality_integrity_availability

---

## 2. El Triángulo de la Usabilidad

Este concepto describe la relación tensionada entre tres atributos clave en el diseño de sistemas seguros:
*   **Seguridad:** La fortaleza de las medidas de protección.
*   **Usabilidad:** La facilidad con la que las personas pueden utilizar el sistema.
*   **Funcionalidad:** La cantidad de características y capacidades que ofrece el sistema.

El principio central es que mejorar uno de estos aspectos a menudo debilita a otro. Un sistema perfectamente seguro que sea imposible de usar o que no realice su función es inútil. El desafío del diseño es encontrar el equilibrio óptimo.

**Fuente:** Adams, A., & Sasse, M. A. (1999). *Users are not the enemy: Why users compromise security mechanisms and how to take remedial measures.* Communications of the ACM. https://doi.org/10.1145/322796.322806

---

## 3. Vocabulario Esencial

### Vulnerabilidad
Una debilidad o flaw inherente en un sistema (software, hardware, procedimiento o control humano) que podría ser explotada por una amenaza.
**Ejemplo:** Un error de programación (bug) en un software que permite la inyección de código SQL.

### Amenaza
Cualquier evento o actor potencial, ya sea interno o externo, que pueda explotar una vulnerabilidad para causar daño a un activo de información.
**Ejemplo:** Un cibercriminal que escanea internet automáticamente en busca del software vulnerable para explotarlo.

### Impacto
La consecuencia o magnitud del daño que ocurre cuando una amenaza se materializa con éxito y explota una vulnerabilidad. El impacto se mide típicamente en términos de pérdida financiera, daño reputacional, interrupción operacional o incumplimiento legal.
**Ejemplo:** La filtración de la base de datos de clientes como resultado del ataque de inyección SQL exitoso.

### Riesgo
El potencial de que ocurra una pérdida o daño, resultante de la explotación de una vulnerabilidad por una amenaza. El riesgo se conceptualiza formalmente como una función de la probabilidad de que ocurra un evento de amenaza y el impacto que tendría.
**Fórmula Conceptual:** `Riesgo = Probabilidad de la Amenaza x Impacto`

**Fuente:** ISO/IEC 27000:2018. *Information technology — Security techniques — Information security management systems — Overview and vocabulary.* https://www.iso.org/standard/73906.html

---

## 4. MFA (Autenticación Multifactor)

Un método de control de acceso que requiere que un usuario presente dos o más pruebas diferentes (o "factores") de su identidad para autenticarse. Estos factores caen en tres categorías:
1.  **Algo que sabes:** Un secreto, como una contraseña o un PIN.
2.  **Algo que tienes:** Un objeto físico, como un teléfono inteligente (para recibir un código por app o SMS) o una llave de seguridad (token USB).
3.  **Algo que eres:** Una característica biométrica, como una huella dactilar, reconocimiento facial o de iris.

El MFA mitiga significativamente el riesgo asociado con el robo de credenciales, ya que comprometer un solo factor (como una contraseña) es insuficiente para obtener acceso no autorizado.

**Fuente:** NIST Special Publication 800-63B. *Digital Identity Guidelines: Authentication and Lifecycle Management.* https://pages.nist.gov/800-63-3/sp800-63b.html

### Conclusión
Estos conceptos forman la base para entender, analizar y gestionar la seguridad de la información. La Tríada CIA define los objetivos, el vocabulario de riesgo proporciona el marco para evaluar las problemas, el triángulo de usabilidad contextualiza la implementación práctica y el MFA es una herramienta crítica para la mitigación.

`[Fin del registro]`