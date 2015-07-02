Classificação dos padrões com uma técnica supervisionada vista no curso (MAP, KNN, NMC, SVM)

Avaliação do desempenho através da matriz de confusão (taxa de acerto ou erro)

## Teoria

KNN (K-Nearest Neighbors) é um método não-paramétrico e não linear. Cada amostra define uma região de influência no espaço de características de modo que a superfície de decisão é não-linear (união de arestas da tesselação de Voronoi) [LEVADA,2015].

![voroni](http://www.cs.wustl.edu/~pless/546/lectures/f16_voronoi.jpg)

## Código
```python

from function import data_path
import csv
import random
import math
import operator

class KNN(object):

    def load_data(self, training, test, split):

        with open(data_path(), 'rb') as csvfile:
            lines = csv.reader(csvfile)
            dataset = list(lines)
            for x in range(len(dataset)-1):
                for y in range(4):
                    dataset[x][y] = float(dataset[x][y])

                if random.random() < split:
                    training.append(dataset[x])
                else:
                    test.append(dataset[x])


    def euclidean_distance(self, instance1, instance2, length):
        distance = 0
        for x in range(length):
            distance += pow((instance1[x] - instance2[x]), 2)
        
        return math.sqrt(distance)

    def neighbors(self, trainingSet, testInstance, k):
        distances = []
        length = len(testInstance)-1
        for x in range(len(trainingSet)):
            dist = self.euclidean_distance(testInstance, trainingSet[x], length)
            distances.append((trainingSet[x], dist))
        
        distances.sort(key=operator.itemgetter(1))	
        neighbors = []
        for x in range(k):
            neighbors.append(distances[x][0])

        return neighbors

    def response(self, neighbors):
        classVotes = {}
        for x in range(len(neighbors)):
            response = neighbors[x][-1]
            if response in classVotes:
                classVotes[response] += 1
            else:
			classVotes[response] = 1
       
        sortedVotes = sorted(classVotes.iteritems(), key=operator.itemgetter(1), reverse=True)
        return sortedVotes[0][0]
 
    def accuracy(self, testSet, predictions):
        correct = 0
        for x in range(len(testSet)):
            if testSet[x][-1] == predictions[x]:
			correct += 1
   
        return (correct/float(len(testSet))) * 100.0 
 
    def run(self, k = 3, split = 0.6):

        training_set = []
        test_set = []

        self.load_data(training_set, test_set, split)

        knn=[]

        print 'Classificação: '
        for x in range(len(test_set)):

            neighbors = self.neighbors(training_set, test_set[x], k)
            result = self.response(neighbors)

            knn.append(result)
            
            
            test = test_set[x][-1];
            print('[Classificado=' + str(result) + ', Classe=' + test + ']')

        accuracy = self.accuracy(test_set, knn)
        print '\n\n'
        print 'Total imagens para treinamento: ' + str(len(training_set))
        print 'Total imagens para teste: ' + str(len(test_set))
        print 'Taxa de Acerto: ' + "{:.2f}".format(accuracy) + '%'
             

# Run Code
if __name__ == '__main__':
    KNN().run(k=3, split=0.7)
```

O método **load_data()** recupera as informações das imagens para treinamento e teste. O parâmetro **split** é utilizado para efetuar a seleção aleátoria das imagens para treinamento e teste.



## Resultado

Após extrair as características das folhas os resultados obtidos são:

Para o k=3 e split=0.7

Pode-se observar abaixo como foi classificado as imagens e as suas respectivas classes. 
Neste exemplo a taxa de acerto é de 67.86%. 
```
Classificação: 
[Classificado=circinatum, Classe=circinatum]
[Classificado=circinatum, Classe=circinatum]
[Classificado=kelloggii, Classe=circinatum]
[Classificado=circinatum, Classe=circinatum]
[Classificado=circinatum, Classe=circinatum]
[Classificado=kelloggii, Classe=circinatum]
[Classificado=circinatum, Classe=circinatum]
[Classificado=kelloggii, Classe=circinatum]
[Classificado=circinatum, Classe=circinatum]
[Classificado=circinatum, Classe=circinatum]
[Classificado=kelloggii, Classe=circinatum]
[Classificado=kelloggii, Classe=circinatum]
[Classificado=circinatum, Classe=circinatum]
[Classificado=kelloggii, Classe=kelloggii]
[Classificado=circinatum, Classe=kelloggii]
[Classificado=kelloggii, Classe=kelloggii]
[Classificado=kelloggii, Classe=kelloggii]
[Classificado=kelloggii, Classe=kelloggii]
[Classificado=circinatum, Classe=kelloggii]
[Classificado=negundo, Classe=negundo]
[Classificado=negundo, Classe=negundo]
[Classificado=kelloggii, Classe=negundo]
[Classificado=negundo, Classe=negundo]
[Classificado=negundo, Classe=negundo]
[Classificado=kelloggii, Classe=negundo]
[Classificado=negundo, Classe=negundo]
[Classificado=negundo, Classe=negundo]
[Classificado=negundo, Classe=negundo]



Total imagens para treinamento: 85
Total imagens para teste: 28
Taxa de Acerto: 67.86%
```

Outras execuções (Omitindo a lista de acertos e erros)

```
Total imagens para treinamento: 88
Total imagens para teste: 25
Taxa de Acerto: 72.00%
```
```
Total imagens para treinamento: 82
Total imagens para teste: 31
Taxa de Acerto: 54.84%
```
```
Total imagens para treinamento: 81
Total imagens para teste: 32
Taxa de Acerto: 62.50%
```

A taxa de acerto varia de acordo com as imagens selecionadas para o treinamento assim como as imagens utilizada para os testes. Os exemplos demonstrados foram executados com as classes **circinatum**, **kelloggii** e **negundo**.


## Referências
LEVADA, Alexandre; Notas de Aula - Fundamentos de Visão Computacional. 2015.