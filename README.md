# Mini-Ghost - Descubridor de Directorios Web

Script en Python que emula la funcionalidad básica de Gobuster/Dirbuster para descubrir directorios y archivos ocultos en servidores web.

## Diagrama del Algoritmo

![Diagrama Mini-Ghost](https://raw.githubusercontent.com/Hoffman99/reconocimiento_red/main/mini-ghost.png)

## Características

- Realiza peticiones HTTP GET a URLs construidas con wordlist
- Detecta directorios/archivos existentes (código ≠ 404)
- Añade automáticamente `http://` si no se especifica protocolo
- Manejo básico de errores de argumentos
- Ligero y sin dependencias externas complejas

## Requisitos

```bash
pip install requests
