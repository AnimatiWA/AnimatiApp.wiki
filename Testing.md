# 🐞 Documentación de Testing
---
### 👉**[ENLACE A PLANILLAS DE TRABAJO](https://docs.google.com/spreadsheets/d/1WLW116SPss63AjFa67K-Zl7Wev9ri-zO/edit?gid=538214942#gid=538214942)**👈
---

# 📊 **Resumen de Test Cases**

Este es el resumen detallado de los casos de prueba realizados por el equipo de testers, incluyendo el estado general de las pruebas.

---

## 📈 **Estado General de los Test Cases**

- **Total de Test Cases**: 🟦 **18**
- **Pass**: 🟩 **17**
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

### 📝 Descripción
Se ha detectado un bug en la vista de Registro, donde no se incluye un campo para la **confirmación de password**. Este problema podría permitir que los usuarios ingresen contraseñas incorrectas sin darse cuenta, lo que podría causar problemas de acceso y frustración. 😟

### 🕵️‍♂️ Pasos para Reproducir
1. Ir a la página de Registro.
2. Completar todos los campos (excepto el campo de confirmación de password... ¡porque no está!).
3. Ingresar una contraseña incorrecta por error.
4. Enviar el formulario y notar que no hay ninguna validación de la contraseña ingresada.

### ✨ Comportamiento Esperado
- El formulario de Registro debe incluir un campo para confirmar la contraseña.
- Si las contraseñas ingresadas no coinciden, el sistema debe mostrar un mensaje de error y evitar el registro.

### 😬 Comportamiento Actual
- No existe un campo de confirmación de password.
- Los usuarios pueden registrarse con una contraseña incorrecta sin advertencias.

### 🌟 Impacto
Este bug afecta la **seguridad** y la **usabilidad** del proceso de registro, ya que los usuarios podrían ingresar contraseñas incorrectas y no darse cuenta hasta que intenten iniciar sesión. 🛡️

**🔥 Prioridad**: Alta  

---
# 🛠️ Bugs Resueltos

## ✅ Bug Resuelto: #BUG02 - Confirmación de Password en Registro
**🗓 Fecha de Resolución**: 03/11/2024  
**👨‍💻 Responsable**: [Gabriel De Nieto](https://github.com/GabrielNDJ)  

### 📝 Descripción
Se resolvió el bug añadiendo un campo de **confirmación de password** y validaciones correspondientes.

### 🌟 Impacto
Mejora en la **seguridad** y **usabilidad** del proceso de registro. 🚀

---

### ⏰ **Estado**: Pendiente de resolución

---





