# Demon List GD

Clasificación comunitaria de Geometry Dash inspirada en Global Demonlist.

## Publicar con GitHub Pages

1. Abre **Settings → Pages** en este repositorio.
2. En **Build and deployment → Source**, selecciona **GitHub Actions**.
3. Abre **Actions** y comprueba que el workflow **Deploy Demon List to GitHub Pages** termine correctamente.
4. La URL pública aparecerá en **Settings → Pages**.

## Escala de puntos

La lista usa una escala propia donde Grief, en la posición global #1, equivale a **1,000.00 puntos**.

`puntos = 1000 / √posición`

Las progresiones parciales reciben la proporción correspondiente al porcentaje. Esta es una fórmula propia; **no es la puntuación oficial de Global Demonlist**.

## GuitarHeroStyles

Se incorporó el historial de récords que aparece en su ficha pública de Global Demonlist (perfil #14126), además de sus verificaciones registradas:

- **Hardest según GDL:** Congregation (#305).
- **Bloodlust según GDL:** 90%.
- **Verificaciones registradas:** PanaSonic, Pumped Up Kicks y ElectroLux.
- **Récords publicados:** se precargaron los niveles y porcentajes que aparecen en su perfil de GDL.
- **Aportes nuevos:** Bloodlust 100% y Shardscapes 73% se muestran aparte como aportes comunitarios pendientes de cotejo. No sustituyen el Bloodlust 90% del perfil de GDL ni reciben puntos hasta ser confirmados.

Fuentes:
- https://demonlist.org/profile/14126
- https://demonlist.org/leaderboard/players

## Alcance actual y limitaciones

- Esta actualización amplía el perfil de GuitarHeroStyles; **todavía no importa automáticamente los 55,000+ usuarios, 140,000+ récords y 1,800+ niveles de Global Demonlist**.
- El ranking global completo y los perfiles de los demás jugadores se pueden consultar en Global Demonlist mediante los enlaces de la web. La sincronización automática con toda la API aún está pendiente de implementar y probar.
- La web guarda los cambios del formulario en `localStorage`; no se sincronizan entre dispositivos.
- Los récords comunitarios no se consideran verificados ni suman puntos automáticamente.
- Las posiciones y los datos públicos pueden cambiar cuando Global Demonlist actualice su lista.
