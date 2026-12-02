# Controle de Versões no Projeto

Este documento explica como vamos controlar e identificar as versões do jogo no repositório Git, usando **tags**, **versionamento semântico (SemVer)** e os **Releases do GitHub**.

---

## Referências

- 🔗 [Documentação do GitHub – Sobre Tags e Releases](https://docs.github.com/pt/repositories/releasing-projects-on-github/about-releases)
- 🔗 [SemVer.org – Versionamento Semântico (pt-BR)](https://semver.org/lang/pt-BR/)
- 🔗 [Git Docs – git tag](https://git-scm.com/docs/git-tag)
- 🔗 [Sobre tags no GitHub Desktop](https://docs.github.com/pt/desktop/managing-commits/managing-tags-in-github-desktop#sobre-tags-no-github-desktop)

---
## Como usamos as versões

1. Desenvolvemos normalmente nas branches `feature/`, `fix/`, `art` etc.
2. Integramos na branch `dev`
3. Quando o jogo estiver estável e testado, fazemos merge da `dev` para `main`
4. Criamos uma **tag** apontando para o commit da `main` que representa a nova versão
5. (Opcional, mas recomendado) Criamos uma **Release no GitHub** com essa tag, incluindo notas e o arquivo do jogo compilado (.zip/.exe)

---

## Como nomeamos as versões – SemVer

Usamos o sistema de **versionamento semântico**, no formato: MAJOR.MINOR.PATCH
### Exemplos

| Versão       | Significado                                    |
| ------------ | ---------------------------------------------- |
| `0.1.0`      | Primeira versão com funcionalidade mínima      |
| `0.2.0`      | Adição de novas funcionalidades                |
| `0.2.1`      | Pequenas correções de bugs                     |
| `1.0.0`      | Primeira versão considerada "completa/jogável" |
| `1.1.0-beta` | Versão beta pública                            |
| `2.0.0-demo` | Versão demo com conteúdo limitado              |

Pode adicionar sufixos como `-beta`, `-demo`, `-alpha`, etc.
