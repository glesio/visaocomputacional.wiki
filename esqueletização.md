Esqueletização (Medial Axis Transform) das formas (extrair esqueleto das imagens)


#Teoria
**Esqueletização:** Consiste em extrair o eixo médio/medial da forma. Trata-se de um processo importante e muito utilizado pois é uma simplificação do objeto através de uma representação hierárquica [LEVADA,2015].
Os esqueletos possuem várias aplicações na área de processamento de imagens, tais como: agrupamento, segmentação, descrição de formas, inspeção, etc.


#Código

```python
from function import image_path
import skimage.filter  
import skimage.morphology  
import numpy as np  
from skimage import io
import matplotlib.pyplot as plt


class Esqueletizacao(object):
    
    def __init__(self, image_name = 'macrophyllum/l04.jpg'):
        self.img_path = image_path(image_name)   

    def __transform(self):
        img = io.imread(self.img_path, True)
        otsu = skimage.filter.threshold_otsu(img)  
        img = img < otsu # Threshold the image  

        self.__img_medial_axis = skimage.morphology.medial_axis(img)
    
    def run(self):    
        self.__transform()
        
        plt.annotate('Tamanho do array do contorno: ' + str(np.sum(self.__img_medial_axis)), xy=(10, 40), color='white') 
        plt.imshow(self.__img_medial_axis, interpolation='nearest', cmap = 'gray')
        plt.show()

# Run Code
if __name__ == '__main__':
    Esqueletizacao().run()
```
A função transform binariza a imagem e a função skimage.morphology.medial_axis(img) realiza a esqueletização da imagem, através da identificação dos pontos que compõem o esqueleto.

```python
img = img < otsu # Threshold the image  
self.__img_medial_axis = skimage.morphology.medial_axis(img)
```

#Resultados

Os resultados mostram os pontos que compõem o esqueleto, bem como o número de pixels deste esqueleto, que pode ser usado como uma característica útil em classificações.

<img src="https://cloud.githubusercontent.com/assets/12958486/8432493/dab9ed52-1f16-11e5-86f0-a5005dd9c6b2.jpg" width="600px" />

Número de pixels do esqueleto: 3404


#Referências
LEVADA, Alexandre; Notas de Aula - Fundamentos de Visão Computacional. 2015.