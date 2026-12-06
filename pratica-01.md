# PRÁTICA 01

## Etapa 1 • Estrutura de Servidor Web

### Atividade 1: Navegação, Inspeção e Deploy Atômico (Requisito 01 e 03)

1. **Qual é a diferença entre a saída de um comando ls comum e o comando ls -la? Que tipo de arquivos a flag -a tornou visíveis?**

O comando ls comum exibe apenas os nomes dos arquivos e pastas visíveis, enquanto o ls -la combina duas opções para mostrar todos os itens (inclusive os ocultos) em formato de lista detalhada.

No terminal, a diferença aparece claramente:

- ls (comum): Lista os itens lado a lado, exibindo apenas os nomes de arquivos e diretórios regulares (README.md, backend, config, etc.).

- ls -la (com flags): Une as flags -l (long format, formato longo) e -a (all, todos), exibindo um item por linha com informações completas:
  - Tipo de arquivo e permissões (ex: d para diretório, - para arquivo comum, l para link simbólico, seguido de rwxrwxr-x).
  - Número de links (ex: 7, 4, 1).
  - Dono e grupo (ubuntu ubuntu).
  - Tamanho em bytes (ex: 1172, 200).
  - Data e hora da última modificação (Nov 30 17:12, Oct 8 22:53).
  - Destino de links simbólicos (como mostra em current-api -> backend/api).

A flag -a revela arquivos e diretórios ocultos — no Linux, qualquer item cujo nome começa com um ponto (.).
Na saída do terminal, os itens ocultos que passaram a aparecer são:

- . (um ponto): Representa o diretório atual (~/linux/app-producao).
- .. (dois pontos): Representa o diretório pai, um nível acima (~/linux).

2. **O que o comando ln -s realizou? Por que a criação de links simbólicos para apontar para a versão ativa de uma aplicação (current-api) é uma prática padrão na indústria para atualizações e deploys atômicos (zero downtime)?**

O comando ln -s backend/api current-api criou um link simbólico (um atalho dinâmico no sistema de arquivos) chamado current-api que aponta para o diretório backend/api.

O comando ls -l current-api confirmou que o link simbólico já está ativo e apontando corretamente para backend/api

A criação de links simbólicos como o current-api é padrão na indústria porque permite alternar a versão ativa de uma aplicação de forma instantânea, sem derrubar o serviço para os usuários (zero downtime). Na prática, o servidor web fica configurado para ler sempre o endereço fixo do link simbólico, enquanto o código real de cada atualização é preparado e compilado isoladamente em pastas versionadas (como releases/v1 e releases/v2).

Quando a nova versão está completamente pronta, o link current-api é redirecionado para a nova pasta em frações de milissegundo, evitando que os usuários acessem arquivos pela metade ou enfrentem falhas durante o processo. Além disso, essa estratégia evita a necessidade de reconfigurar o servidor a cada atualização e garante um rollback imediato: caso surja algum bug crítico, basta apontar o link de volta para a versão anterior para restaurar o sistema na hora.

### Atividade 2: Desafio Prático — Limpeza de Resíduos e Governança (Requisito 01 e 02)

1. **Elaborar e executar no terminal um comando (ou sequência de comandos) para localizar e remover com segurança todos os arquivos .tmp presentes no projeto;**

Localizando os arquivos .tmp:

```bash
find . -type f -name "*.tmp"
```

Foram localizados 3 arquivos:

```text
./backend/temp_debug.tmp
./temp_build.tmp
.logs/cache_antigo.tmp
```

Removendo os arquivos .tmp:

```bash
find . -type f -name "*.tmp" -delete
```

O -type f garante que apenas arquivos sejam afetados, e o -delete remove cada item encontrado sem precisar combinar com rm. O find -delete funciona apenas dentro do find, removendo arquivos encontrados por uma busca. É ideal para exclusão baseada em critérios (nome, data, tamanho etc.).

Confirmando a remoção dos arquivos:

```bash
find . -name "*.tmp"
```

2. **Copiar o modelo oficial config/env.template para o local de configuração ativa backend/.env;**

Utilização do comando cp para duplicar o template mantendo o arquivo original intacto:

```bash
cp config/env.template backend/.env
```

Confirmando a duplicação do template:

```bash
ls -la backend/.env
```

Resposta do terminal:

```text
-rw-r--r-- 1 ubuntu ubuntu 138 Nov 30 19:18 backend/.env
```

3. **Criar ou ajustar o arquivo .gitignore para assegurar que arquivos temporários (_.tmp), logs de execução (logs/_.log) e o arquivo sensível de credenciais (backend/.env) não sejam incluídos no controle de versão.**

Utilização do operador >> (append) com um bloco EOF para adicionar as três regras no final do arquivo .gitignore (criando o arquivo caso ele ainda não exista, sem apagar regras anteriores):´

