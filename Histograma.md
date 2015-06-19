Geração do histograma das imagens e binarização com o algoritmo de Otsu

# Teoria

* **Binarização de Imagem:** Consiste em transformar uma imagem onde os pixels somente podem ser pretos ou brancos. Uma imagem em escala de cinza pode ter pixels que variam ente [0-255]. Para binzarizar uma imagem é preciso calcular o _limiar_ ( Pixels acima do limiar recebem o valor (1 - branco) e pixels abaixo do limiar recebem o valor (0 - preto). Esse processo é muito utilizado para separar uma região de interesse do fundo da imagem. O principal algoritmo para encontrar o limiar é o algoritmo de Otsu:  A ideia é aproximar o histograma de uma imagem por duas funções Gaussianas e escolher o limiar de forma a minimizar a variância intra-classe.  


* **Histograma:** 

#Código

#Resultados
<img src="https://cloud.githubusercontent.com/assets/12958486/8255850/52cbdc16-1679-11e5-9f6c-796683a21d7c.jpg" width="800px" />
##Referências