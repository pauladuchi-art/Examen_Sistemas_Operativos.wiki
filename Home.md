# Infraestructura de Servicios de Red en Linux (DNS, HTTPD y SSH)

**Asignatura:** Sistemas Operativos (S01) — Examen Práctico de Interciclo  
**Modalidad:** Parejas  
**Integrantes:** 
* Siorely Gualan 
* Paula Duchi 

**Entorno:** CentOS Stream 10 (`srv-gualan-duchi`) 

---

## Resumen de Cumplimiento e Infraestructura

| Componente | Servicio / Herramienta | Parámetros Clave | Estado |
| :--- | :--- | :--- | :---: |
| **Entorno Base** | CentOS Stream 10 | Hostname: `srv-gualan-duchi` / Red: Modo Puente |  Verificado |
| **Respaldos** | Directorio seguro en `root` | `/root/backups_interciclo/` (con marca de tiempo) |  Verificado |
| **Servicio 01 (DNS)** | BIND (`named`) | Zona directa: `gualan-duchi.lab` / Puerto `53` |  Verificado |
| **Servicio 02 (Web)** | Apache (`httpd`) | `[http://web.gualan-duchi.lab](http://web.gualan-duchi.lab)` (Portada + Clon Login Netflix) |  Verificado |
| **Servicio 03 (SSH/SCP)** | OpenSSH (`sshd`) | Puerto personalizado `2222` / Transferencia SCP |  Verificado |

---

## Navegación de la Documentación
* **00-Entorno-Base:** Configuración de hostname, red, salida a Internet y política de respaldos.
* **01-DNS:** Despliegue de zona directa propia (`gualan-duchi.lab`) y resolución de nombres.
* **02-HTTPD:** Servidor web Apache con portada de integrantes, logos y réplica académica de inicio de sesión estilo Netflix.
* **03-SSH:** Aseguramiento en puerto `2222`, conexión remota y transferencia bidireccional SCP por dominio.

---

## Video Demostrativo
* **[(https://drive.google.com/drive/folders/1dBREeFNtBjCm0ID9HEFKL-RXkK0RPgS-?usp=sharing)]