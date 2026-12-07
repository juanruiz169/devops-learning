Semana 7 Dia 5 Desafio NEtworking
Contenido: Diseñar red pequeña con frontend/backend y reglas de acceso

Laboratorio
Tarea del plan: Diagrama y tabla de puertos.

1.	Define el direccionamiento: red 10.0.0.0/16 con tres subredes /24 — frontend 10.0.1.0/24, backend 10.0.2.0/24, db 10.0.3.0/24. Puedes cambiarlas si lo justificas.
2.	Dibuja el diagrama (Mermaid o imagen): Internet, gateway, las 3 subredes y flechas con el puerto de cada comunicación.
3.	Escribe la tabla de reglas con estas columnas y como mínimo estas filas:
origen         | destino        | puerto/proto | acción | motivo
Internet       | frontend       | 80,443/tcp   | ALLOW  | usuarios web
frontend       | backend        | 8080/tcp     | ALLOW  | llamadas a la API
backend        | db             | 5432/tcp     | ALLOW  | consultas
Tu IP (admin)  | todas          | 22/tcp       | ALLOW  | administración
cualquier otro | cualquiera     | todos        | DENY   | política por defecto
4.	Revisa tu diseño con una pregunta: ¿puede Internet llegar directo a la base de datos? Si la respuesta es sí, corrígelo.



	
1. Definir el direccionamiento IP
El ejercicio te entrega una red principal:

10.0.0.0/16

Y te pide dividirla en tres subredes /24.

Recuerda que /16 representa una red con un rango bastante amplio de direcciones IP. Dentro de ella podemos crear redes más pequeñas.

La distribución propuesta es:
Componente	Subred	Máscara	IP del servidor
Frontend	10.0.1.0/24	255.255.255.0	10.0.1.10
Backend	10.0.2.0/24	255.255.255.0	10.0.2.10
Base de datos	10.0.3.0/24	255.255.255.0	10.0.3.10

¿Por qué utilizamos esas direcciones?

Porque las tres subredes pertenecen a la red principal 10.0.0.0/16.

Por ejemplo:
- 10.0.1.10 pertenece a 10.0.1.0/24.
- 10.0.2.10 pertenece a 10.0.2.0/24.
- 10.0.3.10 pertenece a 10.0.3.0/24.
Importante: las IP terminadas en .10 son direcciones que elegimos para representar nuestros servidores. No son obligatorias.
2. Dibujar el diagrama de red
Ahora debemos representar cómo se comunican los componentes.

Antes de dibujarlo, identifica cada elemento:
- Internet: representa a los usuarios externos.
- Gateway: permite la comunicación entre la red interna y otras redes.
- Frontend: recibe las solicitudes web.
- Backend: procesa las solicitudes.
- Base de datos: almacena la información.
La comunicación debería seguir este recorrido:

Internet → Gateway → Frontend → Backend → Base de datos
Diagrama de arquitectura
Internet: Usuarios externos
	|
	|
	v
HTTP / HTTPS · TCP 80 / 443
Gateway: Entrada y salida de la red
	|
	|
	|
	v
Redirige tráfico autorizado
SUBRED FRONTEND
10.0.1.0/24
Frontend · 10.0.1.10
	|
	|
	v
TCP 8080 · API
SUBRED BACKEND
10.0.2.0/24
Backend · 10.0.2.10
	|
	|
	V
TCP 5432 · PostgreSQL
SUBRED BASE DE DATOS
10.0.3.0/24
PostgreSQL · 10.0.3.10



3. Crear la tabla de reglas del Firewall
Esta es probablemente la parte más importante del laboratorio.

Aquí debes establecer quién puede comunicarse con quién y bajo qué condiciones.

Primero, interpreta las tres reglas principales:
Origen	Destino	Puerto/protocolo	Acción	Motivo
Internet	Frontend	80, 443/TCP	ALLOW	Usuarios web
Frontend	Backend	8080/TCP	ALLOW	Llamadas a la API
Backend	DB	5432/TCP	ALLOW	Consultas

Veamos qué significa cada una.

Regla 1: Internet → Frontend

Permite que los usuarios accedan a la página web mediante HTTP o HTTPS.

Regla 2: Frontend → Backend

Permite que el frontend realice solicitudes a la aplicación backend mediante el puerto 8080.

Regla 3: Backend → DB

Permite que el backend consulte la base de datos PostgreSQL mediante el puerto 5432.
¿Qué sucede con SSH?
SSH utiliza el puerto TCP 22.

Pero no queremos que cualquier persona pueda administrar nuestros servidores.

Por eso, solamente permitiremos conexiones desde la IP del administrador.

Ejemplo:
Origen	Destino	Puerto/protocolo	Acción	Motivo
203.0.113.10	Servidores autorizados	22/TCP	ALLOW	Administración

La dirección 203.0.113.10 es ficticia y está reservada para documentación. En tu diseño puedes escribir IP_ADMIN para representar tu dirección real sin tener que publicarla.
¿Qué significa la última regla?
Cualquier otro → Cualquiera → Todos → DENY

Esta regla establece que cualquier comunicación que no haya sido autorizada debe bloquearse.

Es la aplicación del principio de mínimo acceso que estudiaste anteriormente.

Una tabla de diseño más completa podría quedar así:
Origen	Destino	Puerto/protocolo	Acción	Motivo
Internet	Frontend	80, 443/TCP	ALLOW	Usuarios web
Frontend	Backend	8080/TCP	ALLOW	Llamadas a la API
Backend	DB	5432/TCP	ALLOW	Consultas PostgreSQL
IP_ADMIN	Servidores autorizados	22/TCP	ALLOW	Administración
Internet	Backend	Todos	DENY	Evitar acceso directo
Internet	DB	Todos	DENY	Proteger información
Frontend	DB	5432/TCP	DENY	Evitar saltarse el backend
Cualquier otro	Cualquiera	Todos	DENY	Política por defecto

Una consideración importante: las reglas DENY específicas deben aplicarse correctamente según el firewall utilizado. También hay que considerar el tráfico de respuesta de conexiones autorizadas, el DNS, las actualizaciones y otros servicios necesarios. No basta con bloquear absolutamente todo sin contemplar esas dependencias.
4. Revisar la seguridad de tu diseño
El ejercicio te plantea esta pregunta:

¿Puede Internet llegar directamente a la base de datos?

La respuesta debe ser NO.

¿Por qué?

Porque la base de datos contiene información que no necesita estar disponible directamente para los usuarios externos.

El flujo correcto es:
1. El usuario accede al frontend.
2. El frontend solicita información al backend.
3. El backend consulta la base de datos.
4. El backend devuelve la información al frontend.
De esta manera, la base de datos solamente recibe conexiones desde el backend autorizado.

