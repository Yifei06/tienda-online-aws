# Tienda AWS

Aplicación web estática desarrollada en HTML, CSS y JavaScript para la creación y seguimiento de pedidos, desplegada en **Amazon S3**.

## Funcionalidades
- **Nuevo Pedido:** Formulario para introducir nombre, apellido/s, correo electrónico, producto y cantidad.
- **Listado y seguimiento de pedidos:** Visualización de pedidos en tarjetas con avance de estado interactivo al hacer clic (*En preparación* → *En camino* → *Entregado*).

## Tecnologías y despliegue en AWS
- **Frontend:** HTML5, CSS3 y JavaScript (`tienda-online-aws.html`).
- **Infraestructura:** Amazon S3 con alojamiento de sitios web estáticos habilitado y política de bucket pública de solo lectura (`s3:GetObject`).
