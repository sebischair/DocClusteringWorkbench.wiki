Welcome to the DocClusteringWorkbench wiki!

This is the documentation for **developers** working with document clustering models.

## Creating a training pipeline
1. Click on **Create Pipeline** tab
1. Type in the pipeline name
1. Select the library to use, e.g. **Apache Spark**
1. Select clustering algorithm, e.g. **KMeans**
1. Select feature extractor, e.g. **Hashing-TF**
1. Click on **Link Sociocortex workspace** checkbox
1. Select **Amelie** in the drop-down menu
1. Select Types: Check **Task**
1. Select attributes for mining: Check **Summary** and **Description**
1. Click on **Save & Run** button

## Cluster documents
1. Click on **Cluster Documents** tab
1. Select the pipeline
1. Input the text in the text area
1. Click on **Get Cluster Label** button

## Clustering results visualization
* After creating & run the pipeline, the user will be automatically redirected to the visualization page;

or
* Click on **Cluster Visualization** tab and select the pipeline to view

## Example training pipelines
#### Spark KMeans
* Word2Vec: `localhost:9000/spark/kmeans/example1`
* HashingTF: `localhost:9000/spark/kmeans/example2`

#### DL4J KMeans
* Word2Vec: `localhost:9000/dl4j/kmeans/example1`

## Results
Results are stored in `myresources` directory. Two types of results are generated currently.
1. Labeled Data in json format: stored in `/myresources/results/<pipeline-name>`
1. Fitted Model from the pipeline: stored in `/myresources/models/<pipeline-name>`

