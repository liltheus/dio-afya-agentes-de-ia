# Desafio Criativo — Criar um prompt para gerar casos de teste de uma feature

Bootcamp Afya — Agentes de IA para Desenvolvedores (DIO) · Módulo: Engenharia e Otimização de Prompts

Feature escolhida: **upload do resultado de um exame no portal do paciente**.

## 1. Prompt final

```text
Gere casos de teste para a funcionalidade descrita abaixo.

Funcionalidade: upload do resultado de um exame
Produto: portal do paciente de uma rede de clínicas, onde o paciente guarda seus exames e os compartilha com a equipe médica antes da consulta
Quem executa essa ação: paciente já cadastrado e logado, no computador ou no celular, geralmente depois de retirar o resultado em um laboratório externo

O caminho principal, passo a passo:
1. O paciente abre a área "Meus exames" e clica em "Enviar exame".
2. O sistema mostra o formulário com os campos Tipo de exame, Data do exame, Descrição (opcional) e o botão "Selecionar arquivo".
3. O paciente preenche o tipo e a data, seleciona o arquivo do resultado e clica em "Enviar".
4. O sistema valida os dados, salva o exame e mostra a mensagem "Exame enviado com sucesso", com o novo exame no topo da lista em "Meus exames".

Regras de negócio que valem para essa funcionalidade:
- Tipo de exame e Data do exame são obrigatórios; sem um dos dois, o envio não é concluído.
- A Data do exame não pode ser futura: no máximo, a data de hoje.
- Só são aceitos arquivos PDF, JPG ou PNG, com no máximo 10 MB.
- A Descrição é opcional e aceita no máximo 200 caracteres.
- O paciente só envia exames para o próprio perfil; não existe campo para escolher outro paciente.
- Se já existir um exame com o mesmo tipo, a mesma data e o mesmo nome de arquivo, o sistema avisa que pode ser duplicado e pede confirmação antes de salvar.

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro.
- Caminho alternativo: envio sem preencher a Descrição opcional; e envio confirmado mesmo após o aviso de possível duplicado.
- Erro e validação: uma tentativa que viola cada regra listada acima.
- Borda: arquivo com exatamente 10 MB e arquivo com 10,1 MB; descrição com exatamente 200 caracteres e com 201 caracteres; data de hoje e data de amanhã.

Quero receber 12 casos, em tabela Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago. Diga o que aparece na tela.

Antes da tabela, liste em tópicos qualquer ponto da descrição que esteja ambíguo para você.
```

## 2. Ambiguidades que o prompt pede para a IA apontar

- O limite de 10 MB é por arquivo ou por envio, se um dia forem aceitos vários arquivos?
- O aviso de duplicado compara só tipo, data e nome do arquivo, ou também o conteúdo do arquivo?
- Existe um limite de quantos exames o paciente pode guardar no total?
- O exame enviado pode ser excluído ou substituído depois pelo paciente?

## 3. Casos de teste gerados a partir do prompt (refinados)

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
|---|---|---|---|---|---|
| CT01 | Envio completo de exame em PDF | Caminho feliz | Paciente logado; arquivo PDF de 2 MB disponível | Abrir "Meus exames"; clicar em "Enviar exame"; preencher tipo "Hemograma" e a data de ontem; selecionar o PDF; clicar em "Enviar" | Mensagem "Exame enviado com sucesso"; exame aparece no topo da lista com tipo e data informados |
| CT02 | Envio sem descrição | Alternativo | Paciente logado; arquivo JPG de 1 MB disponível | Preencher tipo e data válidos; deixar Descrição vazia; selecionar o JPG; clicar em "Enviar" | Envio concluído com a mensagem de sucesso; exame listado sem descrição |
| CT03 | Confirmar envio após aviso de duplicado | Alternativo | Já existe exame do mesmo tipo, data e nome de arquivo | Enviar o mesmo arquivo de novo; no aviso de possível duplicado, confirmar o envio | Segundo exame salvo e exibido na lista |
| CT04 | Enviar sem tipo de exame | Erro/validação | Paciente logado; formulário aberto | Preencher só a data; selecionar arquivo válido; clicar em "Enviar" | Envio não concluído; campo Tipo de exame destacado como obrigatório; nenhum exame novo na lista |
| CT05 | Enviar sem data do exame | Erro/validação | Paciente logado; formulário aberto | Preencher só o tipo; selecionar arquivo válido; clicar em "Enviar" | Envio não concluído; campo Data do exame destacado como obrigatório |
| CT06 | Data do exame no futuro | Erro/validação | Paciente logado; formulário aberto | Preencher tipo válido; informar a data de amanhã; selecionar arquivo válido; clicar em "Enviar" | Envio recusado com aviso de que a data não pode ser futura; exame não aparece na lista |
| CT07 | Arquivo em formato não aceito | Erro/validação | Paciente logado; arquivo DOCX disponível | Preencher tipo e data válidos; selecionar o DOCX; clicar em "Enviar" | Envio recusado com aviso de formatos aceitos (PDF, JPG ou PNG); exame não salvo |
| CT08 | Arquivo acima de 10 MB | Erro/validação | Paciente logado; PDF de 12 MB disponível | Preencher tipo e data válidos; selecionar o PDF de 12 MB; clicar em "Enviar" | Envio recusado com aviso do limite de 10 MB; exame não salvo |
| CT09 | Arquivo com exatamente 10 MB | Borda | Paciente logado; PDF de exatamente 10 MB disponível | Preencher tipo e data válidos; selecionar o PDF; clicar em "Enviar" | Envio aceito; mensagem "Exame enviado com sucesso" |
| CT10 | Arquivo com 10,1 MB | Borda | Paciente logado; PDF de 10,1 MB disponível | Preencher tipo e data válidos; selecionar o PDF; clicar em "Enviar" | Envio recusado com aviso do limite de 10 MB |
| CT11 | Descrição com 200 e com 201 caracteres | Borda | Paciente logado; arquivo válido disponível | Enviar com descrição de 200 caracteres; repetir o envio com descrição de 201 caracteres | Primeiro envio aceito; segundo recusado ou bloqueado no limite de 200 caracteres, sem salvar |
| CT12 | Data de hoje | Borda | Paciente logado; arquivo válido disponível | Preencher tipo válido; informar a data de hoje; selecionar o arquivo; clicar em "Enviar" | Envio aceito; exame listado com a data de hoje |

## 4. Como refinei o resultado

- Conferi se cada regra de negócio gerou pelo menos um caso de erro: obrigatoriedade (CT04, CT05), data futura (CT06), formato (CT07) e tamanho (CT08) estão cobertos.
- Troquei valores vagos por números concretos nos casos de borda: 10 MB, 10,1 MB, 200 e 201 caracteres, hoje e amanhã.
- Removi qualquer campo, botão ou mensagem que não estivesse na descrição da feature.
- Mantive no prompt o pedido para a IA listar ambiguidades antes da tabela, para transformar lacunas da descrição em perguntas para o time de produto.

## 5. Reuso

Para testar outra feature, troco a descrição da funcionalidade, o caminho principal e as regras de negócio, mantendo os tipos de caso obrigatórios, o formato da tabela e as restrições. É assim que o prompt vira ferramenta de trabalho, e não uma tentativa isolada.
