Guía de Instalación de WSL 2 (Subistema) en Windows
WSL 2 (Subsistema de Windows para Linux versión 2) es una implementación completa del kernel de Linux desarrollado por Microsoft que se ejecuta directamente sobre Windows, ofreciendo un rendimiento y una compatibilidad mucho mejor con las aplicaciones Linux.

Características principales de WSL 2:
Rendimiento mejorado : WSL 2 ofrece un rendimiento significativamente superior en operaciones de archivo y una compatibilidad completa con llamadas al sistema de Linux, lo que lo hace ideal para tareas exigentes como desarrollo de software, pruebas y automatización.

Integración con Windows : Puedes ejecutar herramientas y aplicaciones de línea de comandos de Linux —como bash, grep, ssh, git, etc.— directamente en Windows, sin necesidad de una máquina virtual tradicional.

Distribuciones disponibles : Puedes instalar Múltiples distribuciones de Linux desde la Microsoft Store, como Ubuntu, Debian, Fedora, Kali Linux, openSUSE y otras.

Redes : WSL 2 tiene su propia dirección IP y soporta plenamente redes, servidores web, bases de datos y otras aplicaciones que requieren conectividad de red.

Gestión de recursos : Puedes limitar el uso de CPU y memoria de WSL 2 para optimizar el rendimiento de tu sistema. Esto se hace mediante un archivo de configuración llamado .wslconfig en tu carpeta de usuario (%USERPROFILE%.wslconfig).

Acceso a archivos : Puedes acceder fácilmente a los archivos de Windows desde dentro de WSL 2 (en /mnt/c/, /mnt/d/, etc.) y viceversa, lo que facilita el trabajo híbrido entre ambos sistemas.

Requisitos Mínimos
Tener mínimo Windows 10 versión 1903 (o posterior) con Build 18362 (o posterior).
Procesador con soporte de virtualización
Mínimo 4GB de RAM (8GB recomendado)
Espacio de almacenamiento en Disco SSD o NVME mínimo 5GB