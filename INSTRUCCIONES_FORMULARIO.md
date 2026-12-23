# Formulario de cotización: activación

## Qué hace

El formulario envía los campos de una solicitud de cotización a `carlosgonzalez68@proton.me` mediante FormSubmit. No requiere un servidor propio. FormSubmit pide confirmar la dirección de destino en el primer envío; hasta que se complete esa confirmación, el formulario no debe considerarse operativo.

## Activación después de publicar

1. Primero completa el domicilio y revisa el contenido de `aviso-privacidad.html`. No publiques el formulario con el texto `[COMPLETAR...]` pendiente.
2. Despliega la página en un alojamiento apropiado para un sitio comercial. Recomendación: Cloudflare Pages, conectando el repositorio de GitHub.
3. Abre la URL pública y envía una solicitud de prueba con tus propios datos.
4. Abre Proton Mail y busca el mensaje de activación de FormSubmit. Revisa también Spam.
5. Abre el enlace de activación de FormSubmit.
6. Vuelve a enviar una prueba y comprueba que recibes el detalle de todos los campos.
7. Revisa también la carpeta Spam de Proton Mail durante los primeros días.

FormSubmit aplica CAPTCHA por defecto; el formulario no desactiva esa protección. Incluye además un campo honeypot sencillo contra bots.

## Consideraciones

- El endpoint contiene la dirección de destino en el HTML público. Para ocultarla, FormSubmit documenta una dirección aleatoria tras activar el formulario; puedes cambiar el `action` por ese token desde tu panel/correo de FormSubmit si lo habilitas.
- No solicites contraseñas, credenciales, datos financieros ni información confidencial en este formulario.
- El formulario no almacena leads en un CRM. La solicitud se envía a tu correo mediante un proveedor externo.
- No se ha añadido botón de WhatsApp porque no se ha proporcionado un número de negocio.

## Alojamiento

GitHub indica que GitHub Pages no está destinado ni permitido como hosting gratuito para ejecutar un negocio en línea. Como esta página promociona servicios de consultoría y capta solicitudes comerciales, conserva GitHub como repositorio de código y despliega el sitio de producción en otro alojamiento. Este paquete incluye pasos para Cloudflare Pages en el README.
