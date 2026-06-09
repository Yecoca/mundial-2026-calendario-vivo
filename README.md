# Mundial FIFA 2026 · Calendario Vivo

Herramienta interactiva de simulación para el **Mundial FIFA 2026**, diseñada para recorrer el torneo completo desde la fase de grupos hasta la final, con marcadores editables, clasificación dinámica, mejores terceros, llaves de eliminación directa, penales, sedes, estadios, banderas y campeón proyectado.

**Creación, concepto y diseño:** Yesid Correa Cano.

---

## Descripción

Este proyecto es una aplicación web estática desarrollada en un único archivo HTML, pensada para simular el Mundial FIFA 2026 bajo el formato de **48 selecciones, 12 grupos y 104 partidos**.

La herramienta permite ingresar resultados partido a partido, calcular automáticamente las tablas de grupo, ordenar clasificados, identificar los 8 mejores terceros, proyectar los cruces de dieciseisavos de final y avanzar la ruta completa hasta la final.

El diseño busca una experiencia visual editorial, deportiva y premium, con estética oscura, detalles dorados, banderas, fotografías de estadios y una interfaz tipo bracket para la segunda fase.

---

## Funcionalidades principales

- Calendario completo del Mundial FIFA 2026.
- Fase de grupos con 12 grupos de 4 selecciones.
- 72 partidos de fase de grupos.
- Segunda fase completa con 32 partidos.
- Cálculo automático de tablas por grupo.
- Clasificación de los dos primeros de cada grupo.
- Ranking dinámico de los 8 mejores terceros.
- Cruces de dieciseisavos con nomenclatura oficial de clasificación.
- Llaves interactivas hasta la final.
- Partido por el tercer puesto.
- Marcadores editables.
- Campos de penales activados cuando corresponde.
- Banderas visibles en selecciones, grupos y cruces.
- Fotografías de estadios.
- Zoom interactivo sobre imágenes de estadios.
- Selector de zona horaria.
- Buscador por selección, ciudad o estadio.
- Guardado local en el navegador.
- Botón de reset.
- Exportación de resultados en JSON.
- Navegación rápida entre campos con TAB o Enter.
- Ajustes de experiencia para vista móvil.

---

## Lógica de clasificación

### Fase de grupos

Cada grupo se calcula con el sistema tradicional:

- Victoria: 3 puntos.
- Empate: 1 punto.
- Derrota: 0 puntos.

### Criterios de desempate implementados

La tabla de posiciones utiliza los siguientes criterios en orden:

1. Mayor cantidad de puntos.
2. Mejor diferencia de gol.
3. Mayor cantidad de goles a favor.
4. Criterios de enfrentamiento directo entre equipos empatados:
   - puntos en enfrentamientos directos,
   - diferencia de gol en enfrentamientos directos,
   - goles a favor en enfrentamientos directos.
5. Fair Play, preparado para futura extensión.
6. Orden alfabético como último recurso digital estable.

---

## Mejores terceros

El torneo clasifica a:

- los 2 primeros de cada grupo;
- los 8 mejores terceros.

La tabla de mejores terceros muestra selecciones reales únicamente cuando las 48 selecciones tienen al menos un partido jugado o simulado. Antes de ese punto, se mantiene la nomenclatura de cruces para evitar clasificaciones prematuras.

---

## Segunda fase

La fase final incluye:

- Dieciseisavos de final.
- Octavos de final.
- Cuartos de final.
- Semifinales.
- Tercer puesto.
- Final.

Los cruces se actualizan dinámicamente según los resultados ingresados. En caso de empate en partidos de eliminación directa, se activan los campos de penales para determinar el ganador.

---

## Estructura del proyecto

El proyecto está contenido en un solo archivo:

```text
index.html
```

Para publicar en GitHub Pages, se recomienda renombrar el HTML final del proyecto como:

```text
index.html
```

Estructura sugerida del repositorio:

```text
mundial-2026-calendario-vivo/
│
├── index.html
├── README.md
└── assets/              # Opcional, solo si luego separas imágenes o estilos
```

