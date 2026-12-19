# Desafio-Ciberseguran-a-Dio
Descrição do Desafio - projeto prático utilizando Kali Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis ( Metasploitable 2 ), para simular cenários de ataque de força bruta e exercitar medidas de prevenção. 


# 🛡️ Simulação de Ataques de Força Bruta e Estratégias de Mitigação com Medusa

![Kali Linux](https://shields.io)
![VirtualBox](https://shields.io)
![Cybersecurity](https://shields.io)

## 📋 Sobre o Projeto

Este repositório documenta um laboratório prático de segurança ofensiva e defensiva focado em **testes de autenticação e ataques baseados em credenciais**. Utilizando o **Kali Linux** e a ferramenta **Medusa**, foram simulados cenários reais de comprometimento contra um ambiente intencionalmente vulnerável (**Metasploitable 2**), seguidos pela análise de logs e recomendações de mitigação (visão Blue Team).

> ⚠️ **Aviso Legal:** Todas as atividades, comandos e técnicas descritas neste documento foram executados exclusivamente em um ambiente de laboratório isolado e controlado, com fins estritamente educacionais. O uso dessas técnicas contra alvos sem autorização prévia e explícita é ilegal.

---

## 🏗️ Arquitetura do Laboratório

O ambiente foi estruturado no **Oracle VirtualBox** utilizando uma rede interna isolada (**Host-Only Adapter**) para garantir que nenhum tráfego malicioso alcançasse redes externas.

| Função | Sistema Operacional | Endereço IP (Exemplo) | Serviços Alvo |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | `192.168.56.101` | Nmap, Enum4linux, Medusa |
| **Alvo** | Metasploitable 2 | `192.168.56.102` | FTP (21), HTTP/DVWA (80), SMB (445) |

---

## 🔍 Fase 1: Reconhecimento e Preparação

Antes de iniciar os ataques, foi realizada a verificação de conectividade e a enumeração dos serviços ativos no alvo utilizando o `nmap`, além da criação de *wordlists* personalizadas para otimizar a prova de conceito (PoC).

### 1.1. Criação das Wordlists
```bash
# Lista de usuários potenciais
echo -e "msfadmin\nuser\nadmin\npostgres\nservice" > usuarios.txt

# Lista de senhas comuns e padrão
echo -e "123456\npassword\nmsfadmin\nadmin\npostgres" > senhas.txt
```

### 1.2. Enumeração de Serviços e Usuários
* **Descoberta de portas:** `nmap -sV -p 21,80,445 192.168.56.102`
* **Enumeração SMB:** Utilização do `enum4linux -U 192.168.56.102` para identificar contas de usuários válidas no sistema antes de testar senhas.

---

## ⚔️ Fase 2: Execução dos Ataques Simulados (Medusa)

O **Medusa** foi escolhido por sua velocidade, estabilidade e arquitetura modular paralela. Abaixo estão os três cenários explorados:

### Cenário 1: Força Bruta em Serviço FTP (Porta 21)
Teste de múltiplas combinações de usuários e senhas contra o daemon `vsftpd`.

* **Comando executado:**
  ```bash
  medusa -h 192.168.56.102 -U usuarios.txt -P senhas.txt -M ftp -t 4
  ```
* **Parâmetros:** `-h` (IP alvo), `-U` (lista de usuários), `-P` (lista de senhas), `-M` (módulo FTP), `-t` (threads simultâneas).
* **Validação:** Credencial válida encontrada (`msfadmin:msfadmin`). Acesso confirmado via cliente `ftp 192.168.56.102`.
* **Evidência:** *(Insira aqui o print do terminal mostrando o sucesso do Medusa e o login FTP)*

---

### Cenário 2: Automação em Formulário Web - DVWA (Porta 80)
Ataque automatizado contra a página de login da aplicação *Damn Vulnerable Web Application* (configurada no nível *Low*).

* **Análise Prévia:** Inspeção da requisição HTTP via navegador/DevTools para mapear os parâmetros do formulário (`username`, `password`, `Login`), o cookie de sessão (`PHPSESSID`) e a mensagem de erro retornada pelo servidor (`Login failed`).
* **Comando executado:**
  ```bash
  medusa -h 192.168.56.102 -U usuarios.txt -P senhas.txt -M http -m DIR:/dvwa/login.php -m FORM:"username=^USER^&password=^PASS^&Login=Login" -m DENY-SIGNAL:"Login failed" -m COOKIE:"PHPSESSID=<SEU_ID_DE_SESSAO>; security=low"
  ```
* **Validação:** Credencial descoberta (`admin:password`). Acesso ao painel administrativo do DVWA validado via navegador.
* **Evidência:** *(Insira aqui o print do terminal e da tela logada no DVWA)*

---

### Cenário 3: Password Spraying em SMB (Porta 445)
Diferente da força bruta tradicional, o *Password Spraying* testa **uma única senha comum** contra **todos os usuários enumerados** previamente, evitando o bloqueio de contas por excesso de tentativas.

* **Comando executado:**
  ```bash
  medusa -h 192.168.56.102 -U usuarios.txt -p msfadmin -M smbnt
  ```
* **Parâmetros:** `-p` (senha única testada em spray), `-M smbnt` (módulo de autenticação SMB).
* **Validação:** Identificação rápida de contas utilizando senhas padrão sem gerar picos de falha em um único usuário.
* **Evidência:** *(Insira aqui o print do resultado no terminal)*

---

## 🛡️ Fase 3: Análise Defensiva e Recomendações de Mitigação

Após os testes, os logs do servidor alvo (`/var/log/auth.log` e logs do Apache) foram inspecionados, confirmando o rastro de múltiplas tentativas de autenticação vindas do IP `192.168.56.101`.

Para mitigar os riscos explorados neste projeto, recomendam-se as seguintes contramedidas:

1. **Bloqueio Dinâmico e Rate Limiting:**
   * Implementar ferramentas como **Fail2Ban** para monitorar logs de autenticação e bloquear automaticamente via firewall (iptables/ufw) endereços IP que excederem um limite de falhas consecutivas.
2. **Política de Senhas e Autenticação Multifator (MFA):**
   * Eliminar senhas padrão e fracas através de políticas rigorosas de complexidade.
   * Habilitar **MFA** em aplicações web e acessos remotos, tornando credenciais vazadas ou descobertas insuficientes para o acesso.
3. **Hardening de Serviços e Protocolos:**
   * **FTP:** Substituir o protocolo FTP (que trafega dados e senhas em texto claro) pelo **SFTP** (SSH File Transfer Protocol).
   * **SMB:** Desativar versões obsoletas (SMBv1), restringir o acesso anônimo (*null sessions*) e limitar o acesso à porta 445 apenas a redes internas autorizadas.
4. **Proteção de Aplicações Web:**
   * Implementar **CAPTCHA** após 3 tentativas de login malsucedidas.
   * Utilizar tokens **Anti-CSRF** dinâmicos (como ocorre nos níveis *Medium/High* do DVWA) e implementar um **WAF (Web Application Firewall)** para detectar e barrar padrões de automação.

---

## 📚 Aprendizados e Conclusão

Este projeto demonstrou na prática como serviços mal configurados e políticas de senhas fracas expõem infraestruturas inteiras a ataques automatizados. Além do domínio da sintaxe e dos módulos da ferramenta **Medusa**, o exercício reforçou a importância da enumeração prévia para ataques mais cirúrgicos (como o *Password Spraying*) e a necessidade de monitoramento contínuo de logs para detecção rápida de anomalias.
