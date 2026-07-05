 Actividad 3 - Modal Reutilizable JS

Portada

Nombre: Litzi Teresa Gonzalez Cruz
Escuela: Instituto Tecnológico Oaxaca
Materia:Programación Web
Componente: Modal Reutilizable JS

 ¿Qué problema resuelve?

Este componente resuelve el problema de mostrar mensajes importantes y críticos al usuario mediante una ventana modal interactiva centrada en la pantalla. 

En lugar de usar alertas nativas del navegador que interrumpen la experiencia o pequeñas notificaciones que pasan desapercibidas, este componente bloquea el fondo de la pantalla con una capa oscura translúcida, obligando al usuario a interactuar con el mensaje (ya sea de información, advertencia o éxito) y cerrarlo conscientemente mediante un botón personalizado.

Instalación

Para utilizar este componente en cualquier proyecto web, se deben enlazar los archivos de estilos CSS y la lógica de JavaScript dentro de tu estructura HTML:

```html
<link rel="stylesheet" href="css/componente.css">
<script src="js/componente.js"></script>

Uso de ejemplos del codigo
Modal informativo
<button class="btn btn-primary" onclick="mostrarModal('Información', 'Este es un modal informativo reutilizable.', 'Entendido')">
    Abrir modal informativo
</button>
Modal de advertencias 
<button class="btn btn-primary" onclick="mostrarModal('Advertencia', 'Debes revisar los datos antes de continuar.', 'Revisar')">
    Abrir modal de advertencia
</button>
Modal exitosa
<button class="btn btn-primary" onclick="mostrarModal('Éxito', 'La operación se realizó correctamente.', 'Aceptar')">
    Abrir modal de éxito
</button>
 Capturas de pantalla

Aquí se muestra el funcionamiento de la interfaz principal y el comportamiento de cada ventana modal en acción:

1. Interfaz Principal del Proyecto
Alineación central de la librería visual con sus tres botones activos.
[Interfaz Principal](img/Imagen.png)

2. Modal Informativo en Funcionamiento
Ventana emergente que se activa al dar clic en el primer botón.
[Modal Informativo](img/Imagen1.png)

 3. Modal de Advertencia en Funcionamiento
Ventana de alerta con mensaje de revisión y botón personalizado.
[Modal de Advertencia](img/Imagen2.png)

4. Modal de Éxito en Funcionamiento
Ventana de confirmación que notifica que la operación fue correcta.
[Modal de Éxito](img/Imagen3.png)

 5. Estructura de Carpetas y Consola Limpia
Evidencia de la organización del código y el correcto enlazado sin errores.
[Estructura y Consola](img/Imagen4.png)