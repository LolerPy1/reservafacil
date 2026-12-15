# ReservaFácil
Empresa: NubeLocal S.L. (ficticia). Infraestructura Linux de la UD3, actividad A1.

## Entorno
Ubuntu Server 24.04 LTS en VirtualBox (VM "Ubuntu Server": 10 vCPU, 8 GB de RAM, 25 GB de disco, NAT).

## Documentación
[Wiki técnica](docs/index.md) e [incidencias](incidencias/registro-incidencias.md).

## Cómo repetir las pruebas
1. Arrancar la VM e iniciar sesión.
2. `whoami`, `uname -r`, `free -h`, `df -h /`
3. `ip route`, `getent hosts archive.ubuntu.com`, `sudo apt update`
4. `grep -c ' install ' infraestructura/registros/dpkg.log`
5. `java -version`, `git --version`, `systemctl status systemd-journald --no-pager`

## Estado y limitaciones
Repositorio privado: https://github.com/LolerPy1/reservafacil

Pendiente: invitar al profesor como colaborador.
