# PRÁTICA 03

## Etapa 3 • Processos e Recursos do Servidor

### Atividade 1: Execução em Background e Encerramento Gracioso (Requisito 07)

1. **O que os operadores & e > logs/api.log 2>&1 realizaram na linha de execução da aplicação?**

Comando executado:

```bash
python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &
```

Resposta:

```text
[1] 8482
```

O que os operadores & e > logs/api.log 2>&1 realizaram na linha de execução?

- `> logs/api.log`: Redireciona a saída padrão (stdout, descritor de arquivo 1) do servidor web Python para o arquivo logs/api.log, criando-o caso não exista ou sobrescrevendo seu conteúdo;
- `2>&1`: Redireciona a saída de erro padrão (stderr, descritor de arquivo 2) para o mesmo destino da saída padrão (&1). Isso garante que tanto os registros normais de acesso quanto possíveis mensagens de erro sejam gravados juntos no arquivo logs/api.log;
- `&` (ao final do comando): Coloca o processo do servidor em execução em segundo plano (background), liberando o prompt do terminal imediatamente para que novos comandos possam ser executados enquanto o serviço continua rodando.

2. **O que a variável especial $! capturou para ser salva dentro de pids/api.pid?**

A variável especial $! capturou o PID (Process ID / Identificador de Processo) do último comando executado em segundo plano pelo shell.

O número capturado e gravado dentro de pids/api.pid foi 8482, permitindo identificar, monitorar (com o ps aux) e encerrar o processo posteriormente (com o kill -15).

Comando executado:

```bash
echo $! > pids/api.pid
```

Comando executado:

```bash
cat pids/api.pid
```

Resultado exibido:

```text
8482
```

Comando executado:

```bash
ps aux | grep "http.server 8080" | grep -v grep
```

Resultado exibido:

```text
ubuntu    8482  0.1   0.6   47036   22416   pts/0     S     04:08   0:00  python3 -m http.server 8080 --directory backend
```

Comando executado:

```bash
kill -15 $(cat pids/api.pid)
```

Resultado exibido:

```text
[1]+  Terminated    python3 -m http.server 8080 --directory backend > logs/api.log 2>&1
```

3. **Qual é a diferença técnica essencial entre o sinal SIGTERM (kill -15) e o sinal SIGKILL (kill -9)? Por que na administração de servidores web é uma péssima prática iniciar o encerramento de serviços diretamente com kill -9?**

- **Diferença técnica essencial:**

  • SIGTERM (kill -15): É um pedido educado de encerramento enviado à aplicação. O processo consegue interceptar e tratar esse sinal para executar rotinas de limpeza (Graceful Shutdown) antes de finalizar.

  • SIGKILL (kill -9): É interceptado diretamente pelo kernel do Linux, que destrói o processo de forma imediata e forçada. A aplicação não pode capturar, ignorar ou tratar esse sinal.

- **Por que iniciar com kill -9 é uma péssima prática em servidores web:**

  • Interrupção abrupta de clientes: Requisições HTTP que estão sendo processadas no momento são cortadas no meio, gerando falhas e perda de dados para os usuários.

  • Conexões de banco de dados órfãs: A aplicação é encerrada antes de fechar seus pools de conexão logicamente, deixando sessões e bloqueios (locks) travados no banco de dados até expirarem por timeout.

  • Portas presas em TIME_WAIT: O fechamento forçado dos sockets de rede pelo kernel pode deixar a porta (8080, por exemplo) ocupada temporariamente, impedindo o reinício imediato do servidor.

  • Corrupção de arquivos: Escritas em disco ou gravações de logs em andamento são interrompidas pela metade.

### Atividade 2: Desafio Prático — Diagnóstico de Hardware e Portas de Rede (Requisito 08)

1. **Auditoria de Memória RAM:**

Comando executado:

```bash
free -h
```

Resposta do terminal:

```text
            total       used      free    shared    buff/cache    available
Mem:        3.5Gi      1.7Gi     341Mi    354Mi         2.1Gi         1.8Gi
Swap:          0B         0B        0B
```

**Resumo das métricas identificadas:**

- **Memória Total (`total`):** `3.5Gi` (3,5 GiB de RAM física alocada para a máquina virtual);
- **Memória Usada (`used`):** `1.7Gi` atualmente ocupados pelos processos ativos e pelo sistema;
- **Buffers/Cache (`buff/cache`):** `2.1Gi` reservados pelo kernel do Linux para cache de disco e buffers de E/S;
- **Memória Livre (`free`) vs. Disponível (`available`):** Embora apenas `341Mi` estejam completamente ociosos (`free`), a máquina possui \*\*`1.8Gi` realmente disponíveis (`available`)\*_ para novas aplicações. _(Nota: Não há área de `Swap` configurada nesta VM).\*

**Como interpretar os valores de memória RAM no Linux:**

- No Linux, o gerenciamento de memória segue o princípio de que _"RAM livre é RAM desperdiçada"_. Por isso, o kernel aproveita a memória não utilizada pelas aplicações para armazenar cache de leitura/escrita em disco (`buff/cache`), o que explica o valor aparentemente baixo na coluna `free` (`341Mi`). Esse cache não representa falta de memória: se a aplicação precisar de mais recursos, o Linux libera automaticamente parte desses `2.1Gi` sem prejudicar o sistema. Assim, o indicador real para saber se a máquina suporta a aplicação é a coluna **`available` (`1.8Gi`)**, e não a coluna `free`.

2. **Auditoria de Armazenamento:**

Comando executado:

```bash
df -h /
```

Resposta do terminal:

```text
Filesystem      Size    Used    Avail   Use%   Mounted on
/cow            1.8G    316M    1.5G    18%    /
```

**Resumo das métricas identificadas:**

- **Porcentagem utilizada (`Use%`):** `18%` da capacidade total da partição raiz (`/`);
- **Detalhamento de espaço:** De um total de `1.8G` (`Size`), apenas `316M` estão em uso (`Used`), restando **`1.5G` livres (`Avail`)** para gravação de arquivos, logs e dependências da aplicação.

3. **Auditoria de Portas Ocupadas:**

- Iniciando a API em background e salvando o PID:

Comando executado:

```bash
python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &
```

Resposta do terminal:

```text
[1] 8596
```

Comando executado:

```bash
echo $! > pids/api.pid
```

- Inspecionando quem está escutando na porta 8080 (exibe nome e PID):

Comando executado:

```bash
ss -tulpn | grep :8080
```

Resposta do terminal:

```text
tcp   LISTEN 0      5          0.0.0.0:8080       0.0.0.0:*    users:(("python3",pid=8596,fd=3))
```

- Encerramento graciosos:

Comando executado:

```bash
kill -15 $(cat pids/api.pdi)
```

Resposta do terminal:

```text
[1] +  Terminated      python3 -m http.server 8080 --directory backend > logs/api.log 2>&1
```

**Resumo e justificativa dos resultados:**

- **Estado da porta:** O comando `ss -tulpn` confirmou que a porta TCP `8080` estava em estado `LISTEN` (escutando requisições em todas as interfaces de rede `0.0.0.0:8080`);
- **Processo responsável:** O processo dono da porta era o **`python3`**, identificado pelo **`PID 8596`** (utilizando o descritor de arquivo `fd=3`), exatamente o mesmo PID capturado anteriormente pela variável `$!` em `pids/api.pid`;
- **Liberação do recurso:** Após a auditoria, o serviço foi finalizado de forma limpa com o sinal `SIGTERM` (`kill -15`), exibindo o status `+ Terminated` e liberando a porta `8080`.

### Atividade 3: [Pesquisa Autônoma - Além da Disciplina] Métricas de Memória no Top/Htop (Requisito 08)

Respostas fundamentadas na documentação oficial (`man top` e `man htop`) do Linux.

