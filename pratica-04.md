# PRÁTICA 04

## Etapa 4 • Testes HTTP e Acesso Remoto SSH

### Atividade 1: Execução e Diagnóstico HTTP com Shell Scripting (Requisito 09)

Comando executado:

```bash
python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &
```

Resposta do terminal:

```text
[1] 9756
```

Comando executado:

```bash
ss -tuln | grep 8080
```

Resposta do terminal:

```text
tcp    LISTEN 0        5          0.0.0.0:8080             0.0.0.0:*
```

Comando executado:

```bash
curl -I http://localhost:8080/api/server.js
```

Resposta do terminal:

```text
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.4
Date: Tue, 01 Dec 2026 08:54:42 GMT
Content-type: text/javascript
Content-Length: 989
Last-Modified: Thu, 08 Oct 2026 22:51:17 GMT
```

Comando executado:

```bash
echo 'export APP_API_URL="http://localhost:8080"' >> ~/.bashrc
```

Comando executado:

```bash
echo "alias check-api='curl -s -I \$APP_API_URL | head -n 1'" >> ~/.bashrc
```

Comando executado:

```bash
source ~/.bashrc
```

Comando executado:

```bash
check-api
```

Resposta do terminal:

```text
HTTP/1.0 200 OK
```

Comando executado:

```bash
pkill -f "http.server 8080" 2>/dev/null || true
```

Resposta do terminal:

```text
[1]+    Terminated      python3 -m http.server 8080 --directory backend > logs/api.log 2>&1
```

1. **O significado das principais informações retornadas pelo cabeçalho HTTP do curl -I (código de status HTTP, tipo de conteúdo MIME e servidor);**

- **Código de status HTTP (`HTTP/1.0 200 OK`):** Indica o resultado da requisição feita ao servidor. O código `200 OK` significa que o pedido foi bem-sucedido e o recurso solicitado (`/api/server.js`) foi encontrado e entregue sem erros, utilizando a versão `1.0` do protocolo HTTP.
- **Tipo de conteúdo MIME (`Content-type: text/javascript`):** Informa ao cliente (navegador ou terminal) qual é o formato dos dados enviados para que sejam interpretados da maneira correta. Aqui, o servidor identificou o arquivo .js e informou que se trata de um script JavaScript em formato de texto.
- **Servidor (`Server: SimpleHTTP/0.6 Python/3.14.4`):** Identifica o software web responsável por atender à requisição na porta `8080`. Ele mostra que a resposta foi gerada pelo servidor HTTP embutido do Python (módulo `SimpleHTTP/0.6` na versão `3.14.4`), iniciado anteriormente em segundo plano.

2. **Para que serve o arquivo ~/.bashrc e por que é necessário executar o comando source ~/.bashrc para que os novos aliases tenham efeito imediato na sessão atual.**

- **Para que serve o `~/.bashrc`:** É um arquivo oculto de configuração do interpretador de comandos **Bash**, localizado no diretório pessoal do usuário (`~`). Ele é executado automaticamente toda vez que uma nova sessão interativa de terminal é aberta, servindo para salvar personalizações permanentes, como variáveis de ambiente (`export`), atalhos de comandos (`alias`) e ajustes de aparência.
- **Por que executar `source ~/.bashrc`:** O terminal carrega o arquivo `~/.bashrc` na memória apenas no momento em que a janela/sessão é iniciada. Quando você edita o arquivo com a sessão já aberta (usando `echo ... >> ~/.bashrc`), o terminal atual não detecta as mudanças sozinho. O comando `source` força o shell atual a ler e executar o arquivo imediatamente, aplicando os novos aliases e variáveis sem a necessidade de fechar e abrir o terminal novamente.

### Atividade 2: Desafio Prático — Governança Criptográfica SSH (Requisito 10)

#### 1. Geração de Chaves Ed25519

Comandos executados:

```bash
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -C "deploy@app-producao.local" -f ~/.ssh/id_ed25519_app -N ""
```

- **`-t ed25519`:** Define o algoritmo moderno de curva elíptica.
- **`-C`:** Adiciona o comentário identificador na chave pública.
- **`-f`:** Especifica o caminho e o nome do arquivo de saída.
- **`-N ""`:** Define uma _passphrase_ vazia (necessário para automação CI/CD sem intervenção humana).

Resposta do terminal:

```text
Generating public/private ed25519 key pair.
Your identification has been saved in /home/ubuntu/.ssh/id_ed25519_app
Your public key has been saved in /home/ubuntu/.ssh/id_ed25519_app.pub
The key fingerprint is:
SHA256:N4UW5VQN1tAWAzqXYbi35q+EUTC7DUQDedNs14mbZBQ deploy@app-producao.local
The key's randomart image is:
+--[ED25519 256]--+
|         o**E#O+|
|         .***+=O|
|         o=*++..|
|        . oB+   |
|        S oo... |
|         . .oo  |
|          .o.   |
|          ..    |
|           .o.  |
+----[SHA256]-----+
```

