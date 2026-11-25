# 📚 Referência da API FydelisTechOS

> ✅ Disponível em C | 🔄 Em implantação para C++

## 📋 Convenções

- Prefixo `fy_` para todas as funções públicas → `fy_nome_da_funcao()`
- Prefixo `FY_` para constantes → `FY_SUCESSO`, `FY_ERRO`
- Cabeçalhos: `.h` para C — compatíveis com C++ via `extern "C"`

---

## 🔐 Módulo: Criptografia — `fydcipher.h`

### Constantes
| Constante | Valor | Descrição |
|---|---|---|
| `FYCIPHER_BLOCO_TAM` | 16 bytes | Tamanho de um bloco |
| `FYCIPHER_CHAVE_TAM` | 32 bytes | Tamanho da chave (256 bits) |

### Funções
| Função | Descrição |
|---|---|
| `fydcipher_inicia(&ctx, chave)` | Inicializa contexto com a chave |
| `fydcipher_criptografa(&ctx, in, out)` | Criptografa um bloco de 16 bytes |
| `fydcipher_descriptografa(&ctx, in, out)` | Descriptografa um bloco de 16 bytes |
| `fydcipher_xts_criptografa(&ctx, setor, buf, tam)` | Criptografia em modo XTS (vários blocos) |
| `fydcipher_xts_descriptografa(&ctx, setor, buf, tam)` | Descriptografia em modo XTS |

---

## 🔒 Módulo: Segurança — `security_syscalls.h`

| Função | Descrição |
|---|---|
| `fy_security_init()` | Inicializa subsistema de segurança |
| `fy_perm_verificar(permissão)` | Verifica permissões de acesso |

---

## 📝 Módulo: Log e Auditoria — `fydlog.h`

| Função | Descrição |
|---|---|
| `fy_log_event(nível, mensagem)` | Registra evento de sistema |
| `fy_log_ler(destino)` | Lê registros de log |

---

## 🖥️ Outros Módulos

| Módulo | Cabeçalho | Status |
|---|---|---|
| Gráficos | `graphics.h` | ✅ Disponível |
| Rede | `rede_syscalls.h` | ✅ Disponível |
| Disco/Partições | `disktools_syscalls.h` | ✅ Disponível |
| Usuários | `user_syscalls.h` | ✅ Disponível |
| Memória Virtual | `virtual_syscalls.h` | ✅ Disponível |

---

> 📌 Exemplos de uso: consulte os arquivos na pasta `exemplos/` do repositório
