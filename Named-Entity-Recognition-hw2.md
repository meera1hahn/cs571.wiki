**Partner:** [Reid Kilgore](https://github.com/ARKilgore/cs571)

**To run:**
* Clone our [Emory NLP repository](https://github.com/meera1hahn/emorynlp)
* Use the config file provided in that repository called config_ner_train.xml 
* Download the benchmark [dataset](http://mathcs.emory.edu/~choi/courses/cs571/dat/ner.tgz) and [brown clusters](http://mathcs.emory.edu/~choi/courses/cs571/dat/brown-rcv1.clean.tokenized-CoNLL03.txt-c1000-freq1.txt.xz).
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


## Data Format

```
Only      only      RB   _  O
France    france    NNP  _  U-LOC
and       and       CC   _  O
Britain   britain   NNP  _  U-LOC
backed    back      VBD  _  O
Fischler  fischler  NNP  _  U-PER
's        's        POS  _  O
proposal  proposal  NN   _  O
.         .         .    _  O
```

Each column represents:

* `0`: word-form.	
* `1`: lemma (predicted).
* `2`: POS tag (predicted).
* `3`: extra features (blank).
* `4`: named entity recognition (gold).
