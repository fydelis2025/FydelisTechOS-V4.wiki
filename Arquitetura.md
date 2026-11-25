# 🏗️ Arquitetura do Sistema

## 📐 Visão Geral

O FydelisTechOS segue uma arquitetura em camadas, clara e modular. Cada componente tem uma responsabilidade bem definida.

┌─────────────────────────────────────────────┐
│        Aplicativos / Interface do Usuário    │
├─────────────────────────────────────────────┤
│        API — Chamadas de Sistema (C)          │
├─────────────────────────────────────────────┤
│        Kernel — Gerenciamento Central        │
│  ├── Gerenciador de Memória                  │
│  ├── Agendador de Processos                 │
│  ├── Sistema de Arquivos                     │
│  └── Drivers de Dispositivos                 │
├─────────────────────────────────────────────┤
│        Inicialização — Assembly (Boot)       │
├─────────────────────────────────────────────┤
│        Hardware — x86 / Bare-Metal           │
└─────────────────────────────────────────────┘


## 📂 Estrutura de Pastas no Repositório

| Pasta | Função |
|---|---|
| `boot/` | Código de inicialização — Assembly puro |
| `kernel/` | Núcleo principal — gerenciamento de recursos |
| `include/syscalls/` | Interface pública — funções disponíveis para aplicativos |
| `docs/` | Documentação, referência da API, guias |

## ⚙️ Características Principais

- **Sem libc:** Todas as funções padrão são implementadas internamente
- **Modular:** Módulos podem ser adicionados/removidos sem reconstruir o núcleo
- **Segurança integrada:** Criptografia, permissões e auditoria desde o nível mais baixo
- **Compatibilidade:** Suporta boot Legacy BIOS e UEFI

---

> 📌 Consulte também: **[API Reference](API-Reference)** para detalhes das funções públicas