1. **Qual é a diferença conceitual entre as colunas VIRT (Virtual Image), RES (Resident Size) e SHR (Shared Memory)?**

- **`VIRT` (_Virtual Image_ / Memória Virtual):** É o total de espaço de endereçamento virtual reservado pelo processo. Inclui o código executável, dados, bibliotecas mapeadas, arquivos mapeados em memória e blocos apenas reservados pelo programa, mesmo que ainda não estejam ocupando RAM física.
- **`RES` (_Resident Size_ / Memória Residente):** É a quantidade exata de **memória RAM física** que o processo está utilizando naquele instante (excluindo o que foi enviado para o _swap_). Engloba a memória exclusiva do processo somada às partes das bibliotecas compartilhadas carregadas na RAM.
- **`SHR` (_Shared Memory_ / Memória Compartilhada):** Indica a porção da memória residente (`RES`) que pode ser compartilhada com outros processos no sistema, como bibliotecas dinâmicas padrão (`.so`) carregadas uma única vez na RAM e reutilizadas por múltiplos programas.

2. **Ao monitorar um processo web em execução (Node.js ou Python), qual dessas três métricas reflete com maior precisão a quantidade real de memória física que o processo está ocupando na máquina?**

A métrica **`RES` (_Resident Size_)** reflete com maior precisão o consumo real de memória física (RAM) do processo.

- Por que usar `RES` ?

O `RES` mostra exatamente quanto da memória RAM física da máquina está comprometida com aquele processo ativo no momento, sendo o indicador direto para avaliar se o servidor corre risco de esgotar a memória e sofrer um encerramento forçado pelo OOM Killer (Out-Of-Memory Killer) do kernel Linux.

(Nota: Para saber apenas a memória exclusiva do processo sem contar bibliotecas compartilhadas, calcula-se `RES - SHR`).

- Por que não usar `VIRT` ?

Runtimes como o V8 (Node.js) ou o interpretador Python costumam pré-alocar grandes blocos de memória virtual para gerenciamento de heap e threads, fazendo o valor de `VIRT` parecer muito maior (às vezes gigabytes) do que a RAM realmente consumida.

### Atividade 4: Experimentação com Inteligência Artificial

**No Linux Ubuntu, por que processos que são encerrados abruptamente com kill -9 podem deixar portas TCP presas em estado TIME_WAIT ou conexões de banco de dados órfãs? Como uma aplicação Node.js ou Python deve tratar o sinal SIGTERM para realizar um encerramento gracioso (Graceful Shutdown)?"**

O comando kill -9 envia o sinal SIGKILL, que é interceptado diretamente pelo kernel do Linux para destruir o processo imediatamente, sem dar à aplicação a chance de executar rotinas de limpeza. Isso interrompe o fechamento ordenado de sockets de rede e impede o envio de comandos de encerramento aos bancos de dados.

1. Por que ocorrem portas presas e conexões órfãs?

Quando um processo sofre um SIGKILL, o kernel assume a limpeza dos descritores de arquivo (sockets), gerando dois efeitos colaterais principais:

- **Portas TCP em TIME_WAIT:** Ao encerrar um processo abruptamente, o kernel fecha os sockets TCP abertos enviando um pacote FIN para a outra ponta da conexão. Pelo protocolo TCP, o lado que inicia o fechamento ativo (Active Close) entra obrigatoriamente no estado TIME_WAIT (geralmente por 60 segundos no Ubuntu) para garantir que pacotes atrasados na rede não corrompam futuras conexões na mesma porta. Se o servidor reinicia rápido e tenta dar bind na mesma porta sem a flag SO_REUSEADDR, ocorre o erro Address already in use.
- **Conexões de banco de dados órfãs:** Pools de conexão (como pg no Node.js ou SQLAlchemy no Python) mantêm sessões TCP persistentes. Como a aplicação morreu antes de enviar o pacote de encerramento lógico do protocolo do banco (ex: mensagem Terminate no PostgreSQL ou COM_QUIT no MySQL), o servidor de banco de dados não sabe que o cliente morreu. Ele mantém a conexão aberta (e eventuais locks de transação ativos) até que um timeout de rede (TCP Keepalive) expire, o que pode levar minutos ou horas.

