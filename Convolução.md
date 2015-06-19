Leitura e filtragem de imagens por convolução (com máscaras de filtros passa baixas para borramento e passa altas para detectar bordas no domínio do espaço)

# Teoria
**Convolução** é o processo de mover uma máscara (filtro rotacionado em 180º) pela imagem e calcular a soma dos produtos em cada posição. Considerando que uma imagem é uma matriz de números e um filtro é uma sequência de números: A convolução de um filtro por uma imagem significa efetuar cálculos matemáticos entre os dois elementos citados de forma a gerar uma nova imagem.

**Filtro Passa-Baixa:** Filtros de suavização utilizados para borramento e redução de ruído. O borramento é aplicado em tarefas de pré-processamento, como remoção de pequenos detalhes da imagem antes da extração de objetos e conexão de pequenas descontinuidades em linhas ou curvas.[GONZALEZ e WOODS,2010] 




**Filtro Passa-Alta:** 


# Código

```python
from visao.util import Util
from skimage import filter
from skimage import io
from skimage.color import rgb2gray
from matplotlib import pyplot

class Convolucao(object):

    def __init__(self, blur = 8, image_name = 'macrophyllum/l04.jpg'):
        self.__blur_size = blur
        self.__image_path = Util.image_path(image_name)

    def __convolucao(self):
        self.__img = io.imread(self.__image_path)
        self.__img_blurred = filter.gaussian_filter(self.__img, self.__blur_size)
        self.__img_sobel = filter.sobel(rgb2gray(self.__img))

    def run(self):

        self.__convolucao()        

        pyplot.subplot(131)
        pyplot.annotate('Imagem Original', xy=(30, 0), color='black') 
        pyplot.imshow(self.__img, vmin=0, vmax=1)
        
        pyplot.subplot(132)
        pyplot.annotate('Imagem Gaussiana P.B', xy=(30, 0), color='black')
        pyplot.imshow(self.__img_blurred, vmin=0, vmax=1)

        pyplot.subplot(133)
        pyplot.annotate('Imagem Sobel P.A', xy=(30, 0), color='white')
        pyplot.imshow(self.__img_sobel, vmin=0, vmax=1, cmap='gray')

        pyplot.show()

```
# Resultados
<img src="https://cloud.githubusercontent.com/assets/12958486/8243534/367b4c62-15ee-11e5-8aea-305345ab275d.jpg" width="200px" />

##Referências
GONZALEZ, R. C.; WOODS, R. E. Processamento Digital de Imagens. 3º ed. Prentice Hall, 2010.
