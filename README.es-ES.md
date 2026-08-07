

# Demo de SSO SAML 2.0 con Keycloak

El objetivo principal de este proyecto es establecer un sistema de autenticación SAML utilizando Keycloak. Esto implicará configurar dos instancias de Keycloak: una como Proveedor de Identidad (IdP) y la otra como Proveedor de Servicios (SP). Además, dispondremos de una aplicación de demostración que actuará como cliente protegida por el SP de Keycloak, garantizando que todos los flujos de autenticación se manejen exclusivamente a través de SAML. Esta configuración integral demostrará una integración fluida y flujos de autenticación seguros entre el IdP, el SP y la aplicación de demostración.

### Esta demostración cubre 2 tipos de flujos de SSO basados en SAML

- Flujo iniciado por el IdP
- Flujo iniciado por el Proveedor de Servicios (SP)

### Flujo iniciado por el IdP

```mermaid
sequenceDiagram
    actor User
    participant IdP as SAML Identity Provider
    participant SP as SAML Service Provider
    participant Application as Service Provider's <br> OAuth2 Application
    User ->> IdP: Logs in with credentials
    IdP ->> User: Authenticates user and prepares SAML Response
    IdP ->> SP: Sends SAML Response (with user info)
    Note over SP: Maps user to an existing account<br>or dynamically creates a new account
    SP ->> Application: Issues OAuth2 Authorization Code
    SP ->> User: Redirects user to Application with <br>OAuth2 Authorization Code
    User ->> Application: Accesses application using <br>OAuth2 Authorization Code

```

En el **Flujo iniciado por el IdP**, el proceso comienza en el Proveedor de Identidad (IdP). Este flujo se utiliza típicamente cuando un usuario desea acceder a un servicio sin tener que navegar primero al Proveedor de Servicios (SP). Así es como funciona:

1. **Acceso del usuario**: El usuario navega directamente al IdP y se autentica. Esto se puede hacer a través de una página de inicio de sesión o un panel de control.
2. **Generación de aserción SAML**: Una vez autenticado, el IdP genera una aserción SAML que contiene información sobre el usuario y su estado de autenticación.
3. **Redirección al SP**: El IdP redirige al usuario a la URL del servicio consumidor de aserciones del SP. Esta redirección incluye la aserción SAML, que normalmente se transmite mediante una solicitud HTTP POST.
4. **Validación de la aserción**: El SP recibe la aserción y la valida para asegurar que es genuina y no ha sido manipulada. Esto suele implicar verificar la firma y el emisor.
5. **Acceso del usuario concedido**: Tras la validación exitosa, el SP concede el acceso al usuario, permitiéndole utilizar el servicio.

### Beneficios

- **Experiencia de usuario**: Simplifica el proceso de inicio de sesión para los usuarios que a menudo acceden directamente al IdP.
- **Autenticación centralizada**: Permite la gestión centralizada de identidades de usuario y controles de acceso.

### Flujo iniciado por el Proveedor de Servicios (SP)

```mermaid
sequenceDiagram
    actor User
    participant Application as Service Provider's <br> OAuth2 Application
    participant SP as SAML Service Provider
    participant IdP as SAML Identity Provider
    User ->> Application: Requests access
    Application ->> SP: Checks if the user is authenticated
    SP ->> Application: User is not authenticated
    Application ->> SP: Redirects user for authentication
    SP ->> IdP: Redirects user for authentication<br>(AuthnRequest)
    IdP ->> User: Prompts user to log in
    User ->> IdP: Logs in with credentials
    IdP ->> SP: Redirects authenticated user<br>(SAML Response)
    Note over SP: Maps user to an existing account<br>or dynamically creates a new account
    SP ->> User: Redirects authenticated user<br>(OAuth2 Authorization Code)
```

En el **Flujo iniciado por el Proveedor de Servicios (SP)**, el usuario comienza en el SP y es redirigido al Proveedor de Identidad (IdP) para autenticarse. Este flujo es común cuando los usuarios acceden a un servicio que requiere iniciar sesión. Así es como funciona:

