# LDR1 — Histórico funcional

Versão atual: 2.1.17. Os intervalos agrupam as alterações identificadas; não garantem uma atribuição exaustiva a cada subversão. Os protótipos nomeados são descritos a partir de seus títulos e contexto; os marcos numerados se baseiam nos símbolos adicionados ao código e nas notas existentes. Nenhum teste PROD nem data de implantação confirmados.

## v2.1.17 — Seletores de fontes
- Menus compactos sobrepostos com pesquisa e pré-visualização.

## v2.1.16 — Biblioteca tipográfica
- Trinta fontes WOFF2 locais com pesquisa, pré-visualização, itálico e espaçamento.

## v2.1.15 — Guias magnéticas
- Os textos correspondentes dos dois comboios são alinhados pela linha de base com uma guia ciano.

## v2.1.14 — Estilos dos cartazes
- Texto Premium mais nítido, fontes locais, estilos por elemento e guias magnéticas.

## v2.1.13 — Modelos partilhados
- Biblioteca R4/R5 com revisões, fundos privados e modelo Premium original protegido.

## v2.1.12 — Modelos de cartazes
- O menu de geração amplia a pré-visualização e guarda a visibilidade e os textos de cada modelo Premium.

## v2.1.11 — Cartazes do comboio
- Escolha um fundo Premium e edite os textos. O PNG mantém as dimensões originais.

## v2.1.10 — Calendário
- Um símbolo por jogador e dia dá acesso a todas as declarações.

## v2.1.9 — Ausências
- Membros, rotação R4 e Desert Storm mostram ausências atuais e futuras. Os avisos diários dos trens não alteram atribuições.
- Cartaz Premium atualizado, visualizador direto e tabelas adaptáveis. O acesso dos membros requer ativação no servidor.

## v2.1.8 — Desempenho VS
- Os indicadores e o gráfico mostram os dias afetados. Os símbolos repetidos são agrupados e o botão de fontes fica legível.

## v2.1.7 — Histórico VS
- As ausências totais e a atividade reduzida aparecem por semana sem alterar as pontuações.

## v2.1.6 — Reformulação e otimização do OCR — VS e doações
- Importação múltipla móvel: cópia binária imediata, descodificação alternativa e arquivo compatível com HTTP local. Diagnósticos ocultos por padrão. Sem alterações SQL.
- Reconhecimento de posições e pontuações, memória OCR, validação contextual, diagnósticos JSON, cache e percentil exato, paralelização adaptativa com modo sequencial em móveis. Coroas limitadas às posições VIP. Sem alterações SQL.
- Leituras independentes em paralelo nos dispositivos compatíveis, sem workers adicionais. Modo sequencial em móveis ou com recursos limitados, ou via ?ocr=sequential. Diagnóstico de concorrência adicionado; regras de reconhecimento e SQL inalterados.
- Cálculo exato do percentil numa cópia das luminâncias, preservando a ordem dos píxeis. Cache, reconhecimento, validação e SQL inalterados.
- Confirmação adicional de doações por leituras concordantes, número de dígitos e limites fiáveis; confirmação de posições entre referências da mesma captura. Posições finais não observadas distinguem-se de erros. Reconhecimento, desempenho e SQL inalterados.
- Confirmação adicional de pontuações com três leituras concordantes, duas com confiança positiva suficiente, número de dígitos corroborado, posição e identidade fiáveis e limites coerentes. Os avisos restantes são mantidos. Reconhecimento, desempenho e SQL inalterados.
- Exportação JSON local de linhas OCR, evidências, alternativas, avisos, correções manuais e desempenho. Reconhecimento inalterado. Sem alterações SQL.
- Relatório local de tempos por etapa, chamadas Tesseract e envios paralelos, com cópia e exportação JSON. Reconhecimento e validação inalterados. Sem alterações SQL.
- Limites de pontuação comuns à recuperação e validação, confirmação de posições através de linhas vizinhas fiáveis e leituras corroboradas. Ambiguidades credíveis desencadeiam uma nova leitura seletiva; as leituras rejeitadas permanecem no diagnóstico. Diagnóstico de posições em VS. Sem alterações SQL.
- Avaliação comum das evidências de posições, identidades e pontuações de VS e doações. As pontuações corroboradas podem ser pré-selecionadas dentro de limites fiáveis; as alternativas incompatíveis permanecem nos diagnósticos. As correspondências guardadas são preservadas. Sem alterações SQL.
- As associações guardadas são reutilizadas sem limiar de semelhança, após nomes exatos e aliases. Os destinos ausentes e as associações ambíguas continuam bloqueados. Sem alterações SQL.
- As correspondências exatas têm prioridade; as incertas exigem revisão e os duplicados não são reatribuídos arbitrariamente. Diagnóstico de identidade adicionado. Sem alterações SQL.
- Consolidação OCR simplificada: isolar pontuações suspeitas, reutilizar leituras concordantes e verificar identidades duplicadas. Sem alterações SQL.
- Os diagnósticos estão disponíveis para Donativos e VS. Após a consolidação pode ocorrer nova leitura seletiva; as correções exigem revisão manual. Sem alterações SQL.
- Pontuações incoerentes entre duas posições vizinhas fiáveis acionam nova leitura. As correções exigem leituras concordantes e revisão manual. Sem alterações SQL.
- A reconstrução das posições também utiliza leituras brutas e sequências corroboradas. Os conflitos entre observações são avaliados com pontuações vizinhas fiáveis. As alternativas e lacunas são mantidas. Sem alterações SQL.
- As posições observadas são mantidas sem renumeração por pontuação. Sequências suficientemente corroboradas permitem corrigir erros isolados e preservar lacunas. Pontuações ambíguas exigem revisão. Sem alterações SQL.

