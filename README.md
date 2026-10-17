# Governança Inteligente de Dados

**Detecção de Anomalias e Análise Comparativa de Maturidade com Redes Neurais**

Projeto de Trabalho de Conclusão de Curso do MBA em Data Science & Analytics
da USP/ESALQ (2026).

## Sobre o trabalho

O estudo investiga como técnicas de inteligência artificial e processamento de
linguagem natural podem apoiar a avaliação da governança de dados em
instituições financeiras brasileiras. O objetivo é combinar a análise
semântica de relatórios anuais e dados de reclamações do Banco Central do
Brasil (BCB) com indicadores financeiros coletados nas próprias instituições,
para comparar a maturidade declarada e investigar sua relação com reclamações
e desempenho financeiro.

Para isso, o trabalho:

- analisa relatórios anuais integrados de 35 instituições financeiras,
  referentes a 2024 ou ao ano mais recente disponível;
- utiliza dados públicos do BACEN sobre reclamações e irregularidades,
  incluindo 172 tipologias para caracterizar perfis de governança;
- propõe um Índice de Maturidade Sintético (ISM), fundamentado nos frameworks
  DAMA-DMBOK e BCBS 239, com dimensões de processos e estrutura (40%) e de
  conformidade e risco (60%);
- representa o conteúdo dos relatórios com embeddings do modelo
  `paraphrase-multilingual-MiniLM-L12-v2` e explora comparação semântica por
  meio de uma rede neural siamesa;
- utiliza análise de componentes principais (PCA), agrupamentos e análises de
  correlação para comparar perfis entre instituições.

## Principais resultados reportados

O trabalho descreve três perfis de instituições: bancos com comunicação mais
burocrática, instituições que combinam maturidade técnica e comunicação
moderna, e fintechs em transição. A análise também reporta associação positiva
entre o ISM e indicadores de desempenho financeiro.

**Ressalva sobre os resultados de reclamações:** o texto relata frequência
maior de reclamações para instituições com ISM inferior a 0,15, mas também
descreve como fraca e não estatisticamente significante a correlação entre o
ISM e o índice de reclamações do BACEN. Essa divergência interna deve ser
considerada ao interpretar ou citar esse resultado. Os achados são associações
observadas na amostra e não demonstram, por si só, causalidade.

## Visualizações

### Mapa de maturidade e perfis das instituições

A projeção resume as instituições segundo o ISM e as dimensões semânticas
extraídas dos relatórios. Ela ajuda a comparar perfis e visualizar possíveis
agrupamentos; as cores representam o perfil de negócio (PC2), não rótulos de
clusters.

![Mapa de maturidade de governança de dados](06.graficos/06.b%20Mapa%20de%20Maturidade%20de%20Governan%C3%A7a%20de%20Dados.png)

### Maturidade de governança e desempenho financeiro

O gráfico compara o ISM com o lucro anual; a cor representa o ROE e a linha
vermelha mostra a tendência reportada no estudo.

![Maturidade de governança versus desempenho financeiro](06.graficos/06.c%20Mapa%20de%20Maturidade%20de%20Governan%C3%A7a%20vs.%20Performance%20Financeira.png)

## Estrutura dos arquivos

Os prefixos numéricos organizam os materiais por etapa:

- `00.requisitos/` — dependências do notebook (`requirements-colab.txt`) e do
  painel (`requirements-streamlit.txt`);
- `01.códigos/` — notebook principal de desenvolvimento
  (`01.a Código para desenvolvimento do trabalho de conclusão de curso.ipynb`);
- `02.indicadores/` — CSV de indicadores financeiros e institucionais
  compilados (`02.a Lista dos principais indicadores por instituicao financeira.csv`);
- `03.framework/` — referências sobre governança de dados e regulação
  (`03.a` — publicação BCBS 239; `03.b` — obra DAMA-DMBOK); materiais de
  terceiros incluídos para uso acadêmico (ver "Licença");
- `04.reclamacoes/` — PDFs do ranking de reclamações do BCB (`04.a`–`04.c`) e
  bases do Banco Central (`04.d`–`04.f`), incluindo a tabela de irregularidades
  regulatórias (`04.g`);
