# 🐞 Documentación de Testing
---
### 👉**[ENLACE A PLANILLAS DE TRABAJO](https://docs.google.com/spreadsheets/d/1WLW116SPss63AjFa67K-Zl7Wev9ri-zO/edit?gid=538214942#gid=538214942)**👈
---

# 📊 **Resumen de Test Cases**

Este es el resumen detallado de los casos de prueba realizados por el equipo de testers, incluyendo el estado general de las pruebas.

---

## 📈 **Estado General de los Test Cases**

- **Total de Test Cases**: 🟦 **19**
- **Pass**: 🟩 **18**
- **Blocked**: 🟨 **1**

---

## 👥 **Testers Asignados**

El equipo de testers que participó en la ejecución de los casos de prueba es el siguiente:

| **#** | **Tester**                | **Participación** |
|-------|---------------------------|-------------------|
| 1     | **Luciana Ferace**         |  ✔️ Participó     |
| 2     | **Lautaro Palacio**        |  ✔️ Participó     |
| 3     | **Yasmin Lara Burrut**     |  ✔️ Participó     |
| 4     | **Dalila Palomenque**      |  ✔️ Participó     |
| 5     | **Gabriel De Nieto**       |  ✔️ Participó     |
| 6     | **Emir Sam Sam**           |  ✔️ Participó     |
| 7     | **Malvina Christiansen**   |  ✔️ Participó     |
| 8     | **Uriel Rochetti**         |  ✔️ Participó     |

---


## 🐞 **Reporte de Bugs** (⏳ En construcción)

---

### 🔧 **TC011 - Problema con la recepción de emails**

**Descripción**: Actualmente, al ejecutar el test case **TC011**, los emails no se están recibiendo correctamente. Este problema impide la validación del flujo de pruebas que requiere confirmación por correo electrónico.

**Posible Solución**: Revisar la configuración del servidor de correo o los servicios de notificación. Verificar si los mensajes están siendo bloqueados o si hay algún retraso en la entrega.

--- 

### 🔧 #Bug02 Encontrado: Confirmación de Password en Registro

**🗓️ Fecha de Detección**: 31/10/2024  
**📢 Reportado por**: Profesores  

#### 📝 Descripción
Se ha detectado un bug en la vista de Registro, donde no se incluye un campo para la **confirmación de password**. Este problema podría permitir que los usuarios ingresen contraseñas incorrectas sin darse cuenta, lo que podría causar problemas de acceso y frustración. 😟

#### 🕵️‍♂️ Pasos para Reproducir
1. Ir a la página de Registro.
2. Completar todos los campos (excepto el campo de confirmación de password... ¡porque no está!).
3. Ingresar una contraseña incorrecta por error.
4. Enviar el formulario y notar que no hay ninguna validación de la contraseña ingresada.

#### ✨ Comportamiento Esperado
- El formulario de Registro debe incluir un campo para confirmar la contraseña.
- Si las contraseñas ingresadas no coinciden, el sistema debe mostrar un mensaje de error y evitar el registro.

#### 😬 Comportamiento Actual
- No existe un campo de confirmación de password.
- Los usuarios pueden registrarse con una contraseña incorrecta sin advertencias.

#### 🌟 Impacto
Este bug afecta la **seguridad** y la **usabilidad** del proceso de registro, ya que los usuarios podrían ingresar contraseñas incorrectas y no darse cuenta hasta que intenten iniciar sesión. 🛡️

**🔥 Prioridad**: Alta  

---

#### 🔧 #Bug03 Encontrado: Prevención de Fuerza Bruta en Intentos de Login

**🗓️ Fecha de Detección**: 31/10/2024  
**📢 Reportado por**: Profesores  

#### 📝 Descripción
Se ha identificado un problema de seguridad en el sistema de login. Actualmente, no hay mecanismos para prevenir ataques de **fuerza bruta**, permitiendo múltiples intentos de inicio de sesión con credenciales incorrectas sin restricciones. Esto podría comprometer la seguridad de las cuentas de los usuarios. 🚨

#### 🕵️‍♂️ Pasos para Reproducir
1. Navegar a la página de login.
2. Intentar iniciar sesión con credenciales incorrectas repetidamente.
3. Observar que el sistema permite intentos ilimitados sin ninguna restricción o advertencia.

#### ✨ Comportamiento Esperado
- Después de 5 intentos fallidos, el sistema debería bloquear temporalmente la cuenta.
- Debería mostrarse un mensaje de advertencia tras varios intentos fallidos.

#### 😬 Comportamiento Actual
- No hay límite en la cantidad de intentos de login fallidos.
- Los atacantes pueden intentar múltiples combinaciones de contraseñas sin ninguna penalización.

#### 🌟 Impacto
Este bug representa una **vulnerabilidad crítica** que podría permitir a un atacante comprometer cuentas de usuarios mediante ataques de fuerza bruta. 🛡️

**🔥 Prioridad**: Crítica  

---

## 🛠️ Bugs Resueltos

### ✅ Bug Resuelto: #BUG02 - Confirmación de Password en Registro
**🗓 Fecha de Resolución**: 03/11/2024  
**👨‍💻 Responsable**: [Gabriel De Nieto](https://github.com/GabrielNDJ)  

#### 📝 Descripción
Se resolvió el bug añadiendo un campo de **confirmación de password** y validaciones correspondientes.

#### 🌟 Impacto
Mejora en la **seguridad** y **usabilidad** del proceso de registro. 🚀

---

### ✅ Bug Resuelto: #Bug03 - Prevención de Fuerza Bruta en Intentos de Login

**🗓️ Fecha de Resolución**: 03/11/2024  
**👨‍💻 Responsable**: [Gabriel De Nieto](https://github.com/GabrielNDJ)   

#### 📝 Descripción
Se implementó un mecanismo para prevenir ataques de **fuerza bruta** en el sistema de login. Ahora, después de un número definido de intentos fallidos, la cuenta del usuario se bloquea temporalmente. Además, se muestra un mensaje de advertencia para informar al usuario sobre el bloqueo temporal.

#### 🌟 Impacto
Esta solución refuerza la **seguridad** del sistema, evitando que atacantes puedan intentar múltiples combinaciones de contraseñas sin restricciones. Con esta mejora, protegemos las cuentas de los usuarios de accesos no autorizados. 🛡️

---


#### ⏰ **Estado**: Pendiente de resolución

---





