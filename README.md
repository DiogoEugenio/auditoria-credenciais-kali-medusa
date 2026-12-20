# Auditoria de Credenciais com Kali Linux e Medusa

## 1. Introdução

Este projeto tem como objetivo estudar técnicas de auditoria de credenciais utilizando Kali Linux e Medusa em um ambiente controlado de laboratório.

O foco é compreender o funcionamento de ataques de força bruta (Brute Force) e Password Spraying, identificar riscos relacionados a senhas fracas e apresentar medidas de proteção.

Área: Cybersecurity / Ethical Hacking

Ferramentas: Kali Linux, Medusa, Nmap e VirtualBox.

## 2. Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Conhecer a ferramenta Medusa.
- Estudar vulnerabilidades em serviços FTP, SMB e aplicações Web.
- Compreender os riscos relacionados a senhas fracas.
- Conhecer técnicas de prevenção e defesa.
- Desenvolver documentação técnica para portfólio.

## 3. Ambiente de laboratório

O ambiente proposto utiliza máquinas virtuais configuradas no VirtualBox.

Máquinas utilizadas:

- Kali Linux: sistema utilizado para auditoria de segurança.
- Metasploitable 2: sistema vulnerável destinado a testes controlados.
- DVWA: aplicação Web vulnerável para estudos de segurança.

A comunicação entre as máquinas deve ocorrer por meio de uma rede isolada.

## 4. Ferramentas utilizadas

### Kali Linux

Distribuição Linux voltada para testes de segurança, auditoria e análise de vulnerabilidades.

### Medusa

Ferramenta utilizada para testar autenticações em diferentes serviços de rede, permitindo avaliar a resistência de credenciais em ambientes autorizados.

### Nmap

Ferramenta de reconhecimento de rede utilizada para identificar hosts, portas e serviços disponíveis.

### DVWA

Aplicação Web intencionalmente vulnerável, utilizada para estudos de segurança em aplicações Web.

### VirtualBox

Software de virtualização utilizado para criar ambientes isolados de laboratório.

## 5. Cenários de estudo

### 5.1. Auditoria FTP

O FTP é um protocolo utilizado para transferência de arquivos.

Em uma auditoria de segurança, o Medusa pode ser utilizado para avaliar a resistência das credenciais de autenticação de um serviço FTP.

Objetivos:
- Identificar o serviço FTP.
- Compreender o processo de autenticação.
- Estudar os riscos de senhas fracas.
- Identificar medidas de proteção.

Status: Cenário documentado. Execução prática pendente.

### 5.2. Auditoria Web com DVWA

O DVWA permite estudar vulnerabilidades em formulários de autenticação.

Objetivos:
- Compreender o funcionamento de formulários de login.
- Estudar tentativas automatizadas de autenticação.
- Identificar riscos relacionados à ausência de mecanismos de proteção.

Status: Cenário documentado. Execução prática pendente.

### 5.3. Password Spraying em SMB

O SMB é um protocolo utilizado para compartilhamento de arquivos e recursos em redes.

Password Spraying consiste em testar uma mesma senha contra diferentes contas, em vez de testar diversas senhas contra uma única conta.

Objetivos:
- Compreender o funcionamento do SMB.
- Estudar a enumeração de usuários.
- Identificar riscos relacionados a senhas fracas.
- Conhecer medidas de proteção contra tentativas indevidas de autenticação.

Status: Cenário documentado. Execução prática
