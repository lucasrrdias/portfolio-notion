# Portfólio de Segurança da Informação – Lucas Ramos Rui Dias (1)

Me chamo **Lucas Ramos Rui Dias**, profissional de TI em transição para **Segurança da Informação**, com foco em **Cibersegurança, SOC e Blue Team**. Tenho experiência prática em **suporte de TI** e **Gestão de Acessos (IAM)**, incluindo **MFA (Azure AD)**, gerenciamento e higienização de usuários, gestão de ativos e inventário, resolução de problemas de hardware e software e **SCCM básico**.

Atualmente, desenvolvo **laboratórios práticos em Wazuh SIEM** e projetos de **análise de logs, monitoramento de alertas e simulação de incidentes**, documentados em meu **portfólio online (Notion/GitHub)**, aplicando técnicas de **detecção, resposta e investigação de incidentes** em **ambientes SOC e Blue Team**, com foco em experiência prática e resultados concretos.

---

## 🎓 Formação Acadêmica

- **Segurança da Informação** – FADERGS (2023)
- **Ensino Médio** – Colégio Militar de Porto Alegre (2018)

---

## 📜 Certificações

- ISO/IEC 27001 Foundation – EXIN (2024)
- The Evolution of Cybersecurity – Fortinet (2023)
- Information Security Awareness – Fortinet (2023)
- Fundamentos em Cibersegurança – IBSEC (2023)
- Analista SOC – Essentials – IBSEC (2025)
---

## 🧩 Cursos Complementares / Laboratórios

- Operating Systems: Overview, Administration and Security – IBM (2024)
- Information Security Foundation – Clavis Academy (2024)
- Introduction to Cybersecurity Tools & Cyberattacks – IBM / Coursera (2023)
- Introduction to Cybersecurity – Cisco Networking Academy (2023)
- Redes TCP/IP – Gabriel Torres / Udemy (2023)
- Monitoramento de Ataques Cibernéticos com Wazuh – Victor Oliveira *(Em andamento, 2025)*

---

## 💼 Experiência Profissional

**Assistente de TI e Serviços – CSC Lojas Renner S.A.** (2023–2025)

- Suporte técnico com **ênfase em segurança e infraestrutura**
- Implementação e manutenção de **Active Directory, Azure AD, Endpoint Manager e MFA**
- Apoio em **auditorias internas e processos de conformidade**
- Controle de inventário, backup e segurança de ativos

**Estagiário em Suporte de TI e Segurança da Informação – Instituto de Pesquisas Eldorado** (2022–2023)

- Auditoria de chamados, hardening e conscientização em segurança
- Suporte em **Active Directory, Windows e Linux**
- Apoio em projetos de segurança da informação e conformidade

**Estagiário em Suporte de TI – Dell Computadores do Brasil Ltda** (2021)

- Atendimento a clientes via telefone e chat
- Manutenção de computadores, troubleshooting de hardware e software

---

# Projetos

## 🔷 SOC-Monitoramento de Segurança – Wazuh (Lab e Curso)

**Resumo:**

Laboratório prático do curso *Monitoramento de Ataques Cibernéticos com Wazuh*, com objetivo de configurar e operar **SIEM**, detectar incidentes e aplicar respostas automatizadas em **cenários SOC / Blue Team**.

**Atividades principais:**

- **Integração com ferramentas:** Sysmon, VirusTotal, Auditd, AbuseIPDB, pfSense via syslog, Grafana e MISP
- **Configuração de alertas e notificações:** Discord
- **Active Response:** bloqueio automático de brute force e remoção de malware (lab controlado)
- **Criação de detecções:** MITRE ATT&CK e simulações de malwares.
- **Gestão de vulnerabilidades e inventário de ativos**

**Laboratório SOC/SIEM:**

- **Dashboard Wazuh (SIEM)**
    - Dashboard Wazuh (hosts anonimizados)
        
        *(Informações sensíveis foram censuradas para segurança e privacidade.)*
        
        Dashboard da plataforma Wazuh Siem onde é possível ter acesso aos hosts conectados no ambiente de produção, sistemas operacionais utilizados pelos hosts, endereços de IP e versão do agent instalado.
        
        ![image.png](../imagens/image1.png)
        
