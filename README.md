# config-server

Servidor de configuración centralizada (Spring Cloud Config, perfil `native`).
La configuración de cada microservicio está en `src/main/resources/configurations/`:

| Archivo | Aplica a |
|---|---|
| `application.yml` | Todos los microservicios (Eureka, actuator, logging) |
| `<servicio>.yml` | Un microservicio en particular (puerto, base de datos, rutas) |

```bash
mvn spring-boot:run   # puerto 8888
```
Verificar: `http://localhost:8888/customer-service/default`
