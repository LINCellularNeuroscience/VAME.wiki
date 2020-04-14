## Workflow
![workflow](https://github.com/LINCellularNeuroscience/VAME/blob/master/Images/workflow.png)

The VAME workflow consists of 5 Steps. In this page we will walk you through all of them.

To start a VAME project you need to have your behavior and pose estimation data ready. In this beta version
of VAME it is required that your pose estimation data is a priori egocentrically aligned which means
that your postural (x,y)-coordinate move within the egocentric coordinates of the animal and not through the
global coordinate space which the animal is exploring (Open-Field case). If you are using a restrained setup
like a treadmill where your animals are headfixed your postural coordinates a implicitly egocentric.
Once you have your data ready you can begin your journey. 

***
### Step 1: vame.init_new_project()
VAME starts like most frameworks by initializing  a new project. 

***
### Step 2: vame.rnn_model()

***
### Step 3: vame.evaluate_model()

***
### Step 4: vame.behavior_segmentation()

***
### Step 5: vame.behavior_quantification()
