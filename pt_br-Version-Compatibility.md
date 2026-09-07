# Compatibilidade de Versões e Ciclo de Vida

Esta página documenta a matriz de compatibilidade do Minecraft e o histórico de versões.

> 📌 **Aviso sobre o código-fonte do repositório**: A documentação nesta Wiki reflete o **estado atual do código-fonte no repositório**, podendo conter alterações ainda não lançadas no CurseForge e Modrinth.

---

## 📊 Matriz de compatibilidade do Minecraft

| Versão do Minecraft | Versão do Speedometer | Tag da build | Status de suporte | JDK principal |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | Versão anterior | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | Versão anterior | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | Versão anterior | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | Versão inicial | JDK 25 |

---

## 🔒 Especificação de limites de dependência (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 Evolução de versões e notas de migração

1. **v1.0.0 – Lançamento inicial**: Exibição nativa na tela de depuração F3 da velocidade do jogador em blocos por segundo (b/s).
2. **v1.1.0 – Alinhamento com a engine vanilla**: Migração de cálculos delta personalizados para a API nativa `Entity.getKnownSpeed()`.
3. **v1.2.1 – Consolidação inteligente**: Introdução do padrão de encapsulamento `DebugEntryPlayerSpeedWrapper`.
4. **v1.2.12 – Localização universal**: Suporte completo de tradução em 10 idiomas.

---

## 🔗 Páginas relacionadas

* [[Guia do Minecraft 26.2|pt_br-Minecraft-26.2-Guide]]
* [[Arquitetura e Mixins|pt_br-Architecture-and-Mixins]]
