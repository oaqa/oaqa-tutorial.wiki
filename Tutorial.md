# Prerequisites

* Familiarity with Java.
* JDK 1.6, Eclipse (Helios+), Maven (desirable).

** Other pages
* General explanation of YAML

* Migrating your UIMA project to CSE

# Introduction
* What is UIMA?

* What is CSE?


* Why use CSE?



# Configuring an Eclipse project for CSE annotator
* (hw0) pp. (7-12)
* (hw1) pp. 1 directory structure
* Optional: (Installing UIMA SDK (hw1))

# Writing my first CSE annotator

## Writing annotator descriptors

## Writing annotator code

## Writing a type system
## Examples
These examples are based on the UIMA SDK tutorial (USDK)(put anchor here), to see how they were migrated see section (Migrating your existing UIMA pipeline to CSE (and here)). 
### Example 1 (simple RoomNumberAnnotator)



### Example 2 (passing parameters to an annotator)


# Migrating your existing UIMA pipeline to CSE

1. Have to use UIMA-fit style of declaring type system in META-INF/org.uimafit/types.txt (see slides)

2. Have to use UIMA-fit hierarchy of cas_consumerimpl annotators etc. in order for it to work in the pipeline
        - initialize() -> initialize(UimaContext context)
        - initialize takes argument UimaContext context
        - instead of processCas() -> process()


3. Collection reader has to extend AbstractCollectionReader
        - can not use out-of-the-box UIMA collection readers
        - implement method getNextElement
                > returns the next data element in the pipeline
                > This is instead of using getNext(jcas)
        - Override and call super of initialize


# FAQ


# References

[1] (Session 12: Configuration Space Exploration (SE class)) - (SE)
[2] (Elmer's technical report) - (E)
[3] (Zi's Slides) - (Z)
[4] Zi HW0 - (hw0)
[5] Zi HW1 - (hw1)
[6] Zi HW2 - (hw2)
[7] [UIMA SDK Tutorial](http://uima.apache.org/d/uimaj-2.4.0/index.html) (USDK)