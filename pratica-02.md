# PRÁTICA 02

## Etapa 2 • Permissões e Auditoria de Logs

### Atividade 1: Hardening de Permissões e Análise Crítica (Requisito 04)

1. **O que significa a máscara octal 600 em termos de permissões de leitura, escrita e execução para o dono, grupo e outros?**

A máscara octal **`600`** define permissões restritas exclusivamente ao dono do arquivo, bloqueando qualquer acesso do grupo e dos demais usuários do sistema.

Na saída de `ls -l backend/.env` (`-rw------- 1 ubuntu ubuntu`), cada dígito da máscara **`600`** corresponde a uma categoria de usuário (onde **leitura `r` = 4**, **escrita `w` = 2** e **execução `x` = 1**):

- **Primeiro dígito (`6` = `4 + 2` → `rw-` | Dono: `ubuntu`):** Concede permissão de **leitura (`r`)** e **escrita (`w`)**, mas **sem execução (`-`)**. Apenas o usuário `ubuntu` pode ler ou editar as credenciais dentro do `.env`.
- **Segundo dígito (`0` = `0` → `---` | Grupo: `ubuntu`):** Nenhuma permissão de leitura, escrita ou execução. Outros membros do mesmo grupo não conseguem abrir nem modificar o arquivo.
- **Terceiro dígito (`0` = `0` → `---` | Outros usuários):** Nenhuma permissão de leitura, escrita ou execução. Qualquer outro usuário ou processo no sistema tem o acesso completamente bloqueado.

> **Observação sobre o diretório pai:** Como `ls -ld backend` exibiu `drwxr-xr-x` (`755`), o usuário dono consegue atravessar a pasta `backend` (`x`) para ler e editar o `.env`, enquanto os demais usuários do sistema conseguem até listar o diretório, mas são bloqueados ao tentar ler ou alterar o conteúdo sensível do arquivo `.env` devido à proteção `600`.

2. **Por que o arquivo backend/.env exige estritamente essa restrição (600) em um servidor real?**

Aplicar a restrição `600` é estritamente necessário em servidores reais porque o arquivo `.env` armazena credenciais críticas da infraestrutura — como senhas de banco de dados, chaves de API, segredos de tokens JWT e chaves privadas.

Em ambientes de produção compartilhados ou com múltiplos serviços rodando em contas separadas (como o servidor web `www-data`, bancos de dados ou agentes de monitoramento), essa regra garante o **Princípio do Menor Privilégio**: apenas o usuário proprietário que executa a aplicação consegue ler essas variáveis, impedindo que outro serviço comprometido no servidor faça o vazamento (_dump_) das credenciais.

Além disso, o bit de execução (`x`) permanece desativado porque o `.env` é apenas um arquivo passivo de configuração (`CHAVE=VALOR`), evitando que o sistema operacional o interprete acidentalmente como um script executável caso comandos maliciosos sejam injetados em suas variáveis.

3. **Por que conceder permissão chmod 777 em diretórios de aplicação web é considerado uma falha crítica de segurança pela comunidade de infraestrutura?**

Conceder permissão chmod 777 (rwxrwxrwx) em diretórios de aplicação web é uma falha crítica porque viola o Princípio do Menor Privilégio, dando acesso total de leitura, escrita e execução a qualquer usuário ou processo do sistema.

Na prática, isso cria três riscos graves:

- Execução Remota de Código (RCE): Se houver qualquer brecha de upload, um invasor pode gravar scripts maliciosos (web shells) no diretório e executá-los diretamente pelo navegador para assumir o controle do servidor;
- Alteração ou destruição da aplicação: Qualquer processo secundário comprometido no servidor consegue modificar arquivos de código-fonte, injetar malwares (como skimmers de dados ou redirecionamentos) ou apagar o sistema inteiro;
- Exposição de dados sensíveis: Qualquer conta local no servidor ganha permissão irrestrita para ler arquivos de configuração, chaves de API e credenciais (como o .env).

### Atividade 2: Edição de Configurações no Terminal (Requisito 05)

1. **Passos e atalhos de teclado utilizados dentro do editor de terminal para editar, salvar e sair do arquivo.**

Comando executado:

```bash
nano backend/.env
```

Informações iniciais:

