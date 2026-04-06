<html>
<body>
<!--StartFragment--><h2 data-section-id="ha3xsa" data-start="3272" data-end="3299">🔍 Manutenção por Nível</h2>
<h3 data-section-id="1uf08bw" data-start="3301" data-end="3317">N1 — Triagem</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Tipos de Erros
--
Erro ao abrir chamado
Problemas de login
Falhas simples
Dúvidas do usuário
Uso incorreto do sistema

</div></div>
<p data-start="4043" data-end="4056"><strong data-start="4043" data-end="4056">Processo:</strong></p>
<ul data-start="4057" data-end="4157">
<li data-section-id="10uyhok" data-start="4057" data-end="4080">
Análise aprofundada
</li>
<li data-section-id="1gh2pxk" data-start="4081" data-end="4097">
Planejamento
</li>
<li data-section-id="p4yp46" data-start="4098" data-end="4117">
Desenvolvimento
</li>
<li data-section-id="hz44zs" data-start="4118" data-end="4128">
Testes
</li>
<li data-section-id="1efatsz" data-start="4129" data-end="4139">
Deploy
</li>
<li data-section-id="1tktye0" data-start="4140" data-end="4157">
Monitoramento</li></ul><!--EndFragment-->
</body>
</html> 
<html>
<body>
<!--StartFragment--><h3 data-section-id="1vp72bl" data-start="3573" data-end="3597">N2 — Suporte Técnico</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Tipos de Erros
--
Falha no upload (bug)
Problemas no fluxo
Lentidão
Inconsistência de dados

</div></div>
<p data-start="3727" data-end="3740"><strong data-start="3727" data-end="3740">Processo:</strong></p>
<ul data-start="3741" data-end="3823">
<li data-section-id="vooa4u" data-start="3741" data-end="3760">
Análise técnica
</li>
<li data-section-id="q26rat" data-start="3761" data-end="3787">
Identificação da causa
</li>
<li data-section-id="118syju" data-start="3788" data-end="3800">
Correção
</li>
<li data-section-id="hz44zs" data-start="3801" data-end="3811">
Testes
</li>
<li data-section-id="174xgc7" data-start="3812" data-end="3823">
Retorno</li></ul><!--EndFragment-->
</body>
</html> 
<html>
<body>
<!--StartFragment--><h3 data-section-id="h3i0gn" data-start="3830" data-end="3852">N3 — Especialistas</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Tipos de Erros
--
Bugs críticos
Falhas de arquitetura
Problemas de performance
Falhas de segurança
Novas funcionalidades
Erros no banco de dados

</div></div>
<p data-start="4043" data-end="4056"><strong data-start="4043" data-end="4056">Processo:</strong></p>
<ul data-start="4057" data-end="4157">
<li data-section-id="10uyhok" data-start="4057" data-end="4080">
Análise aprofundada
</li>
<li data-section-id="1gh2pxk" data-start="4081" data-end="4097">
Planejamento
</li>
<li data-section-id="p4yp46" data-start="4098" data-end="4117">
Desenvolvimento
</li>
<li data-section-id="hz44zs" data-start="4118" data-end="4128">
Testes
</li>
<li data-section-id="1efatsz" data-start="4129" data-end="4139">
Deploy
</li>
<li data-section-id="1tktye0" data-start="4140" data-end="4157">
Monitoramento</li></ul><!--EndFragment-->
</body>
</html> 

🏗️ Arquitetura do Sistema

| Camada | Descrição | Tecnologia Utilizada |
|--------|----------|---------------------|
| Frontend | Interface utilizada por usuários e técnicos que tem interação com o sistema (abertura de chamados, acompanhamento, entre outras funcionalidades). | View |
| Backend | Responsável pelas regras de negócio, processamento das requisições e controle do fluxo do sistema. | Python |
| Banco de Dados | Responsável pelo armazenamento de dados como chamados, usuários, equipamentos e histórico. | MySQL |
📌 Fonte: Própria (2026) 

🔐 Controle de Acesso

O sistema possui controle de acesso baseado no tipo de usuário, garantindo que cada perfil tenha permissões adequadas.

| Tipo de Usuário | Permissões |
|-----------------|-----------|
| Cliente | - Abrir e acompanhar chamados<br>- Comentar<br>- Anexar imagens e vídeos<br>- Reabrir chamados<br>- Acessar histórico |
| Técnico | - Atualizar status<br>- Registrar soluções<br>- Anexar evidências<br>- Responsável pelo atendimento |
| Administrador | - Gerenciamento completo<br>- Controle de usuários<br>- Configurações do sistema<br>- Supervisão geral |

Esse modelo garante maior segurança, organização e controle, evitando acessos indevidos e assegurando que cada usuário execute apenas as ações permitidas ao seu perfil.
