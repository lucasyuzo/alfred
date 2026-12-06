# Formato do relatório

## Linguagem

- Português do Brasil, frases curtas, palavras do dia a dia.
- Termo técnico em inglês consagrado (race condition, merge-base, N+1) fica em
  inglês, com explicação curta na primeira vez: "race condition (duas
  requisições ao mesmo tempo atropelam uma à outra)".
- Quem lê pode nunca ter visto esse código e pode ser júnior. Diga onde está
  errado e por quê, sem rodeio e sem jargão solto.
- Sem seção de "pontos positivos". Só o que precisa de ação.

## Estrutura

```
## 🐽 sniff: <branch> → <base>

**O que esta mudança faz:** <2 a 3 frases>
**Especificação:** <origem> | **Carga assumida:** <uma linha>

### 🔴 Corrigir antes do merge

1. **<Título curto>** `[Qualidade]` (`caminho/arquivo.ext:L40-52`)
   - **O que é:** <o que esse trecho faz>
   - **Problema:** <o que está errado, com o caso concreto>
   - **Correção:** <a menor mudança que resolve>
   - **Se ignorarmos:** <a consequência prática>

### 🟡 Deveria corrigir

2. ...

### 🔵 Opcional

3. ...

---
**Veredito:** pode subir. | corrija 1 e 3 antes do merge.
**Enxuto:** -<N> linhas possíveis.
**Não verificado:** <uma linha>
```

Regras:
- Omita grupos vazios. Numeração contínua entre os grupos.
- Etiquetas: `[Qualidade]`, `[Padrões]`, `[Spec]`; várias quando mais de um
  farejador achou o mesmo problema.
- Achados de `[Padrões]` citam a fonte no **Problema** (ex.: "o
  `CONTRIBUTING.md` pede..."; "possível violação de SRP").
- Achados de `[Spec]` citam o trecho da spec no **Problema**.
- O cabeçalho `<branch> → <base>` é o único lugar onde a base aparece; não
  escreva "Comparando X com Y" antes do relatório.
- Riscos que não deu para confirmar ficam em 🔵, com `(a confirmar)` no
  título e o que conferir na **Correção**.
- `Enxuto:` traz a soma de `linhas_removiveis` de todos os farejadores, só
  quando for maior que zero. `Não verificado:` só quando
  algo relevante ficou sem checar (farejador que falhou, spec incompleta,
  sem padrões documentados).
- Veredito "corrija ... antes" lista todos os 🔴.

## Exemplo de achado

2. **Pedidos caem no dia errado** `[Qualidade]` (`billing/close_day.py:L40-52`)
   - **O que é:** À meia-noite este job fecha o dia e fatura todos os pedidos daquele dia.
   - **Problema:** Ele pega "hoje" do relógio do servidor, que roda em UTC. Um pedido feito
     às 00:30 em São Paulo é faturado no dia anterior.
   - **Correção:** Calcule o dia uma vez no fuso da loja:
     `datetime.now(ZoneInfo("America/Sao_Paulo")).date()`. Uma linha, nada mais muda.
   - **Se ignorarmos:** Pedidos da madrugada saem com a data errada e o financeiro corrige à mão.

## Nada encontrado

```
## 🐽 sniff: <branch> → <base>
**O que esta mudança faz:** <2 a 3 frases>
Nada encontrado. Pode subir.
<uma linha sobre o que foi checado>
```
