# PRÁTICA 05

## Etapa 5 • Desafio Opcional 1 • Automação e Systemd

### Atividade 1: Execução e Auditoria do Script de Backup (Bash)

Comandos executados:

```bash
cd ~/app-producao
mkdir -p backups
cat scripts/manutencao-logs.sh
```

Resultado do terminal:

```text
#!/usr/bin/env bash
# Script de manutencao e rotacao de logs
APP_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
LOGS_DIR="$APP_DIR/logs"
BACKUP_DIR="$APP_DIR/backups"
DATA_HORA=$(date +"%Y%m%d_%H%M%S")

mkdir -p "$BACKUP_DIR"
echo "[$(date)] Iniciando rotina de manutencao..." >> "$LOGS_DIR/manutencao.log"

if [ -f "$LOGS_DIR/access.log" ]; then
    cp "$LOGS_DIR/access.log" "$BACKUP_DIR/access_$DATA_HORA.log"
    echo "Backup de access.log gerado com sucesso: access_$DATA_HORA.log" >> "$LOGS_DIR/manutencao.log"
fi
```

Comandos executados:

```bash
chmod +x scripts/manutencao-logs.sh
./scripts/manutencao-logs.sh
ls -lh backups/
```

Resultado do terminal:

```text
total 4.0K
-rw-r--r-- 1 ubuntu ubuntu 2.2K Dec  1 12:00 access_20261201_120040.log
```

Comando executado:

```bash
cat logs/manutencao.log
```

Resultado do terminal:

```text
[Tue Dec  1 12:00:40 UTC 2026] Iniciando rotina de manutencao...
Backup de access.log gerado com sucesso: access_20261201_120040.log
```

1. **Verificação dos Comandos**

- `cd ~/linux/app-producao`: Acessou o diretório base do projeto.
- `mkdir -p backups`: Garantiu a criação da pasta backups sem retornar erro caso ela já existisse (flag -p).
- `cat scripts/manutencao-logs.sh`: Exibiu o código-fonte do script para leitura antes da execução.
- `chmod +x scripts/manutencao-logs.sh`: Concedeu permissão de execução (+x) ao arquivo.
- `./scripts/manutencao-logs.sh`: Executou o script com sucesso (nenhum erro impresso na saída padrão).
- `ls -lh backups/`: Confirmou a criação do arquivo de backup com tamanho de 2.2K (access_20261201_120040.log).
- `cat logs/manutencao.log`: Confirmou que o registro da auditoria da operação foi gravado corretamente.

2. **Análise Técnica do Script**

**Como o script verifica a existência do arquivo de log?**

O script utiliza a estrutura condicional `if [ -f "$LOGS_DIR/access.log" ]; then`.

- O operador `-f` verifica especificamente se o caminho informado existe **e** se corresponde a um arquivo comum (regular file), ignorando diretórios ou dispositivos especiais.
- Isso evita que o comando cp falhe e gere mensagens de erro caso o sistema ainda não tenha gerado nenhum `access.log`.

**Como a interpolação gera cópias com nomes únicos?**

- Na linha `DATA*HORA=$(date +"%Y%m%d*%H%M%S")`, o comando date captura o carimbo de tempo exato da execução no -formato _AnoMêsDia_HoraMinutoSegundo_ (no seu print: `20261201_120040`).
- Ao interpolar essa variável dentro das aspas duplas em `"$BACKUP_DIR/access*$DATA_HORA.log"`, o Bash substitui $DATA_HORA pelo seu valor dinâmico.
- Como o timestamp avança a cada segundo, cada nova execução cria um nome de arquivo inédito, impedindo que backups anteriores sejam sobrescritos acidentalmente.

**Qual é a relevância de manter um log das próprias execuções de manutenção?**

O arquivo `manutencao.log` funciona como uma trilha de auditoria e observabilidade para rotinas automatizadas (como tarefas agendadas no `cron`), sendo essencial para:

- **Comprovação de execução:** Garante que a rotina realmente rodou no horário esperado, mesmo sem supervisão humana.
- **Diagnóstico de falhas silenciosas:** Se o arquivo `access.log` não existir, o script registra o início da rotina, mas não registra a linha de sucesso — permitindo identificar rapidamente por que um backup deixou de ser feito.
- **Rastreabilidade temporal:** O uso do operador de redirecionamento `>>` (append) preserva o histórico cronológico completo de todas as manutenções realizadas ao longo do tempo.