## v2.1.1 — Regresso à navegação normal
- O modo de página independente está disponível em Administração > Resolução de problemas, apenas para administradores. Um botão de retorno repõe a navegação persistente no módulo atual, incluindo sessões já independentes. Sem alterações SQL ou às regras de negócio.

## v2.1.0 — Identidades permanentes, navegação persistente e base CSS
- Os comboios, a rotação R4/R5 e as atribuições oficiais de Desert Storm utilizam ID de membros, preservando os nomes históricos. O menu e a barra permanecem ao mudar de módulo; as páginas independentes continuam disponíveis. Os estilos comuns são harmonizados. São necessárias as migrações 19–22 e a de DS; falta validar em produção.
- As atribuições oficiais do DS podem ser associadas aos ID dos membros através da gravação existente, após verificar a revisão e os nomes guardados. A navegação carrega os módulos anteriores numa janela isolada da mesma origem; o menu e a barra permanecem, com opção de voltar à página independente.
- Os sorteios, exclusões, estatísticas e históricos de comboios e a rotação R4/R5 utilizam os ID dos membros. Os nomes históricos são preservados e as escolhas manuais mantêm prioridade na geração normal.

## Portal comunitário unificado
- v2.0.9 : Os membros comunicam, editam e cancelam ausências ou atividade reduzida sem aprovação. R4/R5 também podem agir em nome de um membro e consultar um calendário semanal ou mensal com pesquisa e histórico. Datas inclusivas na hora do servidor, aviso de sobreposição, registo do autor e da última edição, cancelamentos preservados e acesso seguro. Migração 18 necessária. Sem alterações automáticas nos comboios, DS ou objetivos.
- v2.0.8 : O coreano passa a ser o 11.º idioma nas interfaces públicas, de membros e de administração, nas exportações de imagens, nas preferências e testes locais de notificações e nos dois históricos de alterações. Mantêm-se os dez idiomas anteriores e o sentido RTL do árabe. Falta verificar as notificações push em coreano enviadas pelo servidor.
- v2.0.7 : O meu desempenho deixa de carregar e apresentar o histórico de comboios, que continua disponível em Os meus comboios e na Administração. O meu perfil pessoal reúne os pedidos de alteração de nome e aniversário numa secção sujeita à aprovação R4/R5, separada da segurança da conta. Os formulários, as aprovações e as permissões mantêm-se inalterados. Administração de membros: coluna Última atividade personalizável, ordenável e filtrável por data, com indicador de presença e atualização automática. Apenas uma data por conta, atualizada no máximo a cada dois minutos durante a utilização real; sem histórico de atividade. Requer a migração 17.
- v2.0.6 : Minha T1 apresenta cinco categorias motivadoras, uma distribuição coletiva anónima sem classificação individual, a categoria própria e a participação. Só são contabilizadas as potências de membros ativos atualizadas há menos de 21 dias. Configuração (R4/R5): quatro limites em milhões, inicialmente 10 / 20 / 35 / 50 M, editáveis sem quotas, com validação, histórico e proteção contra alterações simultâneas. O progresso pessoal de 30 dias utiliza a última medição disponível nessa data, se existir. Migração 16: acesso por funções protegidas; as potências individuais dos outros membros permanecem privadas. O DS continua a usar a potência real.
- v2.0.5 : Os membros registam o seu poder T1; os R4/R5 autorizados gerem os poderes de todos os membros ativos. Histórico com datas e aviso a partir de 21 dias. Pré-atribuição de Desert Storm por posição segundo a estratégia V1, pré-visualização editável de P1/P2 sem bloqueios nem reutilização automática do plano anterior, contadores de ocupação e confirmação antes de guardar. Filtros T1 por estado, contadores e ordenação por apelido, poder ou data. Relógio alternável entre hora do servidor e hora local, com preferência guardada no navegador; os horários de alertas e eventos seguem o modo ST/LT, com conversão na data relevante e indicação da mudança de dia. As datas do calendário, os dados guardados e a programação das notificações mantêm a hora do servidor. A barra superior reorganiza-se sem sobreposição e a composição de DS adapta-se à largura disponível sem deslocamento horizontal. A introdução de T1 usa o formato 31.86 com o sufixo M visível e um exemplo claro. O campo compacto integra o M à direita do valor. O cabeçalho móvel mantém o menu e o relógio na mesma linha; os controlos de Desert Storm estão centrados e alinhados. A área de membros inclui Meu desempenho (Jogador, Aliança, Histórico VS, Histórico de doações), Meus comboios (histórico pessoal e atribuições futuras assinaladas como alteráveis e excluídas dos totais) e as Notas de versão transferidas da Administração. Limitação conhecida: a barra superior ainda pode ocupar três linhas em algumas larguras intermédias; a consolidação CSS fica para uma versão posterior. O perfil pessoal passa para a área de membros; a secção de configuração vazia é removida.
- v2.0.4 : As contas são geridas na ficha do membro, com último acesso e alias de acesso/OCR. A promoção a R4/R5 continua explícita; a despromoção conserva a conta se não houver restrições manuais. Os administradores independentes podem ser associados manualmente. Lista de membros compacta com colunas personalizáveis guardadas por dispositivo e ficha lateral com três separadores (informações, conta web e trens). Filtros e ordenação mantidos; permissões inalteradas. Lista de membros mais compacta em PC e telemóvel, deslocamento natural da página, filtros por estado da conta e ordenação móvel. Graus desconhecidos são assinalados sem alterar dados ou permissões.
- v2.0.3 : Os históricos de desempenho e as classificações dos membros adaptam-se a ecrãs estreitos; a rotação R4 e os formulários de acesso foram ajustados. As mensagens distinguem credenciais recusadas, limites de tentativas e erros técnicos sem revelar se existe uma conta.
- v2.0.2 : Os administradores podem consultar e ordenar o último início de sessão bem-sucedido das contas de membros e administradores. Distinguem-se contas por criar, sem início de sessão anterior e dados indisponíveis; as cores indicam a antiguidade.
- v2.0.1 : Os pedidos de nome e aniversário aparecem no topo da gestão de membros; o painel abre automaticamente quando há pedidos pendentes. Na área de membros, o acompanhamento de VS e de doações passa a chamar-se Histórico VS e Histórico de doações. Na administração, as secções passam a chamar-se Gestão do calendário, Gestão de membros e Contas do site.
- v2.0.0 : Navegação comum para visitantes, membros e administradores conforme as permissões; perfil pessoal, desempenho próprio selecionado por padrão, datas dia/mês e aprovação de aniversários por outro R4/R5. Palavra-passe temporária configurável no servidor.

