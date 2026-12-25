# Compartilhamento de Arquivos em Rede Local com Samba — Void Linux

## 1. Visão geral

Este projeto implementa um servidor de compartilhamento de arquivos em uma rede local utilizando o protocolo SMB (Server Message Block), através do Samba.

O objetivo é permitir a comunicação e transferência bidirecional de arquivos entre um computador com Void Linux e um dispositivo Android conectado à mesma rede Wi-Fi.

O compartilhamento utiliza autenticação por usuário e senha, restringindo o acesso a um diretório específico do sistema.

### 1.1 Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Void Linux | Sistema operacional do servidor |
| Samba | Serviço de compartilhamento SMB |
| runit | Gerenciamento de serviços |
| nftables | Firewall e controle de tráfego |
| SMB2 ou superior | Protocolo de compartilhamento |
| Android / Samsung Meus Arquivos | Cliente de acesso aos arquivos |
| TCP 445 | Porta de comunicação SMB |

## 2. Arquitetura

A arquitetura utiliza o computador como servidor SMB e o dispositivo Android como cliente.

```text
                 REDE WI-FI LOCAL
                        |
              +---------+---------+
              |                   |
        COMPUTADOR              ANDROID
        Void Linux           Samsung Galaxy
              |                   |
          Samba SMB          Meus Arquivos
              |                   |
          TCP 445  <---------->   |
              |
       Diretório compartilhado
              |
       /home/<usuario>/Documents/share
```

A comunicação ocorre exclusivamente pela rede local, sem necessidade de exposição do serviço à Internet.

## 3. Instalação do Samba

A instalação foi realizada utilizando o gerenciador de pacotes XBPS.

```bash
sudo xbps-install -S samba
```

O pacote instalado disponibiliza os seguintes componentes:

- `smbd`: servidor responsável pelo compartilhamento de arquivos.
- `nmbd`: serviço auxiliar de resolução de nomes NetBIOS.
- Arquivo de configuração: `/etc/samba/smb.conf`.
- Scripts de serviço: `/etc/sv/smbd` e `/etc/sv/nmbd`.

O cliente `smbclient` não estava disponível inicialmente no sistema.

## 4. Configuração do diretório compartilhado

O diretório disponibilizado na rede foi criado em:

```text
/home/<usuario>/Documents/share
```

Criação do diretório:

```bash
mkdir -p ~/Documents/share
```

Permissões:

```bash
chmod 700 ~/Documents/share
```

A permissão `700` permite que somente o proprietário tenha acesso direto ao diretório no sistema de arquivos Linux.

O compartilhamento não disponibiliza automaticamente todo o diretório pessoal do usuário.

## 5. Configuração do Samba

O arquivo principal de configuração é:

```text
/etc/samba/smb.conf
```

A configuração utilizada para o compartilhamento segue o modelo:

```ini
[global]
    workgroup = WORKGROUP
    server string = Linux File Server
    server role = standalone server
    security = user
    map to guest = Never
    server min protocol = SMB2
    smb ports = 445
    log file = /var/log/samba/%m.log
    max log size = 50

[share]
    path = /home/<usuario>/Documents/share
    browseable = yes
    read only = no
    guest ok = no
    valid users = <usuario>
    create mask = 0600
    directory mask = 0700
```

### 5.1 Descrição dos parâmetros

| Parâmetro | Descrição |
|---|---|
| `workgroup` | Grupo de trabalho da rede |
| `server role` | Define o servidor como independente |
| `security = user` | Exige autenticação por usuário |
| `map to guest` | Impede o mapeamento automático de usuários desconhecidos para convidados |
| `server min protocol` | Define SMB2 como versão mínima |
| `smb ports` | Define a porta TCP utilizada pelo SMB |
| `path` | Caminho do diretório compartilhado |
| `browseable` | Permite visualizar o compartilhamento |
| `read only = no` | Permite operações de escrita |
| `guest ok = no` | Desabilita acesso anônimo |
| `valid users` | Restringe os usuários autorizados |
| `create mask` | Define permissões dos arquivos criados |
| `directory mask` | Define permissões dos diretórios criados |

### 5.2 Validação da configuração

Para verificar a sintaxe e os parâmetros:

```bash
sudo testparm -s
```

O resultado esperado é:

```text
Loaded services file OK.
Server role: ROLE_STANDALONE
```

A validação também permite identificar parâmetros desconhecidos e problemas na configuração.

## 6. Autenticação

O Samba possui um banco próprio de autenticação, separado das contas do sistema operacional.

Para cadastrar um usuário:

```bash
sudo smbpasswd -a <usuario>
```

Para listar os usuários cadastrados:

```bash
sudo pdbedit -L
```

A autenticação é realizada utilizando as credenciais cadastradas no Samba.

