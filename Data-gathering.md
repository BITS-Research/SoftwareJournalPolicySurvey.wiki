A previous study on data publishing offered a useful framework to measure and report on "alternative" publication models. 

The goal of this study is to replicate (where possible) these methods for software publications. 

Here is a mapping of what the previous paper did and what we will do for this study: 

1. Reviewed the journals and publishers from a list of data journals they constructed by hand. We have reused (and I have added some additional journals) this list of software journals from SSI: https://www.software.ac.uk/which-journals-should-i-publish-my-software 

2. Compared approaches of data journals related to their implementation of a "data paper" including 
- how to properly describe a dataset
- how to promote datasets availability
- how to properly cite a dataset and guarantee rewards, 
- how to guarantee dataset quality, 
- how to guarantee open access to dataset. 

"The paper ends by giving some suggestions aiming at enhancing the role of data journals as a true data sharing means." 

Below are some further elaborations on the two sets of data gathered: 

### Journal Overview 

This is going to require a lot of data gathering. I have started a google sheet for this here: https://docs.google.com/spreadsheets/d/15e7zGOIJpePFKgDIt9jkslQQWvkRjTZ7PDY8BgwDtN8/edit?usp=sharing

The data reported by the original survey is as follows: 

- the nature, i.e., whether the journal publishes only data papers (“pure”) or any typology of paper including data papers (“mixed”); 
- the subject extent, i.e., the number of subjects covered; 
- - Gather this by looking up the journal in Scopus, and then determining the subject cluster, and specific subjects covered by each journal. Scopus database can be access here: https://www.scopus.com/ Below is how to obtain data we are looking for in Scopus. 

![](https://github.com/BITS-Research/SoftwareJournalPolicySurvey/blob/master/Screen%20Shot%202020-06-25%20at%207.55.10%20AM.png)

- the exploitation, i.e., an indicator of the amount of software papers currently published (up to July 2020); 
- - We need to determine a way to do this for each journal - the date range should be Jan 2014 - June 2020

- the offering, i.e., the number of journals supporting data papers;
- - I have added this column to our spreadsheet 
 
- the index, i.e., the number of journals indexed by professional services (e.g. we used Thomson Reuters Web of Science); 

- the length, i.e., an average “size” for data papers (“n” stands for “normal” meaning that there is no limitation for data papers, “s” stands for “small” meaning that data papers are expected to be up to 4 pages); 

- the open access nature, i.e., whether the journal is an open access one or not.

### Software Papers 

"The concept of a data paper has at least two elements that have to be materialized into concrete and identifiable infor-mation objects: the data set (the subject of the data paper)and the data paper itself (the artifact produced to describe the data set)." The same holds true for Software - there should be an identifiable software artifact, as well as 

#### Concepts and Naming

We need to come up with the a comprehensive list of the ways that software contributions are described. This probably includes something like: 
- - Software as part of empirical publication 
- - Software paper standalone - just describes the software
- - Systems paper that includes description of technical architecture including software components 
- - Etc 

#### How Journals Describe Software Contributions
First, read the "How Data Journals Describe Data Sets" in the original paper. 
Next, we need to do some comparison of what is required for a software publication across all journals. 

The comparison should include:


- How software is made accessible (is it to be archived in a repository, provided as part of the submission, as a code-ocean integration, etc)
- In what format is the software supposed to be submitted (native format, ASCII (e.g. https://www.jstatsoft.org/pages/view/authors) 
- Does the journal require software comments in the code? (required, not required, suggested) 
- Does the journal require related documentation? (required, not required, suggested) 
