# La Paz Sí Pasa

**[lapazsipasa.com](https://lapazsipasa.com)** cuenta, con fotos, voces y videos, cómo avanza la paz en los territorios de Colombia. Es un sitio del Fondo Colombia en Paz.

Aquí se guarda todo lo que hace funcionar el sitio: su diseño, su código y sus guías.

## Qué hay en el sitio

- **Inicio:** retratos de personas de los territorios, las subcuentas del Fondo, noticias y videos.
- **[Proyectos destacados](https://lapazsipasa.com/proyectos-destacados/):** PaisSana en cifras, un mapa por regiones, relatos para escuchar y las ferias donde han estado los productores.
- **[Productores](https://lapazsipasa.com/productores/):** un catálogo para encontrar organizaciones por nombre, departamento o tipo de producto.
- **[Boletín](https://lapazsipasa.com/boletin/):** las ediciones de *Caminos de Transformación*.
- **[Historias](https://lapazsipasa.com/historias/):** cada mes, la historia de una organización productora.

## Quiero cambiar algo del sitio

Para publicar una noticia, cambiar una foto o sacar una nueva edición del boletín no necesitas tocar nada de este repositorio. Todo eso se hace en WordPress, con tu usuario, y se ve en el sitio en cuanto lo publicas.

Hay un manual para cada tipo de contenido, con imágenes que muestran qué cambia cada campo:

- Dentro de WordPress, en la caja **Ayuda** que aparece al editar.
- Aquí mismo, en la lista de abajo. Si es tu primera vez, empieza por el [manual general](apps/wp-fse/manuales/general.pdf).

| Quiero cambiar… | Manual |
|---|---|
| Las páginas Inicio y Proyectos destacados | [Páginas](apps/wp-fse/manuales/paginas.pdf) |
| Las noticias | [Noticias](apps/wp-fse/manuales/noticias.pdf) |
| Los retratos de personas | [Retratos](apps/wp-fse/manuales/retratos.pdf) |
| Los logos de las subcuentas | [Subcuentas](apps/wp-fse/manuales/subcuentas.pdf) |
| Los videos | [Videos](apps/wp-fse/manuales/videos.pdf) |
| Los relatos para escuchar | [Relatos sonoros](apps/wp-fse/manuales/relatos-sonoros.pdf) |
| Las ferias | [Ferias](apps/wp-fse/manuales/ferias.pdf) |
| El catálogo de productores | [Productores](apps/wp-fse/manuales/productores.pdf) |
| El boletín | [Boletín](apps/wp-fse/manuales/boletin.pdf) |
| La historia del mes | [Historia](apps/wp-fse/manuales/historia.pdf) |

## Algo no funciona

Escríbele al equipo técnico del sitio y cuéntale en qué página estabas, qué querías hacer y qué pasó. Una captura de pantalla ayuda mucho.

## Contraseñas

Este repositorio es público y no guarda contraseñas. Los accesos se entregan aparte, a quien los necesita. No escribas aquí contraseñas ni datos personales, tampoco en los comentarios.

Si olvidaste tu contraseña de WordPress, usa «¿Olvidaste tu contraseña?» en la [pantalla de ingreso](https://lapazsipasa.com/wp-admin/).

## Para el equipo técnico

El sitio es un WordPress con un tema propio. Lo necesario para trabajar en él está en estas guías:

- [Cómo está el proyecto](wiki/index.md): estado, estructura y decisiones.
- [Cómo instalarlo en tu computador](AGENTS.md#comandos) y [cómo trabajamos](wiki/entorno-desarrollo.md).
- [Cómo publicar cambios](wiki/despliegue-fse.md).

### Versiones

Las que usa el sitio publicado, a diciembre de 2026:

| Qué | Versión |
|---|---|
| WordPress | 7.1.5 |
| PHP (lenguaje del sitio) | 8.3 |
| MariaDB (base de datos) | 11.8 |
| Secure Custom Fields (campos de contenido) | 6.9.10 |
| The SEO Framework (buscadores) | 5.2.3 |
| WP Super Cache (velocidad) | 3.1.5 |

El diseño usa además HTML, CSS y JavaScript, que corren en el navegador. Node.js 22.23.4 solo se usa para las pruebas.

Las versiones se fijan en [`Dockerfile`](apps/wp-fse/Dockerfile) y [`compose.yaml`](apps/wp-fse/compose.yaml). Si cambian allí, hay que actualizar esta tabla.

La carpeta `apps/frontend/` es de la versión anterior del sitio. Se conserva como respaldo y ya no está en uso.
