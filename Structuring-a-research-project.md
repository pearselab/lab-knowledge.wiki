The most fundamental aspect of organizing any kind of project that you want to scientifically defensible and easy to work with is keeping raw data separate from cleaned data. What this means, in practice, is that you want to keep whatever it was that you collected in the original format you collected it in, and then distinguish between that data and the “clean” version of it you work with for analysis. What I describe below is by no means the best way of keeping things clean, but it is what has worked for me for quite some time. The interested might want to look into projects like remake , which offers a bells-and-whistles way of doing these sorts of things within R , or something like rake , which is what I use as well. I don’t have time to teach you these things today, but if you’re interested I’m happy to give you pointers. I would also strongly advise you to use something like Git to keep track of different versions of your project, combined with something like GitHub to privately share copies of everything with collaborators and/or advisor(s). I’m happy to give advise on that, but if you’re interested I suggest you check out <https://try.github.io/> or take my Programming for Biologists course.

## How to structure a simulation study

This is the easiest sort of thing to structure, so let’s start by thinking about this. You want to create, at a minimum, the following sub-folders within you main project folder (you have one folder for each project you’re working on, kept somewhere like Documents , right?):

* `src`. This is where you should keep the source code that underpins the rest of your project. Perhaps your study is testing a new metric that you’ve invented: in that case, the code that calculates that metric will live in here. Perhaps you’re simulating some ecosystems under different environmental conditions—whatever
the routines are that each of your different simulations uses that is unique to your project but common to most of your work, you’ll keep that here. If you’re familiar with simulation work, you’ll get what I’m suggesting, and if you’re not, then don’t worry about it.
• paper. This is where you’ll keep the actual manuscript you’re writing. Whatever format it’s in, it should be in the project folder, in its own separate area so it’s easy to see. If you’re using something like git , there won’t be many files in this folder; if you’re not, this is where all the files called draft_7.docx and submission_ecology.docx will live.
* `name_of_section`. Every simulation study has different sections to it. Maybe it’s an ecological study where you’re looking at the effects of competition in one simulation and environmental filtering in the other; in that case you would have two folders, one called competition and the other called env_filtering . There should be a single script in this folder with an obvious name (e.g., run_sims.R ) that generates figures and tables that are saved as separate files within this folder. If you’re using LaTeX,
then these files will be loaded by the manuscript file in paper, otherwise they’ll be loaded into Word or whatever from here.
* `build.sh`. If you’re using something like rake or remake , this file will have a slightly different name, but
at the root of the project folder there should be a single file that is a script that will run all the other  scripts (and then, if you’re using LaTeX, build your manuscript). This doesn’t need to be a complicated file, and I give an example of one below.

```{bash}
# Run simulations
Rscript competition/run_comp_sims.R
Rscript env_filtering/run_env_sims.R
# Build manuscript
pdflatex paper/paper.tex
biber paper/paper.bcf
pdflatex paper/paper.tex
pdflatex paper/paper.tex
```

## How to structure an empirical study

All of the advice above applies to an empirical study, it’s just you have one more thing to worry about: the data you’ve used. I like to make use of workspaces to get this done; in practice it means you only need to add two more folders to your project and modify slightly the way you view sections. So here are the extra bits, along with a new exemplar build.sh file:
* `raw_data`. This is where you put all of the raw data that you collected. This should be every form of
“raw data”, but notably it shouldn’t be in the “final” format that you do your analysis (see below). So, for
example, you might put the photos you’ve taken of your field notebook, and the Excel version of your
field notebook that you transribed. But it wouldn’t be the data in the format that you used for analysis.
* `clean_data`. This is where you put a script, called something like clean_data.R , that loads the data
in raw_data and generates the ‘clean’ data that you’ll use for analysis. Maybe it changes the species
names to match taxonomic standards; maybe it downloads temperature data for the gridcells where
species were seen. Whatever it does, it neatens up the data for other steps and then saves it out. It can
either save the data out as separate CSV files in this folder, or it can save the data out as an R workspace
(using saveRDS or save.image ). If you save a workspace, consider calling this folder (and that script)
workspace, because that makes a bit more sense.
* `name_of_section`. These are similar to how they are in a simulation paper, but now they’re themed by
dataset or major analytical piece. So, for example, if you’re analyzing a mammal and a butterfly dataset,
you would have two folders called mammal and butterfly, each with the tables and figures of those
analyses. If you were looking at the α- and β -diversity of a set of sites you surveyed, you would have an
alpha and a beta folder. Critically, don’t just have one folder called ‘analysis’: this would be too vague,
and you’d have trouble finding the different parts of your work when you came back to it later.