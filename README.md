ï»¿# Jogue fora os seus skills

![Jogue fora os seus skills](docs/capa.jpg)

Dicas, prompt e script para fazer a faxina das skills do seu agente (Claude Code, Codex e cia.) e ficar sêÂ³ com as que ainda ganham a vaga.

> Em 22/10/2026 a Anthropic doou o padrêÂ£o **Agent Skills** para o Agentic AI Foundation, da **Linux Foundation** (a mesma casa do MCP). O formato fica. Mas os modelos de hoje precisam de cada vez menos "cola": skill demais polui o contexto e aumenta a chance de o modelo escolher a errada.

## O que tem aqui

| arquivo | o quêÂª |
|---|---|
| [`COMECE-AQUI.md`](COMECE-AQUI.md) | como rodar a auditoria em 4 passos |
| [`PROMPT-AUDITORIA.txt`](PROMPT-AUDITORIA.txt) | o prompt em portuguêÂªs, pronto para colar (sêÂ³ leitura, gera um relatêÂ³rio HTML) |
| [`TRES-PERGUNTAS.md`](TRES-PERGUNTAS.md) | as trêÂªs perguntas para cada skill + a dica "skill na hora certa" |
| [`scripts/auditar_skills.py`](scripts/auditar_skills.py) | contagem local, sem IA e sem internet: quantas skills, quais vocêÂª usa, peso das descriêÂ§êÂµes |

## 10 dicas rêÂ¡pidas

1. **Cada skill instalada deixa nome e descriêÂ§êÂ£o em toda sessêÂ£o.** Uma pesa pouco; cem juntas poluem o contexto.
2. **Cem skills sêÂ£o cem chances de escolher a errada.** Seis skills de design parecidas deixam o resultado sorteado, nêÂ£o melhor.
3. **Skill era muleta de modelo fraco.** Em 2025 o modelo precisava do passo a passo; os de hoje deduzem os prêÂ³ximos passos sozinhos.
4. **Muita skill cabe numa linha.** Ex.: em vez de uma skill de 300+ palavras que faz a IA te interrogar, uma linha no `AGENTS.md`: *"quando o pedido nêÂ£o estiver claro, me faêÂ§a perguntas antes de comeêÂ§ar."*
5. **Fica a skill que roda cêÂ³digo exato** (o mesmo tratamento toda vez).
6. **Fica a skill que sabe o que o modelo nêÂ£o sabe** (seu processo, seus clientes, seu estilo) ê¢â¬â desde que nêÂ£o repita o `memory.md`.
7. **Sai a skill que um conector/MCP oficial jêÂ¡ resolve.** Confira antes se ele cobre a tarefa.
8. **Duas skills que se sobrepêÂµem viram uma**, mais enxuta, com o melhor de cada.
9. **Nunca apague direto:** mova para uma pasta de backup com data.
10. **Skill rara entra na hora certa:** guarde numa pasta que o agente nêÂ£o carrega sozinho e peêÂ§a "lêÂª a skill X e segue" quando precisar.

## Prova real (mêÂ¡quina do INEMA, 24/10/2026)

Rodando `scripts/auditar_skills.py --dias 90 --projetos ~/projetos`:

- **328** skills encontradas, **78** sêÂ³ de plugins;
- **129** com uso registrado nos êÂºltimos 90 dias, **199** sem uso observado;
- as **10** mais usadas somam **47%** de todos os usos;
- **~16,5 mil** palavras de descriêÂ§êÂ£o somadas no inventêÂ¡rio.

![RelatêÂ³rio da auditoria](docs/relatorio-exemplo.png)

(Contagem local do histêÂ³rico do Claude Code e do Codex; histêÂ³rico ausente = uso desconhecido.)

## O processo, do inêÂ­cio ao fim

| # | passo | comando | quem |
|---|---|---|---|
| 1 | Contar as skills e o uso (rêÂ¡pido, local) | `python3 scripts/auditar_skills.py --dias 90 --projetos ~/projetos --json auditoria.json` | ê¢Å¡â¢ê¯Â¸Â script |
| 2 | Auditoria completa com relatêÂ³rio HTML | colar `PROMPT-AUDITORIA.txt` numa sessêÂ£o nova do Claude Code/Codex | ê°Å¸Â§Â  vocêÂª + agente |
| 3 | Ler o relatêÂ³rio e decidir (Manter/Juntar/Arquivar/Revisar) | abrir `auditoria-skills-AAAA-MM-DD/relatorio.html` | ê°Å¸Â§Â  vocêÂª |
| 4 | Pedir a limpeza das skills escolhidas, com backup com data | "move as skills X, Y, Z para ~/skills-backup-AAAA-MM-DD" | ê°Å¸Â§Â  vocêÂª + agente |
| 5 | Guardar as de uso raro fora da pasta carregada | mover para `~/skills-guardadas/` e chamar "lêÂª a skill X e segue" | ê°Å¸Â§Â  vocêÂª |
| 6 | Repetir a cada trimestre | voltar ao passo 1 | ê¢Å¡â¢ê¯Â¸Â / ê°Å¸Â§Â  |

## VêÂ­deo

VêÂ­deo explicativo (16:9 e 9:16): links em [`VIDEOS.md`](VIDEOS.md).

---

Projetos e cursos abertos e gratuitos: **https://inema.club**

---

Projeto  - ARCKHÉe