## v1.59.0
- Semanas de referência mais claras, formato numérico uniforme e registo das correções de objetivos.

## Endereços da administração
- v1.58.1 : Foi corrigido um ciclo de redirecionamento ao abrir a administração no Netlify.
- v1.57.57 : As páginas de administração estão reunidas em /admin/. Os endereços anteriores redirecionam para as páginas correspondentes.

## Traduções históricas e médias dos trens
- v1.57.56 : Foram corrigidas as traduções das entradas antigas. A ordenação manual usa as contagens até domingo e considera uma semana como tempo mínimo de participação.

## Títulos das notas de versão
- v1.57.55 : Corrigido o título do histórico por funcionalidade em checo e árabe.

## Ordenação nos seletores manuais de trens
- v1.57.54 : Nos dois trens, os menus de Condutor e VIP ordenam pelas médias semanais por função e depois pelo apelido. Membros sem data de entrada válida aparecem depois dos que têm médias calculáveis. Os dois contadores e a atribuição automática são mantidos.

## Notas de versão multilíngues
- v1.57.53 : Os dois históricos completos acompanham o idioma selecionado, com leitura da direita para a esquerda em árabe e retorno ao francês se uma tradução estiver indisponível.

## Gestão de trens
- Protótipos de 2–3 de dezembro: gestão de membros e trens, visão mensal, seleção manual, exclusão de R4 e das duas semanas anteriores; correção da rotação R4.
- Tactical V24–26: anúncio em idioma selecionável, salvamento automático do planejamento, menções de aniversário.
- Tactical V30–36: dois trens por dia, gestão de conflitos de aniversário, semana de ranking e avisos de sorteio.
- v1.56.4: seletor manual dedicado.
- v1.57.21–27: anúncio em três colunas, cores por dia, estilo Premium e posicionamento dos aniversários.
- v1.57.31–40: origem por vaga, contadores históricos, estatísticas por tempo de permanência, aniversários fora do cálculo, equidade de 25 %, contadores separados e ordenação contextual.
- v1.57.41–47: bloqueio inicial J+14 substituído por S-2, blocos retráteis, configurações automáticas e alinhamentos.
- v1.58.5 : Uma marca verde identifica a geração normal e as três linhas da legenda ficam alinhadas.
- v1.58.4 : Um contorno vermelho e um ponto de exclamação assinalam a regeneração completa do plano do comboio.
- v1.58.3 : Uma atribuição manual a um membro de patente R1 a R3 adia o turno R4. A legenda explica o que cada botão mantém ou substitui.
- v1.58.2 : A geração normal mantém as atribuições manuais do comboio. «Gerar tudo novamente» substitui as atribuições manuais normais após confirmação.
- v1.57.63 : O sorteio preenche o maior número possível de lugares válidos. Os aniversários adiam o turno da rotação R4, e os de 29 de fevereiro são celebrados no dia 28 nos anos não bissextos.

