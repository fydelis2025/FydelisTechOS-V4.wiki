# 🔒 Segurança no FydelisTechOS

## 🛡️ Princípios

Segurança não é um recurso adicional — é parte fundamental do design do sistema desde o primeiro dia.

## 🧱 Camadas de Proteção

| Camada | Módulo | Função |
|---|---|---|
| 🔐 **Criptografia** | Fydelis-Cipher v2 | Cifra nativa — 24 rodadas, modo XTS para disco |
| 📝 **Integridade** | SHA-256 / HMAC | Verificação de dados |
| 👤 **Acesso** | `fydperm.h` | Controle de permissões |
| 📋 **Auditoria** | `fydlog.h` | Registro de eventos do sistema |
| ⚠️ **Vulnerabilidades** | `cve_guard.h` | Detecção e prevenção de padrões de risco |

## 🔑 Fydelis-Cipher v2

- Algoritmo nativo — 24 rodadas Feistel de 4 ramos + ARX
- Chave de 256 bits
- Modo XTS nativo para criptografia de disco
- Sem dependências externas — implementação totalmente independente

## 📊 Auditoria e Transparência

- Todo acesso e modificação importante é registrado
- Os logs do sistema podem ser consultados sem ferramentas proprietárias
- O código dos módulos de segurança está visível para revisão pública

---

> ✅ "Segurança através da transparência, não através da escuridão."
