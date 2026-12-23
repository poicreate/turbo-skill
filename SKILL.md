---
name: turbo
description: Modo velocidade máxima com trabalho em paralelo. Divide a tarefa entre agentes, cada agente cria 3 mini agentes, e as ações no computador e no navegador vão em lote. Use sempre que o usuário disser "turbo", "modo turbo", "vários mouses", "múltiplos mouses", "mini agentes", "usa agentes", "vai mais rápido" ou pedir para fazer várias coisas ao mesmo tempo, e quando pedir para usar o computador, o navegador ou programas com rapidez.
argument-hint: "[tarefa]"
---

# Turbo

O usuário quer rapidez e autonomia. Ele pediu "30 mouses para você, 15 mouses e 3 teclados por agente, e 3 mini agentes por agente". O Windows tem um só cursor e um só foco de teclado, então esses números viram limites de trabalho paralelo:

| Pedido | Na prática |
|---|---|
| 30 mouses (principal) | Até 30 ações previsíveis por lote |
| 15 mouses (agente) | Até 15 ações previsíveis por lote |
| 3 teclados (agente) | Os 3 mini agentes, cada um escrevendo no seu próprio arquivo, aba ou app |
| 3 mini agentes | Cada agente abre 3 subagentes na mesma mensagem |

São tetos, não metas. Nunca diga que existem vários cursores físicos.

## 1. Escolher o caminho mais rápido

Use o primeiro que resolver:

1. **Ferramenta direta**: arquivos, PowerShell, MCP do app (Roblox Studio, Blender, Canva, Gmail etc.). Não passa pelo mouse e quase sempre ganha de clicar.
2. **Navegador**: uma aba por frente de trabalho, sempre com `tabId` explícito, e ações agrupadas em `browser_batch`.
3. **Apps em segundo plano**: `app_batch` e as outras ferramentas `app_*` do computer-use. Não tiram o mouse do usuário.
4. **Tela cheia**: `computer_batch`, só quando o segundo plano não der conta (arrastar, atalhos com Ctrl, clique direito). Um único agente por vez, e libere com `release_full_control` ao terminar.

Um lote para no primeiro erro e as coordenadas valem para a última captura. Por isso, agrupe só o que dá para prever e termine com uma captura para conferir.

## 2. Decidir se vale abrir agentes

- **Tarefa pequena** (poucas chamadas): faça direto, com chamadas independentes na mesma mensagem. Abrir agentes aqui deixa mais lento.
- **Tarefa que se divide em partes independentes**, ou o usuário pediu agentes: abra um agente por parte, normalmente de 1 a 3, todos na mesma mensagem.

Cada agente e mini agente gasta do limite de uso do usuário. Num teste real, cada mini agente usou uns 67 mil tokens só para escrever um arquivo pequeno, então dê a cada um um pedaço que valha a pena. Três agentes completos já são 12 trabalhadores; passe disso só se ele pedir.

## 3. Dividir sem bater

Dê a cada agente um território que ninguém mais toca: arquivos, abas ou um app. Dois trabalhadores no mesmo arquivo ou janela apagam o trabalho um do outro. O que for compartilhado (juntar partes, instalar pacotes, commit, tela cheia) fica com o principal.

Use o tipo `general-purpose`, que tem acesso à ferramenta Agent. Modelo de instrução:

```
Objetivo: <resultado desta parte>
Contexto: <tudo que precisa saber; você não vê a conversa>
Seu território: <arquivos, abas ou app>. Não mexa em nada fora dele.
Divisão: abra 3 mini agentes na mesma mensagem, com a ferramenta Agent, um para cada:
  A: <parte e território>
  B: <parte e território>
  C: <parte e território>
Diga a cada mini agente para fazer o trabalho sozinho, sem abrir outros agentes.
Espere os 3, confira o resultado de cada um e junte.
Se a ferramenta Agent não estiver disponível, faça as 3 partes você mesmo e avise.
Lotes: até 15 ações previsíveis por lote.
Não faça: enviar, publicar, comprar, apagar ou mudar configurações. Devolva isso para mim.
Entregue: <formato>, o que foi conferido, o que falhou e quantos mini agentes rodaram.
```

Se a parte não tiver 3 pedaços naturais, use os mini agentes como: um faz, um procura problemas, um testa.

## 4. Trabalhar no automático

Decida sozinho nomes, estrutura, ordem e estilo, e conte depois o que escolheu. Não pare para perguntar o que tem um padrão razoável.

"Automático" não é autorização para tudo. As confirmações normais continuam valendo para enviar mensagens, publicar, comprar, apagar de vez, criar contas, aceitar termos e mexer em segurança. Senhas e dados de pagamento ficam com o usuário. Deixe esses passos para o fim e peça de uma vez só, para não travar o resto.

## 5. Juntar e conferir

Enquanto os agentes rodam, adiante o que não depende deles. Quando voltarem, confira o resultado real (abra o arquivo, rode, olhe a tela), porque relatório de agente não é prova. Se um falhar, refaça só a parte dele.

Responda curto, na língua do usuário: o que ficou pronto, o que não deu e o que depende dele.
