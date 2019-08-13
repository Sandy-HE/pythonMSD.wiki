# Welcome to the pythonMSD wiki!
## How to load files into google colab
This method is uploading dataset from GoogleDrive
1. upload files from your local to google drive
2. mount your Google Drive with your colab runtime  
`from google.colab import drive`  
`drive.mount('/content/gdrive')`  
3. Find your file path in your google drive.
By default, the main folder path for your google drive is:  
`/content/gdrive/My Drive/`  
Then you find your file and give the full path, for example:  
`/content/gdrive/My Drive/Colab Notebooks/data/termstr_all.csv`  
Also you can use command in colab notebook to check drive directory
4. upload your file to colab notebook as pandas Dataframe  
`import pandas as pd`  
`path = "/content/gdrive/My Drive/..."`  
`df = pd.read_csv(path,index_col=0)`  

This is not the only method to upload file to colab, just, this method is best for uploading big data file.  
Other methods refer to this link:   
https://towardsdatascience.com/3-ways-to-load-csv-files-into-colab-7c14fcbdcb92