---

#### 2. Hardening de Permissões

Comandos executados:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_app
```

---

#### 3. Autorização de Acesso

Comandos executados:

```bash
cat ~/.ssh/id_ed25519_app.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

---

#### 4. Auditoria da Estrutura

Comando executado:

```bash
ls -la ~/.ssh
```

**Resposta do terminal:**

```text
total 12
drwx------  2 ubuntu ubuntu 100 Dec  1 10:09 .
drwxr-x--- 17 ubuntu ubuntu 400 Dec  1 09:32 ..
-rw-------  1 ubuntu ubuntu 107 Dec  1 10:09 authorized_keys
-rw-------  1 ubuntu ubuntu 419 Dec  1 09:45 id_ed25519_app
-rw-r--r--  1 ubuntu ubuntu 107 Dec  1 09:45 id_ed25519_app.pub
```

---

#### Fundamentação Teórica das Permissões Octais

O serviço OpenSSH (`sshd`) opera por padrão com a diretiva `StrictModes yes`, recusando qualquer autenticação por chave caso o diretório ou os arquivos de credenciais possuam permissões abertas que exponham o acesso a outros usuários do sistema.

| Caminho                                           | Permissão Octal |  Simbólico   | Fundamentação Defensiva                                                                                                                                                                                                                             |
| :------------------------------------------------ | :-------------: | :----------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`~/.ssh`** (Diretório)                          |    **`700`**    | `drwx------` | Concede leitura (`4`), escrita (`2`) e execução/travessia (`1`) **apenas ao proprietário**. Impede que outros usuários listem os arquivos internos ou criem links simbólicos maliciosos no diretório.                                               |
| **`~/.ssh/id_ed25519_app`** (Chave Privada)       |    **`600`**    | `-rw-------` | Garante leitura (`4`) e escrita (`2`) **exclusivamente ao proprietário**, sem permissão de execução. Como a chave foi gerada sem _passphrase_ para automação CI/CD, qualquer leitura não autorizada permitiria o sequestro da identidade de deploy. |
| **`~/.ssh/authorized_keys`** (Chaves Autorizadas) |    **`600`**    | `-rw-------` | Restringe leitura e escrita **somente ao proprietário**. Evita que terceiros modifiquem o arquivo para injetar chaves públicas não autorizadas e obter acesso remoto ao servidor.                                                                   |
| **`~/.ssh/id_ed25519_app.pub`** (Chave Pública)   |    **`644`**    | `-rw-r--r--` | Permite leitura e escrita ao dono (`6`) e apenas leitura (`4`) aos demais usuários. Por ser a chave pública da criptografia assimétrica, sua visualização não compromete a segurança, mas apenas o dono pode alterá-la.                             |

### Atividade 3: [Pesquisa Autônoma - Além da Disciplina] Hardening do Daemon OpenSSH

- O hardening do OpenSSH no arquivo `/etc/ssh/sshd_config` baseia-se na **eliminação do acesso administrativo direto e na substituição de senhas estáticas por criptografia assimétrica.**

1. **Quais são e o que fazem as 3 diretivas de segurança fundamentais recomendadas para proteger servidores expostos à internet (PasswordAuthentication no, PermitRootLogin no e PubkeyAuthentication yes)?**

**Diretiva 1:** `PermitRootLogin no`

- **O que faz:** Bloqueia completamente o login direto do superusuário (`root`) via SSH, independentemente do método de autenticação.
- **Impacto na segurança:** Obriga o administrador a autenticar-se primeiro com um usuário comum sem privilégios e, posteriormente, escalar privilégios localmente (via sudo ou su). Isso cria uma camada dupla de defesa e garante rastreabilidade nos logs de auditoria sobre quem executou ações administrativas.

**Diretiva 2:** `PubkeyAuthentication yes`

- **O que faz:** Habilita o método de autenticação baseado em pares de chaves criptográficas assimétricas (chave pública armazenada no servidor em `~/.ssh/authorized_keys` e chave privada mantida em sigilo pelo cliente).
- **Impacto na segurança:** Permite validar a identidade do cliente por meio de desafios matemáticos sem nunca transmitir o segredo (a chave privada) pela rede.

**Diretiva 3:** `PasswordAuthentication no`

- **O que faz:** Desativa o mecanismo tradicional de autenticação interativa baseada em senha.
- **Impacto na segurança:** Impede que qualquer tentativa de conexão apresente um prompt de senha. Se o cliente não possuir uma chave privada válida correspondente à pública autorizada, a conexão é imediatamente encerrada pelo daemon `sshd`.

