**Partner:** [Reid Kilgore](https://github.com/ARKilgore/cs571)

**To run:**

* Use the config file provided in this repository called config_dep_train.xml 
* Run with this [dataset](http://mathcs.emory.edu/~choi/courses/cs571/dat/wsj-dep.tgz)
* Run with feature template 1 (when running include the argument '-f 1')
* Use the model file in this repository

Clone our repo and set up maven with:  
```
export MAVEN_OPTS:"-Xmx20g -XX:+UseConcMark
mvn compile
```  
and then run DEPTrain.java with
```
mvn exec:java -Dexec.mainClass="edu.emory.mathcs.nlp.bin.DEPTrain" -Dexec.args="-c /PATH/TO/DIRECTORY/src/main/resources/configuration/config_train_dep.xml -t /PATH/TO/TRAIN/DATA -d /PATH/TO/DEV/DATA -te dep -de dep -f 1"
```  


**Main Changed Classes:**

* config_train_dep.xml & config_train_dep_ffnn.xml
* DEPFeatureTemplate1 & DEPFeature Template
* DEPState & NLPState
* NLPTrain
* DEPFFNNTrain
* FeedForwardNeuralNetTrain
* StringModel
* NLPComponent
* NLPConfig
* DEPArc
* MultinomialWeightVector
* WeightVector
* DEPStatePrediction
* DEPParser
* Field