A senha SMB não precisa ser igual à senha da conta Linux.

## 7. Gerenciamento de serviços com runit

O Void Linux utiliza runit para gerenciamento dos serviços do sistema, em vez de systemd.

O pacote Samba disponibiliza os serviços:

```text
/etc/sv/smbd/
/etc/sv/nmbd/
```

### 7.1 Inicialização do smbd

O script `/etc/sv/smbd/run` contém:

```bash
#!/bin/sh

exec 2>&1

[ -r ./conf ] && . ./conf

mkdir -p /run/samba
mkdir -p /run/lock/samba

exec smbd -F ${OPTS:--d1}
```

O próprio serviço cria os diretórios temporários necessários antes de iniciar o servidor.

### 7.2 Ativação automática

O serviço é habilitado por meio de um link simbólico:

```bash
sudo ln -s /etc/sv/smbd /var/service/
```

Verificação do estado:

```bash
sudo sv status smbd
```

Iniciar:

```bash
sudo sv up smbd
```

Interromper:

```bash
sudo sv down smbd
```

Reiniciar:

```bash
sudo sv restart smbd
```

O serviço `nmbd` não foi habilitado, pois o acesso pode ser realizado diretamente pelo endereço IP do servidor, sem depender da resolução de nomes NetBIOS.

Como consequência, o Android não localiza o servidor automaticamente na rede: a conexão no Samsung Meus Arquivos precisa ser feita manualmente, informando o endereço IPv4 do servidor.

## 8. Firewall e segurança de rede

O firewall do sistema utiliza nftables, com regras gerenciadas pela infraestrutura iptables-nft.

A política de entrada utiliza `DROP` como padrão.

Foi identificada uma regra permitindo conexões TCP na porta 445 provenientes da sub-rede local, pela interface Wi-Fi.

Modelo lógico da regra:

```text
Interface: <INTERFACE_WIFI>
Origem: <REDE_LOCAL/CIDR>
Protocolo: TCP
Porta de destino: 445
Ação: ACCEPT
```

A regra foi observada na cadeia `INPUT` do IPv4.

Também foi identificado tráfego atingindo essa regra durante as verificações.

A persistência da configuração foi verificada nos arquivos do sistema: o serviço `iptables` está habilitado em `/var/service/iptables` e o script `/etc/sv/iptables/run` executa `iptables-restore -w 3 /etc/iptables/iptables.rules` na inicialização. Não existe `/etc/nftables.conf`, e o serviço `/etc/sv/nftables` não está habilitado; as regras são aplicadas ao nftables pela infraestrutura iptables-nft.

A linha correspondente no arquivo persistente (fragmento da cadeia `*filter`, com os dados do ambiente substituídos por placeholders) é:

```text
-A INPUT -s <REDE_LOCAL/CIDR> -i <INTERFACE_WIFI> -p tcp -m tcp --dport 445 -m conntrack --ctstate NEW -j ACCEPT
```

> **Nota técnica:** a linha executável acima é um fragmento do ruleset existente em `/etc/iptables/iptables.rules`, que já contém a política `INPUT DROP` e as regras de loopback, conexões estabelecidas e SSH. A validação foi feita por inspeção da configuração persistente e do serviço habilitado no boot; a confirmação do comportamento após uma reinicialização completa ainda está pendente (item 5 do checklist em 11.1).

### 8.1 Medidas de segurança

- Exigir autenticação para acessar o compartilhamento.
- Não permitir acesso anônimo.
- Restringir o acesso ao diretório configurado.
- Utilizar SMB2 ou versão superior.
- Restringir a porta TCP 445 à rede local.
- Não realizar redirecionamento da porta 445 no roteador.
- Manter permissões restritivas no diretório compartilhado.

## 9. Acesso pelo Android

O acesso ao compartilhamento é realizado pelo aplicativo Samsung Meus Arquivos, utilizando a funcionalidade de armazenamento de rede.

### 9.1 Parâmetros de conexão

| Campo | Configuração |
|---|---|
| Endereço | Endereço IPv4 local do servidor |
| Porta | 445 |
| Usuário | Credencial cadastrada no Samba |
| Senha | Senha SMB |
| Acesso anônimo | Desabilitado |
| Nome de exibição | Nome escolhido pelo usuário |
| Compartilhamento | `share` |

O nome de exibição é apenas um identificador visual da conexão no aplicativo. O nome efetivo do compartilhamento é definido pela seção correspondente no `smb.conf`.

### 9.2 Transferência de arquivos

O compartilhamento foi planejado para permitir:

- Envio de arquivos do Android para o computador.
- Download de arquivos do computador para o Android.
- Navegação pelo conteúdo do diretório compartilhado.
- Gerenciamento dos arquivos conforme as permissões configuradas.

