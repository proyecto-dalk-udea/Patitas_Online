# Patitas Online

<p align="center">
  <img src="./images/Logo-PatitasOnline.jpeg" alt="Logo Patitas Online" width="250">
</p>

## Descripción del proyecto

Patitas Online es un sistema de gestión de PQRS para registrar, consultar y realizar seguimiento a las solicitudes relacionadas con la atención del Movimiento Estudiantil de Perros y Gatos (MEPEGA) de la Universidad de Antioquia.

## Integrantes del proyecto

### Equipo actual – Segunda entrega

* **Alejandra López Franco:**
*   20 años de edad, Sede Medellín, 4to semestre de Ingeniería Industrial.  
Soy una persona amable y perseverante. Me gusta aprender y asumir nuevos retos. Tengo habilidad para trabajar en equipo y adaptarme fácilmente.

* **Karina Johanna Mejía Uparela:**  
32 años de edad, Seccional Bajo Cauca, 5to semestre de Ingeniería Industrial.  
Soy una persona responsable y comprometida. Me caracterizo por mi capacidad de aprendizaje, empatía, paciencia y facilidad para trabajar en equipo.

* **Lyzt Dayana Simanca Saldarriaga:**  
19 años de edad, Seccional Bajo Cauca, 5to semestre de Ingeniería Industrial.  
Me considero una persona proactiva, disciplinada y responsable. Me gusta aprender y trabajar en equipo.

### Actualización de la conformación del equipo

Inicialmente, el proyecto estuvo conformado por cuatro integrantes. Durante la segunda etapa se presentó un cambio en la conformación del equipo, debido a la falta de participación de Daniel Zora Zuluaga en las actividades correspondientes a esta entrega.

La situación fue comunicada al docente, quien autorizó la continuidad del proyecto con las tres integrantes actuales.

Los detalles de esta novedad se encuentran documentados en el [Acta de colaboración](docs/02_Acta_Colaboracion.md). 

## Funcionalidades del sistema

- Registro de peticiones, quejas, reclamos y sugerencias (PQRS).
- Generación de números de radicado consecutivos.
- Consulta de solicitudes registradas.
- Actualización del estado de las solicitudes.
- Validación de los datos ingresados.
- Almacenamiento de información en archivos planos.
- Generación de comprobantes de registro.
- Generación de reportes y estadísticas.

## Estructura del repositorio

| Carpeta | Descripción |
|---|---|
| `src/` | Código fuente del programa desarrollado en Python. |
| `docs/` | Documentación, actas, manual de usuario y pruebas funcionales. |
| `images/` | Logo y recursos gráficos del proyecto. |
| `data/` | Archivos planos para el almacenamiento de las PQRS. |

## Tecnologías utilizadas

- Python.
- Google Colab.
- GitHub.
- Markdown.
- Archivos planos (.txt).

## Ejecución del programa

Para ejecutar Patitas Online desde Google Colab, se deben seguir los siguientes pasos:

1. Abrir un nuevo cuaderno en Google Colab.

2. Clonar el repositorio de GitHub:

```python
!git clone https://github.com/proyecto-dalk-udea/Patitas_Online.git
```

3. Ingresar a la carpeta del proyecto:

```python
%cd /content/Patitas_Online
```

4. Ejecutar el archivo principal:

```python
!python src/main.py
```

Una vez ejecutado el programa, se mostrará el menú principal de Patitas Online, permitiendo acceder a las diferentes funcionalidades del sistema.

Los registros y comprobantes generados se almacenarán en la carpeta `data/` del entorno de ejecución.

## Documentación del proyecto

- [Acta de entendimiento](docs/01_Acta_Entendimiento.md)
- [Acta de colaboración](docs/02_Acta_Colaboracion.md)
- [Acta de responsabilidad](docs/03_Acta_Responsabilidad.md)
- [Reporte de visión](docs/04_Reporte_visión.md)
- [Especificación de requisitos](docs/05_Requisitos.md)
- [Plan del proyecto](docs/06_Plan_proyecto.md)
- [Plan de versionado](docs/07_Plan_Versionado.md)
- [Manual de usuario](docs/08_Manual_Usuario.md)
- [Pruebas funcionales](docs/09_Pruebas_Funcionales.md)

## Licencia

La información sobre la licencia del proyecto se encuentra disponible en el archivo [LICENSE.md](LICENSE.md).
