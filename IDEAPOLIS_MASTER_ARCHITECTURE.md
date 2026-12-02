# IDEAPOLIS — MASTER ARCHITECTURE

> Documento maestro de continuidad técnica del proyecto Ideapolis SaaS.
> Última actualización: 1 de diciembre de 2026.

## 1. OBJETIVO DEL DOCUMENTO

Este documento es la fuente central de contexto y continuidad del proyecto Ideapolis. Su finalidad es permitir que cualquier nueva sesión o cuenta de ChatGPT pueda comprender el proyecto, inspeccionar su estado real y continuar el desarrollo sin reconstruir lo existente.

Este documento debe actualizarse cuando cambie la arquitectura o se complete una funcionalidad importante.

## 2. REGLA PRINCIPAL

NO reconstruir el proyecto desde cero.

NO eliminar funcionalidades existentes.

NO sobrescribir configuraciones, datos ni archivos de producción.

NO realizar cambios destructivos sin autorización expresa.

Antes de modificar cualquier elemento, inspeccionar su implementación actual y sus dependencias.

No asumir que una funcionalidad está terminada únicamente porque aparece mencionada en este documento.

## 3. IDENTIDAD DEL PROYECTO

Nombre: Ideapolis

Tipo: Plataforma SaaS multi-tenant para administración y operación de negocios gastronómicos.

Dominio institucional: ideapolis.com.mx

Objetivo: ofrecer a diferentes restaurantes una plataforma independiente para administrar sus menús, productos, pedidos, usuarios, configuraciones y operaciones.

Cada negocio debe tener su propia identidad, información y número de WhatsApp.

## 4. TECNOLOGÍAS E INFRAESTRUCTURA

Servicios identificados durante el desarrollo:

- GitHub: repositorios y control de versiones.
- Cloudflare: infraestructura web, Workers, DNS y despliegues.
- Supabase: base de datos, autenticación y servicios backend.
- GoDaddy: proveedor del dominio institucional.

IMPORTANTE:
Verificar mediante las conexiones autorizadas cuáles servicios están activos y cómo se comunican realmente. No asumir configuraciones, identificadores ni nombres de recursos sin inspeccionarlos.

## 5. ARQUITECTURA MULTI-TENANT

La plataforma debe permitir que varios restaurantes operen dentro del mismo sistema.

Requisitos fundamentales:

- Separación real de datos entre restaurantes.
- Cada restaurante debe tener identidad propia.
- Cada restaurante debe contar con su propio número de WhatsApp.
- Los usuarios deben pertenecer al negocio correspondiente.
- Los permisos deben respetar el negocio y el rol del usuario.
- Ningún restaurante debe consultar o modificar información de otro.
- Las operaciones del backend deben validar el contexto del negocio.
- La seguridad debe estar implementada también en Supabase RLS y no solamente en el frontend.

Auditar todas las operaciones de base de datos y comprobar el aislamiento real.

## 6. PANEL MAESTRO

Debe permitir administrar la plataforma completa sin tener que entrar manualmente a Supabase.

Funciones requeridas:

- Crear restaurantes.
- Editar restaurantes.
- Suspender y reactivar negocios.
- Administrar planes.
- Consultar información de cada negocio.
- Crear usuarios.
- Gestionar correos y permisos.
- Administrar configuraciones.
- Consultar estado de los negocios.
- Administrar URLs y subdominios independientes.
- Gestionar credenciales de acceso de manera segura.

La administración de contraseñas y usuarios debe realizarse mediante mecanismos seguros de autenticación.

## 7. ADMINISTRACIÓN DE RESTAURANTES

Cada restaurante debe contar con su propio administrador.

Funciones contempladas:

- Menú digital.
- Productos y categorías.
- Imágenes y descripciones.
- Precios.
- Combos.
- Promociones.
- Opciones y preferencias de productos.
- Pedidos.
- Usuarios y permisos.
- Configuración de WhatsApp.
- Diseño y personalización.
- Gestión de mesas y comandas cuando corresponda.
- Reservaciones y anticipos.
- Reportes y ventas.

Conservar los datos y funcionalidades existentes durante futuras actualizaciones.

## 8. DOMINIOS Y DIRECCIONES

Dominio institucional identificado: ideapolis.com.mx

