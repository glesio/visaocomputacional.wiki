Geração do histograma das imagens e binarização com o algoritmo de Otsu

# Teoria

* **Binarização de Imagem:** Consiste em transformar uma imagem onde os pixels somente podem ser pretos ou brancos. Uma imagem em escala de cinza pode ter pixels que variam ente [0-255]. Para binzarizar uma imagem é preciso calcular o _limiar_ ( Pixels acima do limiar recebem o valor (1 - branco) e pixels abaixo do limiar recebem o valor (0 - preto). Esse processo é muito utilizado para separar uma região de interesse do fundo da imagem. O principal algoritmo para encontrar o limiar é o algoritmo de Otsu:  A ideia é aproximar o histograma de uma imagem por duas funções Gaussianas e escolher o limiar de forma a minimizar a variância intra-classe.  


* **Histograma:** É a distribuição de níveis de cinza de uma imagem. Geralmente essa distribuição é apresentada em forma de gráfico. Segundo [Woods e Gonzales, 2010], histogramas são fáceis de serem calculados utilizando-se um aplicativo computacional, e eles também podem ser calculados em implementações econômicas de hardware, sendo, dessa forma, uma ferramenta popular para o processamento de imagens em tempo real.

#Código
```python
from function import image_path
from matplotlib import pyplot
from skimage import io
from skimage import filter
from skimage import exposure

class Otsu(object):

    def __init__(self, image_name = 'macrophyllum/l04.jpg'):
        self.__img_path = image_path(image_name)   

    def __transform(self):
        self.__img = io.imread(self.__img_path)
        self.__img_gray = io.imread(self.__img_path, True)

        self.__otsu = filter.threshold_otsu(self.__img_gray)

        self.__img_gray = self.__img_gray < self.__otsu

        # buscar função otsu  ou gerar nova imagem com for {0,1}
        self.__hist, self.__bins_center = exposure.histogram(self.__img_gray) # img < val | im

    def run(self):    

        self.__transform()        

        pyplot.figure(figsize=(9, 4))

        pyplot.subplot(131)
        pyplot.imshow(self.__img, cmap='gray', interpolation='nearest')
        pyplot.axis('off')

        pyplot.subplot(132)
        pyplot.imshow(self.__img_gray, cmap='gray', interpolation='nearest')
        pyplot.axis('off')

        pyplot.subplot(133)
        pyplot.plot(self.__bins_center, self.__hist, lw=2)
        pyplot.axvline(self.__otsu, color='k', ls='--')

        pyplot.show()
        

# Run Code
if __name__ == '__main__':
    Otsu().run()
```
A função Transform (i)carrega a imagem, (ii) transforma em escala de cinza, (iii) calcula o limiar na variável otsu, (iv) cria a imagem binarizada na variável img_gray (v) Os dados do histograma e limiar são armazenados nas variáveis hist e bins_center.

```python
        self.__img = io.imread(self.__img_path)
        self.__img_gray = io.imread(self.__img_path, True)
        self.__otsu = filter.threshold_otsu(self.__img_gray)
        self.__img_gray = self.__img_gray < self.__otsu
        # buscar função otsu  ou gerar nova imagem com for {0,1}
        self.__hist, self.__bins_center = exposure.histogram(self.__img_gray) # img < val | im
```


#Resultados
Os resultados mostram a imagem original, seguida pela imagem binarizada e por fim o histograma da imagem binarizada. Como é possível observar, a imagem binarizada contém pouco mais de 800.000 pixels pretos (0) e pouco mais de 200.000 pixels brancos (1).

<img src="https://cloud.githubusercontent.com/assets/12958486/8255850/52cbdc16-1679-11e5-9f6c-796683a21d7c.jpg" width="800px" />
##Referências
GONZALEZ, R. C.; WOODS, R. E. Processamento Digital de Imagens. 3º ed. Prentice Hall, 2010.