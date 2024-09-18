Have you finished another day of surveying? That's amazing! To upload your survey metadata and (derived) data files, follow these steps:

1. Make sure you are on your 'main' branch.

[include picture]

2. Navigate to the `data` folder, click `Add file` and then `+ Create new file`

[insert picture]

3. Where it says `Name your file...` add the name of the folder you want to create, followed by a /. For example, this could be the 2025-02-12_survey. By adding a / at the end, you've created your folder.

[insert picture]

4. Unfortunately, through the GitHub web UI it is not possible to create empty folders. Therefore you'll have to add a file here called `.gitkeep`. Don't worry, this is an 'empty' file and doesn't affect any project data management or mobilization efforts.

5. In the top-right corner, select the green button 'Commit changes...'

[insert picture]

6. Next, select 'Create a new branch for this commit and start a pull request'. Essentially what it does - if you consider 'main' to be the tree trunk - it creates a separate branch that runs parallel to the 'main'. You will be able to make changes to this branch, that you can name, without it affecting your main branch. We'll try and keep the main branch as 'clean' as possible!

[insert picture]

7. Next, navigate to the branch you have just created.

[insert picture]

8. Navigate to your newly created subfolder (e.g., `data/2025-02-19`). You'll notice that this folder is still empty, except for the .gitkeep file. Next, **you will have to create each folder for the instrument-specific data in a separate commit!** To create those 3 folders, make sure you are in the correct survey folder. When creating the new subfolder, you will again have to populate these with a .gitkeep file. Each file can be committed to the new branch you created.

[insert picture]

9. Once you've done that for each subfolder (Instruments, DR1900 and Aquafluor), it's time to upload all your data files. Thankfully this is a lot easier, and it's a simple matter of dragging and dropping them into the correct folder, and committing this. Make sure your files follow the correct naming convention. To see an example of what a populated survey folder looks like, see [here](https://github.com/HakaiInstitute/GEM-in-a-box-dataset-repository-template/tree/main/data/2024-09-16_example_dataset). 