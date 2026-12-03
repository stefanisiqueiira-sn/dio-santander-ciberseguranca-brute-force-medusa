# 🔐 Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Este repositório documenta a resolução prática do desafio proposto no **Bootcamp Santander Cibersegurança** da **DIO (Digital Innovation One)**. O objetivo é compreender na prática como ocorrem ataques de força bruta e *password spraying* em serviços web (HTTP) e de rede (SMB) em um ambiente controlado, além de propor medidas de mitigação.

> ⚠️ **Aviso Legal:** Todos os testes e comandos documentados neste projeto foram executados exclusivamente em ambiente virtualizado isolado e controlado (máquinas virtuais locais), com fins estritamente educacionais e de auditoria de segurança.

---

## 🛠️ Ambiente Utilizado

* **Máquina Atacante:** Kali Linux (`192.168.56.x`)
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.101`)
* **Ferramentas:** `Medusa v2.3`, `smbclient`, `enum4linux`, `Firefox`
* **Serviços Auditados:** 
  * Aplicação Web DVWA (*Damn Vulnerable Web Application* - HTTP)
  * Compartilhamento de Arquivos Samba (*SMB* - Porta 445/139)

---

## 🚀 Etapa 1: Criação de Wordlists Personalizadas

Para iniciar os testes na aplicação web, foram criadas duas listas personalizadas (`users.txt` e `pass.txt`) contendo usuários e senhas comuns diretamente pelo terminal do Kali Linux:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
