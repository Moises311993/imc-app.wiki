# Proyecto

## Estructura del Proyecto

El proyecto sigue la arquitectura Modelo-Vista-Controlador (MVC), que separa la lógica de negocio (Modelo) de la interfaz de usuario (Vista), y la gestión de las solicitudes y respuestas (Controlador).

### Clases Principales

1. **Modelo**: 
   - `IMC`: Representa un cálculo de IMC
   - `User`: Los datos de un usuario
   
2. **Vista**: 
   - **JSP (Java Server Pages)**: La interfaz de usuario está construida con JSP, lo que permite mostrar los resultados del cálculo y el historial de IMC en una forma estructurada.

El flujo del programa se lleva en 4 vistas
   - `dashboard.jsp`: principal donde se pueden hacer cálculos de IMC y se muestra el historial 
   - `index.jsp`: la página principal del programa
   - `login.jsp`: página de inicio de sesión
   - `register.jsp`: página de registro de los usuarios


3. **Controlador**: 
   - `DashboardController`: Controla la lógica de las solicitudes HTTP para realizar calculos de IMC y de listado del historial de IMC
  - `AuthController`: realiza las autenticaciones de inicio de sesión y maneja el cerrado de sesión
   - `RegisterController`: crea nuevos usuarios
---

## Diagrama de Clases

Aquí se presenta un diagrama simple de las clases principales y cómo interactúan entre ellas.
![](https://github.com/Moises311993/imc-app/blob/main/diagrama%20de%20clases%20IMC.drawio.png)

---

## Diseño de la Base de Datos

Debido al alcance del curso, se implementó una base de datos virtual simulada a partir de un objeto `Map` de la clase `Collections` donde se guardan pares llave-valor. El proyecto consta de dos mapas. En ellos se guardan los modelos que constan de los siguientes campos:
   - `IMC`: 
```java
private static int idCounter = 0;
    private int id;
    private String username;
    private double weight;
    private double imcValue;
    private LocalDate date;
```   
  - `User`:
```java
private static int idCounter = 0; 
    private int id;
    private String fullName;
    private String username;
    private String password;
    private int age;
    private String gender;
    private double height;
```

Estos se alojan en los siguientes repositorios según el  patrón CSR y todos soportan operaciones CRUD que aunque no son todas usadas en el proyecto, es un estándar que hay que respetar 
- `IMCRepo`: existe un `Map` cuya llave primaria es el ID del cálculo IMC, una llave foránea para el nombre de usuario al que está relacionado este cálculo y el valor es el objeto de IMC.
- `UserRepo`: Existe un `Map` cuya llave primaria es el nombre de usuario, y el valor es un objeto de User

