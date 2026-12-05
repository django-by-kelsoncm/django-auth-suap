================
O Que Há de Novo
================

Esta página resume as novidades e melhorias introduzidas na série **1.8.x** do ``django-suap-auth``.

.. note::
   Esta página deve ser atualizada a cada nova release publicada.

Versão 1.8.17
=============

- **Correção: "Acesso Negado" Após Login Bem-Sucedido**: a ``SuapLoginView`` mostrava ``access_denied.html`` a todo usuário já autenticado que chegasse ao ``LOGIN_URL``, inclusive quando o callback OAuth2 chegava duas vezes (o segundo falha no ``state`` e volta ao login) ou por favorito/link antigo. Agora a página de acesso negado só aparece quando há ``next`` (uma página protegida negou acesso); sem ``next``, o usuário vai para ``LOGIN_REDIRECT_URL``.

Versão 1.8.16
=============

- **Respostas Paginadas do SUAP Lidas por Inteiro**: Os endpoints de lista do SUAP são paginados (100 itens por página). Ao buscar os ``user_info_endpoints``, a nova função ``fetchers.get_all_pages`` segue o ``next`` e junta os ``results`` de todas as páginas, num envelope com ``next`` nulo. Há limite de 50 páginas (``MAX_PAGINAS``), e o ``next`` só é seguido no host do SUAP configurado.

Versão 1.8.15
=============

- **Correção: Vínculos do SUAP Paginados Não Eram Gravados**: ``/api/rh/meus-vinculos/`` devolve ``{"count", "next", "previous", "results": [...]}``, mas ``sync_suap_profile`` só aceitava lista e descartava a resposta. Os ``Vinculo`` nunca eram regravados no login e ficavam com valores antigos (ex.: modalidade ``Técnico Integrado`` no lugar de ``Técnico integrado ao ensino médio``). Nova função ``lista_de_vinculos`` aceita a lista ou a resposta paginada (usa a primeira página e avisa no log se houver mais), também na extração de telefones institucionais. Os vínculos de cada usuário são corrigidos no próximo login.

Versão 1.8.14
=============

- **Exportar e Importar Usuários com Perfil, Vínculos e Dados Brutos**: Novo módulo ``django_suap_auth.profile.transfer``, ação "Exportar (JSON)" e página "Importar usuários" (com prévia e confirmação) no ``CustomUserAdmin``, só para superusuários, e comandos ``export_suap_user`` e ``import_suap_user [--dry-run]``. A importação é transacional, faz *upsert* por ``username``, substitui vínculos e dados brutos e nunca leva senha, ``is_staff``, ``is_superuser``, grupos ou permissões. O arquivo contém dados pessoais. Veja :doc:`user-transfer`.

Versão 1.8.13
=============

- **Correção: Migração Faltante dos Campos** ``identificador`` **e** ``tipo`` **do** ``Vinculo``: O modelo declarava esses campos com ``max_length=256`` e ``null=True``, mas o banco continuava com ``varchar(50) NOT NULL``; gravar um vínculo sem esses valores ou com mais de 50 caracteres falhava. Adicionada a migração ``0010`` e um teste que falha quando houver mudança de modelo sem migração.

Versão 1.8.12
=============

- **Correção: Editor JSON do Inline "Dados Brutos" ao Adicionar Registro**: No Django Admin, ao clicar em "Adicionar outro(a) Dado Bruto" para um usuário sem ``DadosBrutos``, o editor JSON aparecia mas não aceitava digitação (o admin clona o formulário-modelo e o ``<script>`` de inicialização do ``JSONEditorWidget`` não roda na cópia), e o registro era salvo como ``{}``. O ``DadosBrutosInline`` passa a usar o ``InlineJSONEditorWidget`` (``django_suap_auth.profile.widgets``), que inicializa o editor por um JS estático, ignora o formulário-modelo (``__prefix__``) e trata o evento ``formset:added``.
- **Correção: Endpoints Absolutos Restritos ao Host do** ``base_url`` **(SSRF)**: URLs absolutas de endpoints só são aceitas quando têm o mesmo esquema e host do ``base_url`` e são sempre remontadas sobre ele; outros hosts são rejeitados, evitando enviar o token Bearer a hosts arbitrários.
- **Correção: Mensagens Fixas nas Respostas de Erro dos Endpoints JWT**: As respostas 400/500/503/504 deixam de expor o texto das exceções; a exceção continua registrada no log.

