# BR-P9.3-AST

## Comprobar la validez y autenticidad de certificados digitales

### 1. Análisis del Certificado Válido (github.com)

**Dominio:** `github.com`

![image.png](image.png)

**Calificación:** **A+**

- **Motivos de validez:**
    - **Trusted Chain:** El certificado es emitido por una CA de confianza (DigiCert).
    - **HSTS:** Implementa *HTTP Strict Transport Security* con un periodo largo, lo que le otorga el "+" en la nota.
    - **Protocolos:** Soporta **TLS 1.3** (el más moderno y seguro) y TLS 1.2, habiendo eliminado versiones inseguras como TLS 1.0 y 1.1.
    - **Forward Secrecy:** Utiliza suites de cifrado que garantizan que, si una clave privada se ve comprometida en el futuro, las sesiones pasadas sigan siendo privadas.

### 2. Análisis de Certificados con Errores

Para cumplir con la tarea, se analizan tres sitios con fallos críticos de diferente índole:

### Caso A: Nombre Incorrecto o Mismatch (libriweb.groupedorders.2dcom.fr)

![image.png](image%201.png)

- **Error detectado:** `Hostname Mismatch` (Calificación **T**)
- **Descripción:** El servidor presenta un certificado, pero este no incluye el nombre del dominio solicitado en sus campos CN (Common Name) o SAN (Subject Alternative Name).
- **Motivo de invalidación:** Aunque el certificado sea técnicamente válido para otro dominio (por ejemplo, para `.groupedorders.com`), el navegador lo rechaza porque no puede confirmar que el servidor al que estás accediendo sea el dueño legítimo de esa dirección específica.

### Caso B: Protocolos y Cifrados Obsoletos (www.chukokyo.jp)

![image.png](image%202.png)

- **Error detectado:** `Insecure Protocols / Grade F`
- **Descripción:** Este sitio obtiene una **F** porque permite el uso de protocolos extremadamente antiguos y vulnerables, específicamente **SSL 3.0**.
- **Motivo de invalidación:** SSL 3.0 es vulnerable a ataques como **POODLE**. Además, el servidor utiliza suites de cifrado débiles que hoy en día pueden ser rotas por fuerza bruta o ataques conocidos, lo que hace que la conexión no sea realmente privada frente a un atacante moderno.

### Caso C: Certificado Caducado o Problema de Confianza (www.ncca.navy.mil)

![image.png](image%203.png)

- **Error detectado:** `Certificate Expired / Not Trusted` (Dependiendo del momento de la consulta)
- **Descripción:** En este tipo de reportes, el servidor suele presentar un certificado cuya fecha **"Not After"** ya ha pasado o pertenece a una jerarquía de confianza privada (como la del DoD de EE. UU.) que no está instalada por defecto en los navegadores comerciales.
- **Motivo de invalidación:** Si el certificado ha caducado, la CA ya no garantiza la identidad del sitio. Si la CA no es reconocida, el navegador asume que cualquiera podría haber emitido ese certificado (ataque *Man-in-the-Middle*).

### Resumen Comparativo de Errores

| **Sitio Web** | **Error Principal** | **Consecuencia en el Navegador** |
| --- | --- | --- |
| **github.com** | Ninguno (Válido) | Candado verde, conexión segura. |
| **libriweb...** | Hostname Mismatch | Advertencia de "La conexión no es privada". |
| **chukokyo.jp** | Protocolos Obsoletos | Bloqueo o advertencia de seguridad grave (F). |
| **ncca.navy.mil** | Trust Issue (CA Privada) | Error de "Autoridad de certificación no válida". |