2. **Por que manter a autenticação tradicional por login e senha aberta na porta 22 torna o servidor vulnerável a ataques automatizados de força bruta e dicionário?**

Manter o login por senha ativo na porta padrão expõe o servidor a riscos severos pelos seguintes fatores técnicos:

- **Descoberta massiva e imediata (Varredura na Porta 22):** A porta TCP 22 é o padrão global do protocolo SSH. Botnets e ferramentas automatizadas realizam varreduras contínuas em toda a faixa de endereços IPv4 públicos; assim que um servidor responde na porta 22, ele se torna alvo imediato de scripts de ataque.
- **Ataques de Dicionário e Força Bruta:** Senhas humanas possuem entropia limitada (comprimento finito e caracteres previsíveis). Scripts automatizados testam milhares de combinações por minuto utilizando listas de credenciais vazadas (_credential stuffing_), dicionários de senhas comuns e nomes de usuários padrão (como `root`, `admin`, `ubuntu`, `user`).
- **Fator probabilístico versus impossibilidade matemática:** Em um ataque contra senhas, o invasor precisa apenas acertar uma combinação simples (ex: 8 a 12 caracteres) por tentativa e erro. Já uma chave criptográfica moderna (como **Ed25519** ou **RSA de 4096 bits**) possui um espaço de chaves astronomicamente grande, tornando a quebra por força bruta computacionalmente inviável.
- **Degradação de recursos (DoS indireto):** Mesmo quando o invasor não descobre a senha, o processamento contínuo de milhares de requisições de autenticação falhas consome ciclos de CPU, memória e infla os arquivos de log (`/var/log/auth.log ou journald`), podendo degradar o desempenho do servidor.

### Atividade 4: Experimentação com Inteligência Artificial

**No Linux, por que o cliente OpenSSH se recusa terminantemente a utilizar uma chave privada caso ela esteja com permissão 644 ou 777, exibindo o erro 'Permissions are too open'? Explique a fundamentação técnica de segurança defensiva por trás dessa decisão de projeto.**

O cliente OpenSSH bloqueia chaves privadas com permissões `644` ou `777` porque **qualquer outro usuário ou processo comprometido no mesmo sistema poderia ler a chave e sequestrar sua identidade digital.**

Essa trava é uma medida rigorosa de **segurança defensiva** (conhecida como fail-safe defaults ou "padrão seguro contra falhas") que impede a operação até que o risco de exposição local seja eliminado.

1. O Problema das Permissões `644` e `777`

No modelo de permissões do Linux (POSIX), os três dígitos representam, respectivamente, os direitos do dono (owner), do grupo (group) e de outros usuários (others):

| Permissão | Notação      | Quem pode ler a chave privada?          | Risco de Segurança                                          |
| :-------- | :----------- | :-------------------------------------- | :---------------------------------------------------------- |
| **`644`** | `-rw-r--r--` | Dono, Grupo e **Todos os usuários**     | Qualquer conta ou daemon no servidor pode copiar a chave.   |
| **`777`** | `-rwxrwxrwx` | **Todos** (leitura, escrita e execução) | Além de roubar, qualquer um pode alterar ou apagar a chave. |
| **`600`** | `-rw-------` | **Apenas o dono**                       | Único estado aceito para chaves sem senha ou uso padrão.    |

2. Fundamentação Técnica da Segurança Defensiva

- **Princípio do Menor Privilégio:** Uma chave privada funciona como uma assinatura criptográfica irrefutável. Nenhuma entidade além do próprio usuário legítimo tem necessidade técnica de lê-la.
- **Contenção de Movimentação Lateral:** Em ambientes multiusuário (como servidores compartilhados ou máquinas corporativas), se um atacante comprometer uma conta de baixo privilégio (como o usuário `www-data` de um servidor web), ele fará uma varredura nos diretórios `/home/*/.ssh/`. Com permissão `644`, o atacante rouba sua chave privada e usa sua identidade para acessar outros servidores críticos na rede.
- **Proteção contra Erro Humano (Fail-Safe):** Ao copiar chaves via pendrive (formatado em FAT32/NTFS, que não suporta permissões Linux) ou extraí-las de arquivos `.zip`, o sistema operacional frequentemente atribui permissões amplas por padrão (`644 ou 755`). O OpenSSH aborta a conexão propositalmente para forçar o administrador a corrigir a falha (`chmod 600`) antes de usar a credencial.
- **Mitigação de Chaves sem Passphrase:** Como muitas chaves de automação ou de usuários comuns não possuem senha de proteção (passphrase), a permissão do sistema de arquivos é a única barreira de defesa impedindo o uso imediato da chave por terceiros.

3. Como corrigir

Para atender à exigência do OpenSSH, restrinja o acesso apenas ao proprietário do arquivo:

Comando a ser executado no terminal:

```bash
chmod 600 ~/.ssh/sua_chave_privada
```
