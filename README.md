# Tiempo Muerto

Planificador de estudio para deportistas de élite. Pintas tu semana real —entrenos con su
intensidad, clases, competición, viajes, comida y recuperación— y reparte las horas de estudio
por los huecos que quedan, poniendo lo exigente donde la cabeza rinde.

## Qué hace

- **Bloques de 30 minutos**, de la hora a la que te levantas a la que te acuestas.
- **Tres niveles de aprovechamiento**: hueco libre → materia nueva; viaje → repaso;
  comida, camilla y rodaje suave → audio.
- **Intensidad de entreno**: tras sesión suave o media aprovecha las 2 h siguientes;
  tras sesión dura solo pone repaso ligero.
- **Siesta automática** en días de carga alta, dentro del bajón postcomida.
- **Corte de sueño**: no planifica nada a partir de tu hora de acostarte.
- **Clases perdidas por competir**: marcas el día que estás fuera, esas clases dejan de
  contar, el hueco se libera y sus horas se suman a la asignatura para recuperarlas.

## Publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (público, o privado si tienes plan de pago).
2. Sube el contenido de esta carpeta a la raíz del repositorio:

   ```bash
   git init
   git add .
   git commit -m "Tiempo Muerto"
   git branch -M main
   git remote add origin https://github.com/USUARIO/REPO.git
   git push -u origin main
   ```

3. En el repositorio: **Settings → Pages → Build and deployment**.
   En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guarda.
4. En un minuto estará en `https://USUARIO.github.io/REPO/`.

## En el móvil

Abre esa dirección en el móvil y añádela a la pantalla de inicio
(Safari: Compartir → Añadir a pantalla de inicio; Chrome: menú → Instalar aplicación).
Se abre a pantalla completa, con su icono, y **funciona sin conexión** —útil en
desplazamientos de competición— gracias a `sw.js`.

## Dónde se guardan los datos

En el navegador de cada aparato (`localStorage`). **No se sincronizan solos** entre el
ordenador y el móvil.

Para pasarlos de uno a otro usa el botón **Datos** de arriba a la derecha: copia el texto
en un aparato, ábrelo en el otro, pégalo y pulsa *Cargar lo pegado*.

> Conviene hacerlo de vez en cuando como copia de seguridad: si borras los datos de
> navegación del sitio, se va tu semana.

## Actualizar la página

Si cambias `index.html`, sube también el número de versión en la primera línea de `sw.js`
(`tiempo-muerto-v1` → `tiempo-muerto-v2`). Si no, los móviles que ya la tengan instalada
pueden seguir viendo la versión antigua guardada en caché.

## Ficheros

| Fichero | Para qué |
|---|---|
| `index.html` | La aplicación entera: estructura, estilos y lógica en un solo fichero. Sin dependencias ni compilación. |
| `manifest.webmanifest` | Nombre, colores e iconos al instalarla en el móvil. |
| `sw.js` | Service worker: hace que funcione sin conexión. |
| `icons/` | Iconos de la aplicación (192, 512, maskable y Apple). |
| `.nojekyll` | Evita que GitHub Pages procese el sitio con Jekyll. |

## Aviso

Las reglas del planificador salen de literatura publicada sobre ventana cognitiva
post-ejercicio, fatiga mental por carga de entrenamiento, ritmo circadiano, efecto de
espaciado y consolidación durante el sueño. Son heurísticas generales, no una pauta
individual: ajústalas a lo que te funcione y a lo que te diga tu cuerpo técnico.
