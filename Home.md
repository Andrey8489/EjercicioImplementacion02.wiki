Welcome to the EjercicioImplementacion02 wiki!

Edit

Protecto UML de EjercicioImplementacion01 plataforma audiovisual de streaming.

https://app.genmymodel.com/api/projects/_d6yxkPXcEe2WPKO9eknDFA/diagrams/_d6yxk_XcEe2WPKO9eknDFA/svg

Glosario

Terminos

Artista:

Plataforma: Representa la plataforma de distribución incluyendo nombre, logo, descripción y patrocinador.

Canal: Corresponde al canal de transmisión incluyendo nombre, banner, nombre del transmisor y descripción detallada. Además, también está la relación con la plataforma a la que pertenece.

Transmisor: se refiere a un transmisor con un apodo, una descripción y una lista de cuentas de redes sociales.

Flujo: representa un flujo que contiene actividades, ubicaciones y temas. Asociado a un canal específico.

Categoría: indica la categoría de taxonomía del envío por nombre, descripción e imagen.

Relaciones

Plataforma tiene una relación composición con Canal.
Channel tiene una relación de agregación con flujo, una relación de composición con la clase Streaming
Flujo tiene una relación de composición con la clase Categoría.