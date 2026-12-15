En esta carpeta estará todo lo relacionado con Grafana


#Introducción


De momento como desconozco las versiones de Grafana (cuáles trabajan mejor o la mas estaba para este entorno) elegiré la última que ofrecen en Docker: **grafana/grafana:13.3**

Siguiendo la documentación oficial ejecutaremos:

```docker run -d -p 3000:3000 --name=grafana grafana/grafana:13.3```

Al visitar http://localhost:3000 encontraremos la página de login de Grafana, no se ha configurado cuentas por lo que se realizará una búsqueda con 'grafana default password' para encontrar la cuenta y realizar el primer login, en el cual te recomiendan realizar un cambio de contraseña. Me imagino que este paso lo normal sería pasarle ya la contraseña en una variable para tener una protección al lanzar la aplicación por primera vez, pero si es en un entorno controlado es poco probable que alguien entre justo en ese momento a cambiar la contraseña.


Antes de seguir, nos recomiendan crear un volumen persistente para Grafana, si investigamos podemos encontrar que en /var/lib/grafana existen los siguientes archivos: csv, grafana.db, pdf, plugins, png, unified-search

Para la creación del volumen se puede realizar con docker volume create pero yo voy a aprovechar y empezar a escribir un compose.yml (está ubicado en el directorio raíz). 

Ahora que tenemos ya Grafana corriendo con almacenamiento, investigaremos para ver que opciones tenemos para monitorizar un sistema.

https://grafana.com/docs/grafana/latest/fundamentals/getting-started/first-dashboards/get-started-grafana-prometheus/

La idea resumida sería: Prometheus es el encargado de trata la información y node el que recopila las métricas.

docker pull ubuntu/prometheus:2.50.1-22.04_stable

Al configurar en 'Add Data Sources' me estaba encontrando con un problema que mencionaban en los documentos oficiales y tardé en darme cuenta. Al configurarlo, estaba poniendo http://localhost:9090 pero esto se refiere al localhost del contenedor de Grafana, es decir, que no existe Prometheus ahí. Para ello es necesario hacer un docket network inspect de la red creada, y poner la IP del contenedor de Prometheus, en mi caso era: 172.19.0.2

sudo apt install prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
curl -s localhost:9100/metrics | head


Crear un bind mount para prometheus.yml, es necesario para añadir, en mi caso:

  - job_name: 'node_exporter'
    static_configs:
      - targets: ['10.0.0.6:9100']


En grafana crear el dashboard ID 1860
