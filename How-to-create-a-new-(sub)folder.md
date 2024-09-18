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

10. Now you have populated the data files into their respective folders, it's time to merge, or join, this branch into the 'main' branch. If your survey folder and files are properly formatted, this will be no problem! Navigate to the top of your repository and select ....

[insert picture]

11. Next, you can open a 'pull-request' (PR). By opening a pull request, basically what you're asking is for the new branch to be 'pulled into' the main branch. There will be a few checks - on GitHub's side and those that might get implemented by the GEM Data Team - to ensure that this can be done safely without the need to modify the organization of the main branch. Select 'Open Pull Request'

[insert picture]

12. Here's you'll see your various commits that you made (creating the folders, uploading your data), and the differences in files between your main branch and your new branch. If all checks are complete (green checkmark) you can safely merge this branch into your main!

[insert picture]

13. If any of the checks fail, you'll see a red cross, indicating that something's wrong - this might be as simple as a file being wrongly named, or a little more challenging to deal with. Either way, whenever a check fails, an _issue_ will be created to describe what the problem is and what needs to be done for it to get resolved. Someone from the GEM Data Team will also be assigned to that issue and can help you resolve it.

[insert picture]

14. If all the checks have complete and have merged the branch into main - CONGRATS! You should now see your data in the main branch of your repository!