- **Integração de agente ativo (Windows)**
    - O agente Windows está ativo e configurado para coletar logs críticos do host, incluindo eventos de segurança (logons/logoffs, autenticações SSH, logs de uso powershell/CMD e etc), monitoramento de processos via Sysmon e alertas antivírus do Windows Defender, permitindo uma análise mais completa de incidentes e ameaças.
    
    ![image.png](../imagens/image2.png)
    
- **Integração de agente ativo (Linux)**
    - O agente Linux está ativo e configurado para coletar logs críticos do host, incluindo autenticações e sessões de usuários (logons/logoffs, uso de sudo/root), eventos do Journald e do sistema (processos, serviços, falhas) e monitoramento de processos via Sysmon/Linux, permitindo uma análise mais completa de incidentes e ameaças.
    
    ![image.png](../imagens/image3.png)
    
- **Configuração de alerta/teste**
    
    Implementei uma integração entre o Wazuh e o Discord, permitindo o envio automático de alertas de segurança diretamente para um canal dedicado, simulando o uso de plataformas corporativas como Teams ou Slack.
    
    ![image.png](../imagens/image4.png)
    
    **Objetivo:** Centralizar notificações em tempo real e facilitar o monitoramento de incidentes.
    
    Obs: Alertas customizados filtrando por nível de alerta e grupo de alerta para o lab; Este exemplo utiliza alertas do grupo Microsoft Defender(Antivírus nativo do Windows) de nível 3 ou maior.
    
- **Mini relatório de simulação de incidente**
    - Captura do incidente efetuada na janela de eventos do agente linux via plataforma SIEM Wazuh.
    
    ![image.png](../imagens/image5.png)
    
    - **Data/Hora:** 29/09/2025 16:37:07
    
    **Agente:** DESKTOP-VH7GGHF
    
    **IP do Agente:** 192.168.x.x
    
    **ID do Agente:** 001
    
    **Evento:** Alteração da configuração do Microsoft Defender Antivírus
    
    **Descrição:**
    
    A configuração do Microsoft Defender foi alterada.
    
    - **Valor antigo:** `HKLM\SOFTWARE\Microsoft\Windows Defender\CoreService\WdConfigHash = 0x1C9ADC03`
    - **Novo valor:** `HKLM\SOFTWARE\Microsoft\Windows Defender\CoreService\WdConfigHash = 0xC72382C1`
    
    **Produto:** Microsoft Defender Antivírus
    
    **Versão:** 4.18.25080.5
    
    **Origem do Evento:** Microsoft-Windows-Windows Defender/Operational
    
    **ID do Evento:** 5007
    
    **Severidade:** INFORMATION
    
    **Regra disparada:** Windows Defender: Antimalware platform feature configuration changed
    
    **Referências de Compliance:**
    
    - GDPR: IV_35.7.d, II_5.1.f
    - HIPAA: 164.312.b
    - NIST 800-53: SI.3, AU.14, AU.5, AU.6
    - PCI-DSS: 5.1, 10.2.6, 10.6.1
    
    Ações a serem tomadas:
    
    1. Validar atividades recentes do host uso de terminal, alterações de arquivos e diretórios críticos, downloads de arquivos e seus tipos de extensões, verificar atualizações ou alterações de políticas e configurações de segurança pela equipe de TI, para identificar possíveis **falsos positivos**.
    2. Caso a alteração seja confirmada como **atividade suspeita de invasor**, isolar o equipamento em **quarentena**, removendo-o do ambiente de produção.
    3. Garantir que o isolamento previna movimentações laterais, exposição de arquivos confidenciais, danos ao sistema ou outros impactos à segurança.
    
    **Observações:**
    
    Evento crítico de integridade do antivírus capturado pelo SIEM, indicando alteração no Windows Defender (Antivírus nativo) que pode ser resultado de malware, atividade interna da TI/Ciber (falso positivo) ou ação de invasor detectada.
    

**Aprendizados / Resultados:**

