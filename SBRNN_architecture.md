## Neural Network Sequence Detector





### Understanding of the SBRNN architecture



For the understanding let us consider the transmission of a binary sequence S = (0,1).



The transmitted symbols consists of bits 0s and 1s, which are distorted by the channel due to multiple factors. This includes inter-symbol interference as well.



The receiver receives each piece of data as an input vector ‘yk’. This input vector can consist of the entire waveform or the values of characteristic parameters (pre-processed vector). That depends on our trade-off between the quality of input for the neural network and the computational complexity.



The neural network detector has its input as a sequence of received signals [y1, y2, y3, y4…..yK].



The next stage is passing a window of input sequence through a BRNN (Bi-directional RNN). The reason we are using a bi-directional RNN is to include the past as well as future context. The BRNN includes two RNNs which go through the window in a forward and backward manner respectively. This provides us with both the contexts, (past->future) as well as (future->past).





For every position present in the window, the BRNN provides a Probability Mass function (PMF). For our case, this can look like [0.2, 0.8], which means that the symbol has 20% chance of being a 0 and 80% chance of being a 1.



Since we are covering the input sequence with a sliding window, the windows overlap and each symbol appears multiple times as the input to the BRNN. An average of the predicted PMFs for a particular symbol is calculated. This adds to our efficiency in a way.



For the training phase, we have the true input symbols and predicted PMFs. These two things are used for calculating the loss function, which in our case is the cross-entropy loss function. Changes in the parameters of the neural network detector are made, to minimize the value of this loss function. After enough training, our detector knows how to map noisy inputs to clean symbols.



After training, in real time use, the predicted PMFs undergo argmax function to provide the decision symbol. This is how the final sequence is detected.



















### Technical understanding of the architecture



The received signals at each symbol interval are provided by the receiver as Y = [y1, y2, y3, y4….yK]. Each yi can be a raw sampled waveform or a feature vector which contains characteristic information sufficient for training process.



### Next we have our neural network detector

A window of length L is slid over our input sequence. Every window is passed as an input to the neural network.

We utilize a BRNN for getting a complete context (past as well as future). BRNN consists of two RNNs which traverse through the window in a forward and backward direction. The forward RNN provides past context and backward RNN provides future context. The hidden state at every position in the window is equal to the concatenation of the forward and backward RNN hidden states.



These hidden states are passed through a fully connected dense layer with softmax activation which provides us the predicted PMF (Probability Mass Function).





Due to our sliding mechanism, every symbol xk occurs multiple times in different windows, which leads to the generation of multiple PMFs for the same symbol. These PMFs can be averaged to obtain an efficient prediction.





Based on the predicted PMFs, we apply the argmax function for our decision symbol.



This provides us with a sequence which represents the recovered message.



### The training process is as follows

The training dataset includes transmitted sequences X and the received signals Y. These are paired as (Y,X).

### We utilize a cross entropy loss function which is calculated using the true symbols xk and predicted PMFs. The true symbols are converted into one-hot encoded vectors and the loss is calculated as follows



For optimization, we use gradient descent to update the neural network weights (RNN cells, Dense layer, Bias term) iteratively.

Once the detector has been trained, it learns the channel distortion and can detect transmitted symbols reliably.



### Mathematical Understanding of the architecture



Let us understand the mathematical aspect of this architecture.

### Let us consider a binary sequence

Alphabet: S = {0,1}, therefore m = 2

Channel has inter-symbol interference =>

One-hot representation  =>



### Let us consider a transmitted and received sequence example

Transmitted =>

Received =>



The neural network estimates the probability of each possible symbol and each position. These logits are estimated using the softmax function.







Now, for our sliding window, let us consider a window of size L =3. Because the windows overlaps, the symbols appear multiple times in different windows. The final probability of each symbol is the average of all its window-level predictions.





### A numerical example for the above step is as follows



Now, the following represents our averaging



That provides us with a decoded sequence =>



For training our network, we utilize the true symbols and final predicted PMFs. We use the one-hot-encoded vector of our true symbols and compute the cross entropy loss.





This loss is minimized by using gradient descent optimization techniques like Adam Optimizer.









