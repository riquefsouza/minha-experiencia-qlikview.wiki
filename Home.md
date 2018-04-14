'''Minha Experiência com o Qlikview'''

{|
| Elaborado por: Henrique Figueiredo de Souza
| Data: 27/02/2013
|}

= Sumário =

[[#o-qlikview|1. O Qlikview 5]]

[[#os-papeis-do-qlikview|2. Os Papeis do Qlikview 5]]

[[#as-fases-de-um-projeto-qlikview|3. As fases de um projeto Qlikview 5]]

[[#boas-práticas-para-desenvolver-um-projeto-em-qlikview|4. Boas práticas para desenvolver um projeto em QlikView 6]]

[[#o-layout-padrão-para-um-documento-qlikview|5. O Layout padrão para um documento Qlikview 7]]

[[#etapas-para-a-construção-dos-documentos-qlikview|6. Etapas para a construção dos documentos Qlikview 8]]

[[#como-é-feita-a-integração-do-documento-qlikview-com-algum-sistema|7. Como é feita a integração do documento Qlikview com algum sistema? 10]]

[[#dicas-de-projeto-qlikview|8. Dicas de Projeto Qlikview 11]]

[[#os-scripts-qlikview-para-salvar-qvds|9. Os Scripts Qlikview para Salvar QVDs 20]]

[[#criartabelapropriedades|9.1. criarTabelaPropriedades 20]]

[[#listarnomestabelasbanco|9.2. listarNomesTabelasBanco 20]]

[[#duracaoentrehoras|9.3. duracaoEntreHoras 21]]

[[#duracaoentredatas|9.4. duracaoEntreDatas 22]]

[[#salvararquivosqvd|9.5. salvarArquivosQVD 23]]

[[#criartabelaarquivosqvd|9.6. criarTabelaArquivosQVD 25]]

[[#salvarqvd|9.7. SalvarQVD 26]]

[[#os-scripts-qlikview-para-carregar-qvds|10. Os Scripts Qlikview para Carregar QVDs 26]]

[[#listarnomestabelasbanco-1|10.1. listarNomesTabelasBanco 26]]

[[#carregararquivosqvd|10.2. carregarArquivosQVD 27]]

[[#carregarqvds|10.3. CarregarQVDs 27]]

[[#o-pacote-qlikview-para-o-oracle|11. O Pacote Qlikview para o ORACLE 28]]

[[#o-procedimento-montarload|11.1. O Procedimento MontarLoad 28]]

[[#o-procedimento-montartodosload|11.2. O Procedimento MontarTodosLoad 30]]

[[#o-procedimento-montartodosmappingload|11.3. O Procedimento MontarTodosMappingLoad 31]]

[[#a-função-aplicarmapa|11.4. A Função AplicarMapa 32]]

[[#o-procedimento-listartabelascolunas|11.5. O Procedimento ListarTabelasColunas 33]]

[[#a-função-colunasdarestricaodatabela|11.6. A Função ColunasDaRestricaoDaTabela 34]]

[[#o-procedimento-listartabelasrestricoes|11.7. O Procedimento ListarTabelasRestricoes 35]]

[[#o-procedimento-listartabelarestricao|11.8. O Procedimento ListarTabelaRestricao 36]]

[[#o-procedimento-tabelasnaopossuem_pk_nemfk|11.9. O Procedimento TabelasNaoPossuem_PK_nemFK 37]]

[[#o-procedimento-tabelaspossuemsomente_pk_naofk|11.10. O Procedimento TabelasPossuemSomente_PK_naoFK 38]]

[[#o-procedimento-tabelaspossuem_fk|11.11. O Procedimento TabelasPossuem_FK 39]]

[[#o-procedimento-tabelaspossuemsomente_fk_naopk|11.12. O Procedimento TabelasPossuemSomente_FK_naoPK 40]]

[[#a-função-limitatamanhotexto|11.13. A Função LimitaTamanhoTexto 41]]

[[#o-procedimento-descomentartabelascolunas|11.14. O Procedimento DescomentarTabelasColunas 42]]

[[#a-função-contapalavra-para-o-oracle|11.15. A Função ContaPalavra para o ORACLE 42]]

[[#os-procedimentos-qlikview-para-o-sqlserver|12. Os Procedimentos Qlikview para o SQLSERVER 43]]

[[#o-procedimento-qv_carregartamanhotabela|12.1. O Procedimento QV_CarregarTamanhoTabela 43]]

[[#a-função-qv_limitatamanhotexto|12.2. A Função QV_LimitaTamanhoTexto 45]]

[[#a-função-qv_aplicarmapa|12.3. A Função QV_AplicarMapa 46]]

[[#o-procedimento-qv_montarload|12.4. O Procedimento QV_MontarLoad 47]]

[[#o-procedimento-qv_contarlinhastabela|12.5. O Procedimento QV_ContarLinhasTabela 50]]

[[#o-procedimento-qv_montartodosload|12.6. O Procedimento QV_MontarTodosLoad 50]]

[[#o-procedimento-qv_montartodosmappingload|12.7. O Procedimento QV_MontarTodosMappingLoad 51]]

[[#a-função-qv_colunasdarestricaodatabela|12.8. A Função QV_ColunasDaRestricaoDaTabela 52]]

[[#o-procedimento-qv_listartabelascolunas|12.9. O Procedimento QV_ListarTabelasColunas 53]]

[[#o-procedimento-qv_listartabelasrestricoes|12.10. O Procedimento QV_ListarTabelasRestricoes 54]]

[[#o-procedimento-qv_listartabelarestricao|12.11. O Procedimento QV_ListarTabelaRestricao 56]]

[[#o-procedimento-qv_tabelasnaopossuem_pk_nemfk|12.12. O Procedimento QV_TabelasNaoPossuem_PK_nemFK 57]]

[[#o-procedimento-qv_tabelassomente_pk_naofk|12.13. O Procedimento QV_TabelasSomente_PK_naoFK 58]]

[[#o-procedimento-qv_tabelaspossuem_fk|12.14. O Procedimento QV_TabelasPossuem_FK 59]]

[[#o-procedimento-qv_tabelassomente_fk_naopk|12.15. O Procedimento QV_TabelasSomente_FK_naoPK 61]]

[[#o-procedimento-qv_descomentartabelascolunas|12.16. O Procedimento QV_DescomentarTabelasColunas 62]]

[[#as-funções-qlikview-para-o-postgresql|13. As Funções Qlikview para o POSTGRESQL 64]]

[[#a-função-qv_limitatamanhotexto-1|13.1. A Função QV_LimitaTamanhoTexto 64]]

[[#a-função-qv_aplicarmapa-1|13.2. A Função QV_AplicarMapa 65]]

[[#a-função-qv_colunasdarestricaodatabela-1|13.3. A Função QV_ColunasDaRestricaoDaTabela 66]]

[[#a-função-qv_listartabelarestricao|13.4. A Função QV_ListarTabelaRestricao 67]]

[[#a-função-qv_montarload|13.5. A Função QV_MontarLoad 68]]

[[#a-função-qv_montartodosmappingload|13.6. A Função QV_MontarTodosMappingLoad 71]]

[[#a-função-qv_montartodosload|13.7. A Função QV_MontarTodosLoad 72]]

[[#a-função-qv_listartabelascolunas|13.8. A Função QV_ListarTabelasColunas 72]]

[[#a-função-qv_listartabelasrestricoes|13.9. A Função QV_ListarTabelasRestricoes 74]]

[[#a-função-qv_tabelasnaopossuem_pk_nemfk|13.10. A Função QV_TabelasNaoPossuem_PK_nemFK 75]]

[[#a-função-qv_tabelassomente_pk_naofk|13.11. A Função QV_TabelasSomente_PK_naoFK 76]]

[[#a-função-qv_tabelaspossuem_fk|13.12. A Função QV_TabelasPossuem_FK 77]]

[[#a-função-qv_tabelassomente_fk_naopk|13.13. A Função QV_TabelasSomente_FK_naoPK 78]]

[[#a-função-qv_descomentartabelascolunas|13.14. A Função QV_DescomentarTabelasColunas 79]]

[[#a-função-qv_contarlinhastabela|13.15. A Função QV_ContarLinhasTabela 80]]

[[#os-procedimentos-qlikview-para-o-mysql|14. Os Procedimentos Qlikview para o MYSQL 81]]

[[#a-função-contapalavra|14.1. A Função ContaPalavra 82]]

[[#a-função-qv_limitatamanhotexto-2|14.2. A Função QV_LimitaTamanhoTexto 82]]

[[#a-função-qv_aplicarmapa-2|14.3. A Função QV_AplicarMapa 83]]

[[#a-função-qv_colunasdarestricaodatabela-2|14.4. A Função QV_ColunasDaRestricaoDaTabela 84]]

[[#a-função-qv_listartabelarestricao-1|14.5. A Função QV_ListarTabelaRestricao 85]]

[[#a-função-qv_montarload-1|14.6. A Função QV_MontarLoad 86]]

[[#o-procedimento-qv_contarlinhastabela-1|14.7. O Procedimento QV_ContarLinhasTabela 88]]

[[#o-procedimento-qv_montartodosmappingload-1|14.8. O Procedimento QV_MontarTodosMappingLoad 88]]

[[#o-procedimento-qv_montartodosload-1|14.9. O Procedimento QV_MontarTodosLoad 90]]

[[#a-função-qv_listartabelascolunas-1|14.10. A Função QV_ListarTabelasColunas 90]]

[[#a-função-qv_listartabelasrestricoes-1|14.11. A Função QV_ListarTabelasRestricoes 92]]

[[#a-função-qv_tabelasnaopossuem_pk_nemfk-1|14.12. A Função QV_TabelasNaoPossuem_PK_nemFK 93]]

[[#a-função-qv_tabelassomente_pk_naofk-1|14.13. A Função QV_TabelasSomente_PK_naoFK 94]]

[[#a-função-qv_tabelaspossuem_fk-1|14.14. A Função QV_TabelasPossuem_FK 95]]

[[#a-função-qv_tabelassomente_fk_naopk-1|14.15. A Função QV_TabelasSomente_FK_naoPK 97]]

[[#a-função-qv_descomentartabelascolunas-1|14.16. A Função QV_DescomentarTabelasColunas 98]]

[[#os-procedimentos-qlikview-para-o-sybase-sql-anywhere|15. Os Procedimentos Qlikview para o SYBASE SQL Anywhere 100]]

[[#a-função-qv_contapalavra|15.1. A Função QV_ContaPalavra 101]]

[[#a-função-qv_limitatamanhotexto-3|15.2. A Função QV_LimitaTamanhoTexto 102]]

[[#a-função-qv_aplicarmapa-3|15.3. A Função QV_AplicarMapa 102]]

[[#a-função-qv_colunasdarestricaodatabela-3|15.4. A Função QV_ColunasDaRestricaoDaTabela 103]]

[[#a-função-qv_listartabelarestricao-2|15.5. A Função QV_ListarTabelaRestricao 104]]

[[#a-função-qv_montarload-2|15.6. A Função QV_MontarLoad 106]]

[[#o-procedimento-qv_contarlinhastabela-2|15.7. O Procedimento QV_ContarLinhasTabela 108]]

[[#o-procedimento-qv_montartodosmappingload-2|15.8. O Procedimento QV_MontarTodosMappingLoad 108]]

[[#o-procedimento-qv_montartodosload-2|15.9. O Procedimento QV_MontarTodosLoad 110]]

[[#o-procedimento-qv_listartabelascolunas-1|15.10. O Procedimento QV_ListarTabelasColunas 111]]

[[#o-procedimento-qv_listartabelasrestricoes-1|15.11. O Procedimento QV_ListarTabelasRestricoes 112]]

[[#o-procedimento-qv_tabelasnaopossuem_pk_nemfk-1|15.12. O Procedimento QV_TabelasNaoPossuem_PK_nemFK 113]]

[[#o-procedimento-qv_tabelassomente_pk_naofk-1|15.13. O Procedimento QV_TabelasSomente_PK_naoFK 114]]

[[#o-procedimento-qv_tabelaspossuem_fk-1|15.14. O Procedimento QV_TabelasPossuem_FK 115]]

[[#o-procedimento-qv_tabelassomente_fk_naopk-1|15.15. O Procedimento QV_TabelasSomente_FK_naoPK 116]]

[[#o-procedimento-qv_descomentartabelascolunas-1|15.16. O Procedimento QV_DescomentarTabelasColunas 118]]

[[#os-procedimentos-qlikview-para-o-sybase-adaptive-server-enterprise|16. Os Procedimentos Qlikview para o SYBASE Adaptive Server Enterprise 119]]

[[#as-visões-para-auxiliar-os-procedimentos|16.1. As Visões para auxiliar os procedimentos 120]]

[[#a-tabela-de-comentários-para-auxiliar-os-procedimentos|16.2. A tabela de comentários para auxiliar os procedimentos 123]]

[[#a-função-qv_contapalavra-1|16.3. A Função QV_ContaPalavra 124]]

[[#a-função-qv_limitatamanhotexto-4|16.4. A Função QV_LimitaTamanhoTexto 124]]

[[#a-função-qv_aplicarmapa-4|16.5. A Função QV_AplicarMapa 125]]

[[#a-função-qv_colunasdarestricaodatabela-4|16.6. A Função QV_ColunasDaRestricaoDaTabela 126]]

[[#o-procedimento-qv_listartabelarestricao-1|16.7. O Procedimento QV_ListarTabelaRestricao 127]]

[[#o-procedimento-qv_montarload-1|16.8. O Procedimento QV_MontarLoad 129]]

[[#a-função-qv_contarlinhastabela-1|16.9. A Função QV_ContarLinhasTabela 131]]

[[#o-procedimento-qv_montartodosmappingload-3|16.10. O Procedimento QV_MontarTodosMappingLoad 132]]

[[#o-procedimento-qv_montartodosload-3|16.11. O Procedimento QV_MontarTodosLoad 133]]

[[#o-procedimento-qv_listartabelascolunas-2|16.12. O Procedimento QV_ListarTabelasColunas 134]]

[[#o-procedimento-qv_listartabelasrestricoes-2|16.13. O Procedimento QV_ListarTabelasRestricoes 135]]

[[#o-procedimento-qv_tabelasnaopossuem_pk_nemfk-2|16.14. O Procedimento QV_TabelasNaoPossuem_PK_nemFK 137]]

[[#o-procedimento-qv_tabelassomente_pk_naofk-2|16.15. O Procedimento QV_TabelasSomente_PK_naoFK 137]]

[[#o-procedimento-qv_tabelaspossuem_fk-2|16.16. O Procedimento QV_TabelasPossuem_FK 139]]

[[#o-procedimento-qv_tabelassomente_fk_naopk-2|16.17. O Procedimento QV_TabelasSomente_FK_naoPK 140]]

[[#o-procedimento-qv_descomentartabelascolunas-2|16.18. O Procedimento QV_DescomentarTabelasColunas 142]]

[[#o-pacote-qlikview-para-o-ibm-db2|17. O Pacote Qlikview para o IBM DB2 143]]

[[#a-função-qv_contarlinhastabela-2|17.1. A Função QV_ContarLinhasTabela 144]]

[[#a-função-contapalavra-1|17.2. A Função ContaPalavra 145]]

[[#a-função-limitatamanhotexto-1|17.3. A Função LimitaTamanhoTexto 145]]

[[#a-função-aplicarmapa-1|17.4. A Função AplicarMapa 146]]

[[#a-função-colunasdarestricaodatabela-1|17.5. A Função ColunasDaRestricaoDaTabela 148]]

[[#o-procedimento-listartabelarestricao-1|17.6. O Procedimento ListarTabelaRestricao 148]]

[[#o-procedimento-montarload-1|17.7. O Procedimento MontarLoad 150]]

[[#o-procedimento-montartodosmappingload-1|17.8. O Procedimento MontarTodosMappingLoad 152]]

[[#o-procedimento-montartodosload-1|17.9. O Procedimento MontarTodosLoad 153]]

[[#o-procedimento-listartabelascolunas-1|17.10. O Procedimento ListarTabelasColunas 154]]

[[#o-procedimento-listartabelasrestricoes-1|17.11. O Procedimento ListarTabelasRestricoes 155]]

[[#o-procedimento-tabelasnaopossuem_pk_nemfk-1|17.12. O Procedimento TabelasNaoPossuem_PK_nemFK 156]]

[[#o-procedimento-tabelaspossuemsomente_pk_naofk-1|17.13. O Procedimento TabelasPossuemSomente_PK_naoFK 157]]

[[#o-procedimento-tabelaspossuem_fk-1|17.14. O Procedimento TabelasPossuem_FK 158]]

[[#o-procedimento-tabelaspossuemsomente_fk_naopk-1|17.15. O Procedimento TabelasPossuemSomente_FK_naoPK 160]]

[[#o-procedimento-descomentartabelascolunas-1|17.16. O Procedimento DescomentarTabelasColunas 161]]

[[#os-procedimentos-qlikview-para-o-gupta-sqlbase|18. Os Procedimentos Qlikview para o Gupta SQLBase 162]]

[[#as-visões-para-auxiliar-os-procedimentos-1|18.1. As Visões para auxiliar os procedimentos 164]]

[[#o-procedimento-qv_contapalavra|18.2. O Procedimento QV_ContaPalavra 165]]

[[#o-procedimento-qv_limitatamanhotexto|18.3. O Procedimento QV_LimitaTamanhoTexto 166]]

[[#o-procedimento-qv_aplicarmapa|18.4. O Procedimento QV_AplicarMapa 167]]

[[#o-procedimento-qv_colunasdarestricaodatabela|18.5. O Procedimento QV_ColunasDaRestricaoDaTabela 168]]

[[#o-procedimento-qv_listartabelarestricao-2|18.6. O Procedimento QV_ListarTabelaRestricao 169]]

[[#o-procedimento-qv_montarload-2|18.7. O Procedimento QV_MontarLoad 170]]

[[#o-procedimento-qv_contarlinhastabela-3|18.8. O Procedimento QV_ContarLinhasTabela 172]]

[[#o-procedimento-qv_montartodosmappingload-4|18.9. O Procedimento QV_MontarTodosMappingLoad 173]]

[[#o-procedimento-qv_montartodosload-4|18.10. O Procedimento QV_MontarTodosLoad 174]]

[[#o-procedimento-qv_listartabelascolunas-3|18.11. O Procedimento QV_ListarTabelasColunas 175]]

[[#o-procedimento-qv_listartabelasrestricoes-3|18.12. O Procedimento QV_ListarTabelasRestricoes 176]]

[[#o-procedimento-qv_tabelasnaopossuem_pk_nemfk-3|18.13. O Procedimento QV_TabelasNaoPossuem_PK_nemFK 177]]

[[#o-procedimento-qv_tabelassomente_pk_naofk-3|18.14. O Procedimento QV_TabelasSomente_PK_naoFK 178]]

[[#o-procedimento-qv_tabelaspossuem_fk-3|18.15. O Procedimento QV_TabelasPossuem_FK 180]]

[[#o-procedimento-qv_tabelassomente_fk_naopk-3|18.16. O Procedimento QV_TabelasSomente_FK_naoPK 181]]

[[#o-procedimento-qv_descomentartabelascolunas-3|18.17. O Procedimento QV_DescomentarTabelasColunas 183]]
