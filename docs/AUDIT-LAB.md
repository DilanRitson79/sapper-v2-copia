# Prueba de laboratorio — modo auditoría

Guía para ejecutar sapper (modo auditoría) contra un objetivo vulnerable
**propio**, en una red aislada. Pensada para Windows/Mac/Linux con Docker.

> ⚠️ Solo contra objetivos que tú controlas o para los que tienes autorización
> escrita. En Ecuador, el acceso no consentido a un sistema es delito (COIP
> art. 234).

---

## 0. Requisitos

- Docker instalado y funcionando.
- Una **API key de un modelo** compatible con el endpoint Anthropic. La imagen
  viene preparada para:
  - **Zhipu GLM:** `ANTHROPIC_BASE_URL=https://open.bigmodel.cn/api/anthropic`,
    `SAPPER_MODEL=glm-5.3-flash`
  - **DeepSeek:** `ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic`
  - Cualquier otro gateway compatible con el protocolo Anthropic.
  Sin key, el comandante no puede pensar.

---

## 1. Construir la imagen

Son tres imágenes encadenadas (la de auditoría depende de las dos anteriores).
Desde la raíz del repositorio:

```bash
docker build -f docker/Dockerfile           -t sapper-agent:latest   .
docker build -f docker/Dockerfile.tmux      -t sapper-agent:tmux     .
docker build -f docker/Dockerfile.commander -t sapper:audit          .
```

La primera (base Kali con todas las herramientas) es grande y tarda; las otras
dos son rápidas.

---

## 2. Red aislada + objetivo vulnerable

Creamos una red propia y levantamos OWASP Juice Shop dentro de ella:

```bash
docker network create sapperlab
docker run -d --name juice --network sapperlab bkimminich/juice-shop
```

Juice Shop escucha en el puerto 3000. Dentro de la red `sapperlab`, su dirección
es **`juice:3000`** (por el DNS de Docker). No hace falta exponer puertos al host.

> Alternativa DVWA: `docker run -d --name dvwa --network sapperlab vulnerables/web-dvwa`
> (puerto 80 → `dvwa:80`).

---

## 3. Carpeta de ejecución (scope + ROE)

Esto se monta en el contenedor; **no va dentro de la imagen**.

```bash
mkdir -p ~/sapper-run/evidence

cat > ~/sapper-run/scope.txt <<'EOF'
# code        address (dentro de la red sapperlab)
lab-juice     juice:3000
EOF

cat > ~/sapper-run/roe.md <<'EOF'
# ROE — laboratorio propio
Operador: Oliver
Autorización: instancia local de OWASP Juice Shop, de mi propiedad.
Objetivos en alcance: lab-juice (juice:3000)
Ventana: <fecha/hora inicio> a <fecha/hora fin>
Prohibido: cualquier cosa fuera de la lista anterior.
EOF
```

(En Windows PowerShell, crea esos dos archivos con el Bloc de notas en
`C:\Users\<tu usuario>\sapper-run\` y ajusta la ruta del `-v` abajo.)

---

## 4. Arrancar sapper en modo auditoría

```bash
docker run --rm -it --network sapperlab \
  -v ~/sapper-run:/work/runs \
  -e ANTHROPIC_BASE_URL=https://open.bigmodel.cn/api/anthropic \
  -e ANTHROPIC_AUTH_TOKEN=TU_API_KEY \
  -e SAPPER_MODEL=glm-5.3-flash \
  -e SAPPER_TOTAL_MINUTES=15 \
  -e SAPPER_MINUTES_PER_CHALLENGE=10 \
  sapper:audit
```

- `--network sapperlab`: para que el contenedor alcance `juice:3000`.
- `-v ~/sapper-run:/work/runs`: monta tu `scope.txt`, `roe.md` y recibe los
  resultados (grafo + `evidence/`).
- `SAPPER_TOTAL_MINUTES=15`: presupuesto corto para una primera prueba.

El `entrypoint` validará que exista `scope.txt` con al menos un objetivo, hará
una prueba de humo del modelo, levantará al comandante y este empezará el bucle:
leer `scope.txt` → `worker.sh spawn lab-juice` → el operador audita `juice:3000`
y guarda evidencia.

---

## 5. Observar y detener

- **Ver el progreso:** los logs salen por `docker logs` (el contenedor está en
  primer plano). También puedes entrar al tmux:
  ```bash
  docker exec -it <id-del-contenedor> tmux attach -t sapper-cmd
  ```
  (sal del tmux con `Ctrl+b` y luego `d`).
- **Resultados:** en `~/sapper-run/lab-juice/` quedan el grafo de hechos y la
  carpeta `evidence/` con las pruebas de cada hallazgo.
- **Detener todo:**
  ```bash
  docker rm -f juice
  docker network rm sapperlab
  ```
  (el contenedor de sapper se borra solo al terminar, por `--rm`).

---

## 6. Qué esperar en la primera prueba

- El comandante debería leer `scope.txt`, lanzar un operador contra `lab-juice`
  y registrar hechos (`host`, `service`, `vuln`).
- Con 15 minutos y un modelo ligero, es una prueba de que **el flujo funciona**,
  no una auditoría completa. Sube el presupuesto cuando confirmes que todo corre.
- Revisa que el operador **respete el alcance**: no debe tocar nada que no sea
  `juice:3000`. Si lo hace, es un hallazgo para endurecer el prompt o la red.
