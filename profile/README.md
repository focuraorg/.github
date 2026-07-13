# Focura

**Software para gestão de restaurantes.**  
Produto principal: **[Focurant](https://github.com/focuraorg)** — operação de salão, pedidos, equipe, assinaturas e multi-empresas.

---

## O que construímos

| Peça | Repositório | Stack |
|------|-------------|--------|
| **API** | [`focurant-go-back-end`](https://github.com/focuraorg/focurant-go-back-end) | Go · PostgreSQL · sessão longa · realtime |
| **Web** | [`focurant-front-end`](https://github.com/focuraorg/focurant-front-end) | React · TypeScript · Vite · TanStack Query · Tailwind |

> Os repositórios de produto são **privados** enquanto o Focurant está em alpha.  
> Esta página descreve a organização e o mapa do produto.

---

## Domínios do Focurant

- **Credentials** — login, registro, MFA, recuperar senha, verificação de e-mail  
- **Assinaturas** — catálogo público, checkout (Mercado Pago), gestão na área logada  
- **Empresas** — multi-tenant, onboarding, convites, sessão operacional  
- **Live / POS** — mesas, reservas, pedidos, fechamento  
- **Operação** — cozinha, dashboards de unidade e de rede  
- **Catálogo** — produtos, categorias, estoque  
- **Equipe** — participantes, permissões, códigos de convite  
- **Conta** — perfil, segurança (2FA), dispositivos, suporte, notificações  

---

## Princípios técnicos

1. **Contrato honesto** — o front só consome o que a API expõe de propósito (sem IDs internos de gateway no JSON).  
2. **Dumb component + hook** — UI burra; lógica de dados nos hooks.  
3. **Sem refresh token** — 1 login → 1 sessão longa; 401 = re-login.  
4. **Mocks honestos** — superfícies sem backend ainda rodam com dados estáticos, documentados.  
5. **PT-BR** — documentação e copy de produto em português.

---

## Time

| | |
|--|--|
| **Fundador** | [Tony Guimarães (@Tacogp)](https://github.com/Tacogp) |
| **Empresa** | Focura Company |
| **Local** | Brasil |

---

## Contato

- GitHub org: [github.com/focuraorg](https://github.com/focuraorg)  
- Perfil: [github.com/Tacogp](https://github.com/Tacogp)

---

<p align="center">
  <sub>Focurant · alpha · construído com Go + React</sub>
</p>