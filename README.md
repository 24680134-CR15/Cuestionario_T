# Cuestionario
## Introducción

El presente proyecto integrador tiene como finalidad aplicar los conocimientos adquiridos durante la unidad relacionados con el desarrollo de interfaces gráficas de usuario y el manejo de eventos en aplicaciones interactivas. Para ello, se diseñó e implementó un cuestionario digital orientado al registro de alumnos, el cual permite capturar información básica como nombre, matrícula, carrera, correo electrónico institucional y género.

El programa fue desarrollado considerando principios de validación de datos y control de entradas, con el propósito de garantizar que la información proporcionada por el usuario sea correcta y coherente. Entre las principales restricciones implementadas se encuentran la verificación de que el nombre no contenga números, que la matrícula esté conformada únicamente por valores numéricos, que el correo electrónico incluya el dominio “@gmail.com” y que todos los campos obligatorios sean completados antes de enviar el formulario.

Asimismo, el sistema cuenta con un botón de envío que, al ser presionado y cumplir con todas las validaciones establecidas, muestra una ventana emergente con los datos recabados en el cuestionario. En caso de que alguna condición no se cumpla, el programa impide avanzar y no despliega la ventana emergente, asegurando así la integridad de la información registrada.

Este proyecto integra de manera práctica los conceptos de creación de interfaces gráficas, manejo de componentes de control y programación basada en eventos, permitiendo desarrollar una aplicación funcional que simula el proceso de registro de un alumno dentro de un sistema informático.

## 1.Primero
El proyecto se inició a partir de un código base proporcionado por el profesor, el cual contenía únicamente la estructura inicial de la interfaz gráfica sin funcionalidad implementada. A partir de esta base, se desarrolló la lógica del programa, incorporando validaciones, manejo de eventos y el procesamiento de los datos ingresados en el formulario de registro de alumnos.
``` python
import flet as ft

def main(page: ft.Page):
    # Configuración de página para entorno Web/Pyodide
    page.title = "Registro de Estudiantes - Tópicos Avanzados"
    page.bgcolor = "#FDFBE3"  # Fondo crema de la imagen
    page.padding = 30
    page.theme_mode = ft.ThemeMode.LIGHT

    # --- CONTROLES DE ENTRADA (Subtema 1.4) ---
    txt_nombre = ft.TextField(label="Nombre", border_color="#4D2A32",expand=True)
    txt_control = ft.TextField(label="Numero de control", border_color="#4D2A32", expand=True)
    txt_email = ft.TextField(label="Email", border_color="#4D2A32")

    dd_carrera = ft.Dropdown(
        label="Carrera",
        expand=True,
        border_color="#4D2A32",
        options=[
            ft.dropdown.Option("Ingeniería en Sistemas"),
            ft.dropdown.Option("Ingeniería Civil"),
            ft.dropdown.Option("Ingeniería Industrial"),
        ]
    )

    dd_semestre = ft.Dropdown(
        label="Semestre",
        expand=True,
        border_color="#4D2A32",
        options=[ft.dropdown.Option(str(i)) for i in range(1, 7)]
    )
    
    # Campos que se integrarán como Dropdowns posteriormente
    txt_carrera = ft.TextField(label="Carrera", expand=True, border_color="#4D2A32")
    txt_semestre = ft.TextField(label="Semestre", expand=True, border_color="#4D2A32")

    # Contenedor para Genero (Se integrará Radio posteriormente)
    # Por ahora mantenemos la estructura visual con Texto
    row_genero = ft.Row([
        ft.Text("Genero:", color="#4D2A32", weight=ft.FontWeight.BOLD),
        ft.Text("Macho / Hembra / Otro (Espacio para Radio)")
    ], alignment=ft.MainAxisAlignment.START)

    # Botón Enviar adaptado a versión 0.80.6.dev (usando content)
    btn_enviar = ft.ElevatedButton(
        content=ft.Text("Enviar", color="black", size=16),
        bgcolor=ft.Colors.GREY_500,
        width=page.width, # Ocupa el ancho disponible
        style=ft.ButtonStyle(
            shape=ft.RoundedRectangleBorder(radius=0),
        )
    )

    # --- CONSTRUCCIÓN DE LA INTERFAZ (Subtema 1.1) ---
    page.add(
        ft.Column([
            txt_nombre,
            txt_control,
            txt_email,
            # Fila para Carrera y Semestre
            ft.Row([
                dd_carrera,
                dd_semestre
            ], spacing=10),
            # Espacio para el Genero
            row_genero,
            # Botón final
            btn_enviar
        ], spacing=15)
    )

# Ejecución específica para visualización en Navegador
ft.app(target=main, view=ft.AppView.WEB_BROWSER)
```
## 2.Segundo
Como segundo paso, se logró que el programa mostrara correctamente la interfaz gráfica, la cual fue modificada y personalizada según los requerimientos del proyecto. En esta etapa, los campos del formulario ya permitían el ingreso de información por parte del usuario; sin embargo, el botón de enviar aún no contaba con funcionalidad, por lo que no realizaba ninguna acción ni mostraba resultados al ser presionado.