Se contempla un acceso independiente para el panel maestro y direcciones independientes para los restaurantes.

Verificar la configuración real de DNS, Workers, rutas y subdominios antes de modificarla.

No inventar direcciones ni realizar cambios de DNS sin comprobar su configuración actual.

## 9. PROTECCIÓN DE DATOS

Reglas obligatorias:

- No sobrescribir archivos .env.
- No eliminar secretos ni variables de entorno.
- No eliminar tablas existentes.
- No borrar productos, categorías o imágenes.
- No eliminar usuarios ni permisos.
- No sobrescribir archivos de almacenamiento.
- No eliminar pedidos ni registros históricos.
- No realizar migraciones destructivas.
- Crear respaldos antes de cambios sensibles.
- Utilizar migraciones incrementales y reversibles cuando sea posible.
- Mantener separados los datos de cada restaurante.

Nunca publicar claves privadas, service_role keys, contraseñas o tokens en GitHub.

## 10. METODOLOGÍA DE DESARROLLO

Antes de cada modificación:

1. Inspeccionar el código existente.
2. Identificar los archivos involucrados.
3. Revisar dependencias.
4. Revisar las tablas y políticas afectadas.
5. Evaluar riesgos para otros módulos.
6. Proponer la modificación.
7. Implementar el cambio de manera controlada.
8. Ejecutar pruebas.
9. Verificar que no se afecten otros restaurantes.
10. Documentar el resultado.

Evitar modificaciones innecesarias y duplicación de funcionalidades.

## 11. ESTADO DEL PROYECTO

Estado general: desarrollo en curso.

Los siguientes puntos deben auditarse y actualizarse:

- Arquitectura frontend.
- Arquitectura backend.
- Conexión con Supabase.
- Aislamiento multi-tenant.
- Políticas RLS.
- Panel maestro.
- Creación de restaurantes.
- Creación de usuarios y permisos.
- Gestión de planes.
- Configuración de dominios.
- Workers de Cloudflare.
- Despliegue de producción.
- Pruebas de seguridad.
- Pruebas funcionales.

No marcar como terminado ningún punto sin evidencia técnica.

## 12. REPOSITORIOS

Repositorio observado al crear este documento:

GitHub: ideapolismx/ideapolis

Rama observada: main

Archivos visibles durante la creación:

- CNAME
- agencia_de_marketing_web.html

Estos datos corresponden a la captura de GitHub del 1 de diciembre de 2026.

IMPORTANTE:
Verificar si este repositorio contiene el código principal del SaaS o únicamente el sitio institucional. Identificar todos los repositorios relacionados antes de realizar modificaciones.

## 13. INSTRUCCIONES PARA NUEVAS CUENTAS DE CHATGPT

Cuando una nueva cuenta de ChatGPT continúe este proyecto:

1. Leer este documento completo.
2. Conectar GitHub, Cloudflare y Supabase con autorización del propietario.
3. Inspeccionar los repositorios existentes.
4. Identificar el frontend y backend reales.
5. Inspeccionar la estructura de Supabase.
6. Revisar las políticas RLS.
7. Identificar Workers y despliegues.
8. Reconstruir un mapa técnico basado en evidencia.
9. Comparar el estado real con los avances documentados.
10. Identificar pendientes y errores.
11. Continuar desde el estado real encontrado.

No comenzar una reconstrucción desde cero.

No inventar avances, configuraciones ni funcionalidades.

Si falta información, inspeccionar los servicios conectados o solicitar únicamente la autorización necesaria.

## 14. BITÁCORA DE CAMBIOS

Mantener un registro de:

- Fecha.
- Funcionalidad modificada.
- Archivos afectados.
- Migraciones realizadas.
- Servicios involucrados.
- Pruebas ejecutadas.
- Resultado.
- Riesgos pendientes.

Actualizar este documento cuando se produzcan cambios importantes.

## 15. OBJETIVO FINAL

Entregar Ideapolis como una plataforma SaaS multi-tenant estable, segura, escalable y lista para administrar múltiples restaurantes desde un único panel maestro.

La prioridad es completar el sistema existente, garantizar el aislamiento de datos y preservar toda la información de los negocios.

---

FIN DEL DOCUMENTO MAESTRO.