- Implantação e operação básica de **SIEM** em ambiente controlado
- Criação de **regras de detecção e alertas automáticos**
- Introdução à **análise de incidentes e resposta rápida**
- Produção de **evidências visuais e relatórios de incidentes**

## 🔷 ISO27001-Matriz de risco

Projeto de **análise e classificação de riscos** visando identificar, avaliar e priorizar ameaças em ambientes corporativos. O objetivo é **estruturar uma matriz de risco** que suporte decisões de mitigação e fortaleça a governança de segurança da informação com base nas orientações e diretrizes da ISO27001.

Esta matriz serve como guia inicial para avaliação de riscos de TI, alinhada com ISO27001 e boas práticas de segurança.

| **Ativo / Contexto** | **Risco** | **Probabilidade** | **Impacto** | **Nível de Risco** | **Mitigação / Ação imediata** |
| --- | --- | --- | --- | --- | --- |
| Servidor principal | Falha de hardware / perda de dados | Média | Alto | Alto | Backup diário + monitoramento de disco + plano de recuperação |
| E-mails / Usuários | Phishing (credenciais comprometidas) | Alta | Alto | Alto | Treinamento anti-phishing + MFA obrigatório + filtro de e-mail + alertas SIEM |
| Colaboradores / Escritório | Divulgação de informações sensíveis (post-its, documentos expostos) | Média | Médio | Médio | Política de mesa limpa + conscientização + proibição de post-its com senhas |
| Rede / Navegação de Usuários | Acesso a sites maliciosos ou não autorizados — ZTNA | Média | Médio | Médio | Implementar ZTNA + lista de sites permitidos/denylist + inspeção de tráfego e logs |
| Acessos Críticos | Credenciais comprometidas em contas privilegiadas | Média | Alto | Alto | MFA obrigatório + uso de cofre de senhas (vault) + revisão periódica de acessos |

## 🔷 Análise de Dados com SQL

Projeto focado em consultas SQL avançadas, aplicando filtros condicionais com WHERE, OR, IN. O objetivo é demonstrar habilidade em extrair e analisar dados de forma precisa, garantindo legibilidade e boas práticas nas queries.

**Principais resultados alcançados:**  
1. Filtragem de tentativas de login que falharam após as 18:00  
2. Filtragem de logins com base em datas específicas  
3. Filtragem de logins com base na localidade  
4. Filtragem condicional baseada em tipos dentro de uma coluna  

**Ferramentas utilizadas:**  
- MariaDB (via CLI)  
- GitHub (para documentação e organização do projeto)

### Queries realizadas

-- 1. Logins falhos após 18:00

![image.png](../imagens/query1.png)


-- 2. Logins filtrados por datas específicas

![image.png](../imagens/query2.png)


-- 3. Logins filtrados por localidade

![image.png](../imagens/query3.png)


-- 4. Filtragem condicional por tipo

![image.png](../imagens/query4.png)


## 🔷 Diário de Tratamento de Incidentes(Modelo

-Entrada 001– Alteração incomum no Windows Defender (RH / Lucas.inc)

Who: Usuário do RH / Equipe de TI / Possível atacante malicioso
What: Alteração incomum na configuração do Windows Defender do endpoint
Where: Lucas.inc – Empresa de segurança da informação e consultoria
When: 29/09/2025 – 16: 37: 07

Why:
O incidente foi detectado devido a uma mudança incomum no Windows Defender do endpoint. Possíveis causas:

Atividade maliciosa externa (ataque)

Erro humano do usuário

Teste interno da equipe de TI sem comunicação adequada

Actions / How:

Erro humano / usuário: Restringir permissões de usuários (Power User, PowerShell e CMD) e treinar conscientização

Atacante malicioso: Bloquear portas RDP, restringir privilégios administrativos, monitorar comandos sensíveis

Teste interno da equipe de TI: Documentar alterações, identificar responsáveis, reforçar comunicação de GMUD

Aprendizados / Observações:

Importância da documentação clara e comunicação entre equipes

Controle de permissões e monitoramento contínuo

Triagem de incidentes deve considerar múltiplas causas possíveis