Versão 1.8.9
============

- **Página de Acesso Negado para Usuário Autenticado sem Permissão**: A ``SuapLoginView`` agora detecta quando é acessada por um usuário já autenticado (sinal de que uma verificação de permissão em outra página falhou, como o ``has_permission`` do Django Admin) e, em vez de reiniciar o fluxo OAuth2 — criando um loop confuso de login —, exibe uma página informando que o usuário está logado mas não tem permissão para o recurso solicitado. Personalizável via o atributo ``access_denied_template``.
- **Correção: Catálogos de Tradução Ausentes no Pacote Publicado**: Os workflows de testes e de publicação agora executam ``django-admin compilemessages`` antes de rodar os testes/empacotar. Releases anteriores (incluindo a 1.8.8) nunca continham os arquivos ``.mo`` compilados, então nenhuma tradução (inglês, holandês) funcionava de fato em instalações via PyPI — o Django sempre usava o texto padrão em português.

Versão 1.8.8
============

- **Notificação do Sentry com Nível ``info`` para Falhas de Sincronização Secundária**: As notificações enviadas ao Sentry durante erros de busca secundária de dados no SUAP agora utilizam o nível de severidade ``info`` em vez de ``error``, evitando alertas de erro/bug para falhas não-críticas que não impedem a conclusão do login.

Versão 1.8.7
============

- **Persistência Prioritária de DadosBrutos**: Alterado o fluxo de sincronização do perfil (`sync_suap_profile`) para salvar o modelo `DadosBrutos` antes de tentar manipular ou salvar os modelos `Perfil` e `Vinculo`, garantindo que os dados brutos recebidos do SUAP fiquem salvos mesmo em caso de falha de persistência no perfil.

Versão 1.8.6
============

- **Expansão de Tamanhos de Campos de Perfil e Auditoria**: Expandido o tamanho limite (``max_length``) dos campos dos modelos de perfil, auditoria e erros (de 10/50/100 para 256) para evitar falha ``DataError`` ao receber valores mais longos retornados pelas APIs do SUAP (ex: sexo "PREFERE NÃO INFORMAR", tipo sanguíneo "NÃO INFORMADO").
- **Filtragem de Notificações ao Sentry para Status HTTP 404 e 403**: Atualizado o serviço ``report_sync_error_to_sentry`` para ignorar erros HTTP 404 (Não Encontrado) e 403 (Proibido) em buscas secundárias, evitando falsos alertas de exceção no Sentry quando endpoints opcionais não contêm dados para determinados usuários.

Versão 1.8.5
============

- **Tratamento de Erros em Fetchers Secundários**: Corrigida a tolerância a falhas na busca de dados do usuário via fetchers e endpoints do SUAP. Erros em endpoints secundários registram o erro em ``_sync_errors`` e permitem a conclusão do login, interrompendo o fluxo apenas se a falha ocorrer no endpoint primário de identificação (``/api/rh/eu/``).

Versão 1.8.4
============

- **Internacionalização em Holandês (``nl``)**: Adicionado suporte a internacionalização no código para o idioma Holandês (catálogos de tradução ``.po``/``.mo`` para ``nl``).

Versão 1.8.3
============

- **Configurações de Alertas de Auditoria**: Externalizados os limiares de regras de alertas de segurança para o ``settings.py`` através das configurações ``SUAP_AUTH_AUDIT_*``.

Versão 1.8.2
============

- **Atalho no Django Admin**: Adicionado botão de atalho para o Dashboard de Auditoria diretamente na tela de listagem de Eventos de Auditoria do Django Admin.

Versão 1.8.1
============

- **Resiliência e Migração**: Adicionado tratamento tolerante a falhas no registro de auditoria e atualizadas as migrações nos sandboxes.

Versão 1.8.0
============

- **Novo Módulo de Auditoria (``django_suap_auth.audit``)**:
  - Trilha de auditoria para capturar eventos de autenticação, trocas de tokens e acessos.
  - Dashboard interativo integrado ao Django Admin.
  - Sinais e suporte a monitoramento de segurança.