2. Como implementar Graceful Shutdown com SIGTERM

Em ambientes de produção (Docker, Kubernetes, systemd), o gerenciador envia primeiro o sinal SIGTERM (sinal 15), aguardando um tempo limite antes de apelar para o SIGKILL.

Para tratar o SIGTERM corretamente, a aplicação deve seguir três passos

- Parar de aceitar novas requisições (fechar o servidor HTTP/TCP).
- Aguardar a conclusão das requisições em andamento (com um timeout de segurança).
- Fechar conexões externas (pools de banco de dados, filas, caches) e encerrar o processo com código 0.

**Exemplo em Node.js (Express / HTTP nativo)**

```js
// javascript

const express = require("express");
const { Pool } = require("pg"); // Exemplo com PostgreSQL

const app = express();
const dbPool = new Pool();

const server = app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});

async function gracefulShutdown(signal) {
  console.log(`\nSinal ${signal} recebido. Iniciando encerramento gracioso...`);

  // Timeout de segurança para forçar saída caso algo trave
  const forceExitTimeout = setTimeout(() => {
    console.error("Tempo limite excedido. Forçando encerramento.");
    process.exit(1);
  }, 10000); // 10 segundos

  // 1. Para de aceitar novas conexões e aguarda as atuais terminarem
  server.close(async (err) => {
    if (err) {
      console.error("Erro ao fechar servidor HTTP:", err);
      process.exit(1);
    }
    console.log("Servidor HTTP fechado.");

    try {
      // 2. Encerra o pool de conexões com o banco de dados
      await dbPool.end();
      console.log("Pool de banco de dados encerrado.");

      clearTimeout(forceExitTimeout);
      process.exit(0);
    } catch (dbErr) {
      console.error("Erro ao fechar pool do banco:", dbErr);
      process.exit(1);
    }
  });
}

// Escuta SIGTERM (orquestradores/systemd) e SIGINT (Ctrl+C)
process.on("SIGTERM", () => gracefulShutdown("SIGTERM"));
process.on("SIGINT", () => gracefulShutdown("SIGINT"));
```

**Exemplo em Python (FastAPI / Uvicorn ou asyncio)**

Frameworks ASGI modernos como o Uvicorn (usado com FastAPI) já interceptam o SIGTERM nativamente e executam o ciclo de vida (lifespan) da aplicação para limpeza de recursos:

```py
# python

import signal
import sys
from contextlib import asynccontextmanager
from fastapi import FastAPI


class DatabasePool:
    async def connect(self):
        print("Conectado ao banco de dados.")

    async def disconnect(self):
        print("Pool de banco de dados encerrado com segurança.")


db = DatabasePool()


# O gerenciador lifespan garante o shutdown ao receber SIGTERM no Uvicorn
@asynccontextmanager
async def lifespan(app: FastAPI):
    await db.connect()
    yield  # Executado após todas as requisições em andamento terminarem
    await db.disconnect()


app = FastAPI(lifespan=lifespan)


# Caso utilize um script Python puro sem servidor web:
def handle_sigterm(signum, frame):
    print("SIGTERM recebido. Limpando recursos...")
    sys.exit(0)


if __name__ == "__main__":
    signal.signal(signal.SIGTERM, handle_sigterm)
```

- **Nota sobre contêineres (Docker/Kubernetes):** Certifique-se de que o processo Node.js ou Python rode como PID 1 dentro do contêiner (usando a forma exec no Dockerfile, como CMD ["node", "server.js"]). Caso contrário, um shell intermediário (/bin/sh) pode absorver o SIGTERM e não repassá-lo à aplicação, fazendo com que o orquestrador envie um SIGKILL após o tempo limite.
