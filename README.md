<img width="673" height="311" alt="Captura de pantalla 2026-11-26 a las 22 34 47" src="https://github.com/user-attachments/assets/35d8541a-8d45-4675-8e21-93627ef2fa3d" />

# Prácticas 1, 2 y 3 — Tema 4 (SQL)

Entrega de los ejercicios correspondientes a las prácticas 1, 2 y 3 del tema 4 de SQL, organizada por carpetas para mantener todo claro y ordenado.

## Estructura del repositorio

```text
proyecto-sql/
├── .gitignore          # Excluye archivos temporales, cachés o bases de datos no deseadas
├── .vscode/            # Configuración local de VS Code (oculto en Mac; visible con Cmd + Shift + .)
├── README.md           # Documentación general de la entrega
├── data/               # Bases de datos de los ejercicios (principalmente Parazoo y Moviebig)
│   ├── crash.db
│   ├── moviebig.db
│   ├── parazoo.db copia
│   └── world.db
├── documento/          # Documentación o notas auxiliares de apoyo
├── Practica1/
│   ├── .vscode/        # Configuración local de la práctica
│   └── src/            # Scripts SQL con los ejercicios de la Práctica 1
├── Practica2/
│   ├── .vscode/        # Configuración local de la práctica
│   └── src/            # Scripts SQL con los ejercicios de la Práctica 2
└── Practica3/          # Ejercicios y código SQL de la Práctica 3

```

## Organización y bases de datos

* **Carpetas de prácticas (`Practica1`, `Practica2`, `Practica3`):** cada práctica agrupa sus respectivos ejercicios y el código SQL correspondiente (en `src/` dentro de `Practica1` y `Practica2`, y dentro de `Practica3`).
* **Bases de datos (`data/`):** reúne las distintas bases de datos empleadas en los ejercicios del tema, aunque el trabajo principal de estas prácticas se ha centrado en **Parazoo** (`parazoo.db copia`) y **Moviebig** (`moviebig.db`).
* **Archivos ocultos en macOS:** elementos como `.gitignore` o las carpetas `.vscode` empiezan por punto y permanecen ocultos por defecto en Finder; pueden mostrarse u ocultarse en cualquier momento pulsando `Command + Shift + .` (punto).

## Ejecución

Los scripts `.sql` están preparados para ejecutarse sobre las bases de datos ubicadas en `data/` (en especial `parazoo.db copia` y `moviebig.db`) utilizando un gestor o extensión compatible con SQLite en VS Code.

## Resumen de la entrega

| Apartado | Contenido principal | Notas |
| --- | --- | --- |
| **Práctica 1** | Ejercicios de SQL de la práctica 1 (`Practica1/src/`) | Código estructurado por ejercicio |
| **Práctica 2** | Ejercicios de SQL de la práctica 2 (`Practica2/src/`) | Código estructurado por ejercicio |
| **Práctica 3** | Ejercicios de SQL de la práctica 3 (`Practica3/`) | Código estructurado por ejercicio |
| **Datos (`data/`)** | Bases de datos del tema (`parazoo.db copia`, `moviebig.db`, etc.) | Revisar `.gitignore` si se excluye algún archivo |

