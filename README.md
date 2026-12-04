Talavera Dolores - tienda móvil con TDD

App Flutter de comercio electrónico para artesanías de Dolores Hidalgo, construida paso a paso con TDD (Rojo, Verde, Refactor) siguiendo el Manual paso a paso con TDD de Desarrollo Móvil Integral, UTNG (Prof. Anastacio Rodríguez García).

Funciones: catálogo con filtros, carrito persistente con cupones y envío gratis, checkout en 3 pasos con pasarela de pagos simulada, cuentas de usuario con perfil, favoritos y "Mis compras", y "Ver en tu espacio" con realidad aumentada (model_viewer_plus).

Importante: la pasarela de pagos y el servidor de cuentas son simulados. La app nunca procesa dinero real.


APK

APK de release: build/app/outputs/flutter-apk/app-release.apk

Copia lista para entregar: apk/TalaveraDolores.apk (49.9 MB)

Para generarlo de nuevo:

flutter build apk --release

Instalar: copia el .apk al teléfono, ábrelo y acepta "instalar apps de origen desconocido". "Ver en tu espacio" requiere internet (el modelo 3D se descarga por https) y, para la AR, un teléfono compatible con ARCore y la app Google Play Services for AR.


Arquitectura en capas

lib/dominio/: reglas del negocio (Dart puro, sin Flutter). dinero, producto, carrito, validadores, direccion, tarjeta, usuario, orden, excepciones, contratos, servicio_checkout, bloqueo_intentos.

lib/datos/: implementaciones en memoria, shared_preferences y secure storage. catalogo_memoria, almacenes, pasarela_simulada, auth_simulada.

lib/presentacion/vm/: catalogo_vm, carrito_vm, sesion_vm, checkout_vm (ChangeNotifier).

lib/presentacion/pantallas/: catálogo, detalle, ver_en_tu_espacio, carrito, checkout, perfil.

lib/dependencias.dart: raíz de composición (único lugar donde se eligen implementaciones).

lib/main.dart: el arranque de la app.

test/dominio_test.dart (24 pruebas)

test/servicios_test.dart (22 pruebas)

test/viewmodels_test.dart (14 pruebas)

Las dependencias apuntan siempre hacia el dominio: por eso toda la lógica se prueba en segundos, sin emulador.


Evidencia del ciclo TDD

1. Rojo: las pruebas se escriben primero y fallan.

Se escribieron las 60 pruebas de test/ antes que el código. Al correr flutter test, falla porque lib/dominio/... todavía no existe.

![](capturas/error_01_rojo_no_compila.png)


2. Error de lógica atrapado por una prueba.

Primero se programó porcentaje() de la forma "ingenua", sin redondear:

int porcentaje(int centavos, int pct) => (centavos * pct) ~/ 100;   // trunca

La prueba de borde porcentaje(9999, 10) esperaba 1000 centavos y obtuvo 999: se perdía un centavo. Este es el caso que el manual pide vigilar.

Corrección (se suma la mitad del divisor antes de dividir, solo con enteros):

int porcentaje(int centavos, int pct) => (centavos * pct + 50) ~/ 100;  // redondea

3. Refactor: limpiar sin romper nada.

flutter analyze señaló 3 avisos de estilo en ServicioCheckout (campos que se podían inicializar directo en el constructor). Se refactorizó el constructor a required this._catalogo, ... y se volvió a correr todo hasta dejar flutter analyze limpio.

4. Verde: las 60 pruebas pasan.

Las 60 pruebas del proyecto pasan tras completar el ciclo de desarrollo y correcciones (ver la sección Pruebas de escritorio).

5. Compilación del APK.

El APK de liberación se compila en modo release. La primera compilación tardó unos 71 minutos en un equipo con 8 GB de RAM: el paso de R8 (reducción de código Java) se quedó sin memoria libre y Windows tuvo que usar el disco. Las siguientes compilaciones reutilizan la caché de Gradle y son mucho más rápidas.


Qué cubren las pruebas

Dinero: formato $1,250.00, IVA incluido 16 %, redondeo al centavo.

Producto: solo se acepta modelo 3D por https:// o assets/ (nunca http://).

Carrito: máximo 10 por producto, no excede existencias y queda intacto si falla, envío gratis desde $800, cupones DOLORES10 y TALAVERA15, restaurar sin confiar en datos guardados.

