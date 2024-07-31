

# Minimundo

O sistema de Achados e Perdidos do IFES Campus Serra conterá as informações aqui detalhadas. O sistema trabalhará com os dados das Pessoas usuárias e das Postagens. 
Das **Pessoas** usuárias serão armazenados o id, nome, email, username e a senha. Das Postagens serão armazenadas o id, título, data e hora de publicação e foto.
As **Postagens** possuem, obrigatoriamente, um **Tipo de publicação**, sendo classificada como **Item perdido ou Item achado**. Além disso, cada Postagem possui uma **Categoria**, podendo ser definida como R**oupa e agasalhos, Documentos, Eletrônicos, Garrafas e Lancheiras, Utensílios de cozinha, Materiais escolares, Higiene e cosméticos e Outros**. 
Cada **Pessoa** pode ter nenhuma ou várias **Postagens**, mas cada **Postagem** só pertence a uma **Pessoa**.
Uma **Pessoa** usuária poderá, além de cadastrar Postagens, pesquisar itens através de um filtro das **Categorias** e contatar uma outra **Pessoa** usuária, através de uma **Mensagem**. Uma **Mensagem** guarda id, remetente, destinatário, data e hora de envio e conteúdo. Cada Pessoa pode enviar ou receber nenhuma ou várias **Mensagens**, mas uma **Mensagem** possui apenas um remetente e um destinatário. Uma Pessoa usuária também poderá avaliar o sistema dando um **Feedback**, que possui um id, avaliação e descrição. Qualquer um pode enviar um Feedback do sistema, mas cada avaliação só pertence a uma **Pessoa** usuária.

# Histórias de Usuário
* Como cliente, gostaria de fazer o cadastro e login.
* Como administrador, eu quero gerenciar usuários.
* Como cliente, gostaria de editar meu perfil.
* Como cliente, gostaria de poder publicar itens perdidos ou encontrados.
* Como cliente, gostaria de contactar outros usuários.
* Como cliente, gostaria de pesquisar itens perdidos ou encontrados.
* Como cliente, eu quero poder dar feedback no sistema.
* Como administrador, eu quero criar relatórios.

# Casos de Uso
![diagrama perdiachei](https://github.com/user-attachments/assets/2aecabf4-88fa-4cba-89ac-ff34ec4c259e)


# Diagramas de Atividades
![DiagramaAtividades drawio](https://github.com/user-attachments/assets/14a0f41b-2a09-4720-9ee5-908308af62af)


# Modelo de Dados

## Modelo Conceitual
![image](https://github.com/Marcella1910/perdiAchei/assets/101737211/f9b30dd2-9e73-49bf-9b11-0eb7b1cda055)![](![image](https://github.com/Marcella1910/perdiAchei/assets/101737211/f9b30dd2-9e73-49bf-9b11-0eb7b1cda055))


## Modelo Lógico
![1722380970689](https://github.com/user-attachments/assets/804d5214-0810-40bc-b19e-a11a8bb8cceb)



# Prototipação de Telas

Protótipo mobile (link de teste interativo): [https://app.quant-ux.com/#/test.html?h=a2aa10asQjxb799zaruNjmgnnMg9yGsZqgNnHzvYEJrsdfyvS8bexlNX7Ige&ln=en](https://app.quant-ux.com/#/test.html?h=a2aa10asQjxb799zaruNjmgnnMg9yGsZqgNnHzvYEJrsdfyvS8bexlNX7Ige&ln=en)

Protótipo mobile (link do projeto): [https://app.quant-ux.com/#/apps/65fda5138ee4ec60f347d29a.html](https://app.quant-ux.com/#/apps/65fda5138ee4ec60f347d29a.html)

Protótipo web (link do projeto): [https://app.quant-ux.com/#/apps/662b90eec3924106a891bc16.html](https://app.quant-ux.com/#/apps/662b90eec3924106a891bc16.html)

# Implementação

Link do colab:[https://colab.research.google.com/drive/1KHpc0iQM1-K9PAf4rjuDYvQn-QVs9bH0?usp=sharing]( https://colab.research.google.com/drive/1KHpc0iQM1-K9PAf4rjuDYvQn-QVs9bH0?usp=sharing)


### Feito por: 
Gabriele Modesto, Verônica Gonçalves e Marcella Oliveira.
Info 5