```text
   GNU nano 8.7.1
PORT=3000
NODE_ENV=production
DATABASE_URL=postgres://usuario:senha@localhost:5432/appdb
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:5173
```

- Com as setas do teclado, seguiu-se até o número 3000 (primeira linha), alterando-o para 8080
- Novamente com as setas do teclado, foi-se até o final do arquivo e adicionou-se a linha: MAX_REQUEST_LIMIT=100
- Ctrl + O (salvando o arquivo)
- Enter (confirmando)
- Ctrl + X (saindo do editor)

Validação da alteração no terminal:

```bash
cat backend/.env
```

Informações exibidas:

```text
PORT=8080
NODE_ENV=production
DATABASE_URL=postgres://usuario:senha@localhost:5432/appdb
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:5173
MAX_REQUEST_LIMIT=100
```

### Atividade 3: Desafio Prático — Mineração Forense de Logs (Requisito 06)

1. **Identificação de Ataque de Força Bruta: Qual endereço IP realizou o maior número de tentativas de login com erro (código HTTP 401) no endpoint /api/v1/login, e quantas tentativas foram registradas?**

- Endereço IP atacante: 192.168.1.15
- Número de tentativas com erro (401) no /api/v1/login: 10 tentativas

Comando executado:

```bash
grep "/api/v1/login" logs/access.log | grep " 401 " | awk '{print $1}' |sort | uniq -c | sort -nr | head -n 1
```

Resultado:

```text
10 192.168.1.15
```

Explicação de cada bloco:

- grep "/api/v1/login" logs/access.log: Lê o arquivo de log e filtra apenas as linhas referentes ao endpoint de autenticação (/api/v1/login);
- grep " 401 ": Refina o filtro anterior para manter somente as requisições que retornaram o status HTTP 401 (falha de autenticação / não autorizado), usando espaços ao redor de 401 para evitar falsos positivos com outros números na linha;
- awk '{print $1}': Extrai apenas a primeira coluna ($1) de cada linha filtrada, que corresponde ao endereço IP de origem da requisição;
- sort: Ordena os endereços IP em ordem alfabética/numérica para agrupar ocorrências idênticas lado a lado (pré-requisito obrigatório para o uniq);
- uniq -c: Remove as linhas duplicadas consecutivas e exibe um contador (-c) indicando quantas vezes cada IP apareceu;
- sort -nr: Reordena o resultado numericamente (-n) e em ordem decrescente (-r, do maior para o menor), colocando o atacante mais ativo no topo;
- head -n 1: Exibe apenas a primeira linha do ranking (o IP com maior número de tentativas e sua respectiva contagem);

2. **Identificação de Falhas Críticas: Quantas requisições no total receberam código HTTP 500 (Internal Server Error) no arquivo de log?**

- Número de requisições (total) que receberam código HTTP 500 (Internal Server Error) no arquivo de log: 4

Comando executado:

```bash
grep " 500 " logs/access.log | wc -l
```

Resultado:

```text
4
```

Explicação de cada bloco:

- grep " 500 " logs/access.log: Filtra todas as entradas do log que registraram o código de status HTTP 500 (Internal Server Error), delimitado por espaços para não confundir com tamanhos de bytes ou datas;
- wc -l: Conta o número total de linhas (-l) recebidas pelo pipe, retornando a quantidade exata de requisições que sofreram falha crítica no servidor.

3. **Geração de Relatório: Exporte a lista consolidada e ordenada de IPs suspeitos que geraram erros (4xx ou 5xx) para o arquivo logs/relatorio-incidentes.txt.**

Comando executado:

```bash
grep -E '[45][0-9]{2}' logs/access.log | awk '{print $1}' | sort | uniq -c | sort -nr > logs/relatorio-incidentes.txt
```

Conferência do resultado gerado:

```bash
cat logs/relatorio-incidentes.txt
```

Conteúdo do relatório:

```text
10 192.168.1.15
 4 172.16.0.8
 4 10.0.0.45
 3 10.0.0.99
 1 192.168.1.60
 1 192.168.1.50
 1 192.168.1.30
 1 192.168.1.20
```

---

**O relatório logs/relatorio-incidentes.txt foi gerado corretamente.**

Os resultados consolidados no relatório confirmam integralmente a análise forense preliminar:

