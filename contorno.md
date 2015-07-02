Extração paramétrica do contorno das imagens (capturar a forma dos objetos): algoritmo do "ceguinho"

#Teoria
**Extração paramétrica do contorno** consiste em identificar os pontos que compõem as bordas de um objeto. Bordas são regiões onde a diferença de intensidade entre pixels vizinhos é alta. Segundo [LEVADA, 2015], a extração paramétrica de contorno serve para obter a curva parametrizada por comprimento de arco (vetores x(t) e y(t) que definem o contorno).


#Código
```python
from function import image_path
from skimage import io
import numpy as np
from matplotlib import pyplot
import math
from skimage import filter
from skimage import measure


class Contorno(object):
    
    def __init__(self, image_name = 'macrophyllum/l04.jpg'):
        self.__img_path = image_path(image_name)   

    def __transform(self):
        self.__img_gray = io.imread(self.__img_path, True)

        self.__otsu = filter.threshold_otsu(self.__img_gray) #Aplicar otsu para binarizar a imagem
        self.__img_gray = self.__img_gray < self.__otsu

        # Find contours at a constant value of 0.5
        self.__contours = measure.find_contours(self.__img_gray, 0.5)

        self.__arclen = 0.0
        for n, contour in enumerate(self.__contours):
            arclenTemp=0.0
            for indice, valor in enumerate(contour):
               if indice > 0:
                    d1 = math.fabs(round(valor[0]) - round(contour[indice-1,0]))
                    d2 = math.fabs(round(valor[1]) - round(contour[indice-1,1]))
                    if d1+d2>1.0:
                        arclenTemp+=math.sqrt(2)
                    elif d1+d2 == 1:
                        arclenTemp+=1

            if arclenTemp > self.__arclen:
                self.__arclen = arclenTemp
                self.__bestn = n
        #self.__bestn = 0
        print self.__contours[0]
    def run(self):

        self.__transform()
        

        #print "\nExtração Paramétrica do contorno"
        #print self.__contours[contorno['bestn']]

        pyplot.annotate('Tamanho do array do contorno: ' + str(np.shape(self.__contours[self.__bestn])[0]), xy=(0, -150)) 
        pyplot.annotate('Comprimento de Arco: ' + str(self.__arclen), xy=(0, -100))
        pyplot.annotate('Area: ' + str(np.sum(self.__img_gray)), xy=(0, -50))

        pyplot.imshow(self.__img_gray, interpolation='nearest', cmap=pyplot.cm.gray)

        for contour in self.__contours:
            pyplot.plot(contour[:, 1], contour[:, 0], linewidth=2)

        pyplot.axis('off')
        pyplot.show()


# Run Code
if __name__ == '__main__':     
     Contorno().run()
```
A função transform binariza a imagem de forma a facilitar a identificação das bordas. Em seguida a função measure.find_contours retorna as coordenadas do contorno onde as diferenças de intensidades forem maior que 0.5. Essa função retorna vários arrays, portanto o restante da função transform calcula o array que melhor descreve o contorno, bem como o valor do comprimento de arco ao longo desse contorno. 

#Resultados
Os resultados mostram a plotagem dos pontos extraídos do contorno em azul. Logo abaixo da imagem é possível verificar alguns pontos extraídos do contorno (O Spyder não plota todos os pontos extraídos, mas eles foram armazenados) e informações como tamanho do array, comprimento de arco e perímetro.

<img src="https://cloud.githubusercontent.com/assets/12958486/8431830/7a7aa4d0-1f12-11e5-8b07-a099e2371acf.jpg" width="600px" />

Extração Paramétrica do contorno:
[[ 943.5  475. ]
 [ 943.5  474. ]
 [ 943.5  473. ]
 ..., 
 [ 942.5  476. ]
 [ 943.   475.5]
 [ 943.5  475. ]]
[[943 475]
 [943 474]
 [943 473]
 ..., 
 [942 476]
 [943 475]
 [943 475]]
(4421, 2)
943

Tamanho do array do contorno
(4421, 2)

Comprimento de Arco = Perímetro
4042.16774773

Area
224087

#Referências
LEVADA, Alexandre; Notas de Aula - Fundamentos de Visão Computacional. 2015.