- `05.relatorios/` — relatórios anuais integrados das 35 instituições
  (`05.01`–`05.35`), versionados para reprodução da análise; o inventário em
  `09.docs/` mantém os links oficiais, as datas de verificação e as ressalvas
  de uso de cada fonte;
- `06.graficos/` — diagramas e visualizações (`06.a`–`06.h`);
- `07.outputs/` — base consolidada gerada pela análise (`07.a Relatório Anual
  Integrado TCC.csv`);
- `08.dashboard/` — painel interativo em Streamlit (`app.py`), descrito adiante;
- `09.docs/` — inventário dos relatórios anuais (`fontes-relatorios-anuais.csv`)
  e o PDF do trabalho final (`tcc-final-redigido.pdf`);
- `.streamlit/config.toml` — configurações visuais e de servidor do painel;
- `.vscode/` — configurações locais do editor, ignoradas pelo Git;
- `LICENSE` — licença MIT do código do notebook.

### Nomes esperados pelo notebook

O notebook foi desenvolvido no Google Colab e referencia os arquivos com nomes
fixos em `/content/`, anteriores a esta organização em pastas. Ao enviar os
arquivos para o Colab, renomeie-os para o nome esperado pelo notebook:

| Arquivo no repositório | Nome usado pelo notebook (`/content/`) |
| --- | --- |
| `02.indicadores/02.a Lista dos principais indicadores por instituicao financeira.csv` | `00.b Lista dos principais indicadores por instituicao financeira.csv` |
| `03.framework/03.a Relatório BCBS Basel Committee on Banking Supervision.pdf` | `02.a Relatório BCBS Basel Committee on Banking Supervision.pdf` |
| `03.framework/03.b Relatório DAMA Dmbok 2nd Edition.pdf` | `02.b Relatório DAMA Dmbok 2nd Edition.pdf` |
| `04.reclamacoes/04.d Reclamacoes e irregularidades por instituicao financeira.csv` | `03.d Reclamacoes e irregularidades por instituicao financeira.csv` |
| `04.reclamacoes/04.e Reclamacoes e quantidades de clientes por instituicao.csv` | `03.e Reclamacoes e quantidades de clientes por instituicao.csv` |
| `04.reclamacoes/04.g Tabela de irregularidades.csv` | `03.g Tabela de irregularidades.csv` |
| `05.relatorios/05.01`–`05.35` — relatórios anuais | `04.01`–`04.35` — o notebook busca o padrão `04.*.pdf` |
| `07.outputs/07.a Relatório Anual Integrado TCC.csv` — saída da análise | gravado pelo notebook como `06.a Relatório Anual Integrado TCC.csv` |

## Trabalho completo

Para leitura, consulte o [PDF do trabalho final — versão com dados de contato
pessoais removidos](09.docs/tcc-final-redigido.pdf). O documento mantém o conteúdo
do trabalho, mas suprime os endereços e e-mails da capa e remove os metadados
pessoais do PDF. Os arquivos originais permanecem fora desta pasta.

Este repositório está público. As imagens e os diagramas são de autoria do
autor, que confirma ter permissão para publicá-los. Trechos e outros materiais
de terceiros continuam sujeitos às regras de publicação da USP/ESALQ e às
condições de uso de cada fonte.

## Como executar

O notebook principal é
[`01.a Código para desenvolvimento do trabalho de conclusão de curso.ipynb`](01.c%C3%B3digos/01.a%20C%C3%B3digo%20para%20desenvolvimento%20do%20trabalho%20de%20conclus%C3%A3o%20de%20curso.ipynb).
Ele foi desenvolvido em Python no Google Colab e deve ser executado célula a
célula, em ordem.

