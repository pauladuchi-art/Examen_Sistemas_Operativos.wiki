# Guía de Ejecución Práctica: Examen Interciclo de Sistemas Operativos (Ubuntu Server)

Esta guía contiene el orden exacto de ejecución, todos los comandos para **Ubuntu Server (sin GUI - +2 puntos extra)**, verificaciones de éxito y soluciones inmediatas a fallos durante los 45 minutos de evaluación.

## Índice de Páginas y Orden de Ejecución
1. **[00 - Configuración Previa de la Máquina Virtual](00-Configuracion-Previa-VM)** *(Hacer ANTES de encender Ubuntu)*
2. **[01 - Identificación del Servidor y Conectividad](01-Identificacion-y-Conectividad)** *(1.0 pt)*
3. **[02 - Estructura de Archivos Linux](02-Estructura-de-Archivos)** *(1.0 pt)*
4. **[03 - Servidor SSH en Puerto Personalizado](03-Servidor-SSH)** *(1.0 pt)*
5. **[04 - Transferencia de Archivos por SCP](04-Transferencia-SCP)** *(1.0 pt)*
6. **[05 - Servidor Web Apache2](05-Servidor-Apache)** *(2.0 pts)*
7. **[06 - Servidor FTP (vsftpd) y FileZilla](06-Servidor-FTP)** *(2.0 pts)*
8. **[07 - Guía de Errores y Soluciones Rápidas](07-Posibles-Errores-y-Soluciones)**

## Recordatorios Críticos de la Rúbrica
* **Respaldos obligatorios:** Hacer copia `.bak` antes de editar archivos en **SSH, Apache y FTP** y tomar captura del comando `ls -l` que demuestre que el respaldo existe.
* **Identificación:** Cambiar el nombre del equipo (`hostname`) a `srv-apellido` y trabajar desde tu usuario personal[cite: 1].
* **Apache:** NO borrar el contenido de `/var/www/html/index.html`; solo editarlo para agregar tu `nombre_apellido`[cite: 1].
* **Informe final:** Guardar en PDF como `01SO01_EI_ApellidoNombre.pdf` en formato Springer (LaTeX para +1 punto extra) y poner título a TODAS las imágenes[cite: 1].