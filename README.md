Reconnaissance de plantes
==============================

L'objectif de cette application est d’offrir à un individu, ne bénéficiant pas de l’expertise pour reconnaître une plante et sa maladie éventuelle, la capacité de l’identifier via l’appareil photo de son smartphone.

Description
------------

- Du point de vue technique, il s’agit d’utiliser des algorithmes de machine learning, pour analyser les images et classifier les espèces de plantes, détecter les maladies et réaliser des analyses statistiques afin de déterminer, le cas échéant, les corrélations entre espèces de plantes et maladies associées.
- Du point de vue économique, l’application construite pourra aider un certain nombre d’acteurs (agriculteurs, distributeurs de plantes, paysagiste, ...) à détecter précocement les maladies et éviter des pertes de récoltes ou de chiffre d’affaires, et minimiser les coûts associés aux traitements tardifs.
- Du point de vue scientifique, l’utilisation de cette application pourrait offrir un support durable au recensement des espèces, renforcer l’échange de connaissances entre chercheurs, en particulier sur le maintien de la bio-diversité, sensibiliser écoliers, étudiants et grand public à la connaissance des espèces et leur conservation, être élargi à la recherche des causes des maladies à l’aide de données additionnelles (géographie, climat, ...)
  
Datasets
------------
- https://www.kaggle.com/vbookshelf/v2-plant-seedlings-dataset
- https://www.kaggle.com/vipoooool/new-plant-diseases-dataset
- https://www.kaggle.com/saroz014/plant-disease
- https://www.kaggle.com/abdallahalidev/plantvillage-dataset
- https://www.kaggle.com/datasets/nirmalsankalana/sugarcane-leaf-disease-dataset
- https://www.kaggle.com/datasets/nirmalsankalana/grape400-dataset
- https://www.kaggle.com/datasets/shuvokumarbasak4004/rose-leaf-disease-dataset
- https://www.kaggle.com/datasets/nirmalsankalana/cassava-leaf-disease-classification

Organisation du projet
------------

    ├── notebooks                                <- Ensemble des notebooks developpés pour la génération, 
    │   │                                           l'entrainement et l'interpretation des modèles.
    │   │
    │   ├── Step2 - preprocessing                <- Traitements sur l'ensemble du dataset pour ajuster la luminosité, 
    │   │                                           le contraste, la netteté, ainsi que les redimensionnements 
    │   │                                           pour avoir un dataset unifié et homogène.
    │   │
    │   ├── Step3.1 - Transferlearning           <- Transfer learning et comparaison des performances avec les modèles :
    │   │                                           ResNet50V2 - EfficientNetB0 - EfficientNetV2M
    │   │                                           - efficientnet_b0 - MobileNetV2 - AlexNet - VGG16
    │   │
    │   ├── Step3.2 - Finetuning-optimization    <- Finetuning des modèles selectionnés : MobileNetV2 - EfficientNetB0 - VGG12 - VGG16
    │   │                                           - ResNet50V2, EfficientNetV2M et Vit16
    │   │
    │   ├── Step3.3 - Interpretation             <- Interpretation des modèles finetuné : MobileNetV2 - Swintransformer - EfficientNetV2M 
    │   │                                           - VGG16 - ConvNext - ResNet50V2
    │   │
    │   │
    ├── requirements.txt

Initialisation
------------
```bash
git clone https://github.com/DataScientest-Studio/oct24_cds_reco_plantes.git
cd oct24_cds_reco_plantes
pip install -r requirements.txt
