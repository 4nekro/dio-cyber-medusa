# Ataques de força bruta com Medusa em ambiente controlado

Projeto do bootcamp de cibersegurança da DIO, sobre auditoria de credenciais fracas. Montei um laboratório com Kali Linux e Metasploitable 2 e usei o Medusa pra atacar três serviços diferentes: FTP, o formulário de login do DVWA e SMB. Tudo isso rodou dentro das duas VMs, sem sair dali. Metasploitable 2 e DVWA são máquinas cheias de falha de propósito, feitas pra esse tipo de treino.

## Ambiente

Subi duas VMs no VirtualBox, ligadas só por rede interna (host-only), sem saída pra rede do host nem pra internet. O Kali Linux ficou com o IP 192.168.56.10 e fez o papel de atacante. O Metasploitable 2 ficou no 192.168.56.20, com FTP, SMB e o DVWA já embutidos.

Rede host-only garante que o tráfego de ataque fica preso entre as duas VMs, sem risco de sair pra rede real por engano.

## Reconhecimento

Antes de atacar qualquer coisa, rodei um escaneamento básico pra confirmar quais portas estavam abertas:

```bash
nmap -sV -p 21,80,139,445 192.168.56.20
```

Apareceu FTP na porta 21 (vsftpd, numa versão que até tem backdoor conhecido), servidor web na porta 80, onde fica o DVWA, e Samba nas portas 139 e 445.

## Wordlists

Montei duas listas pequenas, em [`wordlists/usuarios.txt`](wordlists/usuarios.txt) e [`wordlists/senhas.txt`](wordlists/senhas.txt), com credenciais padrão conhecidas do próprio Metasploitable 2, como `msfadmin:msfadmin`, e senhas triviais que aparecem em qualquer lista de piores senhas do ano. Não foi força bruta exaustiva, o objetivo era testar o método com um conjunto que já tinha boa chance de funcionar num servidor mal configurado.

## 1. Força bruta em FTP

```bash
medusa -h 192.168.56.20 -u msfadmin -P wordlists/senhas.txt -M ftp
```

`-h` é o alvo, `-u` fixa um único usuário pra testar várias senhas contra ele, e `-P` aponta a lista de senhas. O Medusa encontrou a credencial logo no início da lista:

```
ACCOUNT FOUND: [ftp] Host: 192.168.56.20 User: msfadmin Password: msfadmin [SUCCESS]
```

Faz sentido, o Metasploitable 2 vem com essa credencial de fábrica, e é literalmente o primeiro teste que qualquer ferramenta de varredura automatizada faria contra um FTP exposto.

## 2. Automatizando tentativas no formulário do DVWA

Aqui o alvo muda. Em vez de um protocolo binário, é um formulário HTML de login na seção Brute Force do DVWA, com o nível de segurança em "low", sem limite de tentativas nem captcha.

Peguei o cookie de sessão válido fazendo login normal no DVWA e ajustando o nível em "DVWA Security", depois usei o módulo `web-form` do Medusa:

```bash
medusa -h 192.168.56.20 -u admin -P wordlists/senhas.txt -M web-form \
  -m FORM:"/dvwa/vulnerabilities/brute/index.php:username=^USER^&password=^PASS^&Login=Login:F=Username and/or password incorrect." \
  -m COOKIE:"security=low; PHPSESSID=<session_id>"
```

O parâmetro `F=` diz ao Medusa qual texto aparece na resposta quando o login falha. É assim que a ferramenta distingue tentativa certa de errada num formulário web, já que não existe um código de erro HTTP próprio pra isso.

## 3. Enumeração e password spraying em SMB

Primeiro enumerei as contas existentes no servidor Samba:

```bash
enum4linux -U 192.168.56.20
```

Com a lista de usuários válidos em mãos, parti pra password spraying: em vez de testar muitas senhas contra um usuário só, o que dispara bloqueio de conta em ambiente real, testei uma ou duas senhas comuns contra todos os usuários de uma vez.

```bash
medusa -h 192.168.56.20 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M smbnt -t 1
```

O `-t 1` limita a uma tentativa por vez. Num pentest de verdade é isso que separa password spraying de um ataque que derruba a conta de todo mundo por excesso de tentativas de login.

## O que ficou claro sobre defesa

Depois de rodar os três ataques, deu pra entender na prática por que cada recomendação abaixo existe, e não é só uma lista genérica de boa prática.

O ataque de FTP e o de SMB só funcionaram porque nada impedia tentativa repetida. Um `fail2ban` monitorando o log do vsftpd, ou uma política de bloqueio depois de 5 tentativas, já resolve a maior parte disso.

No formulário web o problema é parecido, o DVWA em nível "low" não tem nenhuma proteção. Qualquer aplicação real precisa de um atraso crescente entre tentativas falhas, ou um captcha depois de poucas tentativas.

Tem também o caso mais óbvio de todos, que é a senha padrão. `msfadmin:msfadmin` é uma imagem de VM com credencial de fábrica que nunca foi trocada, e trocar essa credencial no primeiro acesso costuma ser o primeiro item de qualquer checklist de hardening.

Mesmo com a senha certa em mãos, autenticação multifator invalida o ataque inteiro, porque o segundo fator não está na wordlist de ninguém. E separar os serviços internos do que precisa ficar exposto, com log de autenticação sendo monitorado, é o que acaba detectando o ataque mesmo quando ele não é bloqueado na hora.
