**Partner:** [Reid Kilgore](https://github.com/ARKilgore/cs571)

**To run:**

* Use the config file provided in this repository called config_ner_train.xml 
* Run with this [dataset](http://mathcs.emory.edu/~choi/courses/cs571/dat/wsj-dep.tgz)
* Run with feature template 1 (when running include the argument '-f 1')

Clone our repo and set up maven with:  
```
export MAVEN_OPTS:"-Xmx20g -XX:+UseConcMark
mvn compile
```  
Then change the cong fig file so that it /PATH/TO/BrownClusters/ is set correctly

Then run NERTrain.java with
```
mvn exec:java -Dexec.mainClass="edu.emory.mathcs.nlp.bin.DEPTrain" -Dexec.args="-c /PATH/TO/DIRECTORY/src/main/resources/configuration/config_train_dep.xml -t /PATH/TO/TRAIN/DATA -d /PATH/TO/DEV/DATA -te dep -de dep -f 1"

mvn exec:java -Dexec.mainClass="edu.emory.mathcs.nlp.bin.NERTrain" -Dexec.args="-c /PATH/TO/DIRECTORY/src/main/resources/configuration/config_train_ner.xml -t /PATH/TO/DIRECTORY/eng.trn.bilou -d /PATH/TO/DIRECTORY/eng.tst.bilou -te bilou -de bilou"
```  
