# Implantação — CS Controle de Refeições QR (Release 01)

## Fase 0 — Antes de começar
1. Use uma conta Google corporativa CS autorizada para criar a planilha e Apps Script.
2. Defina quem será administrador. Não use e-mails pessoais de funcionários como administradores do sistema.
3. Não carregue dados reais de pessoas até validar acesso e segurança.

## Fase 1 — Criar a base central
1. Crie uma planilha Google vazia: `CS_CONTROLE_REFEICOES_QR_PILOTO`.
2. Copie o ID da planilha na URL (trecho entre `/d/` e `/edit`).
3. Abra **Extensões → Apps Script**.
4. Renomeie o projeto `CS Controle Refeições QR — Piloto`.
5. Abra `Code.gs`, apague o conteúdo de exemplo e cole o arquivo `Code.gs` deste pacote.
6. No bloco `CONFIG`, preencha `SPREADSHEET_ID` e `ADMIN_EMAILS` (um ou mais e-mails, como strings dentro do array).
7. Salve.
8. No seletor de função, escolha `setupSistema` e clique **Executar**. Conceda permissões solicitadas à conta corporativa.
9. Retorne à planilha e confira as abas criadas e cabeçalhos.


## Fase 2 — Instalar interface
1. No editor Apps Script, clique **+ → HTML**.
2. Nomeie o arquivo exatamente `index` (sem extensão adicional).
3. Abra `index.html` do pacote, copie tudo e cole no arquivo HTML criado no Apps Script.
4. Salve o projeto.
5. Em `Code.gs`, confira `doGet()` e a função `getTerminalConfig()`; não remova a validação de tablet.

## Fase 3 — Preparar cadastros
1. Aba `CAD_TABLETS`: registre cada tablet com `TABLET_ID`, `OBRA`, `FRENTE`, `LOCAL`, `ATIVO=TRUE` e `DEVICE_TOKEN` (segredo aleatório longo, 32+ caracteres, exclusivo por tablet). Ex.: `TAB-001 | RODOANEL NORTE | 101 | Tenda café | TRUE | | token-aleatorio-longo`. Para criar o segredo: no Apps Script selecione `gerarTokenTerminal` → Executar → abra o registro de execução e copie o valor retornado; rode novamente para cada tablet e não reutilize tokens.
2. Aba `CAD_VALORES_REFEICOES`: revise nomes, janelas, turnos, preços e vigências. Os valores iniciais são exemplos ilustrativos e precisam de aprovação do financeiro.
3. Cadastre um colaborador de teste na tela Pessoas. Use um ID fictício; a interface gera token QR aleatório.
4. Cadastre visitante de teste com validade inicial/final. `MAX_REFEICOES=0` significa sem limite adicional nesta versão; valor maior que zero limita o total diário de refeições registradas.
5. Confira que a pessoa e QR aparecem na lista e que é possível imprimir o cartão.

## Fase 4 — Publicação e segurança (não pular)
1. Clique **Implantar → Nova implantação → Aplicativo da Web**.
2. Escolha quem executa e quem tem acesso conforme política de identidade CS. A escolha afeta a autenticação e a autorização do painel.
3. **Não publique com acesso anônimo/publico antes de uma revisão de segurança.** O MVP usa identidade Google para administrador; terminais sem login Google exigem estratégia de autenticação de dispositivo/terminal, que não está endurecida nesta versão.
4. Faça a primeira publicação somente em ambiente controlado, com dados fictícios. Copie URL do Web App.
5. Verifique a conta Google ativa do administrador. Se o e-mail retornado pelo Apps Script não for reconhecido, interrompa e ajuste a implantação/autorização.

## Fase 5 — Configurar tablets
1. Abra a URL Web App no tablet, acrescentando `?tablet=TAB-001&deviceToken=SEGREDO-LONGO` (exemplo) ao final. Use o ID real cadastrado e o segredo definido na coluna DEVICE_TOKEN.
2. Conceda permissão de câmera ao navegador.
3. Instale o atalho na tela inicial e configure o modo quiosque/auto-start no MDM ou Android, se disponível.
4. Confirme a câmera frontal. Não use tablet sem ID configurado.
5. Repita para cada tablet, alterando o parâmetro `tablet=TAB-002` e usando o token exclusivo desse tablet..

## Fase 6 — Piloto controlado
1. Use 5–10 cadastros fictícios/internos autorizados e QR impressos.
2. Teste leitura liberada, QR inexistente, pessoa inativa, fora do horário, refeição não permitida, duplicidade, validade vencida e tablet inativo.
3. Teste QR reemitido: QR antigo bloqueia, QR novo libera.
4. Teste visitante/prestador, limite de refeições e vigência.
5. Simule fila com cronômetro, medindo leitura, retorno à câmera, taxa de erro e throughput; não aceite com base em estimativa.
6. Confirme os registros na planilha e os valores totais no dashboard.
7. Exporte registros e compare manualmente com amostra.
8. Só avance para dados reais após aceite escrito de TI/Segurança, DP, Financeiro, Operação e responsável LGPD.

## Como retornar ao painel admin
Use a mesma URL da implantação. O painel admin está no menu da aplicação. O acesso depende de conta Google e e-mail configurado em `ADMIN_EMAILS`.

