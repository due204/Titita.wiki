Titita pretende ser un programa sat multi-plataforma(GNU/Linux y Windows por el momento), súper sencillo orientado a los pequeños y medianos talleres de electrónica, con opciones básicas, bien simples, fáciles de comprender y utilizar en el día a día de las reparaciones electrónicas.

Cargamos todos los datos que nos solicita el programa, los datos con un asterisco (*) son obligatorios, los demás son opcionales.
Al terminar la carga de los datos pulsamos el botón "Guardar", los datos se guardaran en la base de datos SQLite del programa y se nos preguntara si queremos imprimir la orden de reparación o no, adicionalmente también podemos ver la orden de reparación en el navegador predeterminado de nuestro sistema operativo.

Con el botón "Buscar" podemos hacer una búsqueda por numero de orden, apellido, numero de teléfono, tipo y marca en la base de datos del programa.

Con el botón "Editar" ingresamos a la base de datos secundaria que contiene información como el estado de la reparación, costos de la reparación, precio total de la reparación, descripción de reparación y notificación al cliente. Por el momento falta terminar la notificación automática al cliente y generar algunos gráficos de balances de fin de mes con matplotlib.

Con el botón "Generar" se vuelve a generar una orden de reparación en pdf con el numero de orden que nosotros ingresemos en caso de que hayamos borrado la boleta.

Con el botón "Configurar" podemos configurar la ruta a donde guardaremos las ordenes de reparaciones en pdf, los datos de las boletas generadas en pdf como el nombre de nuestro taller, dirección, teléfonos, celular y por ultimo la visualización de la orden de reparación en el navegador. En esta sección me falta la parte de backup del programa.