1. **Acceso del usuario**: El usuario navega al SP e intenta acceder a un recurso protegido.
2. **Redirección al IdP**: El SP detecta que el usuario no está autenticado y lo redirige a la página de inicio de sesión del IdP. Esta redirección a menudo incluye una solicitud SAML que especifica los detalles del SP y el recurso solicitado.
3. **Autenticación del usuario**: El usuario ingresa sus credenciales en la página de inicio de sesión del IdP. Tras una autenticación exitosa, el IdP genera una aserción SAML.
4. **Redirección de vuelta al SP**: El IdP redirige al usuario de nuevo a la URL del servicio consumidor de aserciones del SP, incluyendo la aserción SAML en la respuesta.
5. **Validación de la aserción**: El SP recibe y valida la aserción SAML, asegurándose de que sea legítima.
6. **Acceso concedido**: Si la aserción es válida, se concede al usuario el acceso al recurso solicitado en el SP.

### Beneficios

- **Comodidad para el usuario**: Los usuarios pueden comenzar en el SP, lo cual suele ser más intuitivo para acceder a aplicaciones específicas.
- **Seguridad**: Garantiza que el usuario esté autenticado antes de acceder a información o servicios sensibles.

Ambos flujos facilitan el Inicio de Sesión Único (SSO), permitiendo a los usuarios acceder a múltiples servicios sin tener que ingresar repetidamente sus credenciales, mejorando tanto la experiencia de usuario como la seguridad.

## Funcionalidades cubiertas

### Inicio de sesión mediante el IdP

### Inicio de sesión mediante el SP

### Creación de un usuario en el SP utilizando los datos del usuario del IdP tras la autenticación

### Incorporación de usuario simplificada al SP

- Elimina el paso adicional para los nuevos usuarios, permitiéndoles iniciar sesión sin tener que solicitarles que ingresen su nombre de usuario, nombre y apellido durante su primer acceso.

### Mapeo de atributos de usuario

- **Mapeo de propiedades de usuario**: Transfiere automáticamente `firstName` y `lastName` desde el Proveedor de Identidad (IdP) al perfil de usuario del Proveedor de Servicios (SP).
- **Correo electrónico como nombre de usuario**: Utiliza el correo electrónico del usuario desde el IdP como su nombre de usuario en el SP para facilitar el acceso.
- **Soporte para atributos personalizados**:
    - Mapea información adicional, como `tenant-id`, para garantizar que los usuarios estén vinculados al inquilino (tenant) correcto.
    - Permite asignar usuarios a grupos específicos en el SP basándose en atributos personalizados del IdP.

## Ejecutar la configuración completa

```shell
./start.sh
```

Acceda a la configuración en http://localhost

### Verificar las configuraciones de los servidores de autenticación del IdP y el SP

| Keycloak del IdP              | Keycloak del SP              |
|---------------------------|--------------------------|
| http://localhost/idp-auth | http://localhost/sp-auth |
| Nombre de usuario: `admin`         | Nombre de usuario: `admin`        |
| Contraseña: `admin`         | Contraseña: `admin`        |
| Realm: `my-idp`           | Realm: `my-sp`           |

### Desde el IdP

| Inicio de sesión único desde el IdP                              | Cierre de sesión único desde el IdP                             |
|------------------------------------------------------|------------------------------------------------------|
| 1. Abra [http://localhost/idp](http://localhost/idp) | 1. Abra [http://localhost/idp](http://localhost/idp) |
| 2. Haga clic en `Open SP App`                               | 2. Haga clic en `Logout`                                    |
| 3. Ingrese Nombre de usuario: `idpuser`, Contraseña: `test`       | 3. Deberá cerrar sesión tanto en el IdP como en el SP     |
| 4. Haga clic en `Sign in`                                   |                                                      |
| 5. Ahora está conectado en ambas aplicaciones                 |                                                      |

### Desde el SP

| Inicio de sesión único desde el SP                             | Cierre de sesión único desde el SP                            |
|----------------------------------------------------|----------------------------------------------------|
| 1. Abra [http://localhost/sp](http://localhost/sp) | 1. Abra [http://localhost/sp](http://localhost/sp) |
| 2. Haga clic en `SSO with IdP via SAML`                | 2. Haga clic en `Logout`                                  |
| 3. Ingrese Nombre de usuario: `idpuser`, Contraseña: `test`     | 3. Deberá cerrar sesión tanto en el IdP como en el SP   |
| 4. Haga clic en `Sign in`                                 |                                                    |
| 5. Ahora está conectado en ambas aplicaciones               |                                                    |


## [Enlace a la demostración en vídeo](https://www.youtube.com/watch?v=aUVNjNNhQik)

https://github.com/user-attachments/assets/b743d71f-f34b-4ab3-b38e-c35fb4168ad5

## Mejoras potenciales

- [ ] Redirecciones a URLs específicas utilizando `RelayState`
- [ ] Redirecciones a la aplicación del IdP/SP al cerrar sesión
