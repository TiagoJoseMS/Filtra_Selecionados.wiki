# Como Usar

1. **Carregue uma camada vetorial** no QGIS (por exemplo, um Shapefile, GeoPackage, CSV, WFS, etc.).
2. **Selecione as feições** na camada que você deseja usar como base para o filtro.
3. **Execute o plugin** clicando no botão `Filtra Selecionados` na barra de ferramentas ou através do menu `Plugins` > `Filtra Selecionados`.
![image](https://github.com/user-attachments/assets/ef6ab150-4f9f-4585-9e48-2f6d9999357c)
4. **O plugin analisará a camada e aplicará o filtro** com base nas feições selecionadas, utilizando o campo mais adequado.
    *   Se a camada for editável e nenhum campo adequado for encontrado, o plugin criará e preencherá automaticamente um campo chamado `id_row_nr` para ser usado no filtro.
    *   Se a camada não for editável e nenhum campo adequado for encontrado, uma mensagem de erro será exibida, explicando o motivo e sugerindo a conversão para uma camada editável.
5. **Uma mensagem será exibida na barra de status** do QGIS informando o resultado da operação, incluindo o campo utilizado e a expressão do filtro.

**Observações:**

*   O plugin prioriza campos com nomes e tipos de dados específicos para otimizar a filtragem.
*   Campos de texto são tratados com aspas simples na expressão do filtro para garantir a compatibilidade com a sintaxe SQL do QGIS.
*   Camadas não editáveis que não possuem campos adequados para filtro não serão filtradas.

https://github.com/user-attachments/assets/6d5e58c0-bf03-430a-b96c-53dd2a9cdc77