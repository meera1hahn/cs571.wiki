I experimented with using different learning algorithms. 
I tried adagrad mini batch, adadelta mini batch and average perceptron.
I set the feature cutoff to 9 and set the label cutoff to 6.
From the results below you can see that the adadelta mini batch preformed the best. 


**Results:**


_ADAGRAD_

Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.01, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 120176

final score: 96.99


_ADADELTA_

Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 120176

final score: 97.15

_AVERAGE PERCEPTRON_

Training: 0

Perceptron: average = true, learning rate = 0.01, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 120176

 final score: 96.89