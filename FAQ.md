# FAQ (Perguntas Frequentes)

**1. Por que o plugin não filtrou minha camada WFS (não editável)?**

O plugin `FiltraSelecionados` agora só aplica filtros em camadas não editáveis se encontrar campos que atendam a critérios específicos de prioridade. Campos **não únicos** não são mais considerados. Além disso, **campos que contenham valores nulos** são despriorizados, a menos que sejam a última opção e sejam únicos. Se nenhum campo adequado for encontrado, o filtro não será aplicado e uma mensagem de erro será exibida. 

**2. Minha camada WFS tem campos com valores únicos, o filtro foi feito na camada, mas dá erro na hora de mostrar as feições. Por que?**

Mesmo que uma camada WFS possua campos com valores únicos, após a confirmação do usuário para a execução do filtro, a camada pode não ser carregada e o QGIS apresentar um erro. Isso ocorre porque o protocolo WFS, que é usado para acessar essas camadas, muitas vezes utiliza o método GET para fazer requisições, e as URLs dessas requisições têm um tamanho limitado. Quando você seleciona muitas feições e o plugin `FiltraSelecionados` tenta aplicar um filtro com muitos valores na cláusula IN (por exemplo, campo IN ('valor1', 'valor2', ..., 'valorN')), a URL da requisição pode exceder esse limite, resultando em um erro do tipo "Request-URI Too Large". Para contornar esse problema, tente selecionar menos feições por vez ou salve a camada WFS como um arquivo local (por exemplo, Shapefile ou GeoPackage), que não possui essa limitação.

**3. O que fazer se o filtro não funcionar em uma camada (não editável)?**

Você pode considerar a possibilidade de tornar a camada editável (por exemplo, salvando-a como um Shapefile ou GeoPackage). Isso permitirá que o plugin crie o campo auxiliar `id_row_nr` para a filtragem.

**4. O plugin modifica minha camada original?**

Se a camada for editável e nenhum campo adequado para filtro for encontrado, o plugin criará um campo auxiliar chamado `id_row_nr`. Caso contrário, o plugin não modifica a camada original.

**5. Posso alterar as prioridades de seleção de campos?**

Na versão atual (2.0), as prioridades de seleção de campos são fixas. No entanto, você pode modificar o código-fonte do plugin para personalizar as prioridades de acordo com suas necessidades.

**6. Onde posso obter suporte ou reportar problemas?**

Você pode entrar em contato com o autor do plugin através do email: [tiago.moraessilva@hotmail.com](mailto:tiago.moraessilva@hotmail.com) ou escrever na aba ISSUES deste repositório.