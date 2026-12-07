# FROG SERVER — Matchmaking e Gerenciamento de Lobbies 2v2

Sistema distribuído desenvolvido para a disciplina de Sistemas Distribuídos, utilizando **Java 21**, **Spring Boot**, **gRPC (Protocol Buffers)**, **PostgreSQL** e orquestração em **K3s**.

## Estrutura do Repositório
- `common-contracts/`: Contrato `.proto` e classes gRPC geradas.
- `api-gateway/`: API REST (porta `8080`) para entrada na fila e consultas.
- `matchmaking-service/`: Agrupamento de equipes 2v2 por tempo de espera.
- `allocator-service/`: Balanceamento por menor carga (`ativas + reservas`) com desempate Round Robin.
- `failure-monitor/`: Monitoramento via heartbeats (`2s`) e recuperação por timeout (`6s`).
- `game-server/`: Instâncias dos servidores de partida (`A`, `B` e `C`).
- `k8s/frog-stack.yaml`: Manifestos de implantação do PostgreSQL e dos microsserviços no K3s.

## Como Reproduzir a Implantação
1. Criar o cluster K3s local:
   `k3d cluster create frog-cluster --servers 1 --agents 2 -p "8080:80@loadbalancer"`
2. Compilar os módulos Java:
   `mvn clean package -DskipTests`
3. Construir e importar as imagens Docker:
   `docker build --build-arg MODULE_NAME=api-gateway -t frog-api:latest .` *(repetir para cada módulo)*
   `k3d image import frog-api:latest frog-matchmaking:latest frog-allocator:latest frog-monitor:latest frog-gameserver:latest -c frog-cluster`
4. Aplicar os manifestos no cluster:
   `kubectl apply -f k8s/frog-stack.yaml`
