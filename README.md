# Mapping the after-use classifications of former peat extraction sites in South Ostrobothnia (Finland)

---
## Short Summary
This project uses semantic segmentation on Sentinel-2 satellite imagery to classify the after-use categories of former peat extraction sites in the study area of South Ostrobothnia (Finland) for the year 2021. The boundaries of the peat sites were provided by the Finnish Environment Institute (Syke) as polygons. These polygons also included after-use classifications and were used to label and train the models. This project contains one binary semantic segmentation model and two multiclass models. The first multiclass model (unmasked) was trained on the full image while the second multiclass model (masked) was only trained on imagery that was masked to the known site boundaries, ignoring the background. The best model (multiclass masked) was then applied to a second year (2026) to look at how the sites have changed.

---
## Research question
How have former peat extraction sites in South Ostrobothnia developed after extraction ended, and how does the recovery differ between the sites?

---
## Data sources
The data sources have been described in more detail within the notebook 1_data_inventory.
- Sentinel-2 L2A imagery (2021 and 2026) was downloaded via openEO from the CDSE. The bands B02, B03, B04 and B08 were used at their original 10m resolution while B11 and B12 were resampled from 20m to 10m. A summer composite (June to August) was downloaded for the training and test regions where the maximum cloud cover was set to 30%.
- Peat production areas and their after-use (turvetuotantoalueet_jalkikaytto) from Syke were downloaded manually from their website for the whole of Finland (https://ckan.ymparisto.fi/dataset/%7B237948BD-B713-422E-BE84-3D1FFFF71420%7D).
- Orthophotos from the National Land Survey of Finland (NLS) were manually downloaded from their website (https://asiointi.maanmittauslaitos.fi/karttapaikka/tiedostopalvelu/ortoilmakuva?lang=en). The map sheets downloaded were N4122B, N4211D and N4221A.

---
## Methods
Four training regions and one independent test region were defined as bounding boxes and downloaded from Sentinel-2. All of these regions are spatially separated. The Syke peat sites were filtered to the study area and polygons under 0.5ha were dropped. For the multiclass semantic segmentation 6 classes were chosen (0 = background; 1 = still in production; 2 = open; 3 = afforested; 4 = agriculture; 5 = other). The classes water and built_up were mapped into class 5 (other) as they are underrepresented.
The training regions were cut into 256 by 256 pixel tiles with a stride of 128 leading to a 50% overlap. A U-Net model was used to train with a resnet34 encoder and imagenet weights. Additionally there were 6 input channels and 6 classes. 30 epochs were used for training with a batch size of 8, a learning rate of 0.0001 and a validation split of 0.2.
In total two multiclass segmentation models and one binary segmentation model were trained. The binary segmentation model was done to check that the setup worked and also helped with choosing parameters for the models later on, such as lowering the learning rate to 0.0001, increasing the epochs to 30 and realising that the initially downloaded S2 imagery needed to be cleaned.
The first multiclass semantic segmentation model (unmasked) considered the background when training while the second model (masked) used imagery that had been masked to the Syke polygons. In addition ignore_index=0 was set during training so that the masked out background was not being learned as a class. Only the masked model was applied in the end to the Sentinel-2 imagery of 2026 within the notebook 5_change_analysis_2021_2026 to answer my initial research question.

---
## Repository structure

### Data folder
The data itself is not included in the repository.
- After running the notebook 1.1_data_download this data folder will include the subfolders processed, raw and training.
- data/processed/: All data that has been modified and/or processed will be saved within this folder, including training labels and images. Additionally, the test regions are saved here for the individual models.
- data/raw/: This folder contains all raster and vector datasets that have not been altered.
- data/training/: All training tiles are saved within this folder.

### Models folder
The trained models are included in the repository, so the notebooks can be run without training the models again. Each model folder contains the model weights (best_model.pth), the training history (training_history.pth) and a summary of the training run (training_summary.txt). These have been created within Google Colab and downloaded.
- binary_4regions_clean_within_ep30: The binary model from running the notebook 3_binary_segmentation_model is saved within this folder.
- multiclass_masked: The multiclass model that masked out the background, from notebook 4.1_multiclass_masked_segmentation_model, is saved here.
- multiclass_unmasked: The multiclass model that includes the background information within training, from notebook 4_multiclass_unmasked_segmentation_model, is saved here.

### Notebooks folder
- 1_data_inventory: This notebook describes the data sources in detail, also providing the URL links to the websites.
- 1.1_data_download: This notebook downloads the Sentinel-2 data and creates the folder structure which the later notebooks rely on. The links for the Syke peat polygon dataset and the NLS orthophotos are also provided here. A translation of the official after-use classification definition is also included within this notebook.
- 2_data_check_Syke_S2_NLS: This notebook visualises and checks the downloaded data. The NLS orthophotos were checked within Colab. However, the code to do so is provided within this notebook and is adjusted to work if the data from NLS has been downloaded into the folder data/raw/raster/(downloaded data).
- 3_binary_segmentation_model: This notebook searches for the four training regions and the independent test region, which are then used by all following notebooks. It contains the code needed to run the binary segmentation model, which classifies the sites that are still in production against everything else. This model was used to figure out the necessary parameters and to create a working setup.
- 4_multiclass_unmasked_segmentation_model: This notebook prepares the Syke layer, the class scheme and the multiclass label file (labels_multiclass_sorted.gpkg), which the notebook 4.1 also builds on. The checks on class balance, polygon sizes and the alignment between imagery and labels are done here as well. It then contains the code used to create the training tiles, the multiclass semantic segmentation model and the evaluation of this model. For this model the background is not masked out, meaning it is considered as a class.
- 4.1_multiclass_masked_segmentation_model: This notebook starts from the label file prepared in the notebook 4 and does not repeat the checks done there. It contains the code used to mask the training raster and to create the multiclass semantic segmentation model plus its evaluation. For this model the background is masked out and ignored during training, meaning it is not considered as a class.
- 5_change_analysis_2021_2026: This notebook aims to compare the masked multiclass semantic segmentation model's predictions for the years 2021 and 2026.

### Results folder
- This folder contains all the outputs regarding results and predictions from the models. This includes model confusion matrices, model metrics, training curves, error maps, IoUs, etc.
- results/evaluation: The metric tables of the models are saved here as csv files.
- results/figures: All figures are saved here, including the training curves, IoU charts and a screenshot of the NLS orthophotos that were loaded in Google Colab.
- results/maps: The binary error map has been saved here.
- results/predictions: This folder is empty and will be generated through the initial setup in the notebook 1.1_data_download. Here all the prediction rasters will be saved.

### Important files
- environment.yml: This file contains the packages needed to run the notebooks. The environment "sds320" which is needed is created from this file.
- .gitignore: This lists the folders and files that are not uploaded to GitHub. This is mainly the raw data and predicion rasters.

---
## How to run
1. Clone the repository.
2. Set up the local environment by selecting the kernel called "sds320".
3. Run the notebook 1.1_data_download to download Sentinel-2 imagery and create the folder structure.
4. Download the Syke polygons and the NLS orthophotos manually into the folders listed above (data/raw/...).
5. Continue to run the notebooks in order (2, 3, 4, 4.1, 5).
- The tiling and the model training cells have been run in Google Colab on a GPU. However, the code has been adjusted to work with the local paths.

---
## Results
Three models were trained. While the binary model separates sites still in production from all other regions, the two multiclass models used five after-use classes. Between the two multiclass semantic segmentation models, the masked model, trained on the Sentinel-2 imagery that is masked to the Syke polygons, performed much better than the unmasked model. The unmasked model only learned the class "still in production". Within the masked model, "still in production" works best but is overpredicted, while the class "afforested" failed almost completely. "Open" and "still in production" are often confused by the model and would need further data input for the multiclass model to better distinguish them.

The masked model was then applied to the Sentinel-2 summer composite of 2026 and compared to its own predictions for 2021. Most of the change comes from "still in production", where most sites moved to the classes "agriculture" and "open", while the sites already predicted as "agriculture" and "open" remained almost the same. The predictions are only compared to each other, so without ground truth for 2026 the comparison also shows where the model disagrees with itself.

---
## Limitations
- The single summer composites do not have information on the phenology meaning that it may be difficult for the model to differenciate between classes that may have similar spectral reflectances within the composite.
- The classes afforested and other are strongly underrepresented in the training data, so the model has very few examples to learn them from. Which can also be seen in the results.
- The Syke polygon dataset is used as the reference, so any mistakes within this data are inherited by the model.
- The polygons of the Syke dataset were not all drawn at the same time. The boundaries come from varying years, so they may not completely match the underlying Sentinel-2 imagery of 2021.
- There is no reference dataset for the year of 2026 so the masked model's predictions can only be validated visually through NLS orthophotos.
- The validation split used is random. Therefore validation tiles could contain pixels that were also seen during training creating optimistic validation metrics. The independent test region is not affected by this.
- The evaluation compares the predictions to the Syke peat polygons rather than real observations. This means that the evaluation measures how well the model reproduces the Syke dataset and not how well it describes the actual surface.

---
## AI use
Generally Claude (Opus 5) was used to debug error messages, to connect the repository in VS Code to GitHub and to figure out what is needed in a README file. AI also helped to improve my model by suggesting to mask out the background and to increase the nr. of epochs. When cells from the course website's suggested workflow (sds320- https://hendrikwulf.github.io/sds320-jb/book/course/) crashed my kernel, workarounds were found with AI. Such workarounds include the rewriting of code to use leafmap and Plotly instead of matplotlib, and moving the model training and other parts of the project to Google Colab and downloading the results from there. The code for the figure after_use_2021_vs_2026.png has been created with the help of AI. AI outputs have been revised, edited and validated by me.