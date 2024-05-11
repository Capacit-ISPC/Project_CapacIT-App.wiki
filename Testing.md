# TESTING: 

## Casos de prueba 

* Planificar 3 casos de prueba para la app a desarrollar en el proyecto, de acuerdo a lo sugerido en Documento con Pautas para desarrollo del proyecto.

Se plantea la siguiente estructura de tabla en código Marckdown para realizar el registro de los 3 casos de prueba

| ID | Objetivo | Prioridad | Trazabilidad | Precondiciones | Entradas | Resultados Esperados | Resultados Reales |
|----|----------|-----------|--------------|----------------|----------|-----------------------|-------------------|
| CP1  | Validar Login-Ingresar a la app con datos válidos  | 1     | 1.Completar campos  Email: xxx@xx.xxx <br>Contraseña: xxx <br>2.Presionar botón Iniciar Sesión | Estar registrado en la app     | E-mail:  xxx  <br>Contraseña: xxxxxxxx   |  Se debería acceder y ver la Vista Cursos con el menú para operar correctamente la app. | ResultadoReal1     | 
| CP2  | Validar Login-Ingresar a la app con datos inválidos | 2      | 1.Completar campos Email y Contraseña con datos inválidos o no registrados previamente.<br>2.Presionar botón Iniciar Sesión | No estar registrado en la app     | Email y Contraseña inválidos | Visualizar un mensaje que alerte al ingresar datos inválidos   | ResultadoReal3   |
| CP3  | Validar Login-Ingresar a la app, sólo con Email  | 1     | 1.Sólo completar campo Email: xxx@xx.xxx 2.Presionar botón Iniciar Sesión | Estar registrado en la app     | E-mail:  xxx  <|  Se debería ver un mensaje que indique que el campo Comtraseña es requerido y debe ser completado. | ResultadoReal1     | 
| CP4  | Validar Login-Ingresar a la app, sólo con contraseña. | 1     | 1.Sólo completar campo Contraseña xxxxxxxx 2.Presionar botón Iniciar Sesión | Estar registrado en la app     | Contraseña: xxxxxxxx  <|  Se debería ver un mensaje que indique que el campo Email es requerido y debe ser completado. | ResultadoReal1     | 
| CP5  | 