- 10 192.168.1.15: Lidera o ranking com 10 erros (exatamente as 10 tentativas de força bruta 401 no /api/v1/login encontradas no item 1);
- Ordenação decrescente (sort -nr): Todos os IPs suspeitos que geraram códigos 4xx ou 5xx estão agrupados, contabilizados e ordenados do maior volume de incidentes (10) para o menor (1).

**Explicação de cada bloco:**

- `grep -E '[45][0-9]{2}' logs/access.log`: Utiliza regex estendida (-E) para filtrar requisições com códigos de status HTTP da família 4xx ou 5xx;
- `awk '{print $1}'`: Extrai apenas a primeira coluna ($1), contendo o endereço IP de cada requisição com erro;
- `sort`: Ordena os endereços IP para permitir o agrupamento correto pelo comando seguinte;
- `uniq -c`: Agrupa IPs idênticos e exibe a contagem de erros (-c) por endereço;
- `sort -nr`: Ordena o relatório consolidado do IP com maior número de erros para o menor;
- `> logs/relatorio-incidentes.txt`: Salva a saída final no arquivo de relatório solicitado.

### Atividade 4: [Pesquisa Autônoma - Além da Disciplina] Edição em Lote com Sed (Requisito 06)

Respostas baseadas na documentação / tutorial do utilitário sed (Stream Editor).

1. **Como você utilizaria o comando sed com a flag -i para alterar diretamente a linha PORT=8080 para PORT=3000 no arquivo backend/.env sem precisar abrir um editor interativo?**

Comando executado (conferência de informações):

```bash
cat backend/.env
```

Informações exibidas:

```text
PORT=8080
NODE_ENV=production
DATABASE_URL=postgres://usuario:senha@localhost:5432/appdb
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:5173
MAX_REQUEST_LIMIT=100
```

Alterando diretamente a linha PORT=8080:

```bash
sed -i 's/^PORT=8080$/PORT=3000/' backend/.env
```

Confirmando a alteração:

```bash
cat backend/.env
```

Informação atualizada:

```text
PORT=3000
NODE_ENV=production
DATABASE_URL=postgres://usuario:senha@localhost:5432/appdb
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:5173
MAX_REQUEST_LIMIT=100
```

Explicação dos parâmetros utilizados:

- **`-i` (_in-place_):** Instrui o `sed` a modificar o arquivo original diretamente no disco, em vez de apenas imprimir o resultado na saída padrão do terminal;
- **`s/padrão/substituição/` (_substitute_):** Comando de substituição que procura pelo texto correspondente ao primeiro bloco (`^PORT=8080$`) e o substitui pelo segundo (`PORT=3000`);
- **Âncoras `^` e `$` (boa prática):** Garantem que a correspondência ocorra apenas na linha exata que começa (`^`) com `PORT=8080` e termina (`$`) nele, evitando alterar acidentalmente variáveis semelhantes (como `BACKUP_PORT=8080` ou `PORT=80801`).

2. **Por que o uso de sed em pipelines de automação (CI/CD) é preferível à edição manual em editores visuais?**

Em pipelines de integração e entrega contínua (CI/CD), o `sed` é preferível aos editores interativos (como `nano`, `vim` ou editores gráficos) pelos seguintes motivos técnicos:

- **Execução não interativa (Headless):** Pipelines rodam em servidores efêmeros e containers automatizados sem intervenção humana; editores visuais travam a execução aguardando teclas e entrada de usuário;
- **Determinismo e reprodutibilidade:** Como o comando é declarativo e baseado em regras exatas (expressões regulares), a alteração produz exatamente o mesmo resultado em dezenas ou centenas de servidores, eliminando erros humanos de digitação;
- **Velocidade e baixo consumo de recursos:** O `sed` processa arquivos linha por linha como um fluxo de texto (_stream_), exigindo memória mínima e executando alterações em milissegundos, mesmo em arquivos de configuração extensos;
- **Versionamento e auditabilidade (_Infrastructure as Code_):** O comando `sed` fica registrado dentro do script de deploy ou arquivo de pipeline (ex: `.github/workflows`), permitindo rastrear exatamente o que foi alterado e quando, algo impossível de auditar em edições manuais.

### Atividade 5: Experimentação com Inteligência Artificial

