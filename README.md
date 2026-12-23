# Carlos González IT Consulting

Sitio web estático bilingüe (español/inglés) con tres líneas de servicio y formulario para solicitar cotizaciones.

## Archivos

- `index.html`: página principal y formulario de cotización.
- `styles.css`: diseño adaptable a computadora y celular.
- `script.js`: selector de idioma y menú móvil.
- `aviso-privacidad.html`: borrador de aviso de privacidad; requiere completar y revisar antes de activar el formulario.
- `INSTRUCCIONES_FORMULARIO.md`: activación del formulario FormSubmit.

## Importante sobre el alojamiento

Tu repositorio puede permanecer en GitHub como fuente de código. Sin embargo, GitHub indica que GitHub Pages no está destinado ni permitido como hosting gratuito para ejecutar un negocio en línea. Como el sitio promociona consultoría y recibe solicitudes comerciales, recomiendo desplegar la versión pública en Cloudflare Pages y mantener GitHub como repositorio.

## Publicar en Cloudflare Pages desde GitHub

1. Inicia sesión o crea una cuenta gratuita en Cloudflare: <https://dash.cloudflare.com/>.
2. Abre **Workers & Pages** y elige crear una aplicación.
3. Selecciona **Pages** y **Import an existing Git repository**.
4. Conecta GitHub y selecciona `gonzac36/gonzac36.github.io`.
5. En la configuración de compilación selecciona la rama `main`.
6. Como el sitio es HTML/CSS/JavaScript sin compilación, usa `exit 0` como build command y `.` como build output directory (la carpeta raíz donde está `index.html`).
7. Inicia el despliegue. Cloudflare asignará una dirección gratuita bajo `pages.dev`.
8. En futuras actualizaciones, al subir cambios al repositorio conectado, Cloudflare volverá a desplegar el sitio.

Guía oficial: <https://developers.cloudflare.com/pages/framework-guides/deploy-anything/>

## Activar el formulario

Lee `INSTRUCCIONES_FORMULARIO.md`. El formulario usa FormSubmit y apunta a `carlosgonzalez68@proton.me`. En el primer envío FormSubmit manda un correo para verificar el destino; debes abrirlo y confirmar. Hasta entonces no consideres el formulario habilitado.

## Aviso de privacidad: acción obligatoria antes de producción

Abre `aviso-privacidad.html` y reemplaza el campo marcado `[COMPLETAR...]` por el domicilio que corresponda al responsable. Revisa que la identidad, finalidades, proveedor externo, transferencias y mecanismos ARCO reflejen tu operación real. Este archivo es una plantilla de trabajo, no asesoría legal. No publiques el formulario recabando datos si el aviso permanece incompleto.

## Datos integrados

- Correo de contacto: `carlosgonzalez68@proton.me`
- LinkedIn: `https://www.linkedin.com/in/carlos-arturo-gonzalez-padilla-b02902391/`

Verifica que el perfil de LinkedIn sea el correcto antes de anunciar la página. No se añadió WhatsApp porque todavía no hay un número comercial confirmado.