## Gestão de membros
- v1.58.6 : A ficha de desempenho reúne o perfil do membro, as classificações de Doações e VS e o histórico de comboios.
- v1.58.3 : A lista de membros apresenta os filtros ativos e o número de resultados.
- Protótipos de 2 de dezembro: filtros, formulário de adição separado, confirmação de exclusão e migração de membros/trens.
- Tactical V48: fila de salvamento das alterações dos membros.
- v1.53.2–3: anulação de exclusão e adaptação do layout.
- v1.55.7 (variante): tratamento da renomeação.
- v1.57.28–30: detalhes móveis, contadores por função, indicador de salvamento e busca simplificada.

## Rankings e OCR
- v1.59.0 : Compare o desempenho dos jogadores e da aliança, acompanhe metas com data e encontre os comprovativos no arquivo OCR. A tabela da aliança ficou mais simples e está disponível o sérvio em alfabeto latino.
- v1.58.7 : As capturas são enviadas durante a leitura e associadas após confirmação. As vistas de Doações e VS descarregam as fontes da semana.
- v1.58.6 : As capturas originais de OCR ficam num arquivo privado acessível a partir de Desempenho.
- Tactical V39–41: importação de capturas, reconhecimento de linhas, revisão de posições e pontuações, detecção de incertezas.
- Tactical V44–46: consolidação por posição, limpeza dos rankings e verificação de inconsistências.
- v1.56: páginas VS e Doações separadas e acompanhamento histórico.
- v1.56.7–11: detecção de capturas pessoais, comparação de apelidos e relatório de leitura.
- v1.57.0–4: memória OCR, leitura de pontuações agrupadas, diagnóstico e comparação de pontuações.
- v1.57.7–11: mediana, metas e destaque de resultados, histórico.
- v1.57.12–18: reconstrução de blocos de doações, consolidação das observações, leitura e recuperação de posições incertas.
- v1.57.20: ajustes adicionais de leitura.

