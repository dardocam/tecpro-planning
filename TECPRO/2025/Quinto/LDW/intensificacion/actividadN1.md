Te propongo una actividad introductoria para **5.º año – Laboratorio de Diseño Web**, pensada para trabajar progresivamente el modelo de caja (*Box Model*) y la distribución de elementos mediante *Flexbox*. No requiere conocimientos previos avanzados de CSS.

# Actividad práctica: Construimos tarjetas con CSS

**Espacio curricular:** Laboratorio de Diseño Web – 5.º año\
**Tema:** Box Model y Flexbox\
**Duración estimada:** 2 clases\
**Herramientas:** Visual Studio Code y navegador web.

## 1. Objetivos

Al finalizar la actividad, los estudiantes podrán:

- Reconocer los componentes del modelo de caja de CSS.
- Modificar el espacio interno y externo de un elemento.
- Comprender cómo funcionan `width`, `padding`, `border` y `margin`.
- Utilizar Flexbox para organizar elementos horizontal y verticalmente.
- Crear una distribución sencilla de tarjetas que se adapte al tamaño de la pantalla.

## 2. Situación problemática

Una institución desea publicar en su página web una sección con información de tres proyectos tecnológicos realizados por sus estudiantes.

Cada proyecto debe mostrarse dentro de una tarjeta con un título, una descripción y un botón.

**Nuestro desafío será construir esas tarjetas utilizando HTML y CSS, controlando sus dimensiones y organizándolas mediante Flexbox.**

## 3. Parte A: Estructura HTML

Crear una carpeta llamada `actividad-box-flex` y dentro de ella dos archivos:

- `index.html`
- `estilos.css`

Copiar el siguiente código en `index.html`:

```
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Proyectos tecnológicos</title>
    <link rel="stylesheet" href="estilos.css">
</head>
<body>

    <h1>Proyectos tecnológicos</h1>

    <main class="contenedor">

        <section class="tarjeta">
            <h2>Proyecto 1</h2>
            <p>Desarrollo de una página web institucional.</p>
            <button>Ver proyecto</button>
        </section>

        <section class="tarjeta">
            <h2>Proyecto 2</h2>
            <p>Construcción de un sistema de turnos.</p>
            <button>Ver proyecto</button>
        </section>

        <section class="tarjeta">
            <h2>Proyecto 3</h2>
            <p>Desarrollo de una aplicación móvil.</p>
            <button>Ver proyecto</button>
        </section>

    </main>

</body>
</html>
```

## 4. Parte B: Aprendemos Box Model

En `estilos.css`, escribir:

```
body {
    font-family: Arial, sans-serif;
    background-color: #eeeeee;
}

h1 {
    text-align: center;
}

.tarjeta {
    width: 220px;
    background-color: white;
    padding: 15px;
    border: 2px solid black;
    margin: 10px;
}
```

### Consigna 1: Experimentamos con el modelo de caja

Observar cómo se muestra cada tarjeta en el navegador.

Modificar los siguientes valores y observar qué sucede:

| Propiedad | Valor inicial | Modificación |
| --------- | ------------- | ------------ |
| `width`   | 220px         | 300px        |
| `padding` | 15px          | 30px         |
| `border`  | 2px           | 5px          |
| `margin`  | 10px          | 25px         |

Responder en la carpeta de trabajo:

1. ¿Qué sucede cuando aumentamos el `padding`?
2. ¿Qué diferencia existe entre `padding` y `margin`?
3. ¿Qué función cumple `border`?
4. ¿Qué espacio controla la propiedad `width`?

**Importante:** El modelo de caja está formado por cuatro componentes:

- **Content:** contenido del elemento.
- **Padding:** espacio interno entre el contenido y el borde.
- **Border:** borde del elemento.
- **Margin:** espacio externo que separa un elemento de otros.

## 5. Parte C: Organizamos las tarjetas con Flexbox

Ahora vamos a modificar el contenedor para organizar las tres tarjetas horizontalmente.

Agregar al archivo CSS:

```
.contenedor {
    display: flex;
    justify-content: center;
    align-items: stretch;
    gap: 20px;
    flex-wrap: wrap;
}
```

### Consigna 2: Experimentamos con Flexbox

Modificar una propiedad por vez y observar los resultados.

| Propiedad         | Valor para probar |
| ----------------- | ----------------- |
| `display`         | `flex`            |
| `justify-content` | `center`          |
| `justify-content` | `space-between`   |
| `justify-content` | `space-around`    |
| `align-items`     | `center`          |
| `flex-wrap`       | `nowrap`          |
| `flex-wrap`       | `wrap`            |
| `gap`             | `40px`            |

Responder:

1. ¿Qué sucede cuando aplicamos `display: flex` al contenedor?
2. ¿Qué diferencia existe entre `justify-content` y `align-items`?
3. ¿Para qué sirve `gap`?
4. ¿Qué sucede cuando utilizamos `flex-wrap: wrap` y reducimos el ancho de la ventana del navegador?

## 6. Parte D: Mejoramos el diseño

Incorporar las siguientes modificaciones:

- Cambiar el color de fondo de las tarjetas.
- Redondear sus bordes utilizando `border-radius`.
- Agregar una sombra mediante `box-shadow`.
- Cambiar el color de los botones.
- Centrar el contenido de cada tarjeta.

Ejemplo:

```
.tarjeta {
    width: 220px;
    padding: 20px;
    border: 2px solid #cccccc;
    margin: 10px;
    border-radius: 10px;
    background-color: white;
    box-shadow: 2px 2px 8px gray;
    text-align: center;
}

button {
    padding: 10px 15px;
    background-color: #2878c8;
    color: white;
    border: none;
    border-radius: 5px;
}
```

## 7. Desafío final

Agregar una cuarta tarjeta que represente un proyecto tecnológico propio.

Luego, modificar el diseño para que:

- Las tarjetas queden organizadas horizontalmente cuando haya espacio.
- Se distribuyan en varias filas cuando no haya espacio suficiente.
- Mantengan una separación uniforme.
- Cada tarjeta conserve un espacio interno adecuado.

## 8. Entrega

Presentar:

1. Archivo `index.html`.
2. Archivo `estilos.css`.
3. Captura de pantalla del resultado final.
4. Respuestas a las preguntas de las consignas 1 y 2.

## 9. Criterios de evaluación

| Criterio      | Indicador                                                                   |
| ------------- | --------------------------------------------------------------------------- |
| Box Model     | Identifica y utiliza correctamente `width`, `padding`, `border` y `margin`. |
| Flexbox       | Organiza las tarjetas utilizando `display: flex`.                           |
| Distribución  | Utiliza correctamente `justify-content`, `align-items` y `gap`.             |
| Adaptabilidad | Comprende y aplica `flex-wrap`.                                             |
| Diseño        | Presenta tarjetas ordenadas y visualmente coherentes.                       |
| Comprensión   | Puede explicar oralmente las propiedades utilizadas.                        |

**Conclusión:** El objetivo no es solamente conseguir que las tarjetas se vean bien, sino comprender cómo CSS controla el espacio que ocupa cada elemento y cómo organiza los elementos dentro de un contenedor.

