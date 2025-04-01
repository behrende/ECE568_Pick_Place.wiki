# Cube Fine Tuning

## Roboflow annotation

1. Upload images of objects you want to fine tune detection on.
2. Start manual annotation. Other methods require payment, and the manual annotation just allows you to draw boxes and classify the objects.
3. At any point, you can go to your annotated images and click "Train Model" -> "Custom Training". This allows you augment the data to create more samples.
4. Once you've completed a dataset version, you can export it. The setting that I found easiest to use was YOLOv11. Then:
   1. Check Download zip to computer
   2. Uncheck train model for Label Assist with Roboflow Train, as this requires credits (you get a few free ones to try).

### Export zip folder and prepare YAML file

Export to `ECE568_Pick_Place/cube_detection/colorcubes_v1i/`.

This zipped folder includes a data.yml that has the train/test/val directories and names of labels from dataset.

I had to change the image directories to be full paths to get YOLO to recognize it, unfortunately. Example data.yml:

    train: C:/users/alexl/ECE568_Pick_Place/cube_detection/colorcubes_v1i/train/images
    val: C:/users/alexl/ECE568_Pick_Place/cube_detection/colorcubes_v1i/valid/images
    test: C:/users/alexl/ECE568_Pick_Place/cube_detection/colorcubes_v1i/test/images

    nc: 6
    names: ['bluecube', 'greencube', 'orangecube', 'purplecube', 'redcube', 'yellowcube']

    roboflow:
    workspace: alexlinys
    project: ece568-color-cubes
    version: 3
    license: CC BY 4.0
    url: https://universe.roboflow.com/alexlinys/ece568-color-cubes/dataset/3

Eventually in training script, you just load this yaml file in like this:

    # Load a model
    model = YOLO("yolo11s.pt")  # load a pretrained model (recommended for training)
    model.to('cuda')

    # Train the model
    results = model.train(data="./colorcubes_v1i/data.yaml", 
                          lr0=0.01,
                          lrf=0.01,
                          epochs=300, 
                          imgsz=640, 
                          batch=0.9,
                          plots=True,
                          optimizer='SGD')
    
    # Save the trained model
    model.save("../models/colorcubes2.pt")  # Save the model to a file
