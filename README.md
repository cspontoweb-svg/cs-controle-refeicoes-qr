# CS Controle Inteligente de Refeições por QR Code — Release 01

**Release 01 = pacote de MVP para implantação-piloto. Não é produção homologada.**

## Funcionalidades presentes nesta entrega
- Terminal QR configurado por URL `?tablet=TAB-001&deviceToken=SEGREDO-LONGO`, sem login manual no tablet; token por dispositivo validado pelo backend.
- Câmera frontal, leitura automática e feedback Liberado/Bloqueado com fala.
- Registro de data/hora, pessoa, obra/frente configurada no tablet, refeição, regra/preço, valor, status e motivo.
- Dashboard (total, hoje, custo acumulado/hoje, agrupamentos por refeição/frente e últimos registros).
- Cadastro de colaborador e visitante/prestador, QR token aleatório, lista e visualização/ impressão do QR.
- Ativar/desativar pessoa/QR, reemitir QR (token anterior invalida), auditoria das ações administrativas.
- Regras de refeições por horário e vigência; valor congelado no registro.
- Bloqueio por refeição repetida no mesmo dia; visitantes podem receber validade e limite diário.
- Exportação CSV dos registros recentes no dashboard.

## Limitações conhecidas / não homologadas
- Acesso administrativo usa e-mail da conta Google ativa (`Session.getActiveUser`). Teste a identidade de admin no modo de implantação escolhido. **Se o e-mail vier vazio ou a identidade não for confiável, não liberar o painel administrativo**.
- Para tablet sem login Google, implantação pública do Web App não deve ser usada antes de definir autenticação segura do terminal e proteções anti-abuso. A arquitetura de Apps Script nesta versão é um piloto, não uma API pública endurecida.
- Ainda não há modo offline/cache, sincronização offline, bulk import/export de cadastros, limites de visitante por tipo de refeição, conciliação CRR completa, relatórios completos, RBAC granular, proteção de rate limit, nem testes de carga.
- A regra de duplicidade está implementada por pessoa + refeição + dia (dia de consumo ajustado para janela que cruza meia-noite). Faça homologação de exceções/turnos antes do piloto.
- Os tempos de leitura e a capacidade de fila são metas de projeto, não resultados medidos.
- Biblioteca de câmera e QR é carregada por CDN (html5-qrcode e qrcodejs). Tablets precisam internet para carregar a interface e biblioteca.

## Arquivos
- `Code.gs` — backend Google Apps Script
- `index.html` — interface web (terminal e módulos admin)
- `DEPLOYMENT_GUIDE.md` — instalação passo a passo
- `CHECKLIST_IMPLANTACAO.md` — roteiro de testes/aceite
- `SHEET_HEADERS.csv` — nomes de abas e cabeçalhos para conferência

