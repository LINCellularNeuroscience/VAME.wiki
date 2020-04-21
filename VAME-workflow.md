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
### Step 1: `vame.init_new_project()`
VAME starts by initializing  a new project. This will create your a folder with your project name + the current date. Within this folder four subfolder gets created and a _config.yaml_ file. 

`config = vame.init_new_project(project='Your-VAME-Project', videos=['/directory/to/your/video-1','/directory/to/your/video-2','...'], working_directory='/YOUR/WORKING/DIRECTORY/', videotype='.mp4')`

Once you created your project you can easily find your your config file by specifying the path to it
`config = '/YOUR/WORKING/DIRECTORY/Your-VAME-Project-Apr30-2020/config.yaml'`

The _config.yaml_ file is essential for your VAME project as you can set all the necessary parameter in here. 
***
### Step 2: vame.rnn_model()

***
### Step 3: vame.evaluate_model()

***
### Step 4: vame.behavior_segmentation()

***
### Step 5: vame.behavior_quantification()
