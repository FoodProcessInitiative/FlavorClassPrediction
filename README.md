# FlavorClassPrediction
Flavor Class Prediction

Author: Yasushi Nakata, Organization for Research Promotion, Osaka Metropolitan University, Sakai, Osaka, 599-8531, Japan

Email: yasushi.nakata@omu.ac.jp.

DOI:

This repository accompanies the publication by Y. Nakata, "Flavor Prediction of Pyrazines Using Machine Learning" (now writing). 
The GCN model constructed above are available in 'model240610bk2.zip'.
As an example, we presented the notebook 'pred_radar.ipynb' using this GCN model for creation of thr radar chart of coffee in Figure 3a.

##Execution Environment

- Python 3.11.12 of Google Colaboratory

with numpy 1.23.5, tensorflow 2.12.0, and Deepchem 2.8.1.dev

## Model Configuration

The graph convolutional neural network (GCN) model was implemented using DeepChem (version 2.8.1) in regression mode. The following parameters were used to initialize the model:

```python
model = dc.models.GraphConvModel(
    n_tasks=len(tasks),
    mode='regression',
    dropout=0.2,
    model_dir='/content/drive/My Drive/model240610bk2'
)
```

The trained model was used to predict output values for 12 flavor classes. The predicted class was assigned based on the maximum output value.
 
## Contents
- ```coffee_dataset.csv```: csv file with IUPACName CanonicalSMILES, and intensity data. Upload this file under directory '/content/drive/My Drive/'
- ```model240610bk2.zip```: After unzipping, upload the files under model directory '/content/drive/My Drive/model240610bk2'
- ```pred_radar.ipynb```: jupyternotebook for flavor class prediction
- ```pyrazine_flavor01_3-1.csv```: Binary flavor-descriptor matrix (54 pyrazines × 65 flavor terms)
- ```peanut_dataset.csv```: csv file with IUPACName CanonicalSMILES, and intensity data. Upload this file under directory '/content/drive/My Drive/'
- ```cocoa_dataset.csv```: csv file with IUPACName CanonicalSMILES, and intensity data. Upload this file under directory '/content/drive/My Drive/'
    
## Reference of coffee_dataset.csv
Refer to 'Table III. Normalized Peak Volumes' in the next.
- Cordero C, Liberto E, Bicchi C, Rubiolo P, Reichenbach SE, Tian X, et al. Targeted and non-targeted approaches for complex natural sample profiling by GC× GC-qMS. Journal of chromatographic science. 2010;48(4):251-61.

## Reference of peanut_dataset.csv
Refer to 'TABLE 2 Determination of volatile compounds in roasted peanuts by GC–MS.' in the next.
- Zhang L, Shi P, Sun J, Xie M, Wang H, Shi T, et al. Analysis of roasted peanuts based on GC–MS combined with GC–IMS. Food Science & Nutrition. 2024;12(3):1888-901.

## Reference of cocoa_dataset.csv
Refer to 'Table S1: concentrations (mg/Kg) of volatile compounds in unroasted (F1-F59) and roasted cocoa beans (T1-T59)' in 1-s2.0-S0963996920301265-mmc1.xlsx of Supplementary Data 1.
- Marseglia A, Musci M, Rinaldi M, Palla G, Caligiani A. Volatile fingerprint of unroasted and roasted cocoa beans (Theobroma cacao L.) from different geographical origins. Food Research International. 2020;132:109101.


