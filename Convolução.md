Leitura e filtragem de imagens por convolução (com máscaras de filtros passa baixas para borramento e passa altas para detectar bordas no domínio do espaço)

# Teoria
**Convolução** é o processo de mover uma máscara (filtro rotacionado em 180º) pela imagem e calcular a soma dos produtos em cada posição. Considerando que uma imagem é uma matriz de números e um filtro é uma sequência de números: A convolução de um filtro por uma imagem significa efetuar cálculos matemáticos entre os dois elementos citados de forma a gerar uma nova imagem.

**Filtro Passa-Baixa:** Filtros de suavização utilizados para borramento e redução de ruído. O borramento é aplicado em tarefas de pré-processamento, como remoção de pequenos detalhes da imagem antes da extração de objetos e conexão de pequenas descontinuidades em linhas ou curvas [GONZALEZ e WOODS,2010].

Exemplo de Filtros Passa-Baixa: 
  1. Filtros da Média
  2. Filtro Gaussiano: Criado a partir do triângulo de Pascal. Seus pesos referem-se a probabilidades de uma normal [LEVADA,2015].


**Filtro Passa-Alta:** O objetivo do filtro passa-alta é salientar transições de intensidade para o aumento da nitidez de uma imagem. A utilização desse filtro em imagens são variadas e incluem aplicações como impressão eletrônica, imagens médicas, inspeção industrial e navegação autônoma em sistemas militares [GONZALEZ e WOODS,2010]. 

Exemplo de Filtros Passa-Alta:
 1. Filtro Laplaciano
 2. Filtro de Sobel:  O filtro Sobel calcula o gradiente da intensidade da imagem em cada ponto, dando a direção da maior variação de claro para escuro e a quantidade de variação nessa direcção. Com isto consegue-se estimar a presença de uma transição claro-escuro e qual a orientação. Como as variações claro-escuro intensas correspondem a fronteiras bem definidas entre objectos, consegue-se fazer a detecção de contornos [WIKIPEDIA, 2013].
 
  

# Código

```python

from function import image_path
from skimage import filter
from skimage import io
from skimage.color import rgb2gray
from matplotlib import pyplot

class Convolucao(object):

    def __init__(self, blur = 8, image_name = 'macrophyllum/l04.jpg'):
        self.__blur = blur
        self.__img_path = image_path(image_name)

    def __transform(self):
        self.__img = io.imread(self.__img_path)
        self.__img_gaussian = filter.gaussian_filter(self.__img, self.__blur)
        self.__img_sobel = filter.sobel(rgb2gray(self.__img))

    def run(self):

        self.__transform()

        pyplot.subplot(131)
        pyplot.annotate('Imagem Original', xy=(10, 0), color='black') 
        pyplot.imshow(self.__img, vmin=0, vmax=1)

        pyplot.subplot(132)
        pyplot.annotate('Imagem Gaussiana P.B', xy=(10, 0), color='black')
        pyplot.imshow(self.__img_gaussian, vmin=0, vmax=1)

        pyplot.subplot(133)
        pyplot.annotate('Imagem Sobel P.A', xy=(10, 0), color='white')
        pyplot.imshow(self.__img_sobel, vmin=0, vmax=1, cmap='gray')

        pyplot.show()


# Run Code
if __name__ == '__main__':     
    Convolucao().run()
```
A linha de código abaixo define os valores de variáveis que serão utilizadas ao longo do programa:

Nível de Borramento = 8

Endereço da imagem que será processada: macrophyllum/l04.jpg
```python
def __init__(self, blur = 8, image_name = 'macrophyllum/l04.jpg'):
```

A função Transform:

(i) Faz a leitura da imagem na variável img, (ii)Aplica o filtro gaussiano na imagem e (iii) Detecta as bordas com o filtro sobel.
```python
def __transform(self):
        self.__img = io.imread(self.__img_path)
        self.__img_gaussian = filter.gaussian_filter(self.__img, self.__blur)
        self.__img_sobel = filter.sobel(rgb2gray(self.__img))
```
A função run executa a transformação e mostra os resultados na tela.


##Função Image_Path
A função image_path serve para automatizar a busca por imagens que serão processadas. Com essa função, as imagens armazenadas na pasta "images" serão acessadas e no código principal acrescenta-se o restante do caminho. Salve este código como function.py e basta chamar a biblioteca com a linha 
(i) from function import image_path


```python
import os 
def image_path(image_name = ''):    
    return os.path.realpath(os.path.join(os.path.dirname(os.path.realpath(__file__)), '..', 'images', image_name))
```

# Resultados
Os resultados mostram a imagem original, seguida pela imagem borrada com o filtro gaussiano e por fim a detecção de bordas realizada com o filtro de sobel.
<img src="https://cloud.githubusercontent.com/assets/12958486/8254522/8f69338a-166f-11e5-8b10-3c89a23e87e7.jpg" width="800px" />


##Referências
GONZALEZ, R. C.; WOODS, R. E. Processamento Digital de Imagens. 3º ed. Prentice Hall, 2010.

WIKIPEDIA - Filtro Sobel. Disponível em: https://pt.wikipedia.org/wiki/Filtro_Sobel. 2013.

LEVADA, Alexandre; Notas de Aula - Fundamentos de Visão Computacional. 2015.
