[Proyecto.html](https://github.com/user-attachments/files/36188385/Proyecto.html)
# StudyHelp
Esta pagina te ayudara a registrar tus actividades.
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StudyHelp</title>

    <style>
        body {
            font-family: Agency FB, sans-serif;
            background-color: #5483B3;
            margin: 0;
            color: #333;
        }

        header {
            background-color: #315C9B;
            color: aliceblue;
            text-align: center;
            padding: 10px;
        }

        header h1 {
            font-size: 55px;
            margin: 0;
        }

        header p {
            font-size: 30px;
        }

        main {
            width: 95%;
            margin: 80px auto;
        }

        .contenedor {
            background-color: #79A9D1;
            text-align: center;
            padding: 30px;
            border-radius: 100px;
            margin-bottom: 80px;
            box-shadow: 0 10px 20px #C3DDF2;
        }

        h2 {
            color: #315A85;
        }

        input {
            width: 100%;
            padding: 5px;
            margin: 10px 0;
            border: 1px solid #ccc;
            border-radius: 20px;
        }

        button {
            background-color: #344E68;
            color: #789CC5;
            border: none;
            padding: 10px 10px;
            border-radius: 20px;
            cursor: pointer;
            margin: 10px;
        }

        button:hover {
            background-color: #023E8A;
        }

        .columnas {
            display: flex;
            gap: 80px;
        }

        .columna {
            background-color: #D6F0FF;
            padding: 10px;
            border-radius: 20px;
            width: 60%;
            min-height: 150px;
        }

        .tarea {
            background-color: #789CC5;
            padding: 10px;
            border-radius: 20px;
            margin: 10px 0;
            border-left: 15px solid #7B9EAA;
        }

        .tarea p {
            margin: 10px 0;
        }

        footer {
            text-align: center;
            padding: 30px;
            color: #173B8F;
        }

        @media (max-width: 650px) {
            .columnas {
                flex-direction: column;
            }

            .columna {
                width: auto;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>StudyHelp</h1>
        <p>Tu app para organizar tus actividades</p>
    </header>

    <main>

        <div class="contenedor">
            <h2>Bienvenido a StudyHelp</h2>
            <p>Organiza tus actividades y recuerda fechas de entrega.</p>
        </div>

        <div class="contenedor">
            <h2>Agregar actividades</h2>

            <form id="formulario">
                <label>Nombre de la actividad:</label>
                <input type="text" id="nombre" placeholder="Escribe tu tarea" required>

                <label>Materia:</label>
                <input type="text" id="materia" placeholder="Nombre de la materia">

                <label>  Fecha de entrega:</label>
                <input type="date" id="fecha" required>

                <button type="submit">Agregar tarea</button>
            </form>
        </div>

        <div class="contenedor">
            <h2>Mis actividades</h2>

            <p id="contador">Actividades pendientes: 0 | Terminadas: 0</p>

            <div class="columnas">

                <div class="columna">
                    <h3>📌 Actividades pendientes</h3>
                    <div id="pendientes">
                        <p>No tienes actividades pendientes.</p>
                    </div>
                </div>

                <div class="columna">
                    <h3>✓ Actividades terminadas</h3>
                    <div id="terminadas">
                        <p>Aún no hay actividades terminadas.</p>
                    </div>
                </div>

            </div>
        </div>

        <div class="contenedor">
            <h2>📅 Próximas entregas</h2>
            <div id="proximas">
                <p>No hay entregas registradas.</p>
            </div>
        </div>

    </main>

    <footer>
        <p>StudyHelp - Organiza tus actividades escolares</p>
    </footer>

    <script>
        let tareas = [];

        const formulario = document.getElementById("formulario");

        formulario.addEventListener("submit", function(evento) {
            evento.preventDefault();

            let nombre = document.getElementById("nombre").value;
            let materia = document.getElementById("materia").value;
            let fecha = document.getElementById("fecha").value;

            let tarea = {
                nombre: nombre,
                materia: materia,
                fecha: fecha,
                terminada: false
            };

            tareas.push(tarea);

            formulario.reset();

            mostrarTareas();
        });

        function mostrarTareas() {

            let pendientes = document.getElementById("pendientes");
            let terminadas = document.getElementById("terminadas");
            let proximas = document.getElementById("proximas");

            pendientes.innerHTML = "";
            terminadas.innerHTML = "";
            proximas.innerHTML = "";

            let totalPendientes = 0;
            let totalTerminadas = 0;

            tareas.forEach(function(tarea, indice) {

                let tarjeta = document.createElement("div");
                tarjeta.className = "tarea";

                tarjeta.innerHTML =
                    "<p><strong>" + tarea.nombre + "</strong></p>" +
                    "<p>Materia: " + tarea.materia + "</p>" +
                    "<p>Entrega: " + tarea.fecha + "</p>";

                let boton = document.createElement("button");

                if (tarea.terminada) {
                    boton.textContent = "Regresar a pendientes";

                    boton.onclick = function() {
                        tareas[indice].terminada = false;
                        mostrarTareas();
                    };

                    totalTerminadas++;

                    terminadas.appendChild(tarjeta);

                } else {
                    boton.textContent = "Marcar terminada";

                    boton.onclick = function() {
                        tareas[indice].terminada = true;
                        mostrarTareas();
                    };

                    totalPendientes++;

                    pendientes.appendChild(tarjeta);

                    let entrega = document.createElement("p");
                    entrega.textContent =
                        tarea.fecha + " - " + tarea.nombre;

                    proximas.appendChild(entrega);
                }

                let eliminar = document.createElement("button");
                eliminar.textContent = "Eliminar";

                eliminar.onclick = function() {
                    tareas.splice(indice, 1);
                    mostrarTareas();
                };

                tarjeta.appendChild(boton);
                tarjeta.appendChild(eliminar);

            });

            if (totalPendientes === 0) {
                pendientes.innerHTML = "<p>No tienes tareas pendientes.</p>";
            }

            if (totalTerminadas === 0) {
                terminadas.innerHTML = "<p>Aún no hay tareas terminadas.</p>";
            }

            if (totalPendientes === 0) {
                proximas.innerHTML = "<p>No hay entregas próximas.</p>";
            }

            document.getElementById("contador").textContent =
                "Tareas pendientes: " + totalPendientes +
                " | Terminadas: " + totalTerminadas;
        }

    </script>

</body>
</html>
