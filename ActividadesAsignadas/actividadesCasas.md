#LagacySIIPPEA

## Tareas asignadas a CASAS GONZÁLEZ LUIS SALVADOR

    Registro del usuario.
    Cambio de contraseña.
    Autenticación.

## Objetivo

Definir en "papel" el diseño de los diferentes formularios del usuario; lo cual es base para ingresar al sistema.

## Requisitos

1. CRUD de datos generales del usuario, considerando los siguientes campos:
   a. Clave del empleado o matricula del alumno.
   b. Nombre, materno y paterno.
   c. Correo, confirmar correo.
   d. Foto. Tipo de archivo permitido: .jpg, .jpeg, .png, tamaño máximo: 800 Kb, previsualización antes de enviar.
   e. Perfil (alumno, aspirante, docente, administrativo, director de carrera)
   f. En caso de ser administrativo, definir el departamento (control escolar, finanzas, asistente).
   g. En caso de ser docente, preguntar si es PA o PTC.
   h. En caso de ser asistente o director de carrera, preguntar la división del catálogo de divisiones.
   i. Contraseña, confirmación de la contraseña. Con al menos 8 caracteres que incluyan mayúsculas, minúsculas y números.
   j. Fecha de alta.
   k. Fecha de baja.
   l. Quién modificó, clave del empleado.
   m. La contraseña debe ser encriptada sólo de ida y almacenarse de esa manera.
   n. Solicitar una respuesta secreta.
   
2. Formulario de cambio de contraseña, 
    a. Validación de contraseña actual (usuario autenticado)
        Solicitar la contraseña actual del usuario autenticado.
        Verificar la contraseña contra la almacenada en el sistema con hash seguro
        Si la validación es exitosa, proceder al paso b.
        Si la validación falla, registrar el intento.
        Al cuarto intento fallido, bloquear al usuario de forma indefinida.

    b. Cambio de contraseña
       Permitir el cambio de contraseña y almacenarla encriptada, considerando día y hora del cambio.

    c. Recuperación de contraseña (usuario no autenticado, pero conoce su username)
       Verificar que el nombre de usuario exista en el sistema.
       Generar un token único, seguro y con expiración (puedes usar secrets.token_urlsafe() en Python).
       Enviar el token por correo electrónico al usuario.

       Validar el token al acceder:
            Verificar que sea válido, no expirado y asociado al usuario correcto.
            Si el token es válido, permitir el cambio de contraseña (ver paso b).
    
    d. Recuperación completa (usuario no recuerda ni username ni contraseña)
       Solicitar la respuesta a la pregunta secreta previamente configurada.
       Validar que la respuesta sea correcta.
       Si es válida:
            Generar y enviar un token seguro al correo asociado al usuario.
            Validar el token como en el paso anterior.
            Al validar correctamente:
                Mostrar el nombre de usuario.
                Permitir el cambio de contraseña (ver paso b).

    Consideraciones de seguridad para la forma en que deben ser los tokens:

        Ser generados con funciones criptográficas (secrets en Python)
        Tener una expiración corta (ej. 15–30 minutos).
        Ser de un solo uso.
        Registrar todos los eventos sensibles (fallos, cambios, recuperaciones).
        Aplicar rate limiting y/o captchas donde sea necesario.

3. Formulario de autenticación
   a. Solicitar usuario y contraseña.
   b. Si son correctos, permitir el acceso al sistema.
   c. Si no son correctos, indicar que alguno no es correcto, limpiar el formulario y dar foco al primer componente.
   d. Mostrar opción de "No recuerdo mi contraseña" y considerar todo el funcionamiento del "cambio de contraseña".

## Observaciones

Las bajas consisten en cambiar el estatus del registro NUNCA darlo de baja realmente.

## Entregables

1. Desarrollar el diagrama de flujo de los requisitos en BPMN en línea. 
2. Generar el diseño en la herramienta que gustes.
3. Genera una propuesta del diseño de la(s) tabla(s) que te corresponde, con llave principal y foráneas.

## Fecha de presentación

Martes 1 de julio 2025, 18:30 hrs, con una duración máxima de 10 minutos.

## Observaciones

Este documento se firmará con la intención de deslindar responsabilidades, pero SI puede sufrir cambios o adecuaciones, sobre todo, si propones alguna mejor solución.