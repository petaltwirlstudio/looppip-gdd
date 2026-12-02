# 📁 Fluxo de Trabalho com Git – Loopip

Este documento descreve uma proposta de organização do repositório Git para o projeto. A proposta foi pensada para facilitar o trabalho em equipe e manter o projeto seguro, organizado e expansível.

---

### 🌳 Branches principais

Basicamente, nosso repositório será dividido em **três branches** principais:

- `main` → Contém versões estáveis e jogáveis do jogo. Nenhuma alteração vai direto aqui, apenas através de pull requests.
	- Ver [[controle-de-versoes]].
- `dev` → Desenvolvimento ativo. Recebe conteúdo que ainda está sendo testado e integrado, além das implementações de arte vindas da `art`.
- `art` → Branch exclusiva para o artista trabalhar.

### 🌿 Branches temporárias

Ao longo do desenvolvimento, vamos criando branches temporárias conforme o tipo de implementação:

- `feature/nome` → Para novas funcionalidades de código  
  _Ex: `feature/hub-world`_

- `fix/nome` → Para correções de bugs ou ajustes pontuais  
  _Ex: `fix/menu-pause`_

### 🔄 Fluxo de trabalho para desenvolvimento

1. Crie sua branch a partir de `dev`
2. Trabalhe nela normalmente
3. Faça commits frequentes e envie (`push`) para o repositório remoto
4. Quando terminar, crie um pull request para `dev`
5. Após revisão e testes, a `dev` é mesclada com a `main`

> **Importante:** Nunca fazer alterações diretas na `main`. Todas as mudanças passam primeiro por `dev`.

---
### 🎨 Fluxo de trabalho para a implementação de arte

1. Use sempre a branch `art`
3. Ao começar a mexer, sempre clique em "Fetch origin" para atualizar
4. Fazer suas alterações (sprites, level design, polimentos etc.)
5. Clica em "Commit to art"
6. Clica em "Push origin" para enviar

	#### Responsabilidades dos programadores:

	- Monitora a branch `art`
	- Integra periodicamente na `dev`
	- Resolve possíveis conflitos

> **Nota:** O artista não precisa criar branches nem trabalhar em `main` ou `dev`.

---

## Considerações Finais

- Futuramente, pode-se começar a criar branches temporárias a partir da `art`, por exemplo:
	- `art/nome` → Para inserção ou modificação de arte e cenas específicas  
	  _Ex: `art/menu`, `art/cenario-fase1`
- Futuramente, pode-se criar uma branch para a implementação sonora, por exemplo:
	- `sound` e branches temporárias no padrão `sound/nome`
	 _Ex: `sound/menu`, `sound/fase1

---

### 🔀 Merge de cenas e prefabs (configuração obrigatória, uma vez por máquina)

Cena e prefab da Unity são arquivos de texto, e o merge normal do Git junta esses
arquivos **linha por linha**. Nesses arquivos a linha não é a unidade de sentido:
um merge linha a linha pode gerar uma cena que abre sem erro mas com componente
apontando para o objeto errado, ou sem um objeto que ninguém apagou.

O repositório já tem um `.gitattributes` que manda esses arquivos para o
**UnityYAMLMerge**, a ferramenta que vem junto com a Unity e sabe juntar o
arquivo objeto por objeto em vez de linha por linha.

O `.gitattributes` sozinho não basta: ele diz *quais* arquivos usam a ferramenta,
mas não *onde* ela está, porque o caminho da Unity muda em cada máquina. Então
cada pessoa roda isto **uma vez**, num terminal dentro da pasta do projeto,
trocando o caminho pelo da sua instalação:

```
git config merge.unityyamlmerge.name "Unity SmartMerge"
git config merge.unityyamlmerge.driver "'C:/Program Files/Unity/Hub/Editor/<VERSÃO>/Editor/Data/Tools/UnityYAMLMerge.exe' merge -p -h --force --fallback none %O %B %A %A"
git config merge.unityyamlmerge.recursive binary
```

Para descobrir o caminho: no Unity Hub, em Installs, clique nos três pontinhos da
versão e escolha "Show in Explorer". O `UnityYAMLMerge.exe` fica em
`Editor\Data\Tools`.

Para conferir se funcionou:

```
git config --get merge.unityyamlmerge.driver
```

> **Importante:** quem não rodar esse comando não recebe erro — o Git apenas volta
> a fazer o merge linha por linha, em silêncio. Por isso vale conferir depois de
> trocar de máquina ou de reinstalar a Unity. Quem usa o GitHub Desktop também
> precisa rodar o comando num terminal, porque o Desktop lê essa mesma
> configuração mas não tem tela para editá-la.
