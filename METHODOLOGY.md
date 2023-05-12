1. Image data collection: the database consisted of DXA scans from 63 patients, including 30 patients who suffered a hip fracture after the scan was taken.

2. Segmentation of the femur: first an automatic segmentation was done and then they performed manually corrections.

3. Image registration: they did it, because there are studies that show specific high-risk regions of the femur where fractures take place. They extracted radiomics data from these specific zones of interest.

4. Extraction and selection of the radiomics variables

5. Construction of the predictive model: first they normalized the radiomics to ensure all input variables contribute equally to the model. Then they tested three machine learning algorithms, those were: Support Vector Machines (SVM), Decision Trees and Random Forest. They compared three different kernels used in SVM: lineal, radial basis and sigmoid. Finally two different feature selection techniques were used: Sequential Forward Feature Selection (SFFS) and Sequential Backward Feature Selection (SBFS).

6. Model validation: they used cross-validation tests to estimate the accuracy of the predictive models.

