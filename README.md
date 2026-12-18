# ParkingManager

Aplicación de escritorio para administrar espacios de estacionamiento mediante una interfaz gráfica en Windows.

**C# · .NET Framework 4.7.2 · Windows Forms · SQL Server · ADO.NET**

## Funcionalidades

- Acceso al sistema mediante un formulario de inicio de sesión.
- Registro de espacios con número, estado y fecha de registro.
- Consulta, edición y eliminación de registros desde una interfaz gráfica.
- Visualización de los espacios registrados y cierre de sesión.

## Enfoque técnico

La aplicación utiliza programación orientada a objetos, formularios de Windows Forms y acceso a datos con `System.Data.SqlClient`. Las operaciones de persistencia incluyen consultas parametrizadas para las altas, ediciones y eliminaciones.

| Componente | Responsabilidad |
| --- | --- |
| `Form1.cs` | Gestión de espacios y operaciones CRUD. |
| `Login.cs` | Formulario de acceso. |
| `Parqueo.cs` | Modelo de espacio de estacionamiento. |
| `Conexion.cs` | Acceso a la base de datos. |

## Ejecución local

1. Abre [SitemaDeParqueos.sln](Desktop/Repo-Parqueo/SitemaDeParqueos/SitemaDeParqueos.sln) en Visual Studio con la carga de trabajo de desarrollo de escritorio .NET.
2. Configura una instancia local de SQL Server y la conexión de la aplicación.
3. Prepara las tablas de usuarios y parqueos que requiere el código.
4. Compila y ejecuta la solución.

Utiliza datos ficticios y una configuración local para las pruebas. Este repositorio documenta un proyecto de práctica de desarrollo de escritorio; no se presenta como un servicio en producción.
