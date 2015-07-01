Reconstrução não linear de objetos através da Transformada Distância e do esqueleto

#Teoria
**Reconstrução:** A ideia é reconstruir objetos a partir do esqueleto e da transformada da distância. Para cada ponto do esqueleto desenha-se um círculo cujo raio é dado pela transformada da distância. A união dos círculos retorna uma forma muito próxima do objeto original [LEVADA,2015].
  * Para pontos do esqueleto próximos da borda, os círculos serão pequenos.
  * Já em pontos mais “para dentro” do esqueleto, a tendência é que os círculos aumentem.

#Código
```python
from function import image_path

from matplotlib import pyplot
from skimage import filter
from skimage import morphology
from skimage import io
from skimage.draw import circle_perimeter_aa

class Reconstrucao(object):

    def __init__(self, image_name = 'macrophyllum/l04.jpg'):
        self.__img_path = image_path(image_name)   

    def __transform(self):
        img_gray = io.imread(self.__img_path, True)
        
        thresh = filter.threshold_otsu(img_gray)
        data = img_gray < thresh
        s1, self.__distancia = morphology.medial_axis(data, return_distance=True)
        self.__s2 = s1

        for i in range(len(s1)):
            for j in range(len(s1)):
                if (s1[i,j] <> False): #Percorre o esqueleto da imagem
                    x, y,val = circle_perimeter_aa(i, j, int(self.__distancia[i,j]))

                    #desenha um circulo ao redor do pixel do esqueleto
                    #i,j coordenadas do centro  -- int(distance[i,j]=raio do circulo)
                    #x,y = índices dos pixels  ---- val = intensidade

                    #Define quais circulos devem ficar de acordo com o raio
                    if (int(self.__distancia[i,j]) > 0):
                        self.__s2[x, y] = True
                    else:
                        self.__s2[x, y] = False
                else:
                    self.__s2[i, j] = False        


    def run(self):
        self.__transform()

        fig, axes = pyplot.subplots(ncols=2)
        axes[0].imshow(self.__distancia, cmap=pyplot.cm.gray,interpolation='nearest')
        axes[1].imshow(self.__s2, cmap=pyplot.cm.gray,interpolation='nearest')
        
        pyplot.show()


# Run Code
if __name__ == '__main__':
    Reconstrucao().run()

```
O código fonte mostra que depois que a imagem é lida é preciso binarizá-la e em seguida extrair o esqueleto através da função medial_axis. Perceba que o parâmetro return_distance=True retorna a transformada da distância para a variável distancia. Como tenho o esqueleto na variável s1 e a transformada da distância na variável distancia, basta desenhar os círculos em volta dos pixels do esqueleto com raio = distancia. Para definir quais circulos devo considerar,  uma condição limita o tamanho dos circulos:  
```python
 if (int(self.__distancia[i,j]) > 0):
```
Dessa forma, o programa irá considerar círculos de raio pequenos, o que dá maior precisão, pois segundo [LEVADA,2015] para T muito alto, aproximação muito grosseira: poucos pontos no esqueleto → figura tenderá a
uma bola. Para T próximo de 0, precisão maior na reconstrução.

#Resultados
A Figura abaixo mostra o esqueleto da imagem e ao lado a reconstrução realizada a partir do esqueleto e da transformada da distância.

<img src="https://cloud.githubusercontent.com/assets/12958486/8438825/aa79eb6a-1f3e-11e5-97fa-19391f6770b2.jpg" width="600px" />

#Referências
LEVADA, Alexandre; Notas de Aula - Fundamentos de Visão Computacional. 2015.