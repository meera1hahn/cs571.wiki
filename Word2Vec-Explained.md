In the Word2Vec class

- int negative_size = 5; defines that there are 5 samples to be pulled during negative sampling
- in train() the optimizer chooses to do either negative sampling or hierarchical softmax, this decision is based of configuration
- if the optimizer chooses to negative sampling it passes the entire vocal, the sigmoid activation function, the dimensional size of each vector and the predefined number of negative samples to choose to the Negative Sample Class
- first it makes an array large enough to store all the words in the vocab for each of the negative samples (vocab size * negative sample size * 10), this will be used to choose the negative samples from 
- for every word in the vocab it computes (word ^ .75)/Sum(all words) this computation will define the ratio of number of the that word to put in the array to the size of the array
-then it populates the array

- ----

- **When bag of words is called**: learnBagOfWords() for negative sampling
- It learns that the true word has a probability of 1
- Then it randomly selects negative_size (in this case  5) random integers which will be the index of the random negative sample
    - it checks that random sample was not equal to the true word by checking the index of the true word, in other words making sure it is a truly negative sample
    - then places all the negative samples in a set
    - then iterates over the set to learn that these words have a probability of 0
- To learn that the negative samples should have a probability of 0 and the true word should have a probability of 1, the algorithm calculates the score and the gradient and then updates the weight vector so that the gradient is pushed to 0 thus minimizing the loss

- -----

- **When skip gram is called**: learnSkipGram() for negative sampling
- The word2vec class implements skip gram with negative sampling by breaking the output layer into the chunks for each context word predicted
- By for looping over each of the gold standard words in the context window the algorithm then does the negative sampling in the same way as as the for bag of words except this time for each chuck of the output layer that it associated with the gold standard context word