This txt file explains about the model finetuning : 

My model is trained on Mask dataset , you can train your on any dataset remember to pass your correct path.

####

yolo is already trained on COCO dataset

####

1. Open the mask_detection.ipynb file and run the cells make sure to mount your drive too.
2. You can upload your training data on the drive.
3. For object detection , You need annotations for every training image. I created them using roboflow.
4. Start training the model and remember when training pass your data directory(where your training data is//).
5. If youre using colab remember to use GPU for faster training.
6. RUN the following code :

"I passed my dir.. into YOLO()"

model = YOLO("/content/drive/MyDrive/mask-detection/yolov12/runs/detect/train6/weights/best.pt")
results = model("/content/drive/MyDrive/mask-detection/mask.jpg")
results[0].show()

7. best.pt is your model or you can say your trained weights.

"data.yaml file contains your path and obj. in images"

8. Download dataset from KAGGLE. 

https://www.kaggle.com/datasets/andrewmvd/face-mask-detection

9. Every image comes with annotations but this dataset might contain other type of annotation. You need " 1 0.23 0.75 / / " this annotation tells whether there is a object and if there is what are its parameters.

10. Create annotations from Roboflow using their AI.


 