Validadores: correo, contraseña (8 o más con letras y números), C.P. de 5 dígitos, teléfono de 10.

Tarjeta: algoritmo de Luhn, marcas Visa, Mastercard y Amex, vigencia, CVV, toString nunca muestra el número completo.

Pasarela: aprobada o rechazada, idempotencia (la misma clave no cobra dos veces).

Checkout: revalida precio y existencias antes de cobrar; si se rechaza no crea orden ni toca inventario.

Cuentas: sal y hash, error genérico de login, bloqueo tras 5 intentos, token en almacenamiento seguro.

ViewModels: filtros combinados, persistencia del carrito, reuso y renovación de la clave de idempotencia, doble toque ignorado.

Correr las pruebas:

flutter test


Pruebas de escritorio

Se corrieron en Visual Studio Code con el comando flutter test. Cada captura muestra el archivo de prueba abierto y, en la terminal, el nombre de cada prueba y el resultado. En total son 60 pruebas y todas pasan.

1. dominio_test.dart (24 pruebas): dinero, producto, carrito, validadores y tarjeta.

![](capturas/01_dominio_test.png)

2. servicios_test.dart (22 pruebas): pasarela de pagos simulada, checkout, bloqueo de intentos y cuentas de usuario.

![](capturas/02_servicios_test.png)

3. viewmodels_test.dart (14 pruebas): catálogo, carrito, sesión y checkout desde las pantallas.

![](capturas/03_viewmodels_test.png)

4. Todas las pruebas juntas (flutter test): 60 pruebas, todas pasan.

![](capturas/04_todas_las_pruebas.png)


Capturas de la app

Tomadas en un teléfono físico con el APK instalado.

Catálogo

![](capturas/app_01_catalogo.png)

Detalle del producto

![](capturas/app_02_detalle.png)

Ver en tu espacio (3D/AR)

![](capturas/app_03_ver_en_tu_espacio.png)

Carrito con cupón

![](capturas/app_04_carrito.png)

Checkout - dirección

![](capturas/app_05_checkout_direccion.png)

Checkout - pago

![](capturas/app_06_checkout_pago.png)

Compra confirmada

![](capturas/app_07_confirmacion.png)

Perfil y "Mis compras"

![](capturas/app_08_perfil.png)

Error: tarjeta rechazada

![](capturas/app_09_error_tarjeta_rechazada.png)

Error: login incorrecto

![](capturas/app_10_error_login.png)

Error: cuenta bloqueada

![](capturas/app_11_error_bloqueo.png)

Error: existencias insuficientes

![](capturas/app_12_error_existencias.png)


Datos para probar en la app

Pago aprobado: escribe 4242 4242 4242 4242, mes 12, año 30, CVV 123. Resultado: confirmación y orden en "Mis compras".

Tarjeta rechazada: escribe 4000 0000 0000 0002. Resultado: "Pago rechazado… No se hizo ningún cargo."

Fondos insuficientes: escribe 4000 0000 0000 9995. Resultado: "Pago rechazado: Fondos insuficientes…"

Luhn inválido: escribe 4242 4242 4242 4241. Resultado: "El número de tarjeta no es válido."

Cupón: escribe DOLORES10 o talavera15. Resultado: 10 % o 15 % de descuento.

Cupón inválido: escribe XYZ. Resultado: "Ese cupón no es válido."

Existencias: agrega 6 rebozos (solo hay 5). Resultado: "Solo quedan 5 de "Rebozo tejido"."

Bloqueo: escribe 5 contraseñas mal seguidas. Resultado: "Demasiados intentos. Intenta de nuevo en 15 minutos."


Cómo correr el proyecto

flutter pub get

flutter test

flutter run

Dependencias: model_viewer_plus, shared_preferences, flutter_secure_storage, crypto. El AndroidManifest.xml incluye el permiso INTERNET para cargar los modelos 3D.


Dónde se guarda cada dato

Carrito (id, cantidad): en shared_preferences. No es secreto; el precio se relee del catálogo.

Token de sesión: en flutter_secure_storage (Keystore). Es una llave.

Contraseña: en ningún lado (solo sal y hash en el "servidor"). Nunca se guarda.

Tarjeta completa y CVV: en ningún lado, por PCI DSS.

Últimos 4 dígitos: en la orden, como referencia segura.
