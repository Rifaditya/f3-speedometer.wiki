# Portal Wiki do Velocímetro

🇧🇷 **Português (Brasil)** | [[🇺🇸 English|Home]]

Bem-vindo à Wiki oficial do **Velocímetro (Speedometer)**! Speedometer é um mod leve para Minecraft Fabric do lado do cliente com **100% zero dependências externas**, projetado para exibir a velocidade do jogador e entidades em **blocos por segundo (b/s)** diretamente na tela F3.

> 📌 **Aviso sobre o código-fonte do repositório**: A documentação nesta Wiki reflete o **estado atual do código-fonte no repositório**, podendo conter alterações ainda não lançadas no CurseForge e Modrinth.

---

## 📊 Infobox de Visão Geral do Mod

| Property | Details |
| :--- | :--- |
| **Mod Name** | Velocímetro (`Speedometer`) |
| **Mod ID** | `speedometer` |
| **Collection Track** | **Vanilla Outsider Collection** |
| **Target Minecraft Version** | **26.2** (`>=26.2-`) |
| **Environment** | **Client-Side Only** (`client`) |
| **Dependencies** | **Fabric Loader** (`>=0.15.0`) |
| **Licença** | **Dasik Source-on-Request License (DSRL v1.0)** |
| **Author / Developer** | **Dasik (Rifaditya)** |

---

## 💡 Filosofia de Design e Propósito

No Minecraft vanilla, o movimento é calculado por tick (20 ticks = 1 segundo). No Minecraft 26.3+, foi adicionada a linha `player_speed` em `blocos/tick`. No entanto, os jogadores medem naturalmente a velocidade em **blocos por segundo (b/s)**.

O **Velocímetro (Speedometer)** preenche essa lacuna respeitando a estética vanilla:

1. **Zero External Dependencies**: Fabric Loader 以外の追加ライブラリは一切不要です。
2. **Native F3 Registration**: Minecraft 26.2+ の `DebugScreenEntries` エンジンに直接登録されます。
3. **Smart Consolidation**: バニラ 26.3+ の `player_speed` 行と賢く 1 行に統合します。
4. **Detailed Vector Breakdown**: 合計 3D 速度、水平地上速度 (**H**)、垂直速度 (**V**) を分離表示します。

---

## 📦 Versões do Minecraft Suportadas

* [[Guia do Minecraft 26.2|pt_br-Minecraft-26.2-Guide]]
* [[Compatibilidade de Versões e Ciclo de Vida|pt_br-Version-Compatibility]]

---

## 🎮 Guias do Jogador e Recursos

* [[Matemática de Velocidade e Vetores|pt_br-Velocity-Math-and-Vectors]]
* [[Integração com a Tela de Depuração F3|pt_br-F3-Debug-Integration]]
* [[Consolidação Inteligente e Layouts|pt_br-Smart-Consolidation-and-Layouts]]
* [[Física de Veículos e Montarias|pt_br-Vehicle-and-Riding-Physics]]
* [[Formatação Dinâmica do HUD|pt_br-Dynamic-HUD-Formatting]]
* [[Rastreamento de Câmera e Entidades|pt_br-Camera-and-Entity-Tracking]]
* [[Correção de Velocidade em Repouso|pt_br-Ground-Rest-Fixes]]
* [[Integração de Conquistas|pt_br-Advancements]]
* [[Regras de Jogo (GameRules)|pt_br-GameRules]]
* [[Comandos|pt_br-Commands]]
* [[Configuração e Opções|pt_br-Configuration]]
* [[Saída HUD e Diagnósticos|pt_br-HUD-and-Diagnostics]]

---

## 💻 Referência Técnica e do Desenvolvedor

* [[Configuração de Desenvolvimento e Compilação|pt_br-Developer-Setup-and-Building]]
* [[Arquitetura e Mixins|pt_br-Architecture-and-Mixins]]
* [[API e Integração de Complementos|pt_br-API-and-Addon-Integration]]
* [[Design com Zero Dependências|pt_br-Zero-Dependency-Design]]
* [[Desempenho e Renderização|pt_br-Performance-and-Rendering]]
* [[Solução de Problemas e Perguntas Frequentes|pt_br-Troubleshooting-and-FAQ]]
