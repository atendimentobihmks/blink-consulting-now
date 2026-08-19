# Segurança, Privacidade e Conformidade LGPD — Blink Consulting Now

## 1. Visão Geral
Este documento descreve as diretrizes de segurança, governança e conformidade com a Lei Geral de Proteção de Dados (LGPD - Lei nº 13.709/2018) aplicadas ao projeto de Multi-Link (Blink) da **Consulting Now (Rede Sul)**.

## 2. Coleta e Tratamento de Dados
* **Links Diretos:** O Blink atua como direcionador de tráfego qualificado para os canais oficiais (WhatsApp regional dos sócios-diretores, Landing Page Oficial e e-mails institucionais).
* **Nenhum Dado Sensível no Client:** Nenhum dado pessoal identificável (PII) é gravado em localStorage, sessionStorage ou cookies no navegador.
* **Segurança de Links:** Todos os links externos utilizam el=noopener noreferrer e protocolo HTTPS.

## 3. Segurança HTTP & Cabeçalhos
Conforme configurado em ercel.json:
* Content-Security-Policy (CSP)
* X-Content-Type-Options: nosniff
* X-Frame-Options: SAMEORIGIN
* Strict-Transport-Security (HSTS)
* Referrer-Policy: strict-origin-when-cross-origin

## 4. Retenção e Descarte de Dados
Quaisquer informações trocadas diretamente via canal de atendimento do WhatsApp seguem as políticas de privacidade da Consulting Now, com retenção estrita ao período de qualificação e negociação comercial.
