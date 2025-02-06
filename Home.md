# Filtra Selecionados - Plugin QGIS

**Bem-vindo à página oficial do plugin Filtra Selecionados para QGIS!**

![icon128x128](https://github.com/user-attachments/assets/ccf2ff59-d83c-4504-9bb4-23b4af23e94b)

Este plugin foi desenvolvido para facilitar a filtragem de feições em camadas vetoriais no QGIS, oferecendo uma solução inteligente e automatizada na seleção do campo para a execução do filtro. O `Filtra Selecionados` analisa a estrutura da camada e escolhe o campo mais adequado da tabela de atributos, para aplicar um filtro baseado nas feições selecionadas. Esse processo automatizado busca por campos com valores únicos dentro de uma lista de prioridades, visando mitigar a possibilidade de duplicidade nas feições filtradas. 

**Funcionalidades em Destaque:**

*   Seleção inteligente de campos para filtragem, priorizando campos únicos e com nomes sugestivos de chave primária (`fid`, `id`, `cod`, `co_`, `nome`, `no_`).
*   Suporte a camadas editáveis e não editáveis (GPKG, SHP, SGBD, WFS, CSV, etc).
*   Criação automática de um campo auxiliar (`id_row_nr`) para filtragem em camadas editáveis que não possuem campos adequados.
*   Tratamento especial para campos de texto, garantindo a correta formatação do filtro.
*   Interface amigável e integrada ao QGIS.

**Autor:** Tiago José M Silva

**Versão:** 2.0

**QGIS Mínimo:** 3.x