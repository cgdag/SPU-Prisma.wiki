# Documentação do Projeto PRISMA

Este projeto tem como objetivo auxiliar em tarefas relacionadas a geoprocessamento, análise de dados geoespaciais, geração de layouts, manipulação de camadas, entre outras funcionalidades no ambiente QGIS.

Abaixo, apresentamos a estrutura do projeto, organizada por diretórios e arquivos, com uma breve descrição da função de cada um. Ajuste conforme necessário após revisar o código-fonte.

## Sumário

- [Estrutura Geral](#estrutura-geral)
- [analysis](#analysis)
- [controllers](#controllers)
- [databases](#databases)
- [docs](#docs)
- [help](#help)
- [i18n](#i18n)
- [libs](#libs)
- [qgis](#qgis)
- [screens](#screens)
- [scripts](#scripts)
- [settings](#settings)
- [shapefiles](#shapefiles)
- [styles](#styles)
- [test](#test)
- [utils](#utils)
- [Arquivos Raiz do Projeto](#arquivos-raiz-do-projeto)

---

## Estrutura Geral

O projeto segue uma estrutura modular, separando a lógica em diretórios específicos:

- **analysis/**: Rotinas de análise geoespacial, sobreposição de camadas e cálculos.
- **controllers/**: Controladores que gerenciam a lógica de operações e interface com o usuário.
- **databases/**: Módulos de conexão e manipulação de dados armazenados em bancos.
- **docs/**: Documentação adicional.
- **help/**: Arquivos de ajuda ao usuário.
- **i18n/**: Internacionalização (traduções).
- **libs/**: Bibliotecas externas ou internas customizadas.
- **qgis/**: Scripts para integração direta com QGIS (layouts, canvas, etc.).
- **screens/**: Telas e interfaces gráficas (.ui files e controladores).
- **scripts/**: Scripts utilitários ou tarefas pontuais.
- **settings/**: Configurações, camadas, janelas de configuração e manipulação de JSON.
- **shapefiles/**: Armazenamento de dados geoespaciais em formato Shapefile.
- **styles/**: Estilos para camadas, layouts e elementos visuais.
- **test/**: Testes unitários ou de integração.
- **utils/**: Ferramentas utilitárias, funções de apoio, pré-configurações.

---

## analysis

- **overlay_analysis.py**: Análise de sobreposição entre camadas geoespaciais, interseções e cálculo de estatísticas.

---

## controllers

- **operation_controller.py**: Gerencia operações do sistema (carregar camadas, aplicar filtros, iniciar análises).
- **screen_controller.py**: Controla a interação entre as janelas, lógica da interface gráfica e comunicação entre front-end e back-end.

---

## databases

- **db_connection.py**: Estabelece conexões com o banco de dados, executa queries e gerencia autenticação.
- **handle_selections.py**: Manipula seleções no banco de dados, filtrando e ordenando registros conforme critérios.

---

## docs

Diretório possivelmente usado para documentação adicional do projeto (manuais, guias).

---

## help

Arquivos de ajuda, tutoriais ou documentação auxiliar para o usuário final.

---

## i18n

Arquivos de internacionalização (traduções) para suporte a múltiplos idiomas.

---

## libs

Bibliotecas externas ou internas.

---

## qgis

- **__init__.py**: Torna o diretório um pacote Python.
- **layout_manager.py**: Gerencia layouts no QGIS (impressão, legendas, escalas).
- **map_canvas.py**: Controla o canvas do mapa, interações do usuário (zoom, pan, seleção).
- **memorial.py**: Gera ou manipula memoriais descritivos de polígonos e áreas.
- **image_republica.jpeg**: Recurso de imagem (possivelmente para layouts).
- **spu.png**: Recurso de imagem, possivelmente para ícones ou layouts.

---

## screens

Provavelmente contém .ui files (Qt Designer) e classes Python para janelas específicas da aplicação.

---

## scripts

Scripts utilitários, conversões, pré-processamento ou automações pontuais.

---

## settings

- **__init__.py**: Pacote Python.
- **config_Json/**: Manipulação de arquivos de configuração em JSON.
  - **__init__.py**
- **config_layers.py**: Configurações de camadas do QGIS (ordem, simbologia, visibilidade).
- **config_layers.ui**: Interface gráfica para configuração de camadas.
- **config_window.py**: Controla a janela principal de configurações (caminhos de dados, parâmetros padrão).
- **config_window.ui**: Interface gráfica da janela de configurações principais.
- **dependencies/**: Scripts relacionados à verificação e instalação de dependências.
  - **env_tools.py**: Ferramentas para configuração de ambiente.
  - **example_print_table.py**: Exemplo de tabela impressa (teste ou utilitário).
  - **flag_dependencies.py**: Verifica e marca dependências necessárias.
  - **install_dependecies.py**: Automatiza instalação de dependências externas.
- **json_tools.py**: Funções para leitura, escrita e validação de arquivos JSON.
- **layer_infor.py**: Funções para obter informações sobre camadas (nome, atributos, fonte).
- **layer_infor.ui**: Interface gráfica para exibir informações da camada.

---

## shapefiles

Armazena dados geoespaciais em formato Shapefile (arquivos .shp, .dbf, .shx, etc.).

---

## styles

Estilos de camadas e simbologia (arquivos .qml, .sld ou similares).

---

## test

Testes automatizados (unitários ou de integração) do sistema.

---

## utils

- **__init__.py**: Pacote Python.
- **data_processing.py**: Funções de processamento de dados, conversão e limpeza.
- **default_styles.py**: Estilos padrão para camadas, facilitando a padronização visual.
- **lyr_utils.py**: Funções auxiliares para manipulação de layers (obter lista, atualizar simbologia).
- **pre_config_json.py**: Carrega pré-configurações a partir de JSON antes da interface.
- **utils.py**: Funções genéricas de utilidade (logging, parsing, formatação).
- **wfs_2_qgs_layer.py**: Converte camadas WFS para camadas QGIS, possibilitando uso offline.

---

## Arquivos Raiz do Projeto

- **environment.py**: Configurações de ambiente (variáveis, paths).
- **icon.png**: Ícone do aplicativo.
- **LICENSE**: Licença do projeto.
- **Makefile**: Automatiza tarefas (compilação, testes, documentação).
- **compile.bat**: Script em batch (Windows) para compilar ou configurar o ambiente.
- **.gitignore**: Arquivos e diretórios ignorados pelo Git.

---

## Como Contribuir

- **Documentação**: Adicione docstrings nas classes e funções para melhor geração de documentação.
- **Testes**: Utilize o diretório `test` para criar testes e garantir qualidade do código.
- **Estilos e Camadas**: Mantenha configurações de camadas e estilos organizadas em `settings` e `styles`.
- **Internacionalização**: Mantenha os arquivos de tradução atualizados no `i18n`.

Este é um ponto de partida para a documentação do projeto. Ajuste as descrições conforme aprender mais sobre o funcionamento interno de cada arquivo e classe.
