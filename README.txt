This a project answering the question: How well does a DINOv2 model and a ResNet-50 model classify images outside of its learning.

Our plan: Evaluate Top-N accuracy for DINOv2 and ResNet-50 on ethz/food101. We will also test outside the dataset, but still within the domain on UECFOOD100, comparing between the two models what exactly is encoded and what is lost when leaving the dataset. 
We will visualize the attention maps for DINOv2 and activation maps for ResNet-50 on two images. One within the given dataset and one very clearly outside the dataset.

Notebook Name = computer_vision_project

HOW TO RUN NOTEBOOK: 
- Change runtime type to T4 GPU
- Click run all cells
- be prepared for terminal inputs of y or n (yes or no) to saving certain files or later use
