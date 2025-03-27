# Initial Setup

* Update your system
 
> `sudo apt update && sudo apt upgrade`


* Install the required python tools-*  
 
> `sudo apt install python3 python3-pip python3-venv -y`

For my environment my python version was `Python3 3.10.2` but I believe if you are on `3.9.x` or higher you shouldn't have any issues running any of the other tools. 

# Setting up venv
* Once you have installed your python tools, create and setup your virtual environment or 'venv'

> `python3 -m venv my_project` to create your venv

and 

> `source my_project/bin/activate` to start it 

These commands create your virtual environment and then start it

The intent is to create a virtual environment, similar to DOCKER, so that you can find the compatible versions and contain your work without disrupting your other programs or tools

Once you are within your venv it should look something like this 

![image](https://github.com/user-attachments/assets/4058d9e5-4b53-4825-8ea7-9f6b4205748d)

You can tell you're in your venv when you see the project name at the beginning of your command line. 

# Ultralytics (YOLO) Setup
 
Once you are within your venv, you will want to install the Tools needed to run our YOLO models. You will also want to downgrade numpy to version 1.26.4 as this was the last version that is compatible with our ultralytics. If you have not installed numpy then first install it and then downgrade it. 

* Install Ultralytics

> `pip3 install ultralytics`

* Install openCV
>`pip install opencv-python`

* install PyTorch
> `pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu`

* Install Numpy (Optional) 

> `pip install numpy`

* Downgrade Numpy
> `pip install --upgrade numpy=1.26.4`

### NOTE!

You are making these changes within your virtual environment, which means that none of these will in your main terminal, if you want to have any of these changes to be active in your main terminal please do them BEFORE starting your virtual environment. 


# Double Check Required Dependencies (Optional)

For a working list of dependencies or debug please check the "notes/image_processing" directory. 
 
Next, look for the file "requirements_YOLO_ubuntu.txt" 

![image](https://github.com/user-attachments/assets/9d9865a6-eb66-48a1-9d77-4738f593bc7f)


### NOTE! 

This dependency list was pulled from an Ubuntu 22.04 Distro 

# Congrats! You have installed Ultralytics! 

You SHOULD be able to run any of Sichuan's Training/Testing data stored in the 'trainings' folder, or the multifruit.py folder stored in the src file. Use which ever one you want for your testing purposes! 

I pushed my code to the git before I got a hold of Sichuan's, so their locations may swap before our final presentation. Depending on which code is used for the final implementation.  

If anything was missed or you run into any trouble please reach out to Evan or Sichuan to help debug. 


# Training a Model from Scratch
For training a YOLOv8n or YOLOv11n Model please go to the "Training" Folder. Select the file "train_yolo.ipynb" and follow the instructions listed in the jupyter notebook. Most training is done in COLAB as it is the fastest way to train.  