**No Linux Ubuntu, por que a permissão chmod 777 em diretórios de upload de um servidor web representa uma vulnerabilidade crítica de execução remota de código? Qual é a configuração correta de usuário, grupo e permissões octais para mitigar esse risco em aplicações web?**

Aplicar `chmod 777` em diretórios de upload concede permissão total de leitura, escrita e execução (`rwxrwxrwx`) para qualquer usuário do sistema, permitindo que um invasor envie um script malicioso (como uma _web shell_) e o execute diretamente no servidor.

#### Por que o `chmod 777` gera Execução Remota de Código (RCE)?

Quando o diretório de uploads está acessível publicamente via web e possui permissão `777`, o ataque ocorre em três etapas simples:

1. **Escrita irrestrita:** Qualquer processo ou usuário comprometido no sistema consegue gravar arquivos naquela pasta sem restrição de identidade.
2. **Upload de payload malicioso:** Se a aplicação tiver qualquer falha de validação no formulário de envio, um invasor pode subir um script executável (ex: `shell.php`, `.py` ou binário).
3. **Execução pelo servidor web:** Como a pasta tem permissão de leitura e execução global (`7`) e é servida pelo servidor web (Apache/Nginx), basta o invasor acessar a URL do arquivo enviado (ex: `https://site.com`) para que o servidor interprete o código e execute comandos remotos no sistema operacional.

#### Configuração correta para mitigar o risco

A mitigação segue o **Princípio do Menor Privilégio**, isolando a propriedade dos arquivos e bloqueando a execução de scripts na pasta de uploads:

| Elemento                   | Configuração Recomendada                                               | Justificativa Técnica                                                                                                                                               |
| :------------------------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Usuário (Dono)**         | Usuário de deploy / aplicação (ex: `ubuntu` ou `deploy`)               | Garante que o usuário do servidor web (`www-data`) não seja o dono dos arquivos e não possa alterar permissões.                                                     |
| **Grupo**                  | `www-data` (grupo padrão do Apache/Nginx no Ubuntu)                    | Permite conceder acesso controlado apenas ao processo do servidor web.                                                                                              |
| **Permissão do Diretório** | **`750`** (`rwxr-x---`) ou **`770`** (`rwxrwx---`) na pasta de uploads | O dono e o grupo `www-data` conseguem listar (`r`), gravar uploads (`w`) e atravessar (`x`) a pasta, enquanto "outros" usuários locais (`0`) não têm nenhum acesso. |
| **Permissão dos Arquivos** | **`640`** (`rw-r-----`) ou **`660`** (`rw-rw----`)                     | Remove completamente o bit de execução (`x`) dos arquivos enviados, impedindo que sejam rodados como binários ou scripts diretos.                                   |

#### Configuração mais segura (menor privilégio necessário)

- **Proprietário:** usuário da aplicação ou de implantação (ex.: `ubuntu` ou `appuser`)
- **Grupo:** grupo do servidor web (ex.: `www-data` no Ubuntu)
- **Permissões do diretório:** `750` ou `770` (quando o servidor web precisa gravar uploads)
- **Permissões dos arquivos:** `640` ou `660`

#### Boas práticas adicionais

- Não permitir execução de scripts em diretórios de upload (desativando interpretadores como PHP/CGI na configuração do Nginx/Apache).
- Armazenar uploads fora do diretório público da aplicação sempre que possível.
- Validar tipos e extensões de arquivos enviados utilizando listas de permissões (_allowlists_).
- Renomear os arquivos carregados pelos usuários.

#### Resumo das permissões

- **Permissão `777`:** Qualquer usuário pode escrever e potencialmente introduzir e executar código malicioso.
- **Permissão `770`:** Proprietário e grupo autorizado (ex: `www-data`) leem, escrevem e acessam; demais usuários não têm acesso.
- **Permissão `750`:** Proprietário escreve; apenas o grupo autorizado lê e acessa.
- **Permissão `700`:** Apenas o proprietário tem acesso.
- **Permissão `660`:** Proprietário e grupo autorizado leem e escrevem, mas sem permissão de execução; demais usuários não têm acesso.
- **Permissão `640`:** Proprietário lê e escreve, e o grupo autorizado apenas lê (sem escrita nem execução); demais usuários não têm acesso.
