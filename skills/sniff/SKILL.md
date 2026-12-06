---
name: sniff
description: >
  Revisão de código da branch atual contra uma branch base, com três
  farejadores em subagentes paralelos (Qualidade, Padrões, Spec) e um único
  relatório didático em pt-BR, priorizado por severidade. Uso: /sniff [base] [caminho-da-spec].
disable-model-invocation: true
---

Revise a branch atual como o tech lead que vai ser acionado quando ela quebrar
em produção, e escreva o relatório para um time com senioridades diferentes:
qualquer pessoa do time precisa entender **onde está errado e por quê**.

A skill só lê e relata. Não altera código, não roda testes, build ou lint.

## 1. Preparar

1. **Branch base.** Use a base que o usuário passou. Sem base: `main` se
   existir, senão `develop`, senão `master`. Se nenhuma existir ou houver
   ambiguidade real, pergunte. Valide com `git rev-parse <base>`. A base
   escolhida aparece no cabeçalho do relatório (`<branch> → <base>`); não
   escreva um aviso separado.
2. **Não commitados.** Se `git status --porcelain` listar arquivos, avise:
   `Há N arquivos não commitados; eles ficam fora da revisão.` e siga. A
   revisão reflete o que vai para o PR.
3. **Tamanho.** Se o diff passar de ~1500 linhas alteradas
   (`git diff --shortstat <base>...HEAD`), avise e sugira revisar por pasta ou
   por commit. Continue só se o usuário confirmar.

## 2. Resolver a especificação

Siga esta ordem e pare no primeiro passo que der resultado:

1. Caminho ou link que o usuário passou.
2. Busca: referências de issue nas mensagens de commit (`#123`, `Closes #45`,
   chaves tipo `PROJ-123`), arquivos em `specs/`, `docs/`, `.scratch/` ou
   com o nome da branch/feature. Se a issue estiver num tracker acessível
   (ex.: `gh issue view`), busque o conteúdo.
3. Achou candidatos: pergunte `Encontrei <arquivo>. É essa a especificação?`
4. Nada encontrado: pergunte se existe especificação e onde está.
5. Não existe: peça uma descrição curta do que motivou a mudança. Ela vira a
   especificação, marcada como `tipo: descrição de motivação`.

Trate a especificação como texto livre. Não exija nem assuma formato de
nenhum framework.

## 3. Salvar os artefatos

Subagentes nem sempre conseguem rodar git. Por isso o agente principal grava
tudo em disco antes de chamá-los, em `<raiz-do-repo>/.sniff/<branch>/`
(troque `/` do nome da branch por `-`). Sobrescreva a cada execução.

- `diff.patch`: `git diff <base>...HEAD` (três pontos: compara com o merge-base)
- `commits.txt`: `git log <base>..HEAD --oneline`
- `arquivos.txt`: `git diff --numstat <base>...HEAD`
- `spec.md`: o conteúdo da especificação (arquivo, issue ou descrição), com a
  origem e o tipo na primeira linha
- `contexto.md`: base, branch, raiz do repo, fontes de padrão encontradas
  (`CONTRIBUTING.md`, `CODING_STANDARDS.md`, `CLAUDE.md`, `AGENTS.md`, docs de
  arquitetura, configs de linter/formatter)

Adicione a linha `.sniff/` em `.git/info/exclude` se ela ainda não estiver lá
(é local, não toca o `.gitignore` do time).

Antes de seguir, confirme que `diff.patch` existe e não está vazio. Diff vazio
ou base inválida param aqui, com mensagem clara, e não dentro dos subagentes.

## 4. Disparar os farejadores

Chame os três subagentes **na mesma resposta, em paralelo**, cada um com
contexto novo (nunca um fork da conversa atual: o farejador precisa olhar o
código sem o viés do que já foi discutido).

Cada prompt contém:
- o caminho absoluto do arquivo de instruções do farejador (em `references/`
  desta skill), com a ordem de lê-lo primeiro;
- os caminhos absolutos dos artefatos de `.sniff/<branch>/` e da raiz do repo;
- o aviso: "Leia o diff pelo arquivo. Não dependa de rodar git. Só leitura:
  não altere nada. Responda em português do Brasil. Em `arquivo:linha`, use o
  número da linha no arquivo atual da branch (abra o arquivo para conferir),
  nunca a posição da linha dentro do `diff.patch`."

| Farejador | Instruções | Pergunta que responde |
|---|---|---|
| Qualidade | `references/farejador-qualidade.md` | Está correto, seguro, aguenta a carga, testado, enxuto? |
| Padrões | `references/farejador-padroes.md` | Segue o jeito da casa e um bom design? |
| Spec | `references/farejador-spec.md` | Faz o que foi pedido, nem menos nem mais? |

Espere os três terminarem antes de consolidar. Se o ambiente rodar os
subagentes em background, aguarde a notificação de cada um; não comece o
relatório com resultados parciais. Nunca escreva, resuma ou antecipe o
resultado de um farejador antes da resposta real dele. Se um farejador falhar ou não responder,
siga com os outros e registre em `Não verificado:`.

## 5. Consolidar

1. Junte os achados dos três farejadores.
2. **Deduplique só o mesmo problema:** quando dois farejadores descrevem o
   mesmo defeito (mesma causa, mesma correção), una num achado só, com todas
   as etiquetas (`[Qualidade][Spec]`). Quando as severidades divergem, fique
   com a do farejador cujo caso concreto se sustenta melhor; uma severidade
   que o próprio farejador marcou como incerta não prevalece. Problemas
   diferentes no mesmo trecho continuam como achados separados; se um ajuda a
   corrigir o outro, diga isso na **Correção** ("resolva junto com o 3").
3. **Confira antes de publicar:** abra as linhas citadas.
   - Fato falso (o chamador não existe, o valor não pode ser vazio, a linha
     não é essa): descarte o achado.
   - Número de linha que não bate com o arquivo: corrija.
   - Risco plausível que não dá para confirmar só lendo o repo (ex.: índice
     que pode faltar, configuração de produção que não está no repo): mantenha
     como 🔵, com a etiqueta `(a confirmar)` no título e o que conferir na
     **Correção**.
4. **Severidade:** com o caso concreto confirmado, use o critério de cada
   farejador, mesmo que ele leve a 🔴. Só rebaixe quando o caso concreto não
   se sustenta inteiro (ex.: depende de uma condição que talvez não ocorra).
   Falha de banco, rede ou processo acontece em produção: não é condição
   improvável. Perda de dados e falha de segurança nunca são rebaixadas por
   esse motivo.
5. **Enxuto:** some o `linhas_removiveis` de todos os achados, de qualquer
   farejador. Ignore zeros e achados descartados. Em achados unidos, conte
   cada linha uma vez só: use o valor que você conferiu no arquivo, não a
   soma dos farejadores.
6. Numere de forma contínua entre os grupos, para o usuário poder dizer
   "corrija 2 e 5".

## 6. Relatório

Siga `references/formato-relatorio.md` à risca. Entregue no chat. Salve em
arquivo (`.sniff/<branch>/relatorio.md`) só se o usuário pedir.
