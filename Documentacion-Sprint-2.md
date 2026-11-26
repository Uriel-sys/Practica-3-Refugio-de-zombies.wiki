# Backlog del Sprint 2
HU-06 (Historial de acontecimientos): Estructura Evento (dia y descripcion), registrar_evento con memoria dinámica (malloc/realloc) y mostrar_historial.

HU-07 (Dar de baja a un superviviente): dar_de_baja buscando por nombre, desplazando elementos, ajustando capacidad con realloc (o liberando si n == 0) y registrando la baja en el historial.

HU-08 (Simulación de expedición): expedicion con selección en dos pasadas de superviviente con salud > 0 (sin arreglos fijos), consumo de municiones con modificar_recurso, daño a la salud, ganancia de agua/comida, probabilidad documentada de desaparición/baja y registro en historial.

HU-09 (Registrar pérdida de recursos): perder_recurso restando cantidad sin bajar de 0 y asentando la pérdida en el historial.

HU-10 (Guardado seguro de la partida): guardar_partida escribiendo tres archivos de texto (supervivientes.txt, recursos.txt, historial.txt) primero en archivos temporales y reemplazando con rename tras verificar fopen, escritura y fclose.

# Uso y propósito en el sprint
Este sprint añade la dinámica de riesgo y consecuencias del juego (expediciones, bajas y pérdidas imprevistas), mantiene una bitácora cronológica de sucesos (historial) y habilita la persistencia segura del estado del refugio en disco sin arriesgar partidas anteriores ante fallos o rutas inválidas.

#  Diagrama de flujo 
[Sprint 2-Practica 3-Diagrama de flujo.pdf](https://github.com/user-attachments/files/35476074/Sprint.2-Practica.3-Diagrama.de.flujo.pdf)

# Kanban

esta en la sección de proyectos