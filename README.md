# AgendaTurnos
Portal simulado, sin datos personales. Con Git y Docker Desktop activo, puerto 8080 libre, en Bash:
```bash
git clone https://github.com/miguelvalderramaumana-bit/AgendaTurnos.git
cd AgendaTurnos
docker compose build
docker compose up -d
docker compose ps
docker stats --no-stream agendaturnos
for i in {1..30}; do curl -fsS http://localhost:8080/verificacion.html; done
docker stats --no-stream agendaturnos
sleep 20
docker stats --no-stream agendaturnos
curl -I http://localhost:8080/
curl -i http://localhost:8080/inexistente
docker logs agendaturnos
```
Abrir http://localhost:8080/ y verificar el estado. La ruta inexistente debe responder 404. Finalizar con `docker compose down`.
Actions valida cada PR y reutiliza la imagen probada para un despliegue efímero solo en push a main.
