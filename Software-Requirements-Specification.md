



For SRS documentation


- [SRS.docx.pdf](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/files/10196610/SRS.docx.pdf)


----------------------------------------------------------------------

# **Software Requirements Specification**
![](https://upload.wikimedia.org/wikipedia/tr/2/21/%C3%87ankaya_%C3%9Cniversitesi_logo.png)

                                                                                        
**ÇANKAYA UNIVERSITY**

##            **WebAI**

##  **Web Categorization with Data Science**

  
[Sevgi Koyuncu Tunç](sevgik@cankaya.edu.tr)          Supervisor

[Nurdan Saran](http://academic.cankaya.edu.tr/~buz/)  Co-Supervisor


##             Team Members 

- [Beril Erken](https://github.com/berilerken)      201928015  

- [Gözde Ataç](https://github.com/gozdeatac)      201911010

- [Yasmin Çınar](https://github.com/yasuolina) ­    201928009 




_ÇANKAYA University­ Department of Computer Engineering & Software Engineering_

_Final Project_

_Fall 202_


----------------------------------------------------------------------------------------

## CONTENTS


[Introduction](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#introduction) -------------------------------------2

[Problem Definition](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#problem-definition) -------------------------------2

[System Overview](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#system-overview) ----------------------------------3

[Definitions, Acronyms, and Abbreviations](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#definitions-acronyms-and-abbreviations) ---------4

[Assumptions and Dependencies](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#assumptions-and-dependencies) ---------------------5

[Overall Description](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#overall-description) ------------------------------5

Product Functions --------------------------------6

Use­Case Model Survey -----------------------------7

Interfaces --------------------------------------12

User Interfaces ---------------------------------12

Hardware Interfaces -----------------------------16

Software Interfaces -----------------------------16

Communications Interfaces -----------------------17

Constraints -------------------------------------17

Specific Requirements ---------------------------18

Functional Requirements -------------------------18

System and Web Page Requirements ----------------18

Non­Functional Requirements ----------------------20

Usability ---------------------------------------20

Reliability -------------------------------------20

Performance -------------------------------------20
    
Supportability ----------------------------------21

Data Model and Description ----------------------21

Activity Diagram --------------------------------23

Data Science Lifecycle --------------------------24

References --------------------------------------25






## Introduction 


The growth of the Internet and its widespread use for new purposes day by day cause the number of websites with different content to increase rapidly. There are many web pages with harmful content as well as those with useful content. Since new ones are added to these web pages every day, people cannot determine the types of content manually, and administrative measures are insufficient to protect these sites from harm or waste of time. In addition, such categories constitute a crime in the Republic of Turkey.
 
Every Internet service provider serving in our country offers a number of secure internet solutions in order to take precautions against this situation. However, these solutions are neither comprehensive nor customizable. Another use case for website classification is marketing. For example, an advertiser can classify potential publishers into categories and then select those websites for placement of ads that are in the same category as the client which wants to place ads.
 
As the WebAI project, our aim is to provide the user with the most reliable search engine service. Our project scope aims to reach the most accurate result by categorizing the websites accessed in Turkey. With the machine learning algorithms we use, we categorize the websites with various methods and design an interface that can be easily accessed by the user. With these categories, the user will be able to see the reliability of the URL address they want to access, give feedback to the search engine and access accuracy rates analysis. Thus, with WebAI, they will be able to see categories such as suicide and fraud, which constitute crimes according to the Constitution of the Republic of Turkey, and avoid them in digital environments. In the 21st century, where the digital world has developed so much, anyone who does not have media literacy and does not have sufficient knowledge about cyber security will be able to provide reliable and accurate access, regardless of age and region. As WebAI, our mission is to create a web platform where everyone can have equal and reliable access.
 


## Problem Definition


In this study, we aim to classify websites based on text using machine learning methods. This   way, harmful web pages will be blocked, and the category structure will enable easier access to the searched result on the internet.
There are harmful contents that the internet offers to the user on digital platforms day by day. 


In addition, these contents, which are legally considered a crime in Turkey, are specified in the Law No. 5651. These;
● Suicide
● Child sexual abuse
● Facilitating the use of drugs or stimulants
● Supply of substances harmful to health
● Obscenity
● Prostitution
● Providing a place and opportunity for gambling

The WebAI project aims to identify these categories and present them to the user, giving messages that it would be beneficial not to access these categories. Thus, the user will be protected from harmful content on the internet.


## System Overview


The WebAI search engine system has a user-friendly interface and provides the user with the most accurate analysis and web categories. The categories offered by the system, if the user entered a secure URL address, categorize the relevant categories according to the prohibited items specified in 1.1 , if the user reached an unsafe address. 

After the user reaches the category of the address the user is searching for on the system, the user can give feedback to our WebAI project and examine the total feedback evaluation. The user shares the accuracy rate of the categories offered by the Machine Learning Algorithms used by the WebAI search engine and provides a transparent and reliable service.

The requirements and interfaces planned for the web system we have designed are shared in detail in this study. The Machine Learning algorithms to be used will be obtained by cleaning and processing the data set and the most reliable solutions for the request will be determined.



## Definitions, Acronyms, and Abbreviations


The document contains words and abbreviations related to computer science. The terms and abbreviations are the following ones:


**GLOSSARY | DEFINITION**

Deep Learning | A machine learning method that stimulates the neural network in  human brain

Python | One of the most commonly used programming languages.

NLP | Natural Language Processing

Autoencoder | The core part of the neural network system that is used in deep learning.

Classifier | An algorithm used in Statistics and Machine Learning areas to divide the data in two or more classes.

Word2Vec | A matrix representation of words and their meaning similarities.

Kernel | The lowest level of easily replaceable software that interfaces with the hardware in your computer.

IEEE | Institute of Electrical and Electronics Engineers

API | Application Program Interface

Tokenizer | A component that breaks up a sequence of string into pieces such as words, phrases, symbols and other elements called tokens.



## Assumptions and Dependencies


● The prediction algorithm is for the Turkish URL address.

● The interface of the resulting system will be easy to use and accessible without a time or location constraint.

● The user must have Google Chrome as a Web Browser.

● The application requires a stable network connection because of network access for the web engine.



## Overall Description


In this work, the subject of how automatic web page categorization using machine learning and natural language processing methods for text classification may be handled. A few techniques for classifying texts using machine learning and natural language processing are investigated. 
A general approach to automatically categorizing online pages is suggested from this and tested on actual web pages.

This report's suggestion for categorizing web pages automatically is based on modern techniques for doing automatic text classification.
This includes extracting the textual, natural language content from the web page and using natural language processing methods to encode the document as a feature vector. The approach utilized in this report is briefly described in this subsection.


![](https://docs.google.com/document/d/1xR2Q98qCdVLTO_gyJln4MLRgPzkfupoT/edit#heading=h.tt84lmzef7dv)










































































































































































































































































































































































































































































































































































































































