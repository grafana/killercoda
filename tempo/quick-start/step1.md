# Clone the Tempo repository and start Docker

This quick start guide uses the `single-binary`{{copy}} docker-compose example. Check out our [collection of examples](https://github.com/grafana/tempo/blob/main/example/docker-compose) to explore various
operating modes and configurations.

1. Clone the Tempo repository:

   ```bash
   git clone https://github.com/grafana/tempo.git
   ```{{exec}}
1. Go into the examples directory:

   ```bash
   cd tempo/example/docker-compose/single-binary
   ```{{exec}}
1. Start the services defined in the docker-compose file:

   ```bash
   docker compose up -d
   ```{{exec}}
1. Verify that the services are running:

   ```bash
   docker compose ps
   ```{{exec}}

   You should see something like:

   ```console
   docker compose ps
   NAME                         IMAGE                                                                                               COMMAND                  SERVICE      CREATED         STATUS         PORTS
   single-binary-alloy-1        docker.io/grafana/alloy:v1.23.0                                                                     "run /etc/alloy/conf…"   alloy        7 seconds ago   Up 6 seconds   0.0.0.0:12345->12345/tcp, 0.0.0.0:4319->4317/tcp
   single-binary-grafana-1      docker.io/grafana/grafana:13.4.0                                                                    ""                       grafana      7 seconds ago   Up 6 seconds   0.0.0.0:3000->3000/tcp
   single-binary-k6-tracing-1   ghcr.io/grafana/xk6-client-tracing:v0.0.12                                                          "run /example-script…"   k6-tracing   7 hours ago     Up 6 seconds
   single-binary-prometheus-1   docker.io/prom/prometheus:v3.17.0                                                                   "--config.file=/etc/…"   prometheus   7 seconds ago   Up 6 seconds   0.0.0.0:9090->9090/tcp
   single-binary-tempo-1        docker.io/grafana/tempo:3.1.2                                                                       "-target=all -config…"   tempo        7 seconds ago   Up 6 seconds   0.0.0.0:3200->3200/tcp, 0.0.0.0:4317-4318->4317-4318/tcp
   single-binary-vulture-1      docker.io/grafana/tempo-vulture:3.1.2                                                               "-prometheus-listen-…"   vulture      7 hours ago     Up 6 seconds
   ```{{copy}}
