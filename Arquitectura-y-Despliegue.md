# Arquitectura y despliegue

### Arquitectura adoptada.
Para este proyecto hemos adoptado una arquitectura de monolito en capas basada en ABP Application (Layered).
A continuación, detallamos las características principales de este enfoque:

•	Estructura unificada: El sistema funciona como un único backend desplegable. Todo el código fuente reside en un mismo repositorio y se utiliza un único pipeline para el proceso de integración y despliegue. 

•	Ausencia de microservicios: No utilizamos microservicios ni contamos con módulos que se puedan desplegar de forma independiente. Todo el sistema opera como una sola unidad. 

•	Separación lógica en capas: Aunque el despliegue es unificado, internamente el código mantiene una estricta separación lógica dividida en Presentación, Aplicación, Dominio e Infraestructura. 

•	Responsabilidades por componente:

       o	Angular: Se encarga de implementar la interfaz gráfica con la que interactúa el usuario. 

       o	HttpApi / Host: Actúa como la puerta de entrada, exponiendo nuestra API para recibir las peticiones. 

       o	Application: Es la capa encargada de orquestar y coordinar los diferentes casos de uso del sistema. 

       o	Domain: Es el corazón del software; aquí residen nuestras entidades y las reglas de negocio. 

       o	EntityFrameworkCore: Resuelve toda la capa de infraestructura ligada a la persistencia de datos en la base de datos. 


•	Ventaja principal: menor complejidad para desarrollar, probar y desplegar durante la cursada. Esto facilita las tareas de desarrollo, las pruebas y el despliegue a lo largo de la cursada. 

•	Riesgo principal: acoplamiento interno si no se respetan las responsabilidades de cada capa. Si como equipo no somos disciplinados y no respetamos las responsabilidades estrictas de cada capa, podemos llegar a terminar mezclando la lógica, dificultando el mantenimiento del sistema. 

### Diagrama de componentes.
<img width="777" height="611" alt="PUNTO 11 drawio" src="https://github.com/user-attachments/assets/3601a59f-ca7f-4cae-87be-a59374600f6f" />

[Versión editable del diagrama de componentes en draw.io](https://drive.google.com/file/d/1w0lRkQfYXtqI1fHwc_taXxcXfTtGS-K6/view?usp=sharing)


### Diagrama de despliegue conceptual.
<img width="430" height="394" alt="PUNTO 12 drawio" src="https://github.com/user-attachments/assets/51f781f8-ee8a-4937-8b96-76d9e213a2ec" />

[Versión editable del diagrama de despliegue en draw.io](https://drive.google.com/file/d/1krMzSqNoER03NSpfdD_TyUQnYznzPGJs/view?usp=sharing)