## SpatialDE: Overview of the Code Component
### Frog Example
* This example is most relevant to our data because it is a time course
* SpatialDE/Analysis/Frog/temporal_Frog_analysis.py
* Inputs:
    * Sample Info (Frog_sample_info.csv)- unsure what exactly this contains, code comment states: "Get time points for each sample"
    * Expression data (GSE65785_clutchApolyA_relative_TPM.csv)
* Outputs:
    * Final results (Frog_final_results.csv)- table with important values including fraction spatial variance (FSV), p-value for spatial differential expression, q-value after correcting for multiple testing, etc.
    * Filtered results? (Frog_MS_results.csv)- only q values < 0.05, and some other filter? I'm not sure the difference between these two results files
### Application to our Data
* Our data will be like gene expression values with just one gene-pixel value
* Convert .mov files to numpy arrays
* Convert numpy array into csv file
    * nparray.flatten() and nparray.reshape()
    * Columns will be x, y coordinates (ex: 0,0 - 0,1 - 0,2 ... 120,119 - 120,120 for a 120x120 image)
    * Rows will be each frame
    * Data points will be integers [0, 255] for these grayscale images, giving the pixel value
* This will be our expression data
* What about sample info?
* What outputs do we care about- q-value?