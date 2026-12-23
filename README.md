# Turbo

Skill para o Claude Code que acelera tarefas grandes com trabalho em paralelo: o Claude divide a tarefa entre agentes, e cada agente abre 3 mini agentes.

*A Claude Code skill (in Portuguese) that splits big tasks across agents, each of which spawns 3 mini agents, and batches browser and desktop actions.*

## O que ela faz

- **Agentes com mini agentes:** cada agente divide a sua parte em 3 e confere o resultado.
- **Ações em lote:** até 30 ações previsíveis por lote no Claude principal e até 15 em cada agente.
- **Caminho mais rápido primeiro:** arquivos e ferramentas diretas, depois navegador, depois apps em segundo plano. Tela cheia só em último caso.
- **Sem bater:** cada agente tem os seus próprios arquivos, abas ou app.
- **Automático com limite:** decide os detalhes sozinha, mas pede confirmação para enviar, publicar, comprar ou apagar.

## Instalar

Crie a pasta `turbo` dentro da pasta de skills do Claude Code e coloque o `SKILL.md` nela:

- Windows: `%USERPROFILE%\.claude\skills\turbo\SKILL.md`
- macOS e Linux: `~/.claude/skills/turbo/SKILL.md`

## Usar

```
/turbo cria um site para uma loja com página inicial, produtos e contato
```

## Bom saber

- **Não cria vários mouses de verdade.** O Windows tem um só cursor. A velocidade vem dos lotes e dos agentes em paralelo.
- **Gasta bastante do limite de uso.** Num teste, cada mini agente usou cerca de 67 mil tokens para escrever um arquivo pequeno. Em tarefa pequena, a skill trabalha direto, sem abrir agentes.
- **O que foi testado:** um agente abrindo 3 mini agentes para fazer uma calculadora web. O controle de programas do PC ainda não foi testado, e o ganho de velocidade não foi medido.
- O controle de navegador e de apps depende das ferramentas disponíveis na sua sessão. O texto da skill foi escrito pensando no Windows.
