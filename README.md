# Nataly Pania · Sistema de Gestão para Clínicas de Estética

Sistema web completo para esteticistas organizarem pacientes, fichas, agenda, financeiro e estoque em um só lugar. Feito para ser simples de usar no celular e no computador, com identidade visual em tons nude, rosé, cacau e dourado.

## Funcionalidades

### Pacientes e fichas
- Cadastro de pacientes com busca instantânea por nome.
- Ficha de **anamnese** completa: queixa, histórico de saúde, alergias, medicamentos, gestação e procedimentos anteriores.
- **Termo de consentimento** com riscos, contraindicações e aceite.
- **Fotos antes e depois** anexadas a cada ficha, com compressão automática.
- Cada paciente tem suas próprias fichas, organizadas da mais recente para a mais antiga.
- Impressão de qualquer ficha, pronta para arquivar ou assinar.

### Agenda
- Agendamento com paciente, procedimento, data, horário, valor e status (agendado, realizado ou cancelado).
- **Confirmação automática** por e-mail para a cliente e cópia para a esteticista, ao criar um agendamento.
- **Lembretes** individuais e em lote para os atendimentos do dia seguinte.
- Integração com webhook (Make, Zapier ou similar) para envio automático sem depender do app de e-mail.

### Financeiro
- Lançamento de **entradas** e **saídas** com data, descrição e categoria.
- Resumo mensal com total de entradas, saídas e **lucro**.
- Quando um atendimento é marcado como realizado, a entrada é lançada automaticamente.

### Gestão e estoque
- Cadastro de produtos com lote, **validade**, quantidade, estoque mínimo e custo.
- Alertas visuais para produtos **vencidos**, que vencem em até 60 dias e com **estoque baixo**.
- Ajuste rápido de quantidade (+1 / −1).
- Valor total do estoque calculado automaticamente.

## Tecnologia

Um único arquivo HTML, sem instalação, sem servidor e sem assinatura mensal. Os dados ficam salvos no próprio navegador da clínica, o que garante privacidade e funcionamento offline.

## Como usar

1. Baixe o arquivo `index.html`.
2. Abra no navegador (Chrome, Edge, Firefox ou Safari).
3. Pronto. Comece cadastrando a primeira paciente.

Para publicar online, basta hospedar o arquivo em qualquer serviço de páginas estáticas, como GitHub Pages, Netlify ou Vercel.

### Ativar o envio automático de e-mails
1. Crie um cenário no Make ou no Zapier com um gatilho de webhook.
2. Copie a URL gerada.
3. Na aba **Agenda**, cole a URL no campo de webhook e salve.

## Privacidade e dados

- Os dados ficam no navegador do computador ou celular onde o sistema é usado.
- Nenhuma informação de paciente é enviada a servidores externos, exceto quando o webhook de e-mail é configurado.
- Recomenda-se fazer backup periódico e manter o aparelho protegido por senha.

## Limitações conhecidas

- Os dados não sincronizam entre aparelhos diferentes. Para isso, é preciso um banco de dados na nuvem.
- As fotos ocupam espaço no navegador. O sistema avisa quando o limite estiver próximo.
- O envio automático de e-mail depende de um serviço de webhook configurado.

## Personalização

As cores ficam no bloco `:root` do arquivo, no início da seção de estilos. Para usar outra marca, basta trocar os códigos hexadecimais e o nome no cabeçalho.

## Sobre

Desenvolvido para a Nataly Pania Estética, em Matão-SP.
