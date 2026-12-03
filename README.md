# Riamar

**Gestión de saldos, recargas y consumiciones para una cafetería.**

![Expo](https://img.shields.io/badge/Expo-SDK%2058-000020?logo=expo)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-16382C?logo=supabase)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages%20%2B%20D1-9B4816?logo=cloudflare&logoColor=white)

**Versión 1.0.0 en producción** · [Abrir la PWA](https://riamar.pages.dev/) · [Descargar APK para Android](https://github.com/lgomez-h/Riamar-Descargas/releases/latest/download/Riamar.apk)

En una cafetería que trabaja con saldo por cliente, cada recarga y cada consumición debe quedar registrada y ser fácil de consultar. Riamar reúne esos movimientos en un historial. El cliente puede comprobar cuánto saldo le queda y el personal puede localizar una cuenta y registrar operaciones desde el móvil. Si la conexión se interrumpe al confirmar una operación, se puede comprobar su resultado antes de volver a enviarla.

## Funcionalidades

| Clientes | Administración |
| --- | --- |
| Acceso con usuario y contraseña, consulta de saldo e historial propio. | Listado de clientes, búsqueda por nombre, filtro de saldo negativo y ficha individual. |
| Registro de consumiciones y recuperación de operaciones pendientes. | Recargas habituales y manuales, registro de consumiciones e historial con filtros. |
| Cambio de contraseña y cierre de sesión. | Alta de clientes y restablecimiento de credenciales. |

## Capturas

Interfaz web de la aplicación en tamaño móvil, ejecutada en local con respuestas simuladas y datos enteramente ficticios.

| Acceso | Cuenta del cliente | Panel de administración | Historial administrativo |
| :---: | :---: | :---: | :---: |
| <img src="./docs/screenshots/acceso.png" width="220" alt="Formulario de acceso de Riamar"> | <img src="./docs/screenshots/cuenta-cliente.png" width="220" alt="Saldo e historial de la cuenta ficticia de Alba Demo"> | <img src="./docs/screenshots/panel-administracion.png" width="220" alt="Panel con clientes ficticios y filtro de saldo negativo"> | <img src="./docs/screenshots/historial-administracion.png" width="220" alt="Historial administrativo con movimientos ficticios"> |

## Arquitectura

```mermaid
flowchart LR
    Android["Android · APK"] -->|"Sesión nativa"| Supabase
    Web["Navegador · PWA"] -->|"HTTPS y cookie de sesión"| Pages["Cloudflare Pages · API web"]
    Pages -->|"Sesiones y pendientes cifrados"| D1[("Cloudflare D1")]
    Pages -->|"Solicitudes con identidad del usuario"| Supabase

    subgraph Supabase["Supabase"]
      Auth["Auth y Edge Functions"]
      DB[("PostgreSQL · cuentas y movimientos")]
      Auth --> DB
    end

    DB -->|"Exportación de solo lectura"| Actions["GitHub Actions · cifrado age"]
    Actions -->|"Copia cifrada y comprobación SHA-256"| Drive[("Google Drive")]
```

### Decisiones técnicas

- **Una interfaz para Android y web.** Expo, React Native, TypeScript y Expo Router permiten compartir pantallas y flujos. El acceso a sesión y datos se adapta a cada plataforma.
- **Un registro de movimientos en PostgreSQL.** Los importes se expresan en céntimos enteros y las operaciones se aplican mediante funciones de base de datos. El historial permite consultar el origen de cada cargo o recarga.
- **Sesiones web gestionadas en servidor.** La API del mismo origen mantiene los tokens fuera del JavaScript del navegador. La sesión usa una cookie `Secure`, `HttpOnly` y `SameSite=Strict`. D1 conserva los tokens y los datos de operaciones pendientes cifrados.

### Seguridad y consistencia

- **Autenticación y autorización.** Supabase Auth gestiona las credenciales. Las políticas de seguridad a nivel de fila (RLS) aíslan los datos de cada cliente. Las funciones de alto impacto comprueban identidad y permisos antes de actuar.
- **Idempotencia.** Cada operación económica lleva un UUID que se conserva al reintentar. PostgreSQL aplica restricciones de unicidad y la aplicación concilia el pendiente con el resultado confirmado.
- **Concurrencia.** Las escrituras se ejecutan en transacciones y usan bloqueos para coordinar operaciones sobre una misma cuenta. Las pruebas incluyen peticiones simultáneas y verifican que el saldo y el historial sean consistentes.

## Copias y recuperación

GitHub Actions ejecuta una exportación de solo lectura cada día a las **03:00, hora de Madrid**. La copia se cifra con `age` antes de enviarla a Google Drive. El proceso vuelve a descargar los archivos cifrados y compara tamaño y SHA-256. Se conservan rotaciones diaria, semanal y mensual.

La recuperación se ensaya en una instancia PostgreSQL aislada donde se verifican estructura, permisos, recuentos y saldos. El código de la aplicación y las automatizaciones se mantienen en el repositorio operativo privado.

## Pruebas y entrega

- **Automatizadas.** Pruebas de lógica y contratos en Node.js, pruebas SQL de permisos e integridad e integración de PWA y Android con Supabase. Se cubren altas, acceso por rol, recargas, consumiciones, reintentos, concurrencia y revocación de sesiones.
- **En dispositivo.** El responsable del proyecto validó físicamente la primera versión y comunicó que no detectó problemas de funcionamiento.
- **Distribución.** Android se distribuye mediante una APK compilada con EAS. La PWA se publica en Cloudflare Pages y puede añadirse a la pantalla de inicio desde un navegador compatible.