1. Abra o notebook no Google Colab ou em um ambiente Jupyter.
2. Os arquivos de entrada estão neste repositório: os CSVs de `04.reclamacoes/`
   (`04.d`–`04.e` e `04.g`), o CSV de `02.indicadores/`, os PDFs de
   `03.framework/` e os relatórios de `05.relatorios/`. No Colab, envie-os ao
   ambiente com os nomes esperados pelo notebook (mapeamento na seção "Nomes
   esperados pelo notebook"). As fontes oficiais estão registradas na seção
   abaixo e, para os relatórios, também em
   `09.docs/fontes-relatorios-anuais.csv`.
3. Disponibilize também `00.requisitos/requirements-colab.txt` no ambiente e
   instale as dependências executando `!pip install -r requirements-colab.txt`.
4. Execute as células do notebook na ordem apresentada. O notebook não instala
   os pacotes Python; a instalação é uma etapa separada.

### Painel interativo com Streamlit

O painel em `08.dashboard/app.py` reúne os gráficos finais do TCC em quatro abas
— "Sobre o estudo", "Maturidade em governança de dados", "Vs. Desempenho
financeiro" e "Vs. Reclamações" —, com contexto e ressalvas de interpretação.
Ele apenas reutiliza as imagens `06.graficos/06.a`–`06.h` já geradas pela análise;
o painel não reexecuta o processamento dos relatórios nem
os modelos. Se um gráfico não for encontrado, o painel exibe uma mensagem com o
caminho esperado em vez de falhar.

Na pasta raiz deste projeto, instale a dependência do painel e inicie o app:

```bash
pip install -r 00.requisitos/requirements-streamlit.txt
streamlit run 08.dashboard/app.py
```

As configurações visuais e de servidor do Streamlit ficam em
`.streamlit/config.toml`. Credenciais locais, caso sejam necessárias no futuro,
devem ser guardadas em `.streamlit/secrets.toml`, que é ignorado pelo Git.

### Arquivos de entrada e versões

O notebook lê diretamente os quatro arquivos de entrada abaixo; no repositório
eles estão com os nomes atuais indicados (no Colab, use os nomes mapeados na
seção "Nomes esperados pelo notebook"). Os CSVs do BCB presentes no projeto
foram conferidos e contêm dados de **2025, 4º trimestre**:

| Arquivo no repositório | Necessário na execução atual? | Versão / período identificado | Fonte e observações |
| --- | --- | --- | --- |
| `04.reclamacoes/04.e Reclamacoes e quantidades de clientes por instituicao.csv` | Sim | 2025, 4º trimestre | [Conjunto de dados do BCB](https://dadosabertos.bcb.gov.br/dataset/ranking-de-instituicoes-por-indice-de-reclamacoes); selecionar a versão histórica correspondente ao período. |
| `04.reclamacoes/04.d Reclamacoes e irregularidades por instituicao financeira.csv` | Sim | 2025, 4º trimestre | Mesmo conjunto de dados do BCB; selecionar a versão histórica correspondente ao período. |
| `04.reclamacoes/04.g Tabela de irregularidades.csv` | Sim | 2025, 4º trimestre | [Rankings do BCB](https://www.bcb.gov.br/estabilidadefinanceira/rankingsbc); obter a tabela de irregularidades do mesmo período. |
| `02.indicadores/02.a Lista dos principais indicadores por instituicao financeira.csv` | Sim | Compilação com bases de referência distintas, detalhadas abaixo | Base compilada para o estudo. A planilha não contém fontes nem datas por linha; períodos e fontes abaixo foram identificados nos registros usados para compilar os dados e não substituem uma trilha de auditoria valor a valor. |

Para o CSV `02.a` de indicadores, as referências identificadas são:

| Indicadores | Fonte identificada | Data-base identificada |
| --- | --- | --- |
| Ativos totais, número de clientes e segmento regulatório (Segmento_BC) | BCB, IF.data e registros do CCS | Dezembro de 2024 |
| Índice de resolutividade e reclamações no trimestre | Ranking de reclamações do BCB | 4º trimestre de 2024; o ranking de 2025 ainda não estava disponível quando a compilação foi feita. |
| Valor de mercado | B3 ou NYSE, conforme a instituição | Janeiro/fevereiro de 2025; o dia de referência não foi preservado. `N/D` foi usado para instituições sem valor de mercado listado aplicável, como estatais não listadas e cooperativas. |
| Lucro anual e ROE anual | Demonstrações financeiras das instituições; BCB/COSIF e Febraban também foram consultados na pesquisa | Exercício social de 2024 |

Essas datas-base foram informadas a partir da busca dos registros da
compilação. Como o CSV não associa cada valor à sua fonte primária, documento,
data de consulta e cálculo, trate-as como referências identificadas para o
conjunto, não como verificação independente de cada célula.

Há também arquivos locais que não são lidos pelo notebook atual: `04.reclamacoes/04.f
Reclamacoes por instituicao financeira e conglomerado.csv` (também referente a
2025, 4º trimestre) e os PDFs de ranking `04.a`–`04.c`. Eles podem servir para
consulta, mas não substituem os quatro arquivos de entrada listados acima. Os
relatórios institucionais `05.01`–`05.35` usados pelo notebook estão em
`05.relatorios/`, com as fontes registradas em
`09.docs/fontes-relatorios-anuais.csv`; no Colab, renomeie-os para os nomes
de arquivo esperados pelo notebook.

Para repetir os resultados com os mesmos dados, não substitua os arquivos por
uma versão mais recente: preserve os períodos indicados e confira o cabeçalho
e o conteúdo após obter cada arquivo. Os períodos do BCB podem ser
identificados pelas colunas `Ano` e `Trimestre`. Note que o CSV `02.a` combina
dados de reclamações do 4º trimestre de 2024 com outras métricas financeiras
de exercício 2024 ou de início de 2025, enquanto os arquivos `04.d` / `04.e` e `04.g`
incluídos aqui são do 4º trimestre de 2025; portanto, essas bases não
representam todas a mesma data de observação. O ranking de reclamações do
4º trimestre de 2025 não estava disponível quando os indicadores de `02.a`
foram compilados; por isso, para esse CSV foi usado o ranking de 2024. As
fontes consultadas para a compilação incluíram o BCB, os sites das instituições
e a Febraban.

A execução do notebook é reproduzível com os arquivos originais. Já a
reconstrução independente de cada indicador financeiro ainda requer registrar,
por valor, instituição e indicador, o documento ou endereço de origem, a data
exata de referência/consulta e, quando aplicável, o critério de cálculo. Em
particular, o CSV não preserva o dia de referência dos valores de mercado nem
as fontes primárias vinculadas a cada linha.

O notebook foi testado com sucesso pelo autor no Google Colab. O ambiente
informado nessa execução foi Python 3.13.15, com as versões das dependências
diretas registradas em [`requirements-colab.txt`](00.requisitos/requirements-colab.txt). O
notebook usa caminhos absolutos como `/content/...`, próprios do Google Colab;
para executá-lo localmente, será necessário adaptar os caminhos dos arquivos.
O arquivo de dependências não fixa todas as dependências transitivas nem a
imagem/runtime do Colab, portanto uma reprodução bit a bit não é garantida.
Para reproduzir a análise, mantenha também os arquivos de entrada e os períodos
de dados descritos acima.

A execução gera o CSV consolidado versionado como `07.outputs/07.a Relatório
Anual Integrado TCC.csv` no diretório de trabalho (o notebook o grava como
`06.a Relatório Anual Integrado TCC.csv`).

## Fontes e distribuição

As fontes devem ser citadas junto com o período e a data de consulta quando
esses dados estiverem disponíveis:

| Material | Fonte | Referência |
| --- | --- | --- |
| CSVs de reclamações e clientes (`04.d`–`04.f`) | Banco Central do Brasil (BCB) | Os três arquivos CSV foram obtidos do conjunto [Ranking de Instituições por Índice de Reclamações](https://dadosabertos.bcb.gov.br/dataset/ranking-de-instituicoes-por-indice-de-reclamacoes). Confira o período ao obter uma versão atualizada. |
| PDFs do ranking de reclamações (`04.a`–`04.c`) e tabela de irregularidades (`04.g`) | Banco Central do Brasil (BCB) | Consulte a [página oficial dos rankings do Banco Central](https://www.bcb.gov.br/estabilidadefinanceira/rankingsbc) e selecione o período correspondente. |
| Indicadores financeiros e institucionais (`02.a`) | Instituições financeiras individualmente | Os indicadores foram coletados nas fontes oficiais de cada banco, como demonstrações financeiras e páginas de relações com investidores. |
| Material de referência sobre autorregulação bancária | Banco Central do Brasil (BCB), sobre a autorregulação da Febraban | [Apresentação “Autorregulação Bancária Febraban”, do diretor Isaac Sidney](https://www.bcb.gov.br/conteudo/home-ptbr/TextosApresentacoes/Autorregula%C3%A7%C3%A3o%20Banc%C3%A1ria%20Febraban%20-%20Diretor%20Isaac%20Sidney.pdf), hospedada no site do BCB. |
| Principles for Effective Risk Data Aggregation and Risk Reporting (BCBS 239) | Basel Committee on Banking Supervision / Bank for International Settlements | [Publicação oficial do BIS](https://www.bis.org/publ/bcbs239.htm); a cópia PDF local (`03.framework/03.a`) está incluída para uso acadêmico, e a versão oficial está disponível no link. |
| Relatórios anuais integrados (`05.01`–`05.35`) | Instituições financeiras identificadas no inventário | Os PDFs estão versionados neste repositório para reprodução da análise. O [inventário por arquivo](09.docs/fontes-relatorios-anuais.csv) registra o portal oficial, a data de verificação e os links. As observações identificam referências complementares que não correspondem ao relatório integrado do ano listado. |
| Gráficos e base consolidada (`06.a`–`06.h` / `07.a`) | Resultados deste projeto | Produzidos pelo notebook deste projeto a partir dos dados e documentos identificados acima. |

As bases do BCB são públicas e os arquivos `02.a`, `04.d`–`04.g` e os PDFs de
ranking `04.a`–`04.c` estão versionados neste repositório para reprodução da
análise; consulte os portais oficiais para obter versões atualizadas e confira
o período antes de reutilizá-los. Os relatórios anuais estão disponíveis nas
instituições emissoras, mas isso não torna automaticamente irrestrita a
redistribuição de cada documento; os PDFs são incluídos aqui para uso
acadêmico do TCC. Consulte os links do inventário e as condições de uso de
cada fonte. O inventário reúne as referências diretas e complementares e
registra as ressalvas sobre o tipo e o ano do documento. A data registrada é
a verificação do portal oficial.

Os PDFs do DAMA-DMBOK e da publicação BCBS 239 estão em `03.framework/`,
incluídos para uso acadêmico do TCC e não cobertos pela licença MIT deste
repositório. Para usos outros, consulte as condições de acesso do editor e a
fonte oficial do BIS; a apresentação do BCB sobre autorregulação permanece
disponível pelo link indicado acima.

## Estado e limitações

O notebook foi executado com sucesso pelo autor no Google Colab com o ambiente
registrado acima. A execução pode variar com alterações no runtime, nas
dependências transitivas e nos modelos externos; além disso, a reconstrução
independente dos indicadores financeiros exige as referências por valor
descritas acima. O ISM é um índice sintético proposto pelo estudo, construído a
partir de informações públicas e declarações institucionais; não deve ser
interpretado isoladamente como certificação independente da maturidade real de
uma instituição.

## Licença

O código-fonte original nas células Python do notebook está sob a licença
[MIT](LICENSE). Essa licença não cobre o texto do notebook ou do TCC, os dados,
os resultados gerados, as imagens, os diagramas, os gráficos nem os materiais
de terceiros. A licença não concede direitos sobre esses itens; consulte as
condições próprias de cada fonte antes de reutilizá-los ou redistribuí-los.
Os materiais de terceiros (PDFs de frameworks, relatórios institucionais e
bases de dados) estão incluídos no repositório apenas para fins acadêmicos e
de reprodução da análise; essa inclusão não amplia os direitos sobre eles.
