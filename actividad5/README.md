# Guía de componentes del refugio

Abre `index.html` para ver los componentes. Para usarlos en otra página
de la misma carpeta, enlaza `style.css` dentro de `<head>`:

`<link rel="stylesheet" href="style.css">`

- **Botones:** usa `boton` junto con `boton-primario`, `boton-secundario` o `boton-peligro`.
- **Formulario:** usa `formulario-demo` en el formulario. Dentro de cada `grupo-campo`,
  coloca el `label` y su `input` o `select`. Haz coincidir el `for` del rótulo con el `id` del campo.
- **Tarjetas:** coloca cada `tarjeta-animal` dentro de `lista-animales`, como en las fichas de Luna y Milo.
- **Urgencia:** combina `etiqueta` con `urgencia-alta`, `urgencia-media` o `urgencia-baja`
  y escribe el nivel para que también se pueda identificar por su nombre.

Los colores y la tipografía se pueden cambiar en `:root`, al inicio de `style.css`.