# Pruebas E2E

Los resultados de las pruebas de playwright se pueden revisar en los archivos comprimidos disponibles en el repositorio de la página web: https://github.com/SoloAWS/frontend-angular-app/tree/main/test-results

| Nombre del Test | Funcionalidad | Descripción | Resultado Esperado | Resultado |
|----------------|----------------|-------------|-------------------|------------|
| `should create a new incident` | - Iniciar Sesión<br>- Registrar incidente<br>- Consultar Incidente | 1. Login como manager<br>2. Navegar a crear incidente<br>3. Ingresar datos válidos de usuario<br>4. Seleccionar Company<br>5. Llenar detalles del incidente y prioridad<br>6. Enviar el formulario<br>7. Se refresca la página y se valida que el incidente exista en el historial de incidentes con la descripción creada<br>8. Navegar a Consultar Incidente<br>9. El incidente debe existir en el listado con la misma descripción<br>10. Hacer click en el incidente para ir al detalle del incidente, validar que la descripción y prioridad sea igual al incidente creado | - Login exitoso<br>- Redirección a página principal<br>- Carga de empresas exitosa<br>- Creación de incidente exitosa<br>- Mensaje de "Request Successful"<br>- Incidente visible en historial<br>- Incidente visible en listado de consulta de incidentes<br>- Detalle del incidente con información correcta | OK |
| `should show no companies available for invalid user` | - Iniciar sesión<br>- Registrar Incidente | 1. Login como manager<br>2. Navegar a crear incidente<br>3. Ingresar datos inválidos de usuario<br>4. Verificar estado del formulario | - Login exitoso<br>- Redirección a página principal<br>- API retorna 404 | OK |
| `successful company signup and plan subscription` | - Registro de cliente<br>- Gestionar planes de servicio| 1. Navegar a registro<br>2. Llenar formulario de registro con datos válidos<br>3. Confirmar registro<br>4. Navegar a selección de plan<br>5. Seleccionar plan Empresario<br>6. Llenar datos de pago válidos<br>7. Confirmar pago | - Registro exitoso<br>- Redirección a selección de plan<br>- Planes cargados correctamente<br>- Redirección a página de pago<br>- API retorna 200 en pago<br>- Suscripción completada exitosamente | OK|
| `invalid signup data` | - Registro de empresa<br> | 1. Navegar a registro<br>2. Llenar formulario con datos inválidos:<br>- Nombre empresa muy corto<br>- Campos vacíos<br>- Fecha nacimiento menor de edad<br>- Teléfono inválido<br>- Email inválido<br>- Contraseña débil<br>- Contraseñas no coinciden<br>3. Intentar confirmar registro | - Mensajes de error visibles:<br>- "Mínimo 2 caracteres"<br>- "Este campo es requerido"<br>- "Debe ser mayor de 18 años"<br>- "Formato de teléfono inválido"<br>- "Email inválido"<br>- "Contraseña debe contener mayúsculas..."<br>- "Contraseñas no coinciden" | OK|
| `invalid payment data` | - Registro de cliente<br>- Gestionar plan de servicio | 1. Completar registro exitoso<br>2. Seleccionar plan<br>3. Llenar datos de pago inválidos:<br>- Número de tarjeta incompleto<br>- Fecha expiración inválida<br>- CVV incompleto<br>- Nombre titular inválido<br>4. Intentar confirmar pago | - Mensajes de error visibles:<br>- "Tarjeta debe tener 16 dígitos"<br>- "Formato fecha MM/AA inválido"<br>- "CVV debe tener 3 dígitos"<br>- "Número de tarjeta inválido" | OK|
I'll add the new test cases to the table following the same format.


# Semana 6

| Nombre del Test | Funcionalidad | Descripción | Resultado Esperado | Resultado |
|----------------|----------------|-------------|-------------------|------------|
| `should show similar incidents when description is provided` | - Iniciar Sesión<br>- Registrar incidente<br>- Base de conocimientos | 1. Login como manager<br>2. Navegar a crear incidente<br>3. Ingresar datos válidos de usuario<br>4. Seleccionar Company<br>5. Llenar descripción del incidente<br>6. Click en "BUSCAR PROBLEMAS SIMILARES"<br>7. Verificar sugerencias | - Login exitoso<br>- Redirección a página principal<br>- Creación de incidente parcial exitosa<br>- Sugerencias visibles en textarea<br>- Sugerencias con formato de lista (contienen "- ") | OK |
| `should show AI response when description is provided` | - Iniciar Sesión<br>- Registrar incidente<br>- Asistencia IA | 1. Login como manager<br>2. Navegar a crear incidente<br>3. Ingresar datos válidos de usuario<br>4. Seleccionar Company<br>5. Llenar descripción del incidente<br>6. Click en "GENERAR POSIBLES RESPUESTAS"<br>7. Verificar respuesta IA | - Login exitoso<br>- Redirección a página principal<br>- Creación de incidente parcial exitosa<br>- Respuesta IA visible en textarea<br>- Textarea con contenido no vacío | OK |
| `should show warnings when buttons are clicked without description` | - Iniciar Sesión<br>- Registrar incidente<br>- Validación de campos<br>- Base de conocimientos<br>- Asistencia IA | 1. Login como manager<br>2. Navegar a crear incidente<br>3. Ingresar datos válidos de usuario<br>4. Seleccionar Company<br>5. Dejar descripción vacía<br>6. Click en ambos botones de ayuda<br>7. Verificar mensajes de error | - Login exitoso<br>- Redirección a página principal<br>- Mensajes de error visibles:<br>- "La descripción del incidente es requerida"<br>- "Error en el formulario"<br>- Textareas permanecen vacías | OK |


## Evidencias
### Test `should create a new incident`
![image](https://github.com/user-attachments/assets/6b0ec8f6-6d74-413f-8647-5df8c007e417)
### Test `should show no companies available for invalid user`
![image (1)](https://github.com/user-attachments/assets/9e987072-dd69-4111-9a9d-23f6acbde90d)
### Test `successful company signup and plan subscription`
![image](https://github.com/user-attachments/assets/249d0ed2-61d6-4f60-933b-2b147e68a242)
### Test `invalid signup data`
![image](https://github.com/user-attachments/assets/626505dd-8051-48b7-a89e-c86ff564d11c)
### Test `invalid payment data`
![image](https://github.com/user-attachments/assets/c5169a19-4070-4ed2-ae46-ca59c767228b)

### Test `should show similar incidents when description is provided`
![image](https://github.com/user-attachments/assets/43751f52-c1cb-458c-8278-fd5c3372efb0)

### Test `should show AI response when description is provided`
![image](https://github.com/user-attachments/assets/24bae3ad-73da-4970-ba38-ce38f3bf3178)

### Test `should show warnings when buttons are clicked without description`
![image](https://github.com/user-attachments/assets/0f71d8f4-9d08-48bd-8c08-339a3750eb99)