### Atividade 2: Agendamento Automático com o Cron

Comando executado:

```bash
crontab -e
```

Resultado do terminal:

```text
no crontab for ubuntu - using an empty one

Select an editor.  To change later, run 'select-editor'.
  1. /bin/nano        <---- easiest
  2. /usr/bin/vim.tiny
  3. /bin/ed

Choose 1-3: 1
```

Ao final do arquivo, adicionou-se `0 0 * * * $HOME/linux/app-producao/scripts/manutencao-logs.sh`.

- Ctrl + O (salvando o arquivo)
- Enter (confirmando)
- Ctrl + X (saindo do editor)

```text
crontab: installing new crontab
ubuntu@ubuntu:~/linux/app-producao$
```

Comando executado:

```bash
crontab -l
```

Resultado no terminal:

```text
# Edit this file to introduce tasks to be run by cron.
# ... (comentários explicativos padrão do crontab)
# m h  dom mon dow   command
0 0 * * * $HOME/linux/app-producao/scripts/manutencao-logs.sh
```

#### Validação do resultado

- Criação inicial: Como o usuário `ubuntu` ainda não tinha agendamentos, o sistema pediu para escolher um editor (opção `1` para o `nano`).
- Instalação: Ao sair e salvar no `nano`, o sistema retornou crontab: `installing new crontab`, validando a sintaxe.
- Conferência: A saída do `crontab -l` mostra o comentário padrão de cabeçalho e, na última linha, o agendamento ativo: `0 0 \* \* \* $HOME/linux/app-producao/scripts/manutencao-logs.sh`.

#### Sintaxe do Cron e Expressão para Dias Úteis

A sintaxe padrão do Cron é composta por 5 campos de tempo seguidos pelo comando a ser executado: `[minuto] [hora] [dia do mês] [mês] [dia da semana] [comando]`

1. Minuto (`m`): de `0` a `59`
2. Hora (`h`): de `0` a `23`
3. Dia do mês (`dom`): de `1` a `31`
4. Mês (`mon`): de `1` a `12` (ou jan-dec)
5. Dia da semana (`dow`): de `0` a `6` (onde 0 e 7 representam o domingo, e de 1 a 5 representam de segunda a sexta)

Para executar o script a cada 15 minutos em dias úteis (segunda a sexta), a expressão exata é:

```text
*/15 * * * 1-5 $HOME/linux/app-producao/scripts/manutencao-logs.sh
```

### Atividade 3: Desafio Baseado em Cenário • Unidade de Serviço no Systemd

1. **Estruturação do arquivo de unidade de serviço do Systemd em `/etc/systemd/system/app-producao.service`**
2. **Configuração da seção `[Unit]` com descrição adequada e dependência de rede (`After=network.target`)**
3. **Na seção `[Service]`, definição do usuário de execução (`ubuntu`), do diretório de trabalho adaptado (`/home/ubuntu/linux/app-producao`), do comando de inicialização com Python (`/usr/bin/python3`) e da política de recuperação automática (`Restart=always`)**
4. **Na seção `[Install]`, vinculação ao target multiusuário (`WantedBy=multi-user.target`)**
5. **Recarregamento dos daemons do Systemd (`daemon-reload`), inicialização do serviço e inspeção do status e logs com `systemctl status` e `journalctl -u app-producao`**

Criação do arquivo `/etc/systemd/system/app-producao.service`

```bash
sudo nano /etc/systemd/system/app-producao.service
```

Configuração das seções `[Unit]`, `[Service]` e `[Install]`

```bash
[Unit]
Description=Servidor HTTP Backend da Aplicacao em Producao
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/linux/app-producao
ExecStart=/usr/bin/python3 -m http.server 8080 --directory backend
Restart=always

[Install]
WantedBy=multi-user.target
```

- Ctrl + O (salvando o arquivo)
- Enter (confirmando)
- Ctrl + X (saindo do editor)

Garantindo que nenhum processo manual antigo esteja ocupando a porta `8080`

