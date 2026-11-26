# Backlog del Sprint 
HU-11 (Recuperar la partida al iniciar): cargar_partida leyendo supervivientes.txt, recursos.txt e historial.txt con memoria dinámica; inicia vacío sin error en la primera ejecución si no existen archivos, y rechaza datos dañados o fuera de rango liberando lo reservado sin dejar estado corrupto.   

HU-12 (Eventos aleatorios): evento_aleatorio eligiendo con rand() (con srand una sola vez) entre cinco sucesos (¡Llegó un médico!, La horda atacó, Alguien robó la comida, Encontraron una mochila y ¡Se fue la luz!), registrando cada uno en el historial y manteniendo recursos no negativos tras 50 eventos seguidos.   

HU-13 (Cerrar sin fugas de memoria): liberar_refugio liberando la lista de supervivientes y el historial, dejando los punteros en NULL y asegurando que cada salida guarde y libere sin fugas bajo valgrind o -fsanitize=address.   

HU-14 (Justificar el diseño): Tabla de funciones documentando parámetros (valor, puntero o puntero const), lectura/modificación y uso de memoria o archivos, con compilación final sin advertencias y sin variables globales.   

# Uso y propósito en el sprint
Este tercer sprint completa el ciclo de vida del programa: permite retomar partidas guardadas al abrir el refugio, incorpora variabilidad y tensión mediante eventos aleatorios, garantiza un cierre limpio sin fugas de memoria y consolida la justificación técnica del diseño para la defensa final.  

# Diagrama de flujo

[Sprint 1-Practica 3-Diagrama de flujo.pdf](https://github.com/user-attachments/files/35476384/Sprint.1-Practica.3-Diagrama.de.flujo.pdf)
