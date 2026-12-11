# homelab de santi

laboratorio casero para aprender administración de servidores linux,
orientado a centros de datos (aws).

## montado el 2026-12-11

- ubuntu 24.04 en virtualbox, usuario propio (santi) con sudo
- diagnóstico de red: la red funcionaba (ping ok) pero el dns no resolvía;
  arreglo temporal con resolvectl y fijo con netplan (8.8.8.8, 1.1.1.1)
- openssh server + acceso por llave ed25519 desde windows (puerto 2222)
- nginx sirviendo una página propia (puerto 8080)
- ejercicio: parar nginx, diagnosticar con systemctl/journalctl y repararlo
- docker: contenedor nginx en el puerto 8081

## comandos que uso

ping, ip a, getent hosts, systemctl, journalctl, tail -f, ssh, curl,
docker ps/logs/stop/start
