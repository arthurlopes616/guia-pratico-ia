# Capítulo 01: O que são assistentes e agentes de IA

[← Voltar ao início](../README.md)

Você provavelmente já conversou com uma inteligência artificial. Mas talvez tenha ouvido falar em "agentes de IA" e ficado na dúvida: é a mesma coisa? Neste capítulo, vamos entender a diferença de forma simples, sem termos técnicos desnecessários.

---

## 🤖 O que é um assistente de IA

Um **assistente de IA** é um programa com o qual você conversa usando linguagem comum, do mesmo jeito que conversaria com uma pessoa. Você escreve uma pergunta ou um pedido, e ele responde.

Alguns exemplos conhecidos:

- **Claude**, da Anthropic
- **ChatGPT**, da OpenAI
- **Gemini**, do Google

Por trás deles existe um **modelo de linguagem**: um sistema treinado com uma quantidade enorme de textos, que aprendeu padrões da linguagem e consegue gerar respostas novas a partir do que você escreve.

Um assistente é ótimo para:

- explicar um assunto que você não entendeu;
- escrever, revisar ou resumir textos;
- traduzir;
- dar ideias e ajudar a organizar o pensamento.

A conversa funciona em **turnos**: você pede, ele responde, e **você decide** o que fazer em seguida.

## 🦾 O que é um agente de IA

Um **agente de IA** vai um passo além. Em vez de apenas responder, ele **recebe um objetivo e executa várias etapas sozinho** para alcançá-lo.

Para isso, o agente usa **ferramentas**. Ele pode, por exemplo:

- pesquisar na internet;
- ler e criar arquivos;
- usar outros programas ou sites;
- conferir o resultado do que fez e decidir o próximo passo.

Uma forma simples de pensar nisso:

> **Assistente** é como um consultor: você faz perguntas e ele responde.
> **Agente** é como um colaborador para quem você **delega uma tarefa**, e ele vai lá e faz.

## ⚖️ Comparando os dois

| | Assistente | Agente |
|---|---|---|
| O que você dá a ele | Uma pergunta ou um pedido | Um objetivo |
| O que ele faz | Responde | Planeja e executa várias etapas |
| Usa ferramentas? | Às vezes | Sim, é a base do funcionamento |
| Quem decide o próximo passo | Você | Ele (dentro dos limites que você der) |

Na prática, essa fronteira está ficando cada vez menos clara: muitos assistentes atuais já conseguem pesquisar na web ou criar arquivos, ou seja, já têm um "pé" no mundo dos agentes.

## 🏠 Exemplos do dia a dia

**Com um assistente:**

- "Explique o que é inflação como se eu tivesse 12 anos."
- "Revise este e-mail e deixe o tom mais educado."
- "Resuma este texto em 5 tópicos."

**Com um agente:**

- "Pesquise três opções de curso gratuito de inglês online, compare carga horária e certificado, e monte uma tabela."
  → O agente faz as buscas, lê as páginas, reúne as informações e entrega a tabela pronta.
- "Organize os arquivos desta pasta por tipo e data."
  → O agente analisa os arquivos e executa a organização.

## ⚠️ Limitações importantes

Assistentes e agentes são muito úteis, mas **não são perfeitos**. Tenha sempre em mente:

1. **A IA pode errar com muita confiança.** Às vezes ela inventa informações que parecem verdadeiras. Isso tem até nome: *alucinação*. Confira dados importantes em fontes confiáveis.
2. **O conhecimento tem data de validade.** Os modelos são treinados até uma certa data. Se a ferramenta não pesquisar na internet, ela pode não saber de acontecimentos recentes.
3. **Ela não conhece o seu contexto.** A IA só sabe o que você conta a ela. Quanto melhor o contexto, melhor a resposta (falaremos disso no Capítulo 03).
4. **Agentes agem, e ações têm consequências.** Antes de deixar um agente enviar mensagens, apagar arquivos ou fazer compras, revise o que ele vai fazer.
5. **Cuidado com dados sensíveis.** Evite compartilhar senhas, documentos pessoais ou informações confidenciais.

## 🧪 Experimente

A IA só sabe o que você conta a ela. Faça este teste para ver isso na prática:

1. Em uma conversa nova, peça:
   ```
   Me indique um curso para eu aprender algo novo.
   ```
2. Em outra conversa nova, peça algo parecido, mas **contando a sua situação real**. Por exemplo:
   ```
   Trabalho durante o dia e tenho cerca de 1 hora livre por noite. Quero aprender algo que me ajude a conseguir um emprego melhor, mas não posso pagar nada. Me indique 3 cursos gratuitos online, em português, e explique em uma frase por que cada um combina comigo.
   ```

Compare as duas respostas. Dependendo da IA, a primeira pode vir com opções genéricas, com várias perguntas de volta ou até com uma recomendação "no chute", já que ela não sabe nada sobre você. A segunda tende a ser muito mais útil, porque a IA finalmente sabe **para quem** está respondendo.

> 💡 Nos testes feitos para este guia, o ChatGPT respondeu ao pedido vago com opções e perguntas, enquanto o Gemini recomendou um curso direto, sem perguntar nada. Cada ferramenta lida de um jeito com a falta de contexto.

Essa diferença é o tema dos próximos capítulos: **como escrever bons prompts** e **como dar o contexto certo**.

## 📝 Resumo

- **Assistentes** respondem perguntas e pedidos, um turno de cada vez.
- **Agentes** recebem um objetivo e executam várias etapas usando ferramentas.
- A fronteira entre os dois está cada vez menor.
- Ambos podem errar: revise, confira e não compartilhe dados sensíveis.

---

**Próximo capítulo:** 02, Como escrever bons prompts *(em breve)*

[← Voltar ao início](../README.md)
