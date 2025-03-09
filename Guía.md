#Guía de Uso de la Aplicación IMC

## Requisitos

Para utilizar esta aplicación, se recomienda:

- Un navegador moderno (Chrome, Firefox, Edge, Safari).

- Una conexión a Internet estable.

- Una cuenta registrada en la plataforma.

- Versión de Glassfish server mayor o igual a 7.0.0 instalado en el sistema operativo

## Instalación y Configuración

Si deseas correr la aplicación en tu propio entorno de desarrollo, sigue estos pasos:

- Clonar el repositorio:

```bash
git clone https://github.com/usuario/imc-app.git
cd imc-app
```

- Montar el servidor de Glassfish 

```bash
asadmin start-domain domain1
```

Ejecutar la aplicación:

```bash
asadmin deploy imc-app.war
```
- Acceder a la aplicación:

Abre http://localhost:8080/imc-app en tu navegador.

## Uso de la Aplicación

### Registro e Inicio de Sesión

Accede a la pantalla de Inicio de sesión.

Si no tienes una cuenta, regístrate con tu correo y contraseña.

Inicia sesión con tus credenciales.

### Cálculo del IMC

Ingresa tu peso y altura en los campos indicados.

Haz clic en el botón "Calcular IMC".

Se mostrará tu IMC en pantalla.

El cálculo se almacenará automáticamente en tu historial.

### Visualización del Historial

En el dashboard, se mostrará la lista de cálculos anteriores.

Cada registro incluye la fecha y el valor del IMC calculado.

## Solución de Problemas

- No puedo registrarme: asegurate ser mayor de 15 años y menor de 21, así como medir entre 1.0 y 2.5 m

- No puedo iniciar sesión: Verifica tu usuario y contraseña.

- No se calcula el IMC: Asegúrate de ingresar valores numéricos válidos en los campos requeridos.

- Historial no aparece: Intenta refrescar la página o verificar la conexión con la base de datos.
