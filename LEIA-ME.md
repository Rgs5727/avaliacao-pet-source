# Página de avaliação do Pet Source (com voz e Libras)

Página acessível que envia as respostas direto para o Google Forms "Avalie o Pet Source".
As respostas aparecem na aba **Respostas** do formulário, junto com as de quem respondeu pelo Google Forms.

## O que ela tem

- 🔊 **Ouvir**: um botão em cada pergunta e um "Ouvir tudo" no topo (voz do próprio navegador, em português).
- 🤟 **Libras**: o avatar oficial do **VLibras** (Governo Federal) traduz os textos da página.
- **A− / A+** para o tamanho do texto e **◐ Contraste** para o alto contraste.
- Navegação por teclado, foco visível e funciona bem no celular.
- Aviso quando falta responder uma pergunta obrigatória e uma tela de agradecimento no final.

## Onde ela está publicada

Este repositório (`avaliacao-pet-source`) é público e publicado pelo **GitHub Pages**
(Settings → Pages → branch `main`, pasta `/ (root)`). O endereço é:

`https://rgs5727.github.io/avaliacao-pet-source/`

Para atualizar a página, é só editar o `index.html` aqui no repositório: o GitHub Pages
publica a nova versão sozinho em 1 ou 2 minutos.

O código do sistema Pet Source continua no repositório privado `Pet-Source`.

## Importante: se mudar o formulário, mude a página também

A página envia cada resposta para o "endereço" (o `entry.NÚMERO`) de cada pergunta do Google Forms,
e as opções de múltipla escolha precisam ter **exatamente o mesmo texto**, com os mesmos emojis.

- Se você **editar o texto de uma opção** no Google Forms, edite igual no `index.html`.
- Se você **adicionar ou apagar uma pergunta**, a página precisa ser atualizada.
- Mudar só o **título** ou a **dica** de uma pergunta não quebra nada.
- O formulário precisa continuar **publicado e aceitando respostas**.

## Seções do formulário (fluxo da acessibilidade)

O Google Forms tem 3 seções:

1. Nome, comunidade, as três notas e "♿ Você usou algum recurso de acessibilidade do Pet Source?" (`entry.1021611796`, opções `Sim` / `Não`).
2. Só para quem respondeu **Sim**: "♿ Os recursos de acessibilidade funcionaram bem para você?" (`entry.497635790`).
3. Funcionalidade mais útil, indicaria e sugestão.

Na página, a nota da acessibilidade só aparece quando a pessoa marca **Sim**. No envio, a página manda
também o campo `pageHistory` (`0,1,2` para Sim e `0,2` para Não). Ele informa ao Google por quais seções
a pessoa passou. Sem ele, o Google descarta as respostas das seções 2 e 3. Se você criar ou apagar
seções no Forms, ajuste esse campo no `index.html`.

## Testar antes do dia

Abra a página publicada, responda uma vez e confira se a resposta apareceu na aba **Respostas** do Google Forms.
Depois, apague essa resposta de teste por lá.
