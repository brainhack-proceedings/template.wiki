In this section, I tried to list some problems you may run into and explained how to deal with them. 

* [If you cannot push a commit to the `remote` from your `local`](https://github.com/brainhack-proceedings/template/wiki/Can't-push-a-commit)
* [What to do when a workflow run fails?]() 
  

## `Error: read ECONNRESET` 

This is a rare error, and it has nothing to do with you! If you see this in a workflow run, it means that the workflow worker reserved for your tasks has a temporary communication problem and failed running your task. 

At the actions tab, select the workflow that failed and re-run all the jobs by clicking the button on the upper-right.  

## Would you like to contribute? 

You are always welcome to improve to make other's life easier! Below are few issues for the amazing developers; 

* Auto equation enumeration works, but there is a problem with hyperlinks. They should appear like [(1)] in the text when they are referenced, however, they appear with the label names (e.g., `eq:fourier`) with broken links. 

* The newer versions of Pandoc can deal with converting native markdowns into various formats. At least for this version of the template repository, we used a BioMed-central based latex template modified for BrainHack 2015 by Cameron Craddock. If you have a Docker container that can convert a native markdown container to a PDF by retaining the LaTeX template, [please let us know](https://github.com/brainhack-proceedings/template/issues/new/choose). I think getting rid of LaTeX components would make this tool more user friendly.

* Wonder what else is there!  