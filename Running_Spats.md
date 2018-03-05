## Calculating reactivities from sequencing reads

SHAPE-Seq sequencing reads will be processed by [[Spats | http://luckslab.github.io/spats/index.html]] to obtain reactivities. 

We will calculate reactivities of the _E. coli_ 5S rRNA in this workshop. 
1. Click on the 'File Manager' icon in the bottom left-side of the screen. Go to Tutorials -> secondary-structures -> 5S_rRNA_Ecoli
   - Full path is `/home/rnasim2016/Tutorials/secondary-structures/5S_rRNA_Ecoli`
2. Create an empty configuration file. 
   - Click on the 'Tools' tab and then click on 'Open Current Folder in Terminal'
   - A terminal will open at the `5S_rRNA_Ecoli` folder
   - Type `spats_tool init` in the terminal and press `Enter`
   - You will notice in the 'File Manager' that a new file called 'spats.config' has been created
3. Edit the configuration file, 'spats.config'
   - Double-click on 'spats.config'. This will open up the file in a text editor.
   - Edit the lines so the following variables are defined as the following: 

     >cotrans=False  
     >r1=./data/17562-AD1AW-KEW1-5S-2p1-23FEB15-ATCACG_S1_L001_R1_001.fastq  
     >r2=./data/17562-AD1AW-KEW1-5S-2p1-23FEB15-ATCACG_S1_L001_R2_001.fastq  
     >targets=./5S.fa  

     Be sure to remove the '#' at the beginning of the above four lines. 
   - Save the file
3. Now that we have configured spats, let's run it!
   - In the terminal, type `spats_tool run` and press `Enter`. 
   - Spats will take about 30 seconds to run and you will see some output as it's running. 
   - When it is done, it will output some summary statistics in the terminal.
     - You have successfully processed ~800,000 sequencing reads in about 30 seconds!
   - Output files also have been created:
     1. run.spats - contains the processed data that we will next output into a more readable format
     2. spats.log - contains the run log
     3. spats.ipynb - This is still in development and we can ignore this file.
4. Output reactivities
   - In the terminal, type `spats_tool dump run` and press `Enter`.
   - The output file '5S.csv' has now been generated.
5. Double click on '5S.csv' in the File Manager
   - You will notice 9 columns
6. Create reactivities file to be used in RNAstructure. 
