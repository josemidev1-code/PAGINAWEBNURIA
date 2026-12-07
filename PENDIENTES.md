# Nuria Cerdá Abogada — Bitácora de pendientes

Actualizado: 7 de diciembre de 2026.

Web publicada: https://nuriacerdaabogada.es (GitHub Pages, HTTPS activo). Dominio `.es` registrado en DonDominio el 7/12/2026; caduca el 7/12/2027.
Google Search Console: propiedad de dominio verificada por DNS (TXT en DonDominio, no borrarlo), sitemap enviado e indexación solicitada para `/` y `/ayudas.html`. Cuenta: la de Josemi; falta añadir a Nuria como propietaria.

## 1. Web — prioridad inmediata

- [ ] Eliminar el formulario/calendario de reservas y los selectores de fechas y horas.
- [ ] Eliminar los horarios de atención de toda la web, incluidas las traducciones y los metadatos estructurados (`openingHours`).
- [ ] Indicar «Atención exclusivamente con cita previa».
- [ ] Hacer que los botones «Solicitar cita previa» abran el WhatsApp profesional ya configurado en la web, con mensaje predefinido: «Hola, Nuria. Me gustaría solicitar una cita para una consulta jurídica. Gracias.»
- [ ] Añadir un icono flotante de WhatsApp en la esquina inferior derecha, accesible y sin solaparse con los controles de móvil.
- [ ] Aclarar que la cita se confirma personalmente con el despacho; Nuria comunica el precio de la consulta antes de reunirse.
- [ ] Adaptar los cambios a castellano, valenciano e inglés, incluidos los mensajes de WhatsApp.
- [ ] Retirar el código de reservas que quede obsoleto sin afectar a la calculadora de plazos ni al checklist documental.
- [ ] Probar enlaces, idiomas, escritorio y móvil; realizar commit a `main` y verificar el despliegue en GitHub Pages.
- [ ] Conseguir fotografía profesional de Nuria y fotos actuales del despacho con permiso de uso; sustituir imágenes antiguas cuando proceda.
- [ ] Revisar aviso legal, privacidad y cookies con Nuria; completar los datos pendientes y eliminar referencias a formularios o integraciones que ya no existan. Verificar que la política describe el almacenamiento local realmente utilizado.

**Decisión:** no integrar Google Calendar en la web. Nuria lo seguirá utilizando internamente para apuntar las citas acordadas por WhatsApp.

**Estado técnico:** se intentó modificar el repositorio anteriormente, pero no se confirmó un commit en `main`. Revisar el estado de las ramas y los archivos antes de aplicar cambios; no asumir que ya están implementados.

## 2. Orbidi y dominio

- [ ] Esperar y hacer seguimiento de la respuesta de Orbidi.
- [ ] Preguntar si pueden apuntar el dominio actual a la nueva web o sustituir la web alojada actualmente, y cómo obtener control sobre el dominio/DNS.
- [ ] Confirmar por escrito la fecha y las condiciones de entrega del control total. Según lo comunicado por el cliente, sería durante el primer trimestre de 2027 (enero-marzo); pendiente de verificar con Orbidi.
- [ ] Priorizar conservar `nuriacerdaabogada.com`. Si no puede utilizarse de inmediato, decidir con Nuria entre esperar o adquirir otro dominio.
- [ ] No cambiar DNS, alojamiento ni correo hasta conocer las condiciones y contar con autorización; mantener GitHub Pages como entorno provisional.

## 3. Google Business Profile — reputación y reseñas

- [ ] Comprobar si Nuria tiene acceso de propietaria/administradora al Perfil de Empresa de Google.
- [ ] Identificar reseñas que, según Nuria, se refieren a servicios de un antiguo socio y no al negocio actual.
- [ ] Recopilar enlaces, fechas, capturas y pruebas del cambio de sociedad/actividad, sin divulgar información confidencial de clientes.
- [ ] Contactar con soporte de Google Business Profile para solicitar revisión de las reseñas que no correspondan al negocio actual, siguiendo sus políticas. No solicitar eliminación únicamente por ser negativas; Google decide si procede retirarlas o desvincularlas.
- [ ] Revisar nombre, información, cita previa y fotos actuales de la ficha.
- [ ] La ficha «Nuria Cerdá Abogada» ya existe (4,1 ★, 23 opiniones): NO crear otra. Cambiar el sitio web de `josemidev1-code.github.io` a `https://nuriacerdaabogada.es`.
- [ ] Quitar el horario «abre a las 9» de la ficha: la atención es solo con cita previa.
- [ ] Pedir reseñas a clientes actuales de Nuria (enlace «Pedir reseñas» de la ficha).

Soporte: https://support.google.com/business/gethelp

## 4. Dominio y SEO

- [ ] En DonDominio: poner a Nuria como titular del dominio y activar la renovación automática.
- [ ] Añadir a Nuria como propietaria en Search Console (Ajustes › Usuarios y permisos).
- [ ] Revisar Search Console dentro de 1-2 semanas (páginas indexadas, búsquedas).
- [ ] Contenido: añadir artículos/preguntas reales sobre herencias en Xàtiva redactados o revisados por Nuria.

## Próxima sesión

1. Revisar `git status`, ramas y últimos commits.
2. Implementar los cambios de cita previa y WhatsApp y probar que las herramientas jurídicas siguen funcionando.
3. Verificar el despliegue.
4. Continuar con fotos, datos legales, Orbidi y Google.

Marcar las tareas únicamente cuando se compruebe su realización.
