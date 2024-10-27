# 🎯 **Plan de Seguridad para AnimatiApp** 🚀

[📄 **Ver el documento completo del Plan de Seguridad de AnimatiApp**](https://docs.google.com/document/d/12r5nJp0mHDVgwnsCwo1Z-lFHlZEDWAMXU_Nf1bdxdVM/edit) 🔗

---

## 1️⃣ **Objetivo**
 Implementar un Sistema de Gestión de Riesgos en AnimatiApp, asegurando la identificación, evaluación y mitigación de riesgos asociados a la ciberseguridad en la aplicación móvil. Esto se realizará mediante políticas de seguridad basadas en las normativas ISO/IEC 27001:2023 e ISO/IEC 27002:2023. 🔐

---

## 2️⃣ **Contexto de la Organización**

### 🌍 **2.1. Comprensión del contexto interno y externo**
Es fundamental, evaluar factores internos (**capacidades de desarrollo**, **recursos tecnológicos**, **objetivos comerciales**) y externos (**normativas legales**, **competidores**, **tecnologías emergentes**) que puedan afectar la seguridad de la información de **AnimatiApp**. Esto se basa en el apartado **4.1** de la norma **ISO 27001**. 📊

### 👥 **2.2. Necesidades y expectativas de las partes interesadas**
Las partes interesadas (**usuarios**, **procesadores de pago**, **desarrolladores**, **entidades regulatorias**) tienen requisitos específicos, como la **protección de datos personales** y **transacciones seguras**. Estos requisitos deben integrarse dentro del **sistema de gestión de seguridad de la información** de AnimatiApp. 💼 

### 🔑 **2.3. Alcance del sistema de gestión de la seguridad de la información**
En línea con el apartado 4.3, todas las áreas que involucren el tratamiento de datos sensibles serán revisadas por el sistema de gestión de la **seguridad de la información** de AnimatiApp. 🔐

---

## 3️⃣ **Liderazgo**

### 🏆 **3.1. Liderazgo y compromiso**
El equipo de desarrollo de **AnimatiApp** se compromete a garantizar la **seguridad de la información** y a proporcionar los recursos necesarios para asegurar que el sistema de seguridad alcance los objetivos previstos. 🙌

### 📜 **3.2. Política de seguridad de la información**
Se establecerá una **política de seguridad** que incluirá objetivos claros y medibles, compromisos de cumplimiento normativo y planes para la **mejora continua**. Esta política será comunicada internamente y estará disponible para las partes interesadas. 📝

### 🛡️ **3.3. Roles y responsabilidades**
Se definirán claramente los roles y responsabilidades relacionados con la **seguridad de la información** dentro de **AnimatiApp**. Cada miembro del equipo tendrá asignaciones específicas para garantizar el cumplimiento de los requisitos de seguridad. 👨‍💻👩‍💻

---

## 4️⃣ **Planificación**

### 🛠️ **4.1. Acciones para abordar riesgos y oportunidades**
Se identifican los riesgos de seguridad (por ejemplo, brechas en la pasarela de pagos) y se planifican medidas para mitigar estos riesgos, alineadas con el apartado **6.1** de **ISO 27001**. 🚧

### 🎯 **4.2. Objetivos de seguridad de la información**
Los objetivos de **AnimatiApp** incluirán **transacciones seguras**, **protección de la privacidad** y **mantenimiento de la integridad del sistema**, en línea con la política de seguridad. 🎯🔐

---

## 5️⃣ **Operación**

### ⚙️ **5.1. Planificación y control operacional**
Se implementarán controles en todos los procesos críticos, como la gestión del **carrito de compras** y la **pasarela de pagos**. Se mantendrá un estricto control de cambios para mitigar cualquier riesgo imprevisto. 🔄

### 🛡️ **5.2. Evaluación y tratamiento de riesgos**
Se realizarán evaluaciones periódicas de los **riesgos de seguridad**, con especial atención a los cambios significativos en la aplicación, y se documentarán los resultados. 🛡️📊

---

## 6️⃣ **Soporte**

### 🎓 **6.1. Recursos y competencias**
El equipo recibirá la formación adecuada para mantener el **sistema de gestión de seguridad de la información** de **AnimatiApp**. 💡

### 📝 **6.2. Comunicación y documentación**
Se crearán procedimientos claros para la **comunicación interna** y **externa** sobre temas de seguridad, así como para la actualización de la **documentación** relacionada con la seguridad de la información. 📢📝

---

## 7️⃣ **Interrelación Ciberseguridad y Proyecto**

### 🔑 **7.1. Requerimientos de Usuario**
* Autenticación Segura
* Protección de Transacciones
* Privacidad de Datos 
🔐

### 💻 **7.2. Protección contra Malware y Ransomware**
Se validarán y sanearán todos los datos introducidos para evitar la introducción de **scripts maliciosos** y ataques como el **ransomware** o la **inyección SQL**. 🛡️

### 🔒 **7.3. Política de Seguridad en las Comunicaciones**
Todo el tráfico entre la aplicación móvil y el servidor será cifrado mediante **HTTPS con TLS 1.2 o superior**, protegiendo contra ataques como el **Man-in-the-Middle (MitM)**. 🌐🔒

### 🗄️ **7.4. Protección de la Base de Datos**
Solo los usuarios y servicios esenciales tendrán acceso a los **datos críticos**. Se implementará el principio de **mínimos privilegios** y se utilizarán consultas parametrizadas para prevenir inyecciones SQL. 🗄️🔐

### 🔑 **7.5. Gestión de Contraseñas**
Se forzará a los usuarios a crear **contraseñas complejas** y se utilizarán algoritmos seguros como **bcrypt** para almacenar las contraseñas de manera segura. 🔑🛡️

### 📧 **7.6. Protección Contra Phishing**
Se instruirá a los usuarios sobre la verificación de mensajes de correo electrónico sospechosos, protegiéndolos contra **ataques de phishing**. 🛡️📧

### 📂 **7.7. Protección de Datos y Copias de Seguridad**
Se implementará el **cifrado de datos en reposo** y se realizarán **copias de seguridad periódicas** para proteger la integridad de la información en caso de un ataque de ransomware. 🔐💾

### 🔍 **7.8. Monitoreo y Respuesta a Incidentes**
Se implementará un sistema de **monitoreo de tráfico** para detectar actividades sospechosas y un plan de **respuesta a incidentes** en caso de ataques. 🔍⚠️

---

## 8️⃣ **Conclusión**
Con este plan de seguridad, **AnimatiApp** protege los datos de los usuarios contra una variedad de ciberataques conocidos, asegurando un entorno seguro y confiable. Además, se establece una base sólida para cumplir con la norma **UNE-ISO/IEC 27001:2023**. ✅🔐
