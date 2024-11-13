## Correctness
* Reemplazar etiqueta _fragment _por _FragmentContainerView _: A diferencia de la etiqueta _fragment_, _FragmentContainerView _utiliza una FragmentTransaction normal en segundo plano para agregar el fragmento inicial, lo que permite más operaciones FragmentTransaction en _FragmentContainerView _y proporciona una temporización consistente para los eventos del ciclo de vida.


**Antes:**
 
![image](https://github.com/user-attachments/assets/dad93f7b-4352-4a4c-9dc5-c543d449d64b)

**Después:** 

![image](https://github.com/user-attachments/assets/3e046093-4896-4ffb-b3e6-81995d07a4b7)

## Performance 
* 