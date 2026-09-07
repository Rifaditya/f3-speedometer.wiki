# Regras de Jogo (GameRules)

Esta página documenta as regras de jogo (GameRules) – opera 100% no cliente sem modificar o servidor.

---

## 📊 Infobox do sistema GameRule

| Property | Details |
| :--- | :--- |
| **GameRules com namespace** | Nenhuma (intencionalmente omitida) |
| **Modificação de estado do servidor** | Zero (mod puramente do lado do cliente) |
| **Compatibilidade multijogador** | Servidores vanilla, Fabric, Forge, Paper, Spigot |
| **Interface de configuração** | Tela de opções de depuração no jogo `F3 + F6` |

---

## 💡 Design do sistema e escopo do lado do cliente

* O Speedometer **não registra GameRules com namespace** nem modifica registros do servidor.
* Opera em **qualquer servidor de Minecraft** sem exigir instalação no servidor ou permissões de OP.
* A configuração é gerenciada no cliente via `F3 + F6`.

---

## 🔗 Páginas relacionadas

* [[Configuração e Opções|pt_br-Configuration]]
* [[Comandos|pt_br-Commands]]
* [[Design com Zero Dependências|pt_br-Zero-Dependency-Design]]
