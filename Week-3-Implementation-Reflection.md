Cam:

During week 3, I deeply explored deep learning and how our AI model will be set up. We came to the conclusion that we will be using PyTorch to create the AI and we will implement a [Modified(leaky) ReLU](https://pytorch.org/docs/stable/generated/torch.nn.LeakyReLU.html) algorithm because it is one of the most efficient activation functions in terms of required computing power because only about 50% of the artificial neurons fire. A normal ReLU function has a gradient of 0 (when the x value or input is <= 0) which means that during back propagation of neural layers, the weights of the input do not get adjusted during descent. However, with the leaky ReLU function, the gradient is never zero which means that all of the neurons remain active.

[ReLU vs. Leaky ReLU Activation Function](https://youtube.com/clip/Ugkx0sHzCE1mUTPyuB_42X85GFIEiI4dksOh)

From the information learned in the research that I conducted this week, we have developed a version 0.1 prototype that we will use to create our first working prototype in week 4.

[Leaky ReLU](https://paperswithcode.com/method/leaky-relu)

Sam:

This week, I spent time working through a "Pytorch in a Day" online lesson from Daniel Bourke along with supplementary theory videos where needed. This tutorial is code oriented and is really giving me a great baseline for understanding how to actually code Ai in Pytorch. My aim with this is to supplement Cam's deep dive into theory with code that can achieve everything he has spent time learning. Since this project is so big, I figured we could not individually just learn everything needed; I broke down my part into a dive into the language library itself. This has left me with many questions about the theory behind my code, but I feel that Cam's knowledge will balance out any confusion we run into, and vice versa. 

Project notes from this week:

Note Doc
https://docs.google.com/document/d/19H92ZCM-CFy-sBSZDfoBPVHS8HZei0sU8QHyQJuFkvY/edit?usp=sharing

Notebook
https://colab.research.google.com/drive/1_3ifnCRzljW6CrhbUOkJ9e85hxv4VoMq?usp=sharing