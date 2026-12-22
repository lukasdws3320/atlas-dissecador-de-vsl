# Atlas: o dissecador de VSL

Skill para o Claude que **disseca uma VSL (Video Sales Letter) inteira**: em vez de resumir o que a VSL diz, ela mostra o que cada
parte **está fazendo** na cabeça de quem assiste, sempre com o trecho original como prova.

Você cola a transcrição da VSL e recebe a dissecação em quatro módulos, entregue em Word (.docx):

| Módulo | O que sai |
|---|---|
| **1. Lead** | Formato, tom, foco (mecanismo do problema ou da solução), nome chiclete, personagens e suas funções, credibilidade, benefícios, provas, DNA da lead e a estrutura invisível bloco a bloco |
| **2. Storytelling** | Formato, tom, personagens, foco (nova causa ou nova oportunidade) e as três etapas (background, emocional e descoberta) |
| **3. Tese de marketing** | Os nove blocos da tese (problema, grande problema, causa raiz, mecanismos, ingredientes, nomes chiclete, superestruturas), as premissas em escada e os logic points de A a Z |
| **4. Fechamento e oferta** | Mapa do fechamento e os blocos tipificados: ancoragem de preço, escada de kits, bônus, garantia, urgência, CTA, FAQ e promessa final |

O Atlas **não opina, não reescreve e não avalia**: ele extrai, organiza, rotula e explica a função de cada elemento.
Quando algo não está no texto, ele avisa que é uma inferência.

## Como instalar

### Claude Code (plugin)

Dentro do Claude Code, rode os dois comandos:

```
/plugin marketplace add lukasdws3320/atlas-dissecador-de-vsl
/plugin install dissecador-de-vsl-atlas@atlas
```

Depois é só colar a transcrição de uma VSL e pedir: "disseca esta VSL".

### Claude Code (skill copiada à mão)

Copie a pasta `plugins/dissecador-de-vsl-atlas/skills/dissecador-de-vsl-atlas` para `~/.claude/skills/`
(no Windows: `C:\Users\<você>\.claude\skills\`).

### claude.ai (site e aplicativo)

1. Baixe o arquivo **`dissecador-de-vsl-atlas.zip`** na página de [Releases](../../releases/latest).
2. No claude.ai, vá em **Configurações > Capacidades > Skills** e envie o .zip.

## Dicas de uso

- Mande a VSL **transcrita inteira** (lead até o fechamento). Quanto mais completa, mais completa a dissecação.
- VSL longa: o Atlas para e escreve "AGUARDANDO PERMISSÃO PARA CONTINUAR"; responda "continue".
- Para o arquivo Word, o Claude usa a skill de documentos (docx) que já vem com ele.
