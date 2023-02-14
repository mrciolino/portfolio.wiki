# Matthew Ciolino Portfolio Wiki

This website text describes the process of creating a machine learning portfolio using React, Bootstrap, and AWS Amplify. The text also provides instructions for using the portfolio as a template, and a list of important files to look at if you want to customize it.

### New Paper Procedure
1) Update "Latest Research" Section Text/Image in data.json
```
"Papers": {
        "PapersIntro": {
            "title": "Research",
            "description": "A running history of my past research experience. Contains various topics including Image Classification, Object Detection, Natural Language Processing, Generative Adversarial Networks, Adversarial AI, Super Resolution and Game Agents."
        },
        "accordion_text": "View Papers",
        "accordion_text_muted": "(2 of 16 shown)",
        "latest_papers": {
            "title": "Soft Labels for Satellite Object Detection",
            "subtitle": "Matthew Ciolino, Grant Rosario, David Noever",
            "description": "The paper examines the use of soft labels in satellite object detection using a YOLOv5 model on the xView dataset to detect cars, planes, and ships. Training on soft labels resulted in similar accuracy to the original dataset.",
            "image": "assets/images/soft_labels.webp",
            "Paper": "https://arxiv.org/abs/2212.00585v3"
        }
    },
```

2) Add paper to https://github.com/mrciolino/papers/tree/dev for future (Time Capsule) release