## Desert Storm
- Protótipos de 3 de dezembro: duas fases, objetivos, reserva e esquadrão móvel comuns, manutenção das atribuições e exportação de imagem.
- Arquivos de 4 de dezembro: ferramenta pública multilíngue, compartilhamento de cópias editáveis, seletor de equipe, usabilidade e exportação móvel; integração oficial e composição retrátil.
- Tactical V3–22: legenda, notas, composição em tabela, ajustes de enquadramento e traduções de exportação.
- v1.53: rótulos das fases.
- v1.55–55.6: atribuição rápida, códigos de posição, legenda de estado, zoom e nomenclatura.
- v1.56.5–6: apresentação de listas de combate e códigos de posição.

## Eventos e notificações
- Arquivos de 2 de dezembro: eventos multicoloridos, alertas diabólicos, escolha de notificações e relógio ST; variantes de relógio em tempo real e compacto.
- Arquivos de 4 de dezembro: agrupamento dos alertas e correção dos botões.
- v1.49: presença dos módulos calendário, eventos confirmados, relógio e push.

## Administração e segurança
- v1.57.58 : Um cadeado junto ao botão Tema abre a administração com a sessão e as permissões existentes.
- Arquivos de 2–4 de dezembro: contas nominais, abandono do código único, gestão manual dos administradores, direitos iguais e proteção da conta adminldr1.
- v1.51–53.3: histórico de atividades, restauração, apresentação de alterações e indicação de restaurações.
- v1.57.41–42: proteção do histórico de trens na interface; proteção SQL distribuída separadamente.
- v1.57.44: notas de versão integradas; v1.57.48–51: histórico funcional e cronologia consolidada sem sobreposições.

## Interface e idiomas
- Arquivos de 2–4 de dezembro: idioma comum em nove idiomas, navegação móvel unificada, harmonização de temas e ícones.
- Tactical V27–29: menu lateral, controles de idioma e tema, exibição de versão.
- v1.49–50: navegação e menu móvel, gestão do fundo e da janela modal.
- v1.57.36: localização dos temas e estatísticas.
- v1.57.43–47: blocos retráteis e alinhamento de configurações e gráficos.

## Simuladores e ferramentas
- Arquivo de 4 de dezembro: restauração da legenda de estrelas UR/SSR do simulador.
- v1.49: presença do simulador, calculadora de baús, tarefas secretas e diretório de servidores; sua data inicial de criação não foi estabelecida.

## Infraestrutura
- v1.58.0 : Esta versão reúne a rotação R4, o sorteio otimizado dos comboios, a partilha segura de Desert Storm e as verificações de publicação. O Turnstile continua desativado.
- v1.57.64 : A partilha de Desert Storm usa funções protegidas e mantém as ligações válidas. A autenticação pode usar Turnstile após a configuração no Supabase Auth.
- v1.57.62 : Corrigido o relógio de administração, acrescentados os textos em falta e reforçadas as verificações de publicação. Se não for possível carregar as classificações, o planeamento volta à última semana carregada. Os sorteios utilizam apenas as classificações da semana anterior.
- v1.57.61 : Cálculo comum da data no módulo de trens, documentação, verificações e empacotamento PROD validado.
- v1.57.60 : O fundo Premium passou para uma pasta própria para facilitar a inclusão de outros estilos de anúncio.
- v1.57.59 : As folhas de estilo foram agrupadas em /styles/. Foram removidas as imagens sem uso e a página independente de demonstração do trem.
- v1.57.58 : Scripts agrupados por módulo. O Netlify mantém os redirecionamentos dos endereços antigos da administração.
- Arquivo de migração de membros/trens de 2 de dezembro: scripts de migração para PROD.
- v1.49: módulos de banco de dados, autenticação, manifesto e service worker presentes.
- Os arquivos comprovam estados do código, não datas de implantação nem o sucesso das migrações.
