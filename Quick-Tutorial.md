If you have analysed RNA-seq via Galaxy and you want go through your data and plot some graphs, you are in the right place.
Papillon is very easy to run.

## Step 1. Install
Install a Scientific IDE such as Jupyter or [Spyder](https://github.com/spyder-ide/spyder#installation) (for this tutorial I use Jupyter)

[Install Jupyter Notebook](http://jupyter.org/install.html) through pip or anaconda

and then install Papillon with from Pypi with:

`pip install papillon`

or from [conda-forge channel](https://github.com/conda-forge/papillon-feedstock) for Anaconda:

`conda config --add channels conda-forge`

`conda install papillon`

***

## Step 2. Load RNA-seq files
After RNA-seq analysis with cuffdiff on [Galaxy](https://usegalaxy.org/), download these 4 files:

_... transcript_FPKM_tracking... .tabular_

_... gene_FPKM_tracking ... .tabular_

_... gene_differential_expression... .tabular_

_... transcript_differential_expression... .tabular_

![Galaxy-Cuffdiff image](https://user-images.githubusercontent.com/34346930/34152766-9df608f2-e4a7-11e7-908d-6aae3f849bf7.png)

Put them in the same folder, named for example "My Experiment". Open jupyter-notebook and run

`import papillon as pp`

`MyExp=pp.read_db("My Experiment")`

This load the data and give you some information, such as sample names, comparisons found,number of genes detected and significant expressed

***

## Step 3. Select

### Select genes/isoforms

You can select either differential expressed genes or differential expressed isoforms with:

`MyExp.get_gene()`

`MyExp.get_isoform()`

You can select only few genes with the parameter genelist:

`MyExp.get_gene( genelist = ["IL1","IL2","IL6"] )`

Or if you have a list of gene names in a .txt file you can use it: 

`MyExp.get_gene( genelist = "my_file.txt" )`

You can use more parameters (at the same time) such as:

* comparison – select only genes/isoforms differential expressed in that specific comparison

     `MyExp.get_isoform( comparison = "Sample 1_vs_Sample 4" )`

* sign – in combination with comparison parameter, can select genes overexpressed in one sample compared to another

     `MyExp.get_gene( comparison = "Sample 1_vs_Sample 4", sign = ">" )`

      This select all the genes significant higher in the Sample 1 compared to Sample 4

* export – True/False save the select genes as .xls file

     `MyExp.get_isoform(export=True)`


### Search
If you are not sure about a gene name you can search it with

`MyExp.search()`

`MyExp.search("IL6", where="genes_significant"):`

* where - accept:
     `"genes_detected" `
     `"genes_significant" `
     `"isoforms_detected"`
`"isoforms_significant"`

***

## Step 4. Make Graphs
If you want, you can change the samples order with `.change_order(new_order_list)`, for example:

`MyExp.change_order(["Sample 4","Sample 3","Sample 2","Sample 1"])`

### Heatmap

Make heatmap is easy. After selected your genes/isoform just run:

`MyExp.heatmap()`

![Heatmap figure](https://user-images.githubusercontent.com/34346930/34152788-b191fc90-e4a7-11e7-943d-644ec7d5bfc5.png)

There are some parameters as well (for a complete list check the manual):
* z_score – True/False apply z-score normalisation. Default for heatmap is True. 
     `MyExp.heatmap(z_score=False)`

![Plot figure z-score=False](https://user-images.githubusercontent.com/34346930/34152780-aa99f01e-e4a7-11e7-9c01-5ad50aa61f52.png)

* col_cluster – True/False cluster samples. Default is False.
* export – True/False save the image as .png. Default is False.

### Plot
Make plots is easy as well:
`MyExp.plot()`

![Plot figure](https://user-images.githubusercontent.com/34346930/34152794-b93f4088-e4a7-11e7-90f7-837499c6be85.png)

and there are some parameters you can use (for a complete list check the manual):
* z_score - True/False apply z-score normalisation. Default for plot is False.
* export - True/False save the image as .png. Default is False.

***

Last update for v 0.0.6