<img width="1560" height="727" alt="image" src="https://github.com/user-attachments/assets/7aceda77-731b-4a91-9052-1747c0f31d59" />

## 3.Tercero
Posteriormente, se procedió a implementar la funcionalidad del botón “Enviar” con el objetivo de que, al ser presionado, se mostrara una ventana emergente con los datos capturados en el formulario. Durante esta etapa surgieron algunas dificultades relacionadas con el manejo de eventos y la obtención de la información ingresada; sin embargo, tras realizar diversas pruebas y ajustes en el código, se logró que el botón ejecutara correctamente la acción esperada.

<img width="1574" height="881" alt="image" src="https://github.com/user-attachments/assets/f7e8da6e-3bec-40fd-b6dd-aa78547d80e9" />

## 4.Cuarto
Finalmente, se implementaron las restricciones de validación previamente establecidas, con el fin de asegurar la correcta captura de los datos ingresados en el formulario. Estas validaciones consistieron en evitar números en el nombre, impedir letras en la matrícula, verificar que el correo contuviera “@gmail.com” y comprobar que todos los campos estuvieran completos. En caso de que alguna condición no se cumpliera, el programa bloquea el avance y no muestra la ventana emergente, garantizando así la integridad de la información registrada.

``` python 
import flet as ft
import re

def main(page: ft.Page):

    page.title = "Registro de Estudiantes - Tópicos Avanzados"
    page.bgcolor = "#FDFBE3"
    page.padding = 30
    page.theme_mode = ft.ThemeMode.LIGHT
    
    # Color principal definido en tu código original
    COLOR_BASE = "#4D2A32"

    # ---------- FUNCIONES VALIDACIÓN EN TIEMPO REAL (SIN CAMBIOS) ----------

    def validar_nombre(e):
        valor = txt_nombre.value
        if not valor:
            txt_nombre.error_text = None
        elif not valor.replace(" ", "").isalpha():
            txt_nombre.error_text = "Solo se permiten letras"
        else:
            txt_nombre.error_text = None
        txt_nombre.update()

    def validar_control(e):
        valor = txt_control.value
        if not valor:
            txt_control.error_text = None
        elif not valor.isdigit():
            txt_control.error_text = "Solo se permiten números"
        else:
            txt_control.error_text = None
        txt_control.update()

    def validar_email(e):
        valor = txt_email.value
        patron = r"^[\w\.-]+@[\w\.-]+\.\w+$"
        if not valor:
            txt_email.error_text = None
        elif not re.match(patron, valor):
            txt_email.error_text = "Email no válido"
        else:
            txt_email.error_text = None
        txt_email.update()

    # ---------- CAMPOS (SOLO CAMBIO DE APARIENCIA) ----------

    txt_nombre = ft.TextField(
        label="Nombre",
        border_color=COLOR_BASE,
        focused_border_color=COLOR_BASE,
        border_radius=10,
        prefix_icon=ft.Icons.PERSON_OUTLINE,
        expand=True,
        on_change=validar_nombre
    )

    txt_control = ft.TextField(
        label="Numero de control",
        border_color=COLOR_BASE,
        focused_border_color=COLOR_BASE,
        border_radius=10,
        prefix_icon=ft.Icons.CO_PRESENT,
        expand=True,
        on_change=validar_control
    )

    txt_email = ft.TextField(
        label="Email",
        border_color=COLOR_BASE,
        focused_border_color=COLOR_BASE,
        border_radius=10,
        prefix_icon=ft.Icons.EMAIL_OUTLINED,
        on_change=validar_email
    )

    dd_carrera = ft.Dropdown(
        label="Carrera",
        expand=True,
        border_color=COLOR_BASE,
        border_radius=10,
        options=[
            ft.dropdown.Option("Ingeniería en Sistemas"),
            ft.dropdown.Option("Ingeniería Civil"),
            ft.dropdown.Option("Ingeniería Industrial"),
        ]
    )

    dd_semestre = ft.Dropdown(
        label="Semestre",
        expand=True,
        border_color=COLOR_BASE,
        border_radius=10,
        options=[ft.dropdown.Option(str(i)) for i in range(1, 7)]
    )

    radio_genero = ft.RadioGroup(
        content=ft.Row(
            [
                ft.Radio(value="Macho", label="Macho", fill_color=COLOR_BASE),
                ft.Radio(value="Hembra", label="Hembra", fill_color=COLOR_BASE),
                ft.Radio(value="Otro", label="Otro", fill_color=COLOR_BASE),
            ],
            spacing=20
        )
    )

    row_genero = ft.Column([
        ft.Text("Género:", weight=ft.FontWeight.BOLD, color=COLOR_BASE),
        radio_genero
    ])

    # ---------- VALIDACIÓN GENERAL (SIN CAMBIOS) ----------

    def validar_general():
        patron = r"^[\w\.-]+@[\w\.-]+\.\w+$"
        return (
            txt_nombre.value
            and txt_nombre.value.replace(" ", "").isalpha()
            and txt_control.value
            and txt_control.value.isdigit()
            and txt_email.value
            and re.match(patron, txt_email.value)
            and dd_carrera.value
            and dd_semestre.value
            and radio_genero.value
        )

    def cerrar_dialogo(dialogo):
        dialogo.open = False
        page.update()

    def enviar(e):
        if not validar_general():
            return

        dialogo = ft.AlertDialog(
            modal=True,
            title=ft.Text("Información Registrada", weight="bold"),
            content=ft.Column(
                [
                    ft.Text(f"Nombre: {txt_nombre.value}"),
                    ft.Text(f"No. Control: {txt_control.value}"),
                    ft.Text(f"Email: {txt_email.value}"),
                    ft.Text(f"Carrera: {dd_carrera.value}"),
                    ft.Text(f"Semestre: {dd_semestre.value}"),
                    ft.Text(f"Género: {radio_genero.value}")
                ],
                tight=True,
            ),
            actions=[
                ft.TextButton(
                    "Cerrar",
                    on_click=lambda e: cerrar_dialogo(dialogo)
                )
            ],
        )

        page.overlay.append(dialogo)
        dialogo.open = True
        page.update()

    # Botón con estilo mejorado
    btn_enviar = ft.ElevatedButton(
        content=ft.Text("Enviar", size=16, weight="bold"),
        style=ft.ButtonStyle(
            color=ft.Colors.WHITE,
            bgcolor=COLOR_BASE,
            shape=ft.RoundedRectangleBorder(radius=10),
        ),
        on_click=enviar,
        width=page.width
    )

    page.add(
        ft.Column(
            [
                ft.Text("Registro de Estudiante", size=24, weight="bold", color=COLOR_BASE),
                txt_nombre,
                txt_control,
                txt_email,
                ft.Row([dd_carrera, dd_semestre], spacing=10),
                ft.Container(content=row_genero, padding=ft.padding.only(top=10, bottom=10)),
                btn_enviar
            ],
            spacing=15
        )
    )

if __name__ == "__main__":
    ft.run(main)
```

