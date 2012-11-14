# Prerequisites

* Familiarity with Java.
* JDK 1.6, Eclipse (Helios+), Maven (desirable), UIMA SDK.

** Other pages
* General explanation of YAML

* Migrating your UIMA project to CSE

# Introduction
* What is UIMA?
* What is CSE?
* Why use CSE?

# Writing my first CSE annotator
## Configuring an Eclipse project for CSE annotator
* (hw0) pp. (7-12)
* (hw1) pp. 1 directory structure make sure to note that descriptors/input/etc. resides in the resources dir
* (Installing UIMA SDK (hw1)) pp. 9

## Writing annotator descriptors

## Writing annotator code

## Writing a type system

## Writing your own pipeline


## Examples
These examples are based on the UIMA SDK tutorial (USDK)(put anchor here), to see how they were migrated see section (Migrating your existing UIMA pipeline to CSE (and here)). 


### Example 1 (simple RoomNumberAnnotator)
For this example we will only use one type --- RoomNumber. 

```XML
<?xml version="1.0" encoding="UTF-8" ?>
  <typeSystemDescription xmlns="http://uima.apache.org/resourceSpecifier">
    <name>TutorialTypeSystem</name>
    <description>Type System Definition for the tutorial examples - 
        as of Exercise 1</description>
    <vendor>Apache Software Foundation</vendor>
    <version>1.0</version>
    <types>
      <typeDescription>
        <name>org.apache.uima.tutorial.RoomNumber</name>
        <description></description>
        <supertypeName>uima.tcas.Annotation</supertypeName>
        <features>
          <featureDescription>
            <name>building</name>
            <description>Building containing this room</description>
            <rangeTypeName>uima.cas.String</rangeTypeName>
          </featureDescription>
        </features>
      </typeDescription>
    </types>
  </typeSystemDescription>
```

```Java
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 * 
 *   http://www.apache.org/licenses/LICENSE-2.0
 * 
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

package org.apache.uima.tutorial.ex1;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

import org.apache.uima.analysis_component.JCasAnnotator_ImplBase;
import org.apache.uima.jcas.JCas;
import org.apache.uima.tutorial.RoomNumber;

/**
 * Example annotator that detects room numbers using Java 1.4 regular expressions.
 */
public class RoomNumberAnnotator extends JCasAnnotator_ImplBase {
  private Pattern mYorktownPattern = Pattern.compile("\\b[0-4]\\d-[0-2]\\d\\d\\b");
  private Pattern mHawthornePattern = Pattern.compile("\\b[JG1-4][1-2NS]-[A-Z]\\d\\d\\b");
  /**
   * @see JCasAnnotator_ImplBase#process(JCas)
   */
  public void process(JCas aJCas) {
    // get document text
    String docText = aJCas.getDocumentText();
    // search for Yorktown room numbers
    Matcher matcher = mYorktownPattern.matcher(docText);
    while (matcher.find()) {
      // found one - create annotation
      RoomNumber annotation = new RoomNumber(aJCas);
      annotation.setBegin(matcher.start());
      annotation.setEnd(matcher.end());
      annotation.setBuilding("Yorktown");
      annotation.addToIndexes();
    }
    // search for Hawthorne room numbers
    matcher = mHawthornePattern.matcher(docText);
    while (matcher.find()) {
      // found one - create annotation
      RoomNumber annotation = new RoomNumber(aJCas);
      annotation.setBegin(matcher.start());
      annotation.setEnd(matcher.end());
      annotation.setBuilding("Hawthorne");
      annotation.addToIndexes();
    }
  }
}
```



### Example 2 (passing parameters to an annotator)
# Migrating your existing UIMA pipeline to CSE
1. Have to use UIMA-fit style of declaring type system in META-INF/org.uimafit/types.txt (see slides)
2. Have to use UIMA-fit hierarchy of cas_consumerimpl annotators etc. in order for it to work in the pipeline
* initialize() -> initialize(UimaContext context)
* initialize takes argument UimaContext context
* instead of processCas() -> process()


3. Collection reader has to extend AbstractCollectionReader
+ can not use out-of-the-box UIMA collection readers
+ implement method getNextElement
* returns the next data element in the pipeline
* This is instead of using getNext(jcas)
+ Override and call super of initialize


# FAQ

# Internal NSFAQ
+ Can we provide a reference to the original homework documents
+ Organization for the wiki: should it be decentralized? (i.e., each wiki is responsible for its own content). Or centralized? (i.e., one big wiki for all the repositories used in the tutorial with references to those repositories). 

# References

[1] (Session 12: Configuration Space Exploration (SE class)) - (SE)
[2] (Elmer's technical report) - (E)
[3] (Zi's Slides) - (Z)
[4] Zi HW0 - (hw0)
[5] Zi HW1 - (hw1)
[6] Zi HW2 - (hw2)
[7] [UIMA SDK Tutorial](http://uima.apache.org/d/uimaj-2.4.0/index.html) (USDK)