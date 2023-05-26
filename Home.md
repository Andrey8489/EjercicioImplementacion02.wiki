Welcome to the EjercicioImplementacion02 wiki!

Edit

Protecto UML de EjercicioImplementacion01 plataforma audiovisual de streaming.

https://app.genmymodel.com/api/projects/_d6yxkPXcEe2WPKO9eknDFA/diagrams/_d6yxk_XcEe2WPKO9eknDFA/svg

Glosario

Terminos

Streamer: Representa los artitas del contenido del video o streamer incluyendo nombre, descripción, redes solciales

Plataforma: Representa la plataforma de distribución incluyendo nombre, logo, descripción y patrocinador.

Canal: Corresponde al canal de transmisión incluyendo nombre, banner, nombre del transmisor y descripción detallada. Además, también está la relación con la plataforma a la que pertenece.

Stream: se refiere a un transmisor con un nombreDelStream, streamer, canal, descripciondelStream, plataforma, categoria.

Flujo: representa un flujo que contiene actividades, ubicaciones y temas. Asociado a un canal específico.

Categoría: indica la categoría de taxonomía del envío por genero, descripción.


Relaciones

Plataforma tiene una relación composición con Canal.
Canal tiene una relación de agregación con flujo, una relación de composición con la clase Streaming
Flujo tiene una relación de composición con la clase Categoría.
Streamer tiene una realción de agregación con canal.
Stream tiene una relacio de composición con categoria y cuneta con una relacion de agregación con streamer y canal.
Categoria tiene una relacio de agregación con flujo y una de composición con canal.
