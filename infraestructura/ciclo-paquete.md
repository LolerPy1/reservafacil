# Ciclo del paquete ncdu
| Paso | Orden | Resultado |
|---|---|---|
| Estado inicial | `dpkg -s ncdu` | no instalado |
| Consulta | `apt search`, `apt show ncdu` | 1.19-0.1, universe |
| Instalación | `sudo apt install -y ncdu` | install ok installed |
| Uso | `ncdu ~/reservafacil` | 856 KiB en total |
| Eliminación | `sudo apt remove -y ncdu` | no instalado |
| Purga | `sudo apt purge -y ncdu` | no quedaba nada que purgar |
| Huérfanos | `sudo apt autoremove --dry-run` | propone libtirpc-common y libtirpc3t64; no se ejecuta |

Se eligió ncdu porque tree ya estaba instalado y el profesor no había asignado paquete.
