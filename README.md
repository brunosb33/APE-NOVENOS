# Evaluaciones de recuperación · Ciencias de la Computación

Cinco evaluaciones interactivas para 9° año. Cada una está en un único archivo HTML, suma 10 puntos y se corrige sola. Al terminar, el estudiante descarga su nota en PDF y la sube a la plataforma.

| # | Evaluación | Archivo |
|---|------------|---------|
| 1 | Hardware y Software | `Recuperacion_1_Hardware_y_Software.html` |
| 2 | Ciudadanía digital | `Recuperacion_2_Ciudadania_Digital.html` |
| 3 | Algoritmos | `Recuperacion_3_Algoritmos.html` |
| 4 | Placas micro:bit | `Recuperacion_4_Placas_microbit.html` |
| 5 | Ciberseguridad | `Recuperacion_5_Ciberseguridad.html` |

`index.html` es una página de inicio con los cinco enlaces.

## Publicar con GitHub Pages

1. Creá un repositorio nuevo en GitHub, por ejemplo `recuperacion-cc`.
2. Subí esta carpeta (ver los comandos más abajo).
3. En el repositorio, entrá a **Settings → Pages**.
4. En **Source**, elegí **Deploy from a branch**, rama `main` y carpeta `/ (root)`, y tocá **Save**.
5. En uno o dos minutos las páginas quedan en:
   - Inicio: `https://TU-USUARIO.github.io/recuperacion-cc/`
   - Cada evaluación: `https://TU-USUARIO.github.io/recuperacion-cc/Recuperacion_1_Hardware_y_Software.html` (y así con las demás).

## Comandos para subir

Reemplazá `TU-USUARIO` por tu usuario de GitHub:

```bash
git add .
git commit -m "Evaluaciones de recuperación"
git remote add origin https://github.com/TU-USUARIO/recuperacion-cc.git
git push -u origin main
```

## Qué no se sube

El archivo `.gitignore` deja afuera:

- `NOTAS_PROYECTO_RECUPERACION.md`, porque tiene las soluciones;
- la carpeta `.claude/` y `skills-lock.json`.
