# Villalobos Logística 2.0

Proyecto final del ciclo de Desarrollo de Aplicaciones Web (DAW) en Digitech Málaga. Desarrollado por Antonio Capel para una empresa de transporte y logística.

[Web pública de Villalobos Logística](https://app.villaloboslogistica.com/)

El panel privado requiere autorización. Esta documentación explica el código e incluye únicamente una captura de la web pública. No publica capturas del panel, cuentas de demostración ni datos de operaciones reales.

## Qué resuelve

- Web pública con formularios de contacto y solicitud de presupuesto.
- Gestión de portes, conductores, presupuestos y roles mediante una zona privada.
- Cierre mensual: cálculo de la facturación, kilómetros y otros indicadores a partir de consultas SQL. El proyecto también incluye scripts Python para consultas y generación de informes.
- Cálculo de distancias y estimaciones de presupuesto mediante un módulo Python.

## Arquitectura

```mermaid
flowchart TD
    A["Web pública: HTML, CSS y JavaScript"] --> B["API PHP"]
    C["Panel privado: PHP y JavaScript"] --> B
    B --> D["MySQL mediante PDO"]
    E["Scripts Python: análisis y reportes"] --> D
```

| Directorio | Responsabilidad |
| --- | --- |
| [public/](public/) | Páginas públicas, formularios y recursos de frontend. |
| [panel/](panel/) | Interfaz privada de gestión y consulta. |
| [backend/](backend/) | Conexión PDO, autenticación, lógica de servidor y API. |
| [database/](database/) | Esquema MySQL. |
| [modules/python/](modules/python/) | Scripts de distancias, estadísticas de facturación y reportes. |

Tecnologías: PHP 8, HTML, CSS, JavaScript nativo, MySQL (PDO), Python 3 (PyMySQL) y Apache/XAMPP. No depende de React ni requiere compilación con Node.js.

## Seguridad aplicada en el código

- **Consultas preparadas con parámetros:** [`backend/api/portes.php`](backend/api/portes.php) usa PDO para operaciones de consulta, alta, modificación y borrado. El cierre mensual también ejecuta consultas parametrizadas.
- **Autenticación:** [`backend/api/auth.php`](backend/api/auth.php) compara el hash con `password_verify` y regenera el identificador de sesión tras iniciar sesión correctamente. Las contraseñas no se comparan como texto plano.
- **Límite de intentos:** el mismo endpoint limita los intentos fallidos a cinco durante diez minutos por sesión. Es un control básico; no sustituye un límite distribuido en servidor.
- **Roles:** [`backend/auth_guard.php`](backend/auth_guard.php) comprueba el rol y [`backend/api/cierre_ejercicio.php`](backend/api/cierre_ejercicio.php) restringe el cierre al rol administrador.
- **Configuración:** [`.htaccess`](.htaccess) bloquea acceso HTTP a archivos internos de backend. No se deben incluir credenciales reales ni divulgar datos de producción.

Estos controles describen el código revisado; no son una certificación ni una auditoría de seguridad del servicio en producción.

## Ejecutar en local

1. Instala PHP 8 o superior, Apache, MySQL y Python 3, por ejemplo con XAMPP.
2. Clona el repositorio en `htdocs`. Crea una base de datos local desechable e importa únicamente el esquema necesario de [`database/schema.sql`](database/schema.sql). Usa datos ficticios; no reutilices semillas o cuentas de prueba en producción.
3. Copia `.env.example` a `.env` y configura credenciales locales propias. No incluyas ese archivo en Git ni utilices SMTP de producción.
4. Instala dependencias Python: `python -m pip install -r modules/python/requirements.txt`.
5. Abre `public/index.html` servido por Apache. Para probar el panel, usa exclusivamente cuentas y datos ficticios creados para el entorno local.

Consulta [DEPLOY.md](DEPLOY.md) para entender la configuración de despliegue. Cualquier despliegue o publicación de datos de la empresa requiere autorización.

## Capturas

![Captura recortada de la portada pública de Villalobos Logística](docs/portada-publica.png)

Captura real de la sección principal de la web pública, tomada sin inicio de sesión y recortada para excluir contactos, reseñas y datos personales. No se incluyen capturas del panel ni de operaciones. Para mostrar el panel será necesario preparar una demostración con datos ficticios y aprobación de la empresa. La publicación del portfolio queda sujeta a confirmación de la empresa.

**Autor:** Antonio Capel. **Curso:** 2025/2026, DAW, Digitech Málaga.
