
***
Welcome to the M7_UF4 wiki!

<h1>Documentación</h1>

Se ha creado una API para la busqueda de datos de alquiler en la ciudad de Barcelona mediante la lectura de un archivo csv y la inclusión de este en la base de datos para que todo el que quiera acceder a esos datos los pueda hacer mediante esta API.


Mediante /api/alquilers accedemos a todos los datos del alquiler.

Mediante /api/alquilers/precios/nombre (donde pone nombre es el nombre del barrio) accedemos a la lista de precios de un barrio.

Mediante /api/alquilers/download/nombre (donde pone nombre es el nombre del barrio) nos descargamos un json con todos los datos consultados del bario.

<table style="text-align: center;">
<tr>
<td colspan="3">
Request
</td>
</tr>
<td colspan="3">
GET /api/alquilers
</td>
</tr>
<tr>
<td>
Param
</td>
<td>
Valor
</td>
<td>
Descripcion
</td>
</tr>
<tr>
<td>
-
</td>
<td>
-
</td>
<td>
Retorna todos los registros de la base de datos
</td>
</tr>
<tr>
</table>