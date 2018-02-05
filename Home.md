# Documentazione

Le funzioni implementate sono:

## sampleDistance(g::AbstractGraph, precision::Int64)
La funzione prende come argomento un grafo connesso e un numero intero usato per calcolare la grandezza del sample size.

## triangleCountingDegree(g::AbstractGraph)
La funzione prende come argomento un grafo connesso e conta il numero totale dei triangoli basandosi sul metodo dei gradi (http://theory.stanford.edu/~tim/s14/l/l1.pdf).

Per ogni vertice si controlla  i suoi vicini. Se il grado di altri due nodi è più alto del nodo preso in considerazione si controlla anche se c'è un edge che li collega delegando così il conteggio ai vertici con grado più basso.

In una nota dell'articolo di specifica: "Ties between vertices with equal degree are broken in some consistent way, for example alphabetically by the “name” of a vertex.". Per questo motivo si è scelto di rompere i legami dei vertici con grado uguale controllando l'etichetta del vertice e basandosi sull'ordine numerico.

### Esempio:

![Grafo con due triangoli](https://github.com/mameli/SuperFastGraphs/blob/master/exampleImgs/triangles.png)

Il nodo che conterà il triangolo formato dai vertici (1,2,3), è 2 perché è il nodo con il grado più basso dei tre.

Per il triangolo formato da (1,4,5) si deve scegliere un vertice tra 4 e 5 (1 viene subito escluso perché ha grado maggiore). Il vertice 4 e il vertice 5 hanno lo stesso grado e quindi la funzione basa il conteggio sull'ordine numerico e sceglie 4.