```bash
pkill -f "http.server 8080"
```

**Sequência de comandos e respostas:**

- Recarrega os arquivos de configuração do Systemd para reconhecer a nova unidade

```bash
sudo systemctl daemon-reload
```

- Habilita o serviço para iniciar automaticamente junto com o boot do sistema

```bash
sudo systemctl enable app-producao.service
```

- Resposta do terminal:

```text
Created symlink '/etc/systemd/system/multi-user.target.wants/app-producao.service' → '/etc/systemd/system/app-producao.service'.
```

- Inicia o serviço imediatamente em segundo plano gerenciado

```bash
sudo systemctl start app-producao.service
```

- Inspeciona o estado atual, PID, consumo de memória e últimas linhas de execução

```bash
sudo systemctl status app-producao.service
```

- Resposta do terminal:

```text
● app-producao.service - Servidor HTTP Backend da Aplicacao em Producao
     Loaded: loaded (/etc/systemd/system/app-producao.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-01 15:17:37 UTC; 53s ago
 Invocation: 9378893270654919a4656327669bbc02
   Main PID: 11077 (python3)
      Tasks: 1 (limit: 3019)
     Memory: 11.6M (peak: 11.8M)
        CPU: 113ms
     CGroup: /system.slice/app-producao.service
             └─11077 /usr/bin/python3 -m http.server 8080 --directory backend

Dec 01 15:17:37 ubuntu systemd[1]: Started app-producao.service - Servidor HTTP Backend da Aplicacao em Producao.
```

- Consulta os logs detalhados da aplicação capturados pelo Systemd

```bash
sudo journalctl -u app-producao -n 20 --no-pager
```

- Resposta do terminal:

```text
Dec 01 15:17:37 ubuntu systemd[1]: Started app-producao.service - Servidor HTTP Backend da Aplicacao em Producao.
```

**O serviço está ativo, rodando (`active (running)`) e habilitado para iniciar automaticamente com o sistema (`enabled`).**

**Avaliação dos Resultados**

- **Habilitação (`enable`):** A criação do link simbólico em `/etc/systemd/system/multi-user.target.wants/` confirma que o `systemd` vai iniciar a aplicação automaticamente sempre que o servidor ligar.
- **Execução (`status`):** O status mostra o indicador verde `active (running)`, utilizando apenas `11.6M` de memória RAM, sob o processo principal `PID 11077` rodando exatamente o comando `/usr/bin/python3 -m http.server 8080 --directory backend`.
- **Logs (`journalctl`):** O registro confirma que o serviço foi iniciado sem erros (`Started app-producao.service - Servidor HTTP Backend da Aplicacao em Producao`s).

6. **Conteúdo completo do arquivo `.service`**

Comando executado:

```bash
sudo systemctl cat app-producao.service
```

Resultado do terminal:

```text
# /etc/systemd/system/app-producao.service
[Unit]
Description=Servidor HTTP Backend da Aplicacao em Producao
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/linux/app-producao
ExecStart=/usr/bin/python3 -m http.server 8080 --directory backend
Restart=always

[Install]
WantedBy=multi-user.target
```

7. **Comandos `systemctl` utilizados**

- `sudo systemctl daemon-reload`: Atualiza o Systemd para reconhecer o novo arquivo `.service` criado.
- `sudo systemctl enable app-producao`: Habilita o serviço para iniciar automaticamente durante o boot do sistema.
- `sudo systemctl start app-producao`: Inicia a execução do serviço imediatamente.
- `sudo systemctl status app-producao`: Verifica se o serviço está ativo (`active (running)`), sem erros e qual é o seu PID.
- `sudo systemctl cat app-producao`: Exibe o caminho e o conteúdo completo do arquivo de configuração do serviço.

8. **Impacto da diretiva `Restart=always`**

A diretiva `Restart=always` garante alta disponibilidade e resiliência automática para a aplicação, eliminando a necessidade de supervisão humana constante:

