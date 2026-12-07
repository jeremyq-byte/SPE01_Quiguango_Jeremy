# SPE01_Quiguango_Jeremy

##Preguntas de Reflexión

## 1. ¿En qué momento exacto del reto su proceso pasó del estado Running a Asleep?
El proceso inicia en estado Running pasa a estado Asleep al entrar al while y ejecutar pause(), haciendo que el programa se suspenda hasta recibir una señal. 
## 2. ¿Qué ocurre si elimina la línea alarm(1) de dentro de la función manejadora? ¿Por qué sucede esto?
Al eliminar alarm(1), el programa contará solo un segundo e imprimira una sola vez el mensaje, luego solo esperara indefinidamente. Porque alarm(1) solo genera la señal una vez y se desactiva. 
## 3. ¿Por qué cree que es necesario declarar la variable global como volatile?
Se declara la variable como volatile porque el valor de este puede cambiar en cualquier momento, evita que el valor que se utilice sea anterior y permite que se realicen correctamente los cambios de señal. 
## 4. ¿Qué diferencia fundamental existe entre usar sleep() y usar alarm() + pause()?
La diferencia esta que sleep() simplemente detiene el programa durante un momento determinado, y las funciones alarm() + pause() permite esperar una señal. 

##Conclusión 
Con esta práctica se aprendió el funcionamiento del manejo de señales y el uso de funciones como pause() que permiten poner a un procesro en espera sin consumir recursos innecesarios. Y que mediante SIGALRM y alarm(), es posible que se ejecuten acciones cuando pasa un evento asíncrono. Y las importancias de definir varibles como volatile para que sea seguro su manejo y que puedan ser modificadas desde el programa.
