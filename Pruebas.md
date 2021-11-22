#### PRUEBAS
| Nombre | Almacenar una canción|
|-------------------------|--------------------------------|
| Descripción | Se deberá llenar los campos correspondientes al formulario para la creación de una canción (ID, Nombre, Autor, duración, nombre de álbum). Todos los campos deben estar diligenciados en su totalidad, ya que no podrá hacer falta ninguno de estos puesto que son importantes para la generación del informe.|
| Datos entrada | Cada uno de los casos de prueba estará compuesto por la operación a realizar. En este caso, las operaciones válidas son: AGREGAR. La cual estará formada por 4 valores (Nombre, Autor, duración,  nombre de álbum).
| Datos salida |La salida estará representada por una única línea formada por cinco valores que representan las canciones y los datos ingresados por el usuario en el formulario.|
| 1. Digitar los datos correspondientes |![image](https://user-images.githubusercontent.com/80018875/142788457-2c07f243-3c11-4f33-af38-683c3d4bc4fa.png) |
| 2. Hacer click sobre el botón "Agregar" |![image](https://user-images.githubusercontent.com/80018875/142788525-f32cc244-ae37-47ad-87c5-6f4abc78c95c.png) |
| 3. Validar que los datos no estén vacíos |![image](https://user-images.githubusercontent.com/80018875/142788529-b6626f6c-560e-4602-82a1-702d2af10e65.png)|  
| 4. Validar que los datos estén digitados correctamente|![image](https://user-images.githubusercontent.com/80018875/142788546-2dceaa83-b3f6-4f11-b8fb-940e97bdb7d7.png)|
| 6. Mostrar en pantalla el mensaje de éxito|![image](https://user-images.githubusercontent.com/80018875/142788551-4f8e3fda-c53a-40ab-91e6-e6feb4d8c736.png)|




| Nombre | Actualizar canción|
|-------------------------|--------------------------------|
| Descripción | Se deberá llenar los campos en el formulario de manera automática, los cuales permitirán al usuario acceder a los datos que se deseen modificar de la canción agregada previamente|
| Datos entrada |Debe contener el nombre y los demás nuevos valores de La canción. (ID, Nombre, Autor, duración, nombre de álbum).
| Datos salida |Estos cinco valores actualizados deben imprimirse después de realizar las operaciones solicitadas en el botón actualizar|
| 1. El usuario accede a la opción de actualizar canción seleccionando en la tabla la canción a modificar |![image](https://user-images.githubusercontent.com/80018875/142789832-45352c66-9420-41c4-8ce1-bd2f3db3205e.png)|
|2. Usuario modificará los datos necesarios y dará click en la opción "ACTUALIZAR" |![image](https://user-images.githubusercontent.com/80018875/142789837-e21f3499-30d2-42d5-b2a5-a494af3aee85.png) ![image](https://user-images.githubusercontent.com/80018875/142789842-90472de3-d380-4b2b-8bd3-c0e2da7fb9ac.png)|
|3. Validar que los datos no estén vacíos|![image](https://user-images.githubusercontent.com/80018875/142789849-4e996411-2b5f-4ceb-a234-fae9f250b2b3.png)|
|4. Validar que los datos estén digitados correctamente|![image](https://user-images.githubusercontent.com/80018875/142789854-1cdc6e2d-7084-46b8-9564-d028684ff61f.png)|
|5. Persistir la información, y devolver mensaje de éxito|![image](https://user-images.githubusercontent.com/80018875/142789859-b33c8c76-fac5-4cf6-a4f4-49c13377ac9a.png)|

| Nombre | Borrar canción|
|-------------------------|--------------------------------|
| Descripción | El usuario podrá borrar todos valores que se tengan de una canción (Nombre canción, nombre del autor, duración)|
| Datos entrada |En el caso de la operación BORRAR se deben especificar todos los atributos del producto a eliminar.(ID, Nombre, Autor, duración, , nombre de álbum).
| Datos salida |En caso de BORRAR una canción que no existe (es decir, que el ID, Nombre, Autor, duración, o nombre de álbum de la canción no se encuentra en la base de datos), se debe imprimir "ERROR".|
| 1. Digitar los datos correspondientes|![image](https://user-images.githubusercontent.com/80018875/142790889-9fd73a5f-8e92-4980-8a0a-631699860ae1.png)|
|2. Hacer click sobre el botón "Borrar"|![image](https://user-images.githubusercontent.com/80018875/142790900-d4d92eeb-6950-486f-8b6b-f59ef65b5fcd.png)|
|3. Validar que los datos no estén vacíos|![image](https://user-images.githubusercontent.com/80018875/142790911-30c0cb00-3199-43ea-b241-50c298c5b811.png)|
|4. Validar que los datos estén digitados correctamente|![image](https://user-images.githubusercontent.com/80018875/142790920-ff4dce03-e337-4898-95fd-7b8d9c5e35e5.png)|
|5. Persistir la información, y devolver mensaje de éxito|![image](https://user-images.githubusercontent.com/80018875/142790928-115522db-e2ce-412a-bd33-ab5b1241bc13.png)|

| Nombre | Generar informe de una canción|
|-------------------------|--------------------------------|
| Descripción | El botón llamado 'Informes' genera una ventana emergente con los datos obtenidos al evaluar el método generar informe, Y obtendrá el nombre de la canción de mayor duración; el nombre nombre de la canción de menor duración; el promedio de tiempos de todas las canciones y el valor total del tiempo de canciones a la fecha. |
| Datos entrada |Los datos ingresados previamente y cargados en la tabla|
| Datos salida |El nombre de la canción de mayor duración; el nombre nombre de la canción de menor duración; el promedio de tiempos de todas las canciones y el valor total del tiempo de canciones a la fecha. |
| 1. Selecciona botón informes|![image](https://user-images.githubusercontent.com/80018875/142791740-7751671c-1d66-4365-a4b3-6ffdac3185ba.png)|
|2. Mostrar datos correspondientes a la selección|![image](https://user-images.githubusercontent.com/80018875/142791745-0223358f-f19a-4140-9fdf-0c134defa84a.png)|

