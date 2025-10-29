# tryhackme
Writeups de TryHackMe — Mariela
# [Hack FakeBank v2.2]
**Enlace:** https://tryhackme.com/room/offensivesecurityintro?path=cybersecurity101
**Fecha:** 29/10/2025
**Dificultad:** Beginner 
**Tiempo aproximado:** 15 min
**Objetivo:** Encontrar la página oculta /bank-transfer, transferir $2000 de la cuenta 2276 a la cuenta 8881 y obtener el flag


## Herramientas utilizadas

- gobuster


## Topología / IP usada
- Hostname usado en el laboratorio: fakebank.thm


## Recon / Enumeración
- Comando: `gobuster dir -u http://fakebank.thm -w wordlist.txt`
- Resultado relevante:
- /bank-transfer (Status: 200)
Observación: /bank-transfer es una página oculta de alta prioridad —  permite transferencias entre cuentas.



## Explotación
Paso a paso con comandos y salidas importantes.
- Paso 1: Enumerar directorios con `gobuster`:
- `gobuster dir -u http://10.10.X.X -w wordlists.txt`
- Resultado relevante: `/uploads` encontrado.
- Paso 2: Acceder a la página oculta
    `http://fakebank.thm/bank-transfer`
- Paso 3: Enviar la transferencia desde el navegador
- Paso 4: Comprobar el balance / obtener el mensaje


## Capturas de pantalla`.
- `screenshots/user_flag.png`
- `screenshots/ssh_access.png`



## Root / User flags
- Este room es un lab de aplicación web — la “flag” es el mensaje que aparece en la cuenta tras la transferencia.



## Aprendizajes
- Cómo usar gobuster para encontrar directorios escondidos.


## Referencias
