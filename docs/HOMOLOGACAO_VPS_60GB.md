# Homologação em VPS de 60 GB

Roteiro para validar a branch de desenvolvimento do DNS Center em um ambiente
isolado. Este documento não autoriza publicação em produção.

## Princípios de segurança

- Usar uma VPS dedicada à homologação, com Debian compatível e cerca de 60 GB.
- Não copiar `.env`, banco, certificados, chaves TSIG, tokens ou backups de produção.
- Não apontar nameservers públicos, agentes operacionais ou IPs de produção para a VPS.
- Usar domínios reservados para teste, dados fictícios e credenciais exclusivas.
- Manter firewall restritivo e acesso administrativo por chave SSH própria do ambiente.
- Reservar espaço para imagens atual/anterior, volumes, backup e rollback; não contornar o precheck.

## Instalação com imagens versionadas do GitHub

A versão candidata `v1.3.70-rc.1` reúne as mudanças dos PRs #3 a #6 no
commit `5d1f90f82f39cd28080b8b05f3da97f2c7a04e0e`. A instalação usa o
`deploy/dns-center-deploy` e o `compose.production.yaml` da mesma tag das
imagens. O instalador é executado a partir do checkout, pois carrega arquivos
do repositório pelo caminho relativo ao script.

1. Prepare uma VM Linux amd64 compatível, com acesso administrativo, Docker
   Engine, Docker Compose v2, Git, Bash, systemd e nftables. Reserve espaço
   para carregar as imagens, manter o PostgreSQL e fazer backup. O instalador
   executa o precheck de disco e ativa o timer de firewall do agente.
2. Defina o hostname de teste e gere configuração, chave Laravel, senha do
   PostgreSQL e certificado TLS exclusivos da VM. Defina o mesmo hostname em
   `APP_URL` e `NGINX_HOST`. Para acesso privado, confirme que o hostname
   resolve para a VM e que os clientes confiam no certificado.
3. Baixe os arquivos da
   [versão candidata no GitHub Releases](https://github.com/TrevizamNetwork001/painel-para-dns-autoritativo/releases/tag/v1.3.70-rc.1)
   e valide a integridade antes de carregar as imagens. Execute os comandos
   abaixo no diretório que contém o arquivo de imagens e o checksum.

   ```bash
   sha256sum -c SHA256SUMS
   sudo docker load -i dns-center-v1.3.70-rc.1-linux-amd64.tar.gz
   git clone --branch v1.3.70-rc.1 https://github.com/TrevizamNetwork001/painel-para-dns-autoritativo.git dns-center
   cd dns-center
   git rev-parse HEAD
   ```

4. Prepare `/etc/dns-center/deployment.env` e `/etc/dns-center/app.env` a
   partir dos modelos em `deploy/`, ambos com modo `0600`. No primeiro,
   configure `DNS_CENTER_VERSION=v1.3.70-rc.1`,
   `DNS_CENTER_APP_IMAGE=dns-center-app` e
   `DNS_CENTER_WEB_IMAGE=dns-center-web`. Confirme os diretórios externos de
   estado, backup e certificado. O Nginx espera `fullchain.pem` e `privkey.pem`
   em `live/<NGINX_HOST>/` dentro do diretório de certificados configurado.
5. Com os arquivos, o certificado e as imagens presentes, execute o
   instalador versionado e confirme o estado.

   ```bash
   sudo ./deploy/dns-center-deploy install v1.3.70-rc.1
   sudo ./deploy/dns-center-deploy status
   ```

6. Valide HTTPS e `/up`, crie o administrador inicial com o comando
   `dns-center:create-admin` do Artisan e configure o 2FA. Antes de promover
   a versão, complete a validação DNS, teste o backup e ensaie o rollback.
   Use `update <versão>` em uma VM que já tenha uma instalação registrada.

## 1. Preparar a VPS

1. Atualizar o Debian e instalar somente os pacotes aprovados para Docker Engine,
   Docker Compose, Git e certificados HTTPS.
2. Criar os diretórios externos definidos em `deploy/deployment.env.example`.
3. Instalar o Disk Guard e os agendamentos conforme `deploy/README.md`.
4. Confirmar capacidade com `df -h` e executar o precheck antes de pulls ou builds.
5. Configurar monitoramento de disco, containers, HTTPS e disponibilidade da aplicação.

## 2. Obter o código isolado

```bash
git clone https://github.com/TrevizamNetwork001/painel-para-dns-autoritativo.git
cd painel-para-dns-autoritativo
git fetch origin feature/dns-center-ux-ops
git switch --track origin/feature/dns-center-ux-ops
git status --short
```

Registrar o hash testado com `git rev-parse HEAD`. Não fazer merge com `main` durante
a homologação.

## 3. Configurar o ambiente de teste

1. Criar arquivos de ambiente fora do repositório a partir dos modelos em `deploy/`.
2. Gerar `APP_KEY`, senhas PostgreSQL/Redis e certificados exclusivos de homologação.
3. Usar nomes de imagens e rede que não coincidam com produção.
4. Configurar hostnames internos ou um subdomínio de teste sem delegação DNS pública.
5. Conferir que arquivos reais de ambiente estejam com modo `0600` e ignorados pelo Git.

## 4. Banco e dados fictícios

1. Criar PostgreSQL e Redis exclusivos do ambiente.
2. Executar migrations somente no banco de homologação.
3. Popular empresas, usuários, domínios, registros, servidores e estados fictícios.
4. Cobrir listas vazias, textos longos, permissões administrativas e não administrativas.
5. Nunca restaurar um dump de produção nesta fase inicial.

## 5. Dependências, testes e assets

1. Instalar dependências PHP e JavaScript com os lockfiles do repositório.
2. Executar os testes Laravel e as validações estáticas disponíveis.
3. Compilar os assets Vite e confirmar a geração e leitura do manifesto.
4. Construir as imagens somente após `deploy/disk-precheck.sh` retornar `PRECHECK_OK`.
5. Registrar versões das ferramentas, hashes das imagens e consumo de disco antes/depois.

## 6. Homologação funcional e visual

Validar em Chromium, nos temas dark e light, as resoluções 1920x1080, 1440x900,
1366x768, 1024x768, 768x1024 e 390x844. Cobrir dashboard, servidores,
nameservers, domínios, registros, zonas reversas, auditoria, usuários, empresas,
configurações, perfil e telas do agente.

Para cada tela, conferir listas preenchidas e vazias, textos longos, modais,
erros de formulário, navegação por teclado, contraste, rolagem interna das tabelas
e ausência de overflow horizontal na página.

Também validar CSRF, permissões, métodos HTTP, pesquisa, filtros, criação e edição
com dados fictícios. Operações de publicação DNS devem usar apenas BIND e agentes
descartáveis, em rede isolada e sem transferência para servidores públicos.

## 7. Backup e rollback

1. Criar um backup do banco de homologação e executar uma restauração de prova.
2. Validar o armazenamento externo com credenciais exclusivas de teste, se aplicável.
3. Manter as imagens imutáveis da versão candidata e da versão anterior.
4. Ensaiar rollback no ambiente isolado e confirmar aplicação, web, fila, scheduler,
   PostgreSQL e Redis saudáveis após a reversão.
5. Registrar tempo de indisponibilidade, consumo máximo de disco e evidências.

## Critérios de saída

A branch somente pode seguir para planejamento de release após testes Laravel,
build Vite, homologação dark/light, fluxos DNS isolados, backup e rollback aprovados.
Falha de precheck, falta de espaço, segredo de produção ou integração com agente/DNS
operacional interrompe a homologação até correção segura.