Actualmente, la herramienta puede funcionar como archivo único sin dependencias locales adicionales.

---

## Uso local

1. Descarga el archivo HTML final.
2. Renómbralo como `index.html`.
3. Abre el archivo directamente en tu navegador.
4. Ingresa marcadores en la fase de grupos.
5. Revisa las tablas, mejores terceros y cruces.
6. Avanza la simulación hasta la final.

---

## Publicación en GitHub Pages

### Opción recomendada

1. Crea un repositorio en GitHub.
2. Sube el archivo `index.html`.
3. Sube también este archivo `README.md`.
4. En GitHub, entra a:

```text
Settings → Pages
```

5. En **Build and deployment**, selecciona:

```text
Deploy from a branch
```

6. Selecciona la rama principal:

```text
main / root
```

7. Guarda los cambios.
8. GitHub generará una URL pública para la herramienta.

La URL quedará con una estructura similar a:

```text
https://usuario.github.io/nombre-del-repositorio/
```

---

## Recomendaciones para GitHub Pages

Para evitar errores:

- El archivo principal debe llamarse `index.html`.
- No uses espacios ni caracteres especiales en el nombre del repositorio.
- Si separas imágenes en una carpeta `assets`, revisa que las rutas sean relativas.
- Prueba siempre la herramienta en escritorio y móvil después del despliegue.
- Usa commits claros cuando hagas cambios.

Ejemplo de commit:

```text
feat: publica simulador interactivo Mundial FIFA 2026
```

---

## Compatibilidad

La herramienta está pensada para navegadores modernos:

- Google Chrome.
- Microsoft Edge.
- Safari.
- Firefox.

También incluye ajustes para móviles, aunque la experiencia óptima se obtiene en pantallas medianas o grandes por la naturaleza visual del bracket.

---

## Datos y contenido

La herramienta incluye:

- calendario de partidos;
- sedes;
- estadios;
- horarios;
- banderas;
- cruces de fase final;
- lógica de clasificación;
- imágenes integradas en el archivo HTML.

Los horarios pueden visualizarse según la zona horaria seleccionada en la interfaz.

---

## Guardado de datos

La herramienta utiliza almacenamiento local del navegador para conservar los marcadores ingresados.

Esto significa que:

- los datos quedan guardados en el navegador del usuario;
- no se envían datos a servidores externos;
- si se limpia el caché o almacenamiento del navegador, los datos pueden perderse;
- cada navegador o dispositivo tendrá su propia simulación.

---

## Exportación JSON

El botón **Exportar JSON** permite descargar los marcadores y resultados simulados en formato JSON.

Esto es útil para:

- guardar escenarios;
- comparar simulaciones;
- documentar predicciones;
- reutilizar datos en futuras versiones.

---

## Estado del proyecto

Versión actual: **v57 · Hero con tablero a la izquierda y optimización móvil previa**.

La herramienta ya cuenta con una estructura funcional completa y una estética consolidada.

---

## Posibles mejoras futuras

Algunas extensiones posibles:

- Importar simulaciones desde JSON.
- Crear perfiles de predicción.
- Agregar probabilidades por partido.
- Incorporar modelo Monte Carlo.
- Agregar ratings Elo por selección.
- Incluir módulo de tarjetas y Fair Play.
- Agregar exportación a PDF.
- Crear una versión PWA instalable en celular.
- Separar código en HTML, CSS y JavaScript.
- Crear una versión React o Next.js.
- Agregar dashboard estadístico del torneo.

---

## Créditos

**Herramienta interactiva de simulación · Mundial FIFA 2026**  
Formato 48 selecciones, 12 grupos, 8 mejores terceros y ruta completa hasta la final.

**Creación, concepto y diseño:** Yesid Correa Cano.

---

## Licencia

Proyecto de autoría conceptual y diseño propio.  
El uso, modificación o distribución debe conservar el crédito de creación:

```text
Creación, concepto y diseño: Yesid Correa Cano.
```
