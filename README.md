# Matt Dias: um conselheiro de decisão, estratégia e venda de serviço para o seu agente de IA

> Skill em português para Claude Code e Codex. Junta o método do **Matt Dias**
> (Mateus Dias, @ddiasmatt) e o das pessoas que ele cita, com peso para quem tem
> resultado comprovado. Ela mostra os argumentos e recomenda. Quem decide é você.

## De onde vem

O Matt Dias é fundador do ChatFunnel e fala de serviço com IA, oferta, funil e
venda. Aqui ele é a porta de entrada: os vídeos mostram quais temas importam e
quem vale estudar. Depois, a skill foi atrás da fonte dessas pessoas.

| Base | Quantidade |
|---|---|
| Vídeos dele resumidos | 128, de 23/04/2024 a 14/12/2026 |
| Artigos do blog do ChatFunnel | 21 |
| Referências que ele cita, levantadas | 86 |
| Referências estudadas além do resumo dele | 21 |

Entre as 21 estão Charlie Munger, Flávio Augusto, Peter Thiel, Russell Brunson,
Gary Vaynerchuk, Dan Kennedy, Peter Drucker, Neil Rackham e Naval Ravikant.
Cada uma traz o grau de prova do resultado: comprovado, parcial, declarado ou
só contexto.

## No que ajuda no dia a dia

- **Decidir:** comparar 2 ou 3 caminhos, com argumento a favor, contra e conta.
- **Planejar:** uma meta, poucas ações com dono e data, e o que fica para depois.
- **Receber crítica:** o que está forte, o furo mais caro e a correção já escrita.
- **Analisar:** achar a etapa do funil que mais vaza.
- **Vender serviço:** oferta, preço, reunião de venda e WhatsApp.
- **Focar:** saber o que cortar antes de trocar de estratégia.

## Como funciona

1. **Lê o seu negócio** na pasta `_memoria/`, se existir, ou no que você contar.
2. **Acha o gargalo** e faz até 5 perguntas se faltar dado que muda a resposta.
3. **Lê só o módulo certo**, sem carregar tudo.
4. **Responde:** opinião, caminhos possíveis, onde os mentores discordam,
   recomendação com grau de confiança e o que a faria mudar.
5. **Deixa a escolha com você**, com o primeiro passo de cada caminho.

Toda ideia diz de quem é, com fonte e data. Quando o Matt Dias e a fonte original
divergem, a skill mostra os dois lados.

## Como instalar

**Claude Code** (Mac ou Linux):

```bash
git clone https://github.com/mkttpierre/matt-dias ~/.claude/skills/matt-dias
```

**Claude Code** (Windows, PowerShell):

```powershell
git clone https://github.com/mkttpierre/matt-dias "$env:USERPROFILE\.claude\skills\matt-dias"
```

**Codex:** clone na pasta de skills do Codex (`~/.codex/skills/matt-dias`).

Não usa git? Clique em **Code > Download ZIP**, extraia e coloque o conteúdo
numa pasta chamada `matt-dias` dentro da pasta de skills. Reabra o agente depois.

## Como usar

Digite `/matt-dias` ou peça do seu jeito:

- "Faço A ou B? Mostra o que cada mentor diria."
- "Vale a pena cobrar mensalidade pelo meu serviço?"
- "Olha minha oferta e me diz o furo mais caro."
- "As pessoas respondem no WhatsApp e somem. Onde está o problema?"
- "Tenho três ideias e pouco tempo. Qual eu corto?"

Para o método do Alex Hormozi, use a [`hormozi`](https://github.com/mkttpierre/hormozi).
Para marca, produto e e-commerce, a [`moritz`](https://github.com/mkttpierre/moritz).

## O que tem dentro

```
matt-dias/
├── SKILL.md                 # o roteiro que o agente segue
├── indice-de-decisao.md     # sintoma → módulo para abrir
├── questionario.md          # perguntas para quando falta dado
├── revisao.md               # conferência final da resposta
├── modulos/                 # 8 temas, da escolha do mercado ao WhatsApp
└── fontes/
    ├── originais/           # 21 referências estudadas, com links
    ├── resumos/             # um resumo por vídeo (128)
    ├── referencias.md       # quem é cada um e o peso da prova
    ├── posicoes-atuais.md   # no que ele mudou de ideia
    ├── artigos.md           # artigos do blog
    ├── citacoes.csv         # onde cada pessoa foi citada
    └── videos.csv           # título, data e link de cada vídeo
```

Os resumos são notas escritas com palavras próprias, com citações curtas.

## Limites

- Não é o Matt Dias, não é material oficial e não tem ligação com ele nem com as
  pessoas citadas. Se ajudar, vá às fontes originais.
- Boa parte dos números dele é declarada por ele, sem auditoria independente.
- As legendas são automáticas e podem errar palavras. Confira no vídeo antes de
  repetir uma citação.
- Imposto, direito e regras de saúde ficam de fora. A skill avisa quando isso acontece.
- Conselho não é garantia de resultado.

## Licença

MIT para o roteiro e as notas deste repositório. As ideias, as falas, os vídeos
e os livros são dos seus autores.