### 9.3 Conexão manual

Como o serviço `nmbd` não está habilitado, o servidor não aparece automaticamente na listagem de dispositivos do aplicativo. A conexão foi realizada manualmente, informando:

- Endereço: IPv4 local do servidor.
- Usuário e senha cadastrados no Samba.
- Nome do compartilhamento `share`, conforme definido na seção correspondente do `smb.conf`.

Imagem de referência da configuração no aplicativo:

![Referência de configuração no Samsung Meus Arquivos](WhatsApp%20Image%202026-12-25%20at%2010.55.13.jpeg)

## 10. Diagnóstico e manutenção

### 10.1 Verificar o serviço

```bash
sudo sv status smbd
```

### 10.2 Verificar a porta SMB

```bash
sudo ss -lntp | grep ':445'
```

### 10.3 Verificar o endereço IPv4

```bash
ip -4 -br addr
```

### 10.4 Verificar as configurações

```bash
sudo testparm -s
```

### 10.5 Verificar os usuários Samba

```bash
sudo pdbedit -L
```

### 10.6 Verificar as permissões do diretório

```bash
ls -ld ~/Documents/share
```

### 10.7 Verificar as regras do firewall

```bash
sudo nft list ruleset
```

### 10.8 Verificar os logs

```bash
sudo sv status smbd
```

Os logs do serviço são encaminhados pelo `vlogger`, conforme o script localizado em:

```text
/etc/sv/smbd/log/run
```

## 11. Testes de funcionamento

Os seguintes testes devem ser realizados para validar a implementação.

| Teste | Resultado |
|---|---|
| Instalação do Samba | Concluído |
| Disponibilidade dos scripts runit | Concluído |
| Configuração reconhecida pelo testparm | Concluído |
| Serviço smbd ativo | Concluído |
| Porta TCP 445 em escuta | Concluído |
| Endereço IPv4 identificado | Concluído |
| Regra de firewall identificada | Concluído |
| Diretório compartilhado criado | Concluído |
| Cadastro do usuário Samba | Concluído |
| Autenticação pelo Android | Concluído (conexão manual) |
| Download de arquivos | Concluído |
| Upload de arquivos | A confirmar |
| Acesso sem autenticação | A confirmar |

### 11.1 Checklist de validação final

Situação dos itens de validação final (marcados apenas após confirmação no ambiente):

- [x] **Autenticação:** confirmar que `sudo pdbedit -L` lista o usuário cadastrado (saída no formato `<usuario>:<UID>:<descrição>`).
- [x] **Android:** confirmar que o Samsung Meus Arquivos consegue conectar ao compartilhamento (conexão manual por IP, usuário, senha e compartilhamento `share`).
- [ ] **Upload e download:** download (servidor → Android) confirmado com transferência de imagem; resta testar o upload (Android → servidor).
- [ ] **Persistência:** reiniciar o computador e verificar se o `smbd` inicia automaticamente.
- [ ] **Firewall persistente:** confirmar que a regra TCP 445 permanece após reinicialização (configuração persistente validada em `/etc/iptables/iptables.rules`, carregada por `/etc/sv/iptables/run`).

## 12. Considerações finais

A implementação utiliza o Samba para disponibilizar um diretório específico do computador na rede local, permitindo a comunicação com dispositivos Android através do protocolo SMB.

A utilização de autenticação, permissões restritivas no sistema de arquivos e regras de firewall reduz a exposição do serviço e limita o acesso aos dispositivos autorizados na rede local.

A arquitetura também permite que o compartilhamento permaneça disponível após reinicializações do sistema, utilizando o gerenciamento de serviços runit.

## 13. Referências

- [Samba Documentation](https://www.samba.org/samba/docs/)
- [Void Linux Handbook](https://docs.voidlinux.org/)
- [Void Linux — Services and Daemons](https://docs.voidlinux.org/config/services/index.html)
- [nftables Documentation](https://wiki.nftables.org/)

## 14. Histórico de alterações

| Data | Alteração |
|---|---|
| 25/12/2026 | Instalação do Samba e identificação dos serviços runit |
| 25/12/2026 | Configuração do compartilhamento e permissões |
| 25/12/2026 | Verificação do serviço, porta TCP 445 e firewall |
| 25/12/2026 | Reinício do smbd via runit e registro da conexão manual pelo Android |
| 25/12/2026 | Validação da regra persistente de TCP 445 em `/etc/iptables/iptables.rules` |
| 25/12/2026 | Confirmação da conexão pelo Android e do download de imagem do servidor |
| 25/12/2026 | Confirmação do cadastro do usuário Samba via `pdbedit -L` |
| 25/12/2026 | Documentação da implementação |
