# O que é?
O arquivo de configuração, como o nome sugere, contém configurações específicas para o bot. É alí onde fica o Token para a autenticação com o discord, por exemplo, então não é incluído no repositório por motivos óbvios.

# Como crio este arquivo?
O arquivo é um json criado na raiz do projeto, com o nome "config.json". Para que o bot funcione ele precisa da seguinte estrutura:

`{
    "prefix": "mb-",
    "token": ""
}`

No valor de "prefix" coloque o prefixo no qual você quer que o bot seja acionado e em token o token criado no [Discord Developers](https://discord.com/developers/applications)