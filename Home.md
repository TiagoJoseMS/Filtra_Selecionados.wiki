# FiltraSelecionados - Plugin QGIS

**Bem-vindo à página oficial do plugin FiltraSelecionados para QGIS!**

![icon128x128](https://github.com/user-attachments/assets/ccf2ff59-d83c-4504-9bb4-23b4af23e94b)

Este plugin foi desenvolvido para aprimorar a experiência de filtragem de feições em camadas vetoriais no QGIS, oferecendo uma solução inteligente e automatizada para a seleção de campos. O `FiltraSelecionados` analisa a estrutura da camada e escolhe o campo mais adequado para aplicar um filtro baseado nas feições selecionadas, buscando (ou criando em camadas editáveis) àqueles campos da tabela de atributos da camada que possuem valores únicos, mitigando a possibilidade de duplicidade nas feições filtradas.

**Para começar, selecione uma das páginas no menu lateral.**

**Funcionalidades em Destaque:**

*   Seleção inteligente de campos para filtragem, priorizando campos únicos e com nomes sugestivos (`fid`, `id`, `cod`, `co_`, `nome`, `no_`).
*   Suporte a camadas editáveis e não editáveis (WFS, CSV, etc.).
*   Criação automática de um campo auxiliar (`id_row_nr`) para filtragem em camadas editáveis que não possuem campos adequados.
*   Tratamento especial para campos de texto, garantindo a correta formatação do filtro.
*   Interface amigável e integrada ao QGIS.

**Autores:** Tiago José M Silva

**Versão:** 1.0

**QGIS Mínimo:** 3.4
