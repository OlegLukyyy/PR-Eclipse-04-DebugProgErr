# PR-Eclipse-04-DebugProgErr

## errores encontrados

1.  Error en while
   - El bucle usaba la condición contador <= numAlumnos, lo que hacía que se pidiera una nota más de las necesarias.  
   - Detectado al observar en la vista Variables que contador llegaba a ser igual a numAlumnos, y el programa seguía pidiendo otra nota.

2. Error en de notas  
   - El programa aceptaba valores fuera del rango, sumándolos igualmente.  
   - Detectado al introducir una nota inválida. el valor se acumulaba en suma


---

## Cómo los detecté

- Depuración 
  - En la línea de lectura de nota sc.nextDouble().
  - En el cálculo de la media double media = suma / numAlumnos;.

---

## Cambios 

1. Cambié la condición del bucle principal:
   do while