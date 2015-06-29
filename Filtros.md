Filtragem adaptativa de imagens (filtro de Wiener adaptativo para remoção de ruído Gaussiano)

# Teoria
* **Ruído Gaussiano:**  É um ruído estatístico cuja função densidade de probabilidade (FDP) é igual a da distribuição normal, que é também conhecida como Distribuição Gaussiana. As principais fontes de ruídos Gaussianos em imagens digitais são problemas de iluminação ou de alta temperatura durante a aquisição ou problemas de transmissão [CATTIN,2012]. Em função da possibilidade de manipulação matemática tanto no domínio do espaço quanto no da frequência, os modelos de ruído gaussiano (também chamados de _normais_) são bastante utilizados na prática [GONZALEZ e WOODS, 2010]. 

* **Filtro de Wiener:** Técnica que incorpora tanto a função de degradação quanto as características estatísticas do ruído no processo de restauração. O método se baseia em considerar imagens e ruído como variáveis aleatórias, e o objetivo é encontrar uma estimativa f' da imagem não corrompida f, de forma que o erro quadrático médio entre eles seja minimizado. Presume-se que o ruído e a imagem não sejam correlacionados [GONZALEZ e WOODS, 2010]. Um filtro adaptativo é aquele que filtra apenas partes da imagem que precisam ser filtradas, preservando bordas e detalhes. Um filtro não-adaptativo atua sobre toda a imagem, até mesmo em partes onde o filtro prejudicaria o resultado final. 




#Código
```python
from function import image_path
from skimage import io
from skimage.util import random_noise
from scipy.signal import wiener
from matplotlib import pyplot


class Filtro(object):

    def __init__(self, image_name = 'macrophyllum/l04.jpg'):
        self.__img_path = image_path(image_name)   

    def __transform(self):
        self.__img_gray = io.imread(self.__img_path, True)
        self.__img_noise = random_noise(self.__img_gray, mode='gaussian')
        self.__img_wiener = wiener(self.__img_noise, (5,5))

    def run(self):

        self.__transform()

        pyplot.subplot(131)
        pyplot.imshow(self.__img_gray, vmin=0, vmax=1, cmap='gray')

        pyplot.subplot(132)
        pyplot.imshow(self.__img_noise, vmin=0, vmax=1, cmap='gray')

        pyplot.subplot(133)
        pyplot.imshow(self.__img_wiener, vmin=0, vmax=1, cmap='gray')

        pyplot.show()
        

# Run Code
if __name__ == '__main__':
    Filtro().run()

```
A função Transform faz a leitura da imagem, aplica o ruído gaussiano e por fim a imagem ruídosa é filtrada com wiener (janela de dimensões 5x5).

```python
def __transform(self):
        self.__img_gray = io.imread(self.__img_path, True)
        self.__img_noise = random_noise(self.__img_gray, mode='gaussian')
        self.__img_wiener = wiener(self.__img_noise, (5,5))
```
A função run mostra os resultados na tela.

#Resultados
Os resultados mostram a imagem original, seguida pela imagem com ruído gaussiano e por fim a imagem filtrada com o filtro de wiener. 

<img src="https://cloud.githubusercontent.com/assets/12958486/8255427/44bab17c-1676-11e5-9450-ca2ab84734af.jpg" width="800px" />

#Referências
 CATTIN, Philippe. Image Restoration: Introduction to Signal and Image Processing MIAC, University of Basel. Disponível em: http://miac.unibas.ch/SIP/06-Restoration.html. 2012.

GONZALEZ, R. C.; WOODS, R. E. Processamento Digital de Imagens. 3º ed. Prentice Hall, 2010.