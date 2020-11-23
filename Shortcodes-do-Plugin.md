Este plugin conta com dois shortcodes para a inclusão dentro do editor do WordPress

## Shortcode do Formulário

Para inserir o formulário padrão, basta copiar e colar o shortcode abaixo. Aonde é possível é configurar:
* **Template** - o nome padronizado (slug) do template criado dentro da aba "Estilos do formulário" (de acordo com as instruções deste manual). Este atributo não é obrigatório, é possível apagar este campo e continuar usando normalmente. 
* **Titlte** - O título do formulário que aparece para o cliente. É possível alterar o dado abaixo para o desejado. (***Este campo é obrigatório***)
* **Button** - A chamada do botão do formulário que aparece para o cliente. É possível alterar o dado abaixo para o desejado. (***Este campo é obrigatório***)

`[seguro-saude template="SLUG-DO-TEMPLATE" title="Cotação Online DESCONTOS ESPECIAIS!" button="Cálculo Online SH"]`

## Shortcode da tabela de valores de cada plano

Para inserir a tabela de valores, basta copiar o shortcode abaixo e trocar o nome **NOME-DO-PLANO** pelo nome padronizado (slug) do plano de saúde adicionado no painel (de acordo com as instruções deste manual.). Todos os outros campos descritos abaixo são opcionais.

`[plano-valores plano="NOME-DO-PLANO" template="SLUG-DO-TEMPLATE" fontSize="16px" width="100%|px|em"]`