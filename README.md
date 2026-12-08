# ⚽ Ahorcado futbolero

El clásico ahorcado, pero con fútbol: adiviná jugadores, clubes, selecciones, estadios y copas de todo el mundo antes de que el muñeco quede colgado del travesaño.

**Jugalo acá:** https://TU-USUARIO.github.io/ahorcado-futbolero/

## Cómo se juega

- Elegí una categoría (Jugadores, Clubes, Selecciones, Estadios y copas o Mixto) y un nivel de dificultad.
- Tocá las letras en pantalla o escribilas con el teclado.
- Cada error patea una pelota y arma una parte del muñeco. Si se te acaban las vidas o el tiempo, te toca la roja.
- Si adivinás, hay gol, confeti y puntos. El récord se guarda en tu navegador.

## Niveles

| Nivel | Errores | Tiempo por palabra | Pista | Puntos | Palabras |
|---|---|---|---|---|---|
| Fácil | 6 | sin reloj | −5 | ×1 | conocidas |
| Medio | 5 | 90 s | −10 | ×1,5 | mezcladas |
| Difícil | 4 | 60 s | −15 | ×2 | difíciles |
| Leyenda | 3 | 40 s | sin pista | ×3 | difíciles, categoría oculta en Mixto |

## Cómo publicarlo en GitHub Pages

Es un solo archivo (`index.html`), sin instalar nada ni compilar.

1. Creá un repositorio nuevo en GitHub, por ejemplo `ahorcado-futbolero`, y dejalo **público**.
2. Subí `index.html`, `README.md` y `LICENSE` (botón **Add file → Upload files**) y hacé el commit.
3. Entrá a **Settings → Pages**. En **Source** elegí **Deploy from a branch**, rama `main` y carpeta `/ (root)`, y guardá.
4. Esperá uno o dos minutos. El enlace aparece arriba en esa misma pantalla y tiene la forma `https://TU-USUARIO.github.io/ahorcado-futbolero/`.
5. Reemplazá `TU-USUARIO` en este README por tu usuario real y compartí el enlace.

Con la terminal sería:

```bash
git init
git add .
git commit -m "Ahorcado futbolero"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/ahorcado-futbolero.git
git push -u origin main
```

## Cómo agregar palabras

Las palabras están en el script de `index.html`, en cuatro objetos:

- `DATA` y `MB`: palabras conocidas (Fácil y Medio).
- `HARD` y `MH`: palabras difíciles (Medio, Difícil y Leyenda).

Cada categoría tiene una línea por palabra con el formato `Nombre|pista`:

```
Lionel Messi|El 10 campeón del mundo en Qatar 2022
```

Reglas para que la palabra se pueda adivinar:

- Usá solo letras y espacios. No pongas guiones, apóstrofes, puntos ni números (escribí `Newells Old Boys` y `Colo Colo`).
- Las tildes y la ñ están permitidas. El jugador las escribe sin tilde.
- Evitá letras que no se separan en base y tilde, como Ø, Đ, Ł o ß.

## Licencia

MIT. Antes de publicar, cambiá `Tu nombre` en el archivo `LICENSE` por el tuyo.
