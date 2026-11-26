### Back log Sprint 1 
HU-00 / Base del refugio: Inicialización segura de la estructura Refugio (lista = NULL, n = 0, capacidad = 0, recursos base, historial vacío y dia_actual = 1) sin variables globales ni arreglos estáticos fijos.
HU-01 / HU-02 (Recursos): Consulta (mostrar_recursos) y modificación controlada (modificar_recurso) de agua, comida, medicamentos y municiones, rechazando salidas mayores al disponible.
HU-03 / HU-04 / HU-05 (Supervivientes): Alta validada (agregar_superviviente) con lectura segura, validación de nombre, edad (> 0), habilidad y salud (0..100), crecimiento dinámico con malloc/realloc y listado (listar_supervivientes).

### Uso y propósito en el sprint
Este primer sprint sienta las bases estructurales y de memoria dinámica del refugio. Permite arrancar un refugio limpio, administrar entradas y salidas de recursos básicos y registrar/consultar supervivientes en un arreglo dinámico que crece conforme se agregan integrantes, garantizando compilación limpia bajo gcc -Wall -Wextra.

### Diagrama de flujo
[Sprint 1-Practica 3-Diagrama de flujo.pdf](https://github.com/user-attachments/files/35475938/Sprint.1-Practica.3-Diagrama.de.flujo.pdf)

### Kanban 

Todas las tablas estan en proyectos


