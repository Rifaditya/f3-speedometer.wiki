# Solução de Problemas e Perguntas Frequentes

Esta página responde a perguntas frequentes e fornece instruções para solução de problemas.

---

## 📊 Infobox de FAQ

| Pergunta | Resposta curta |
| :--- | :--- |
| **O Speedometer é necessário no servidor?** | **Não.** 100% do lado do cliente. |
| **Funciona em servidores vanilla?** | **Sim.** Compatível com Vanilla, Spigot, Paper, Fabric e Forge. |
| **Por que a velocidade mostra 0.00 b/s parado?** | Resolvido na v1.1.0+ usando o nativo `Entity.getKnownSpeed()`. |
| **Como alterno o modo de exibição?** | Pressione **`F3 + F6`** no jogo. |

---

## ❓ Perguntas frequentes detalhadas

### P1: Por que vejo `blocks/tick` e `b/s` na mesma linha?
Este é o **Modo de consolidação inteligente**. Quando o `player_speed` vanilla e o `speedometer` estão ativados no `F3 + F6`, eles são unificados em uma linha limpa.

### P2: Como posso mostrar APENAS blocos por segundo (`b/s`)?
1. Pressione **`F3 + F6`** para abrir as opções de depuração.
2. Defina `player_speed` como **`OFF`**.
3. Defina `speedometer` como **`In Overlay`**.

---

## 🔧 Lista de verificação diagnóstica

Se o Speedometer não aparecer na sua tela de depuração F3:
- [ ] Confirme se o `speedometer-1.2.12+26.2.jar` está na sua pasta `.minecraft/mods/`.
- [ ] Verifique se o Fabric Loader está atualizado para a versão `0.15.0+`.
- [ ] Pressione `F3 + F6` e certifique-se de que `speedometer` NÃO esteja em `OFF`.
- [ ] Certifique-se de que a tela de depuración `F3` esteja ativa.

---

## 🔗 Páginas relacionadas

* [[Consolidação Inteligente e Layouts|pt_br-Smart-Consolidation-and-Layouts]]
* [[Configuração e Opções|pt_br-Configuration]]
* [[Portal Wiki do Velocímetro|pt_br-Home]]
