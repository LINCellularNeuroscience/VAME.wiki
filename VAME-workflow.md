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

Within your project you find a subfolder called _data_ where every video is listed as a folder. Here, you can put your egocentrically aligned pose estimation file for every video. Please make sure its named correctly, i.e. videoname + -PE-seq.npy. Afterwards, you can call the function `vame.create_trainset(config)` which will take your data and creates the trainingset for the recurrent neural network in _"/Your-VAME-Project-Apr30-2020/data/train/..."_
***
### Step 2: `vame.rnn_model()`
With your new project and your pose estimation data egocentrically aligned you can start training your recurrent neural network. 

`vame.rnn_model(config, model_name='VAME', pretrained_weights=False, pretrained_model=None)`

For this step you need to make sure how many input signals you have, i.e. how many virtual marker did you place on the animal. As an example, if you observe a mouse and have only markers at the nose, back and trailroot, you end up with six signals (x-,y-coordinates). Note, the better your virtual markers are learned the better results VAME will get you. It can however cope with some noise in your data. 

Another important variabale is the time window from which VAME should make predictions about the state of the animal. Our camera was shooting with 60 frames per second and we choose the time window to be 30 time steps wide to infer the behavioral state from half a second of data. If you choose the time window to big, the RNN might have troubles with finding a good latent representation. The same goes for too short time windows. For now, we recommend a number between 20 and 40 time steps.

Once you figured out the number of signals and the time window, please specify this in your _config.yaml_:

**num_features**: 12 

**time_window**: 30

The other variable should for the moment stay like they are and we will discuss the fine tuning of the model in another page.

NOTE: This step requires that you have your GPU ready and working. If VAME can not find a GPU it will write an error message. 
***
### Step 3: `vame.evaluate_model()`

***
### Step 4: `vame.behavior_segmentation()`

***
### Step 5: `vame.behavior_quantification()`
