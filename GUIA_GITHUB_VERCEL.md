# Guía paso a paso: GitHub y Vercel

Esta guía sigue la sección 12 del caso. La hace un integrante desde su propia cuenta; ambos servicios tienen plan gratuito. Reemplaza **X** por el número del grupo.

## Antes de empezar

- Abre `index.html` en tu navegador, pulsa **Precargar datos del caso** y revisa que todo funcione.
- Compara el puntaje global con su Excel de la Parte 1. Con la propuesta precargada da **60,3 (amarillo)**; si el equipo escogió otros objetivos o pesos, ajústalos en **Perspectivas** hasta que coincida.
- Escribe los integrantes en la **Portada** y en el `README.md`.

## Paso A – Repositorio en GitHub

1. Un integrante crea una cuenta en github.com e invita a los demás como colaboradores (**Settings → Collaborators**).
2. Pulsa **New** para crear el repositorio:
   - Nombre: `bsc-lacteos-ribera-grupoX`
   - Visibilidad: **Public** (el caso pide repositorio público)
   - Marca **Add a README file** y pulsa **Create repository**.
3. Sube los archivos con **Add file → Upload files**. Arrastra `index.html`, `datos_mensuales_ejemplo.csv` y `README.md`, escribe el mensaje y pulsa **Commit changes**.
   - **`index.html` debe quedar en la raíz del repositorio**, no dentro de una carpeta.
   - El `README.md` que subes reemplaza al que creó GitHub.
4. Edita el README (ícono del lápiz) con el enlace de Vercel cuando lo tengan.

### Cinco commits mínimos, por etapas

El caso exige al menos cinco commits como evidencia del trabajo. Una forma natural de repartirlos:

| # | Mensaje sugerido | Qué se sube |
| --- | --- | --- |
| 1 | `Estructura inicial del aplicativo BSC` | Primera versión de `index.html` |
| 2 | `Direccionamiento y DOFA del equipo` | `index.html` con los textos ajustados por el equipo |
| 3 | `Perspectivas y cuadro de mando alineados con el Excel` | `index.html` con objetivos y pesos de la Parte 1 |
| 4 | `Series mensuales y dashboard` | `datos_mensuales_ejemplo.csv` o el CSV del equipo |
| 5 | `README con integrantes y enlace de Vercel` | `README.md` completo |

Para subir una versión nueva de un archivo, repite **Add file → Upload files** con el mismo nombre: GitHub lo reemplaza y guarda el commit.

## Paso B – Publicación en Vercel

1. Entra a vercel.com, elige el plan gratuito **Hobby** y regístrate con **Continue with GitHub**.
2. En el panel pulsa **Add New… → Project** e importa `bsc-lacteos-ribera-grupoX`. Si no aparece, pulsa **Adjust GitHub App Permissions** y dale acceso a ese repositorio.
3. En **Framework Preset** elige **Other**, deja la carpeta raíz como está y pulsa **Deploy**. No se necesita comando de compilación.
4. Vercel entrega una dirección como `https://bsc-lacteos-ribera-grupox.vercel.app`. Cada commit nuevo en GitHub se publica solo en uno o dos minutos.
5. Copia ese enlace en el `README.md` (otro commit).

## Revisión antes de entregar

- ☐ El enlace de Vercel abre en una ventana de incógnito y en un celular.
- ☐ El botón de precarga muestra los datos del caso y los resultados coinciden con el Excel.
- ☐ El dashboard, los filtros y el botón **Generar informe** funcionan.
- ☐ La consola del navegador (F12) no muestra errores.
- ☐ El README tiene el enlace de Vercel y los nombres de los integrantes.

## Si algo falla

- **Las gráficas no aparecen:** el aplicativo carga Chart.js desde Internet; revisa la conexión. En Vercel siempre hay conexión.
- **Vercel muestra 404:** `index.html` quedó dentro de una carpeta. Muévelo a la raíz del repositorio.
- **Los datos desaparecieron:** se guardan en el navegador de cada computador. Usa **Datos → Exportar JSON** e **Importar JSON** para pasarlos.
- **El informe sale cortado:** en el diálogo de impresión elige «Guardar como PDF», tamaño Carta o A4 y activa «Gráficos de fondo».