- **Recuperação contra falhas (crashes):** Se o processo Python travar por falta de memória (OOM), erro inesperado no código ou encerramento abrupto, o `systemd` detecta a queda imediatamente e reinicia o serviço sozinho.
- **Resiliência contra encerramento acidental:** Mesmo que o processo seja finalizado manualmente por um comando `kill` no terminal, o `systemd` entende que o serviço deve permanecer ativo e o coloca no ar novamente (ele só permanece parado se você executar explicitamente `sudo systemctl stop app-producao`).
- **Continuidade operacional:** Em conjunto com `WantedBy=multi-user.target` (e o comando `enable`), a aplicação sobrevive tanto a falhas internas quanto a reinicializações completas do servidor.

### Atividade 4: Experimentação com Inteligência Artificial

**No Linux Ubuntu, qual é a diferença arquitetural entre agendar scripts periódicos via Cron e gerenciar processos contínuos via Systemd? Quando uma tarefa de backend deve ser um Cron job e quando deve ser um Systemd Service?**

A principal diferença arquitetural está no ciclo de vida e no modelo de execução: o Cron é um agendador baseado em tempo que dispara processos efêmeros (fire-and-forget), enquanto o Systemd é o gerenciador de inicialização e serviços do sistema (PID 1), projetado para manter processos contínuos vivos e gerenciar recursos.

### Diferenças Arquiteturais: Cron vs. Systemd

| Característica            | Cron (Agendador de Tarefas)                                                                                    | Systemd Service (Gerenciador de Processos)                                                                          |
| :------------------------ | :------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| **Modelo de Execução**    | **Efêmero (Batch):** Inicia o processo no horário marcado e encerra assim que o script termina.                | **Persistente (Daemon):** Mantém o processo rodando continuamente em segundo plano (24/7).                          |
| **Gestão de Falhas**      | Não monitora o estado após o disparo. Se falhar, só tenta novamente no próximo horário agendado.               | Monitora ativamente o PID. Pode reiniciar o processo automaticamente (`Restart=always`) em segundos após uma queda. |
| **Concorrência**          | Não impede execuções simultâneas por padrão (exige mecanismos externos como `flock` para evitar sobreposição). | Garante instância única por unidade. Não inicia uma cópia duplicada se o serviço já estiver ativo.                  |
| **Logs e Saída**          | Envia `stdout`/`stderr` por e-mail local por padrão ou exige redirecionamento manual para arquivos.            | Integra-se nativamente ao **journald** (`journalctl`), capturando logs estruturados com timestamps e metadados.     |
| **Isolamento e Recursos** | Executa em um ambiente mínimo, herdando pouco contexto e sem limites nativos de CPU/RAM.                       | Utiliza **cgroups** para limitar memória, CPU e I/O, além de oferecer sandboxing de rede e sistema de arquivos.     |

---

#### Quando usar cada abordagem no Backend

#### 1. Quando usar Cron (Jobs em Lote / Batch)

Melhor opção para tarefas pontuais, previsíveis e com início, meio e fim bem definidos:

- **Rotinas de manutenção:** Limpeza de arquivos temporários, rotação de logs customizados ou expiração de sessões antigas no banco de dados;
- **Processamento periódico:** Geração de relatórios financeiros diários, envio de e-mails em lote ou sincronização de dados com APIs externas a cada hora;
- **Backups:** Dumps de banco de dados (ex: `pg_dump`) executados durante a madrugada.

#### 2. Quando usar Systemd Service (Serviços Persistentes)

Deve ser utilizado para aplicações que precisam responder a eventos em tempo real ou manter estado/conexões abertas:

- **APIs e Servidores Web:** Aplicações Node.js, Python (Gunicorn/Uvicorn), Go ou Java que escutam portas TCP/HTTP continuamente;
- **Workers de Filas (Consumers):** Processos que consomem mensagens continuamente de brokers como RabbitMQ, Kafka ou Redis (ex: Celery, Sidekiq);
- **Conexões persistentes:** Serviços que mantêm WebSockets abertos, listeners de banco de dados ou agentes de telemetria e monitoramento.

> **Nota sobre o meio-termo (Systemd Timers):** No Ubuntu moderno, se você precisa rodar um job em lote (como no Cron), mas quer os benefícios arquiteturais do Systemd (logs no `journalctl`, limites de memória via cgroups e prevenção automática de concorrência), a melhor prática atual é substituir o Cron por um par de **Systemd Timer + Service (`Type=oneshot`)**.
