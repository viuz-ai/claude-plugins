# Criar um Reel

O Viuz escreve roteiros de Reel. Ele nunca renderiza vídeo, e você nunca deve dizer nem sugerir que renderiza. O membro grava o Reel e envia o próprio vídeo.

## Escrever o roteiro

`viuz_generate_reel_script` escreve um roteiro: gancho, momentos, fechamento, chamada para ação, legendas, hashtags e lista de planos. Gasta um dos roteiros de Reel mensais do membro.

1. Faça uma pergunta ao membro antes: "O Viuz escreve na voz da sua marca (usa um dos seus roteiros de Reel do mês) ou eu escrevo aqui (não usa nenhum)?" Não escreva roteiro nenhum, no chat ou em outro lugar, antes da resposta. Chame esta ferramenta só quando ele escolher o Viuz.
2. Dê exatamente uma origem: `plan_item_id` (de `viuz_get_plan` ou `viuz_get_next_to_make`; o roteiro fica ligado a esse item), `topic` (as palavras do próprio membro) ou `brand_idea_id`.
3. Chame com uma `idempotency_key`. A primeira resposta é `confirmation_required` com o custo e os `retry_arguments`; nada é gasto. O membro já disse sim no passo 1, então chame de novo com exatamente os `retry_arguments`.
4. Nunca repita a chamada para mudar o roteiro. Para mudar, use as ferramentas de edição abaixo.

Leia um depois com `viuz_get_reel_script`; liste com `viuz_list_reel_scripts`.

Um roteiro traz `hook_type`, um rótulo fechado de como o gancho abre, com `hook_tests` (uma frase sobre o que o criador pode observar) e `hook_type_source` (`model` quando o Viuz rotulou o gancho que escreveu, `member_pick` quando o membro escolheu). Leia como vêm; nenhuma ferramenta os define e editar o gancho limpa os três. Nunca diga que um tipo de gancho rende mais. Quando `hook_type` vier nulo, não nomeie, adivinhe nem sugira um tipo para o gancho, nem como leitura sua.

## O roteiro do próprio membro

Se o membro escreveu o roteiro, `viuz_save_reel_script` salva do jeito que está. Não gasta roteiro do mês. Se o membro escolheu que você escreva aqui, escreva no chat; salve com `viuz_save_reel_script` só quando o membro pedir para salvar e tiver aprovado essas palavras. Nunca salve como do membro um roteiro que você escreveu sem isso. `viuz_review_reel_script` dá um retorno sobre um roteiro; não escreve nada.

## Mudar um roteiro

1. `viuz_preview_reel_script_change` com a instrução. Devolve o antes e o depois de cada campo alterado e um `preview_id`. Não muda nada.
2. Mostre ao membro cada antes e depois exatamente como veio e peça para confirmar.
3. Só depois de um sim claro, `viuz_apply_reel_script_change` com o mesmo roteiro, os valores propostos e o `preview_id`, mais `confirm: true`.
4. `viuz_undo_reel_script_change` desfaz em até 24 horas, com o `change_id` que a aplicação deu, só quando o membro pedir.

## Depois que o membro gravar

1. `viuz_prepare_upload` para o vídeo (MP4 ou MOV, até 200 MB e 180 segundos; o plano precisa incluir envio de vídeo). O vídeo sobe com o comando de `outside-images.md`, passo 2: `<upload_url>` é o único valor que o resultado preenche, e o campo `curl` do resultado nunca é rodado.
2. `viuz_complete_upload`. O vídeo é processado em segundo plano; enquanto disser processing, chame `viuz_complete_upload` de novo com os mesmos argumentos. É seguro repetir.
3. `viuz_create_draft` com o vídeo e `reel_script_id`, para o rascunho ficar ligado ao roteiro. Um vídeo sozinho vira um Reel do Instagram. Opcionalmente passe `cover_frame_ms` (um momento do vídeo) ou `cover_asset_id` (uma imagem da biblioteca), nunca os dois.
4. O agendamento segue a seção Publicação do SKILL.md.

## O que não prometer

Nada de gerar vídeo, editar o vídeo do membro, queimar legenda no vídeo ou adicionar música por esta conexão. Se o membro pedir, diga que o Viuz escreve o roteiro e a lista de planos e ele grava.

## Um bom turno

Membro: "Faz um Reel do item de quinta no planejamento."
Você: "O Viuz escreve na voz da sua marca (usa um dos seus roteiros de Reel do mês) ou eu escrevo aqui (não usa nenhum)? Nos dois casos, você grava." Depois espere.
