## Curso de la UB - IA Aplicada a los Negocios -  2°Sem. 2024
Sitio web desarrollado con el modelo de IA generativa: ChatGPT. Es una landing page, de una empresa ficticia de venta de calzado "Namun Calzados", cuya Estrategia de Marketing,  Modelo de Negocio  _(Modelo Canvas)_, Manual de Marca _(Fuentes, Imágenes, Papelería, Packaging)_ y Marco Legal _(Términos y Condiciones)_ , fueron también generados utilizando éstas herramientas.
La contextualización del modelo, fue desarrollándose en varias etapas que se resumen a continuación: 
### -Desarrollo web utilizando NodeJs con frontend framework Boostrap y backend con un api rest conectado a BD Mssql Server.
### -Incorporación de un Asistente Virtual conectado via websocket.
### -Vinculación del Asistente Virtual a la api de MISTRAL.
### -Generación de la estructura de la base de datos relacional para mantener un sistema de venta de calzado, productos, pedidos, facturas, etc.
### -Scripts para completar en forma automatizada las tablas de la BD con datos ficticios.
### -Cambio de framework frontend a React (NextJs), con plantilla global de estilos, para adecuar al manual de marca.

El desarrollo fue desplegado en un equipo local, utilizando las herramientas Visual Studio Code + NodeJS + SQL Server Express 2022.


[Prompting para Landing Page - Parte 1:](https://github.com/coliveranqn/landing_agente_IA/wiki/Prompts-IA) En esta sección se encuentra el prompt utilizado para dar contexto al modelo, el cual entrega el código fuente para el desarrollo con perspectiva Fullstack, escribiendo tanto el código para el backend como el frontend y para un asistente virtual.

[Prompting landing page - Parte 2:](https://github.com/coliveranqn/landing_agente_IA/wiki/Prompt-IA-%E2%80%90-Parte-2)Se solicita el código para la integración de un asistente virtual utilizando websocket para consumir un servicio desde el servidor backend.


[Generar una estructura de sitio utilizando Boostrap - Parte 3](https://github.com/coliveranqn/landing_agente_IA/wiki/Prompt-IA-%E2%80%90-Parte-3) Se solicita al modelo que genere el archivo index.html para iniciar el frontend utilizando el framework bootstrap

[Guía implementación VSC + NodeJS - Parte 4:](https://github.com/coliveranqn/landing_agente_IA/wiki/Prompt-IA-%E2%80%90-Parte-4:) Solicitud de una guía de Implementación del código utilizando Visual Studio Code y Node JS


[Persistencia de Datos -Ms SQL Server - Parte 5:](https://github.com/coliveranqn/landing_agente_IA/wiki/Prompt-IA-%E2%80%90-Parte-5:) Se solicita al modelo una estructura de datos para mantener diferentes aspectos del negocio, obteniendo un modelo relacional, con los scripts necesarios para la creación de las tablas.

[Generar datos ficticios en la BD -Parte 6](https://github.com/coliveranqn/landing_agente_IA/wiki/Prompt-IA-%E2%80%90-Parte-6:) Se solicita al modelo generar scripts para completar las tablas con datos ficticios de productos, el modelo propone generar scripts para automatizar la tarea.

[Cambio de framework a NodeJS + NextJs - Parte 7 ](https://github.com/coliveranqn/landing_agente_IA/wiki/Prompt-IA-%E2%80%90-Parte-7) Se vuelve a reformular el prompt para solicitar al modelo que lo genere para utilizar NextJS en lugar de Boostrap. Se toma en consideración todo el código generado por el modelo y se adecúa para la interconexión entre backend, frontend y un chatbot en la landing page que funciona conectado al modelo BART de MISTRAL AI, el cual se puede visualizar y descargar de [aquí](https://github.com/coliveranqn/landing_agente_IA/tree/master).

[LandingTop](https://drive.google.com/file/d/1qET03jDr_ni8PVnr5IohYzPjSXHgH3wZ/view?usp=drive_link)
[Landing Footer](https://drive.google.com/file/d/1N_ywscUtBxJfYpM_lyldkaX2XPGJj5un/view?usp=drive_link)
