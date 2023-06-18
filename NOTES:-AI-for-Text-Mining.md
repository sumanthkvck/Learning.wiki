[Evisort text mining case study](https://services.hbsp.harvard.edu/api/courses/1061499/items/CU253-PDF-ENG/sclinks/a13f86c5e21c2d5560a1ba61186184af)


# Introduction
Evisort uses AI-based text mining to analyze data that is in the form of documents/notes (e.g.: Contracts, Medical records, repair records etc..)
The case study explains techniques applied on "unstructured" text data and how it was useful in two real world examples: "Pacific trust credit Union" and "The Inventor's Den".

Text mining consist of 3 steps
1. Converting image into text
1. Converting text into a format that can be understood by algorithms
1. Extracting relevant information 

The case study mostly explains steps 2 and 3 (Conversion of text data and extracting information)

# Text data
Text data is unstructured and difficult for algorithms to analyze.
Companies tried to structure the data manually(which was not scalable) but Evisort wanted to do this directly from the contract (which was very difficult to do).

"Bag of words" and other related techniques are applied on the data.
At first glance it appears that "context" or "meaning" is lost but eventually the approach is still powerful enough to extract relevant information.

## Bag of words
* Count number of occurrences of each word
* Removing stop words
  * Remove common words which carry little meaning (like "and")
* Stemming
  * Convert/Group words under a stem (or i would call it a tree), for e.g.: agreement comes under "agree" (is replaced with agree)
* Limiting frequencies
  * Remove words that appear too often or too less in multiple contracts
* TF-IDF (Reduce score of frequently occurring words)
  * Score is divided by frequency of the word in all documents. More the word occurs it means less significant it is
* N-Grams
  * Combines two or more words to form additional rows of data (for e.g: words like '20 from', 'David Shall')

# Use case 1: Pacific trust credit union 
### Problem Statement
Credit union wanted to merge with a larger entity to stay relevant/in business. However there were two problems:
* Loan contracts were inconsistent and recovery was dependent on loan officer
* Compensation of loan officers was ad hoc
Any larger organization wanted both these to be sorted out.
Credit union approached Evisort to analyze Loan agreements and compensation contracts.
### Solution

# Use case 2:  The Inventor's Den
### Problem Statement
Inventor's Den served as a corporate entity for entrepreneurs to run their businesses. However there was no control on the contracts and some of them appeared to be illegal (like dealing in Marijuana)

The Inventors Den approached Evisort to analyze and categorize the contracts.
### Solution

