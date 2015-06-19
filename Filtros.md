Filtragem adaptativa de imagens (filtro de Wiener adaptativo para remoção de ruído Gaussiano)

# Teoria
* **Ruído Gaussiano:**  É um ruído estatístico cuja função densidade de probabilidade (FDP) é igual a da distribuição normal, que é também conhecida como Distribuição Gaussiana. As principais fontes de ruídos Gaussianos em imagens digitais são problemas de iluminação ou de alta temperatura durante a aquisição ou problemas de transmissão [CATTIN,2012]. Em função da possibilidade de manipulação matemática tanto no domínio do espaço quanto no da frequência, os modelos de ruído gaussiano (também chamados de _normais_) são bastante utilizados na prática [GONZALEZ e WOODS, 2010]. 

* **Filtro de Wiener:** Técnica que incorpora tanto a função de degradação quanto as características estatísticas do ruído no processo de restauração. O método se baseia em considerar imagens e ruído como variáveis aleatórias, e o objetivo é encontrar uma estimativa f' da imagem não corrompida f, de forma que o erro quadrático médio entre eles seja minimizado. Presume-se que o ruído e a imagem não sejam correlacionados [GONZALEZ e WOODS, 2010]. Um filtro adaptativo é aquele que filtra apenas partes da imagem que precisam ser filtradas, preservando bordas e detalhes. Um filtro não-adaptativo atua sobre toda a imagem, até mesmo em partes onde o filtro prejudicaria o resultado final. 




#Código

#Resultados
<img src="https://cloud.githubusercontent.com/assets/12958486/8255427/44bab17c-1676-11e5-9450-ca2ab84734af.jpg" width="800px" />

#Referências
 CATTIN, Philippe. Image Restoration: Introduction to Signal and Image Processing MIAC, University of Basel. Disponível em: http://miac.unibas.ch/SIP/06-Restoration.html. 2012.

GONZALEZ, R. C.; WOODS, R. E. Processamento Digital de Imagens. 3º ed. Prentice Hall, 2010.