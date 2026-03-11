# container-postgres

PostgreSQL 17 para desenvolvimento local usando Apple containers.

## Requisitos

- macOS 26 (Tahoe) com Apple Silicon
- [Apple Container](https://github.com/apple/container) instalado

## Instalação

```bash
# Clone o repositório
git clone https://github.com/morphew-ai/container-postgres.git
cd container-postgres

# Torne o script executável
chmod +x pg-dev.sh
```

## Uso

```bash
# Iniciar PostgreSQL
./pg-dev.sh start

# Verificar status
./pg-dev.sh status

# Conectar ao banco
./pg-dev.sh shell
```

### String de Conexão

```
postgresql://postgres:postgres@localhost:5432/postgres
```

### Comandos Disponíveis

| Comando | Descrição |
|---------|-----------|
| `start` | Inicia o container PostgreSQL |
| `stop` | Para o container |
| `status` | Mostra status do container |
| `logs` | Exibe logs do PostgreSQL |
| `shell` | Abre psql no container |
| `reset` | Remove container e volume (apaga todos os dados) |
| `backup <file>` | Exporta dados para arquivo SQL |
| `restore <file>` | Restaura dados de arquivo SQL |

## Configuração

Edite as variáveis no topo do script `pg-dev.sh`:

```bash
CONTAINER_NAME="postgres-dev"
VOLUME_NAME="postgres-data"
POSTGRES_USER="postgres"
POSTGRES_PASSWORD="postgres"
POSTGRES_DB="postgres"
PORT=5432
IMAGE="postgres:17-alpine"
```

## Persistência

Os dados são persistidos em um volume nomeado gerenciado pelo Apple container. O volume sobrevive a reinicializações do container.

## Nota Técnica

O Apple container usa virtiofs para volumes. O PostgreSQL não pode inicializar diretamente em `/var/lib/postgresql/data` devido ao diretório `lost+found` presente nos volumes nomeados. A solução é montar em `/var/lib/postgresql` e deixar o PostgreSQL criar o subdiretório `data/`.

Ver [issue #333](https://github.com/apple/container/issues/333) para mais detalhes.

## Referências

- [Apple Container](https://github.com/apple/container)
- [PostgreSQL Docker Image](https://hub.docker.com/_/postgres)