```bash
cat << 'EOF' >> .gitignore
*.tmp
logs/*.log
backend/.env
EOF
```

Confirmando a adição das regras:

```bash
cat .gitignore
```

Resposta do teminal:

```text
*.tmp
logs/*.log
backend/.env
```

### Atividade 3: [Pesquisa Autônoma - Além da Disciplina] Filtros de Tempo e Tamanho no Find (Requisito 03)

1. **Como você estruturaria um comando find para listar apenas arquivos modificados nos últimos 7 dias dentro do diretório logs/?**

```bash
find logs/ -type f -mtime -7
```

- logs/: Diretório alvo da busca;
- -type f: Restringe a busca apenas a arquivos regulares (ignora diretórios e links);
- -mtime -7: Filtra arquivos cujo conteúdo foi modificado há menos de 7 períodos de 24 horas (últimos 7 dias).

2. **Qual a diferença técnica essencial entre os parâmetros -mtime -7 e -mtime +7?**

De acordo com a man page do find, o tempo é medido em períodos inteiros de 24 horas contados para trás a partir do momento atual (desprezando frações de dia):

- -mtime -7 (menor que 7): Seleciona arquivos modificados há menos de 7 dias (entre 0 e 6 períodos completos de 24 horas atrás — ou seja, os mais recentes).
- -mtime +7 (maior que 7): Seleciona arquivos modificados há mais de 7 dias (a partir de 8 períodos completos de 24 horas atrás — ou seja, os mais antigos).

(Observação: -mtime 7, sem sinal, seleciona exatamente arquivos modificados no 7º dia anterior.)

3. **Como adicionar a flag -size para filtrar apenas arquivos com mais de 10 megabytes?**

Incuindo -size +10M ao comando:

```bash
find logs/ -type f -mtime -7 -size +10M
```

- +10M: O sinal + indica "estritamente maior que" e o sufixo M (maiúsculo) especifica megabytes (unidades de \(1024 \times 1024\) bytes, ou MiB, conforme padrão do GNU find).

### Atividade 4: Experimentação com Inteligência Artificial

1. **Diferenças entre os comandos `file` e `stat`:**

A diferença fundamental é que o comando `stat` lê os metadados do arquivo no sistema de arquivos, enquanto o `file` analisa o conteúdo interno para descobrir o tipo real dos dados.

No Linux, extensões no nome (como .jpg, .sh ou .txt) são apenas convenções visuais para o usuário e não definem o que o arquivo realmente é.

- **`stat`:**
  - O que analisa: Metadados do inode (estrutura do sistema);
  - Informações exibidas: Tamanho em bytes, permissões (chmod), dono (UID/GID), número do inode e carimbos de data/hora (acesso, modificação e alteração);
  - Exemplo de uso: Saber quando um arquivo foi modificado pela última vez ou quem é o dono.

- **`file`:**
  - O que analisa: Os bytes internos do próprio arquivo;
  - Informações exibidas: O formato real dos dados (ex: JPEG image data, ASCII text, Bourne-Again shell script);
  - Exemplo de uso: Descobrir o que há dentro de um arquivo desconhecido ou sem extensão.

2. Como o `file` identifica arquivos sem extensão?

No Linux, extensões são apenas convenções visuais. O comando `file` descobre o tipo real executando três testes sequenciais:

- **Sistema de Arquivos:** Verifica se é um arquivo comum, diretório, link simbólico ou dispositivo.
- **Números Mágicos (_Magic Numbers_):** Lê os primeiros bytes (cabeçalho) do arquivo e compara com um banco de assinaturas do sistema (`/usr/share/misc/magic.mgc`).
  - _Imagem JPEG:_ Começa com a assinatura hexadecimal `FF D8 FF`.
  - _Script Executável:_ Começa com o _shebang_ `#!` seguido do interpretador (ex: `#!/bin/bash`).
- **Teste de Linguagem:** Se não houver assinatura binária, analisa a codificação dos caracteres (como **ASCII** ou **UTF-8**) e palavras-chave para identificar texto simples ou código-fonte.

3. Teste prático no terminal:

Comando executado:

```bash
file backend/api/server.js
```

Resposta do terminal:

```text
backend/api/server.js: JavaScript source, ASCII text
```

Comando executado:

```bash
stat backend/api/server.js
```

Resposta do terminal:

```text
  File: backend/api/server.js
  Size: 989         Blocks: 8          IO Block: 4096   regular file
Device: 0,31        Inode: 12922       Links: 1
Access: (0644/-rw-r--r--)  Uid: ( 1000/  ubuntu)   Gid: ( 1000/  ubuntu)
Access: 2026-11-30 20:23:02.956769057 +0000
Modify: 2026-10-08 22:51:17.000000000 +0000
Change: 2026-11-30 17:09:34.852808175 +0000
 Birth: 2026-11-30 17:09:34.852776805 +0000
```