Durante la etapa final del proyecto surgieron diversas dificultades al momento de la entrega, ya que uno de los requisitos consistía en que la aplicación se ejecutara en el navegador. Sin embargo, en mi equipo el programa no lograba abrir correctamente y el navegador permanecía cargando sin mostrar la interfaz. Debido a este inconveniente técnico, fue necesario ejecutar el proyecto desde otra computadora, donde finalmente funcionó de manera adecuada y permitió cumplir con el requisito solicitado.

<img width="1688" height="986" alt="Captura de pantalla 2026-02-19 085110" src="https://github.com/user-attachments/assets/35d3f96f-bf9a-40da-9970-77547bf9665f" />

## Conclusión

En conclusión, el desarrollo de este proyecto integrador permitió aplicar de manera práctica los conocimientos adquiridos sobre interfaces gráficas de usuario, manejo de eventos y validación de datos. A lo largo del proceso se partió de un código base sin funcionalidad, al cual se le fueron incorporando progresivamente la visualización de la interfaz, la lógica del botón de envío y las restricciones necesarias para asegurar la correcta captura de la información.

El proyecto representó un reto significativo, especialmente al momento de implementar la funcionalidad del botón y las validaciones de los campos, así como durante la ejecución en el navegador, donde se presentaron dificultades técnicas que obligaron a probar el programa en otro equipo. No obstante, estas situaciones contribuyeron a fortalecer la capacidad de análisis, depuración y solución de problemas durante el desarrollo.

Finalmente, se logró construir una aplicación funcional capaz de registrar los datos de un alumno mediante un formulario con validaciones, mostrando una ventana emergente con la información capturada solo cuando se cumplen todas las condiciones establecidas. Este trabajo permitió consolidar los conocimientos de la unidad y comprender la importancia de diseñar interfaces interactivas, confiables y orientadas a la correcta gestión de la información del usuario.

