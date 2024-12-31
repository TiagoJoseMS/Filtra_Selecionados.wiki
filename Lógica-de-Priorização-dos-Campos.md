# Funcionalidades

## Seleção Inteligente de Campos

O plugin `Filtra Selecionados` utiliza a seguinte lógica de prioridades para escolher o campo mais adequado na camada ativa para a execução do filtro, buscando uma maior eficiência e a precisão na filtragem:

**Camadas Editáveis:**

1. Campos nomeados como `fid` ou `id` (com valores únicos).
2. Campos numéricos nomeados com `id`, `cod`, `co_`, `nome` ou `no_` como parte do nome do campo (com valores únicos).
3. Campos do tipo texto com `id`, `cod`, `co_`, `nome` ou `no_` como parte do nome do campo (com valores únicos).
4. Campos númericos (com valores únicos).
5. Campos de texto (com valores únicos).
6. Se nenhum campo adequado for encontrado, cria o campo `id_row_nr` (numérico com valores sequenciais).

**Camadas Não Editáveis:**

1. Campos nomeados como `fid` ou `id` (com valores únicos e não nulos).
2. Campos numéricos nomeados com `id`, `cod`, `co_`, `nome` ou `no_` como parte do nome do campo (com valores únicos e não nulos).
3. Campos do tipo texto com `id`, `cod`, `co_`, `nome` ou `no_` como parte do nome do campo (com valores únicos e não nulos).
4. Campos númericos (com valores únicos e não nulos).
5. Campos de texto (com valores únicos e não nulos).
6. Campos numéricos ou de texto com valores únicos, mas que podem ter valores nulos.
7. Se nenhum campo adequado for encontrado, o filtro não poderá ser aplicado e uma mensagem de erro é exibida.

## Otimização para Camadas Editáveis e Não Editáveis

O plugin `Filtra Selecionados` foi projetado para lidar com as diferenças entre camadas editáveis e não editáveis:

*   **Camadas Editáveis:** O plugin pode criar um campo auxiliar (`id_row_nr`) para garantir que um campo adequado para filtro esteja sempre disponível.
*   **Camadas Não Editáveis (por exemplo, WFS):** O plugin não pode criar novos campos. Portanto, ele se baseia em uma lógica de prioridades para encontrar o melhor campo existente para o filtro. O plugin evita filtrar camadas não editáveis quando não encontra campos adequados, exibindo uma mensagem de erro para o usuário.

## Criação Automática de Campo Auxiliar (`id_row_nr`)

Para camadas editáveis que não possuem um campo adequado para filtragem, o plugin cria automaticamente um campo chamado `id_row_nr`. Este campo é preenchido com números inteiros sequenciais, garantindo que cada feição tenha um valor único. Isso permite que o filtro seja aplicado mesmo em camadas que não possuem um identificador único original. Os valores desse campo são atualizados cada vez que se usa o plugin, evitando duplicidade nos valores das feições mesmo que registros sajam deletados ou inseridos.

## Tratamento de Campos de Texto

O plugin lida automaticamente com a formatação correta para campos de texto na expressão do filtro. Os valores dos campos de texto são colocados entre aspas simples para garantir a compatibilidade com a sintaxe SQL do QGIS.

## Interface Amigável

Integrado à interface do QGIS, o plugin adiciona um botão à barra de ferramentas e uma entrada no menu de Plugins, facilitando o acesso e a utilização.