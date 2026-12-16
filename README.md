# Demon List GD

Demonlist comunitaria de Geometry Dash con consulta en vivo a la API pública de Global Demonlist.

## Publicar con GitHub Pages

1. Abre **Settings → Pages** en este repositorio.
2. En **Build and deployment → Source**, selecciona **GitHub Actions**.
3. Abre **Actions** y comprueba que el workflow **Deploy Demon List to GitHub Pages** termine correctamente.
4. La URL pública aparecerá en **Settings → Pages**.

## Datos globales en vivo

La pestaña **Global en vivo** consulta el catálogo oficial mediante la API pública de Global Demonlist:

- **Niveles:** páginas de 50 niveles; muestra posición, creador y verificador.
- **Jugadores:** páginas de 50 jugadores; muestra puesto, país, puntos y hardest.
- **Perfiles:** al seleccionar un jugador se consultan sus récords y completions, con paginación.
- **Niveles:** al seleccionar uno se consultan sus récords registrados, con paginación.
- **Verificaciones:** el verificador y el vídeo disponible aparecen en la tabla de niveles.

El catálogo se consulta bajo demanda, no se copia completo al repositorio. Así se puede recorrer el catálogo completo sin cargar decenas de miles de perfiles y más de cien mil récords de golpe. Global Demonlist anuncia más de 55,000 usuarios, 140,000 récords y 1,800 niveles.

API y documentación:
- https://api.demonlist.org/docs
- https://demonlist.org/

## GuitarHeroStyles

El perfil comunitario conserva los dos logros que se indicaron para esta web:

- **Bloodlust — 100%**, con el vídeo aportado.
- **Shardscapes — 73%**, marcado como progreso, no completion.

Estos dos datos se identifican como aportes comunitarios y no se presentan como récords aprobados por Global Demonlist. El botón **Cargar perfil oficial de GuitarHeroStyles** intenta localizar su perfil en la API y mostrar sus datos oficiales y récords registrados.

## Puntos de la página comunitaria

La tabla comunitaria mantiene una escala experimental propia en la que Grief (#1) equivale a 1,000 puntos, usando `1000 / √posición`. No es la fórmula oficial de Global Demonlist. Los datos consultados en la pestaña Global en vivo conservan la puntuación oficial publicada por GDL.

## Limitaciones

- La consulta global es paginada en bloques de 50; no descarga los 55,000+ perfiles y 140,000+ récords de una sola vez.
- La disponibilidad de los detalles depende de los datos que exponga la API pública y de la conexión del navegador.
- Los récords comunitarios guardados desde el formulario se almacenan en `localStorage` y no se sincronizan entre dispositivos.
- Este proyecto es independiente y no está afiliado a RobTop ni a Global Demonlist.
