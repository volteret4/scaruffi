# Historia del rock

Timeline interactivo de *A History of Rock Music 1951-2000*, de Piero Scaruffi: del rock'n'roll al post-rock, con las listas de mejores discos. Con las influencias entre géneros y escenas, y los discos y canciones que cita, con portada y vídeo.

Es una de las webs de [libros](https://volteret4.github.io/libros/).

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/scaruffi/)

## Instalación

Es una web estática, sin dependencias ni compilación.

```bash
git clone --depth 1 https://github.com/volteret4/scaruffi.git && cd scaruffi
```

```bash
python3 -m http.server 8000
```

Se abre en <http://localhost:8000>. También funciona con doble clic en `index.html`, pero así YouTube no deja reproducir los vídeos dentro de la página.

## Uso

**Versión pública:** <https://volteret4.github.io/scaruffi/>. La copia local se usa igual.

- **Timeline**: los géneros o escenas en el tiempo. El desplegable de menciones añade una fila por artista citado.
- **Mapa de influencias**: qué viene de qué.
- **Secciones**, **Discos** y **Mejores discos**: el contenido del libro y sus listas.
- **Portadas**: rejilla con todos los discos; al pulsar uno sale su ficha, con el artista, los enlaces y los vídeos.

★ marca los discos clave.
