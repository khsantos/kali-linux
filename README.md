# Laboratório Prático de Hacking Ético  
## Kali Linux + Metasploitable 2 + DVWA

Este repositório documenta a criação de um laboratório controlado para estudos de **Segurança da Informação** e **Testes de Intrusão (Pentest)** utilizando:

- Kali Linux (máquina atacante)
- Metasploitable 2 (máquina vulnerável)
- DVWA (aplicação web vulnerável)

> ⚠️ **Aviso Legal:**  
> Todos os testes devem ser realizados exclusivamente em ambiente autorizado e controlado. A exploração de sistemas sem permissão é crime.

---

# 1. Ambiente Utilizado

## 🔹 Máquina Atacante
- Kali Linux  
- Ferramentas principais:
  - nmap
  - medusa
  - hydra
  - smbclient
  - enum4linux
  - metasploit

## 🔹 Máquina Alvo
- Metasploitable 2  
- Serviços vulneráveis:
  - FTP (porta 21)
  - SSH (porta 22)
  - SMB (porta 445)
  - Apache (porta 80)
  - MySQL

## 🔹 Aplicação Web
- DVWA (Damn Vulnerable Web Application)
- Permite testes de:
  - Brute Force
  - SQL Injection
  - Command Injection
  - XSS
  - File Upload

---

# 2. Estrutura do Laboratório
  (Atacante) [ Kali Linux ]  →  (Alvo Vulnerável) [ Metasploitable 2 ]

## Configuração de rede
-Modo: Host-Only ou Rede Interna
-Ambas as máquinas devem estar na mesma rede
-Descobrir IP do alvo com:

```
ifconfig
```

# 3. Ataque Brute Force com Medusa (FTP)
## Ferramenta:

- medusa (já incluída no Kali)

Testando FTP

### Serviço vulnerável no Metasploitable:

- FTP (porta 21)

### Exemplo de ataque:

medusa -h 192.168.X.X -u msfadmin -P rockyou.txt -M ftp

### Explicação:

- -h → IP alvo

- -u → usuário

- -P → lista de senhas

- -M ftp → módulo FTP

### Objetivo:
Descobrir credenciais fracas (ex: msfadmin/msfadmin)

# 4. Exploração SMB

## Serviço:

- SMB (porta 445)

## Enumeração:

```
smbclient -L //192.168.X.X
```

Ou:

```
enum4linux 192.168.X.X
```

### Possível exploração:

- Acesso anônimo

- Compartilhamentos expostos

- Exploração via Metasploit

# 5. Testes na DVWA

Acessar no navegador:

```
http://192.168.X.X/dvwa
```

Login padrão:

```
admin / password
```

## 🔹 Teste de Brute Force

### Módulo "Brute Force":

- Testar múltiplas combinações

- Automatizar com ferramentas como hydra

Exemplo:
```
hydra -l admin -P rockyou.txt 192.168.X.X http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed"
```

# 6. Conceitos Trabalhados

## Durante os testes são praticados:

- Reconhecimento (Footprinting)

- Enumeração de serviços

- Ataques de força bruta

- Exploração de serviços mal configurados

- Exploração de vulnerabilidades web

- Pós-exploração básica

- Princípios de hacking ético
  
# 7. Boas Práticas de Hacking Ético

- ✔ Trabalhar apenas em ambiente autorizado
- ✔ Documentar vulnerabilidades encontradas
- ✔ Classificar riscos
- ✔ Sugerir correções
- ✔ Nunca explorar sistemas reais sem permissão

# 8. Objetivo Educacional

## Este laboratório permite:

- Aprender segurança ofensiva

- Entender falhas comuns

- Melhorar habilidades em Pentest

- Preparação para certificações como:

- eJPT

- CEH

- OSCP (nível introdutório)

# Conclusão
O uso do Kali Linux junto com o Metasploitable 2 e a DVWA proporciona um ambiente seguro e controlado para aprendizado prático de segurança da informação.

A prática constante em laboratório ajuda a desenvolver mentalidade defensiva, pois compreender ataques é fundamental para saber como preveni-los.
