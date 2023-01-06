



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

[Product Functions](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#product-functions) --------------------------------6

[Use­Case Model Survey](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#use-case-model-survey) -----------------------------7

[Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#interfaces) --------------------------------------12

[User Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#interfaces) ---------------------------------12

[Hardware Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#software-interfaces) -----------------------------16

[Software Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#software-interfaces) -----------------------------16

[Communications Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#software-interfaces) -----------------------17

[Constraints](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#specific-requirements) -------------------------------------17

[Specific Requirements](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#specific-requirements) ---------------------------18

[Functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#functional-requirements) -------------------------18

[System and Web Page Requirements](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#functional-requirements) ----------------18

[Non­Functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#nonfunctional-requirements) ----------------------20

[Usability](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#nonfunctional-requirements) ---------------------------------------20

[Reliability](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#nonfunctional-requirements) -------------------------------------20

[Performance](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#nonfunctional-requirements) -------------------------------------20
    
[Supportability](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#nonfunctional-requirements) ----------------------------------21

[Data Model and Description](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#-data-model-and-description) ----------------------21

[Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#-data-model-and-description) --------------------------------23

[Data Science Lifecycle](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Requirements-Specification#-data-model-and-description) --------------------------24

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


![1](https://user-images.githubusercontent.com/74555279/210991722-ac12cf12-0fff-48c2-8d6e-fa86341dce2c.png)



<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7fbb5460-7fff-e965-726a-d3012a6e2854"><br /><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 21.700000000000003pt;padding-left: 4.549999999999997pt;" aria-level="2"><h2 dir="ltr" style="line-height:1.2;text-align: justify;margin-top:3.8pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Product Functions</span></h2></li></ol><p dir="ltr" style="line-height:1.5;margin-left: 11.25pt;margin-right: 17.45pt;text-align: justify;margin-top:6.9pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Major functions of the product and brief descriptions of these functions can be found in this section. Also detailed diagrams and descriptions can be found in subsections of this section.</span></p><br /><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">

ID | Function | Description
-- | -- | --
1 | Check the category of a URL | Entering the URL of the website and searching the category
2 | Check the categories of multiple URLs | Entering the csv/excel URL lists of the websites and searching the categories
3 | Predict the Categories | System predict the categories of the website(s) and return them
4 | Give feedback about categorization service | User gives feedback
5 | View Contact Info | User press the “Contact” button and system will return the “Contact” page
6 | View Team | User press the “Team” Button and system will return the “Team” page
7 | View the system details | User press the “About” button and system will return the system details


* ## **Use Case Model Survey**

This section includes use case diagrams and their detailed descriptions of the functions that are mentioned in section 2.1.

![image](https://user-images.githubusercontent.com/74555279/210995037-5c67e9b6-d506-4be3-9c88-f0e3bc304f18.png)



</div><br /><br /><br /><br /<br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 21.700000000000003pt;padding-left: 4.549999999999997pt;" aria-level="2"><h2 dir="ltr" style="line-height:1.2;margin-top:9.2pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Interfaces</span><span style="font-size:13.5pt;font-family:Arial;color:#ff0000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></h2></li></ol><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 29.200000000000003pt;padding-left: 13.299999999999997pt;" aria-level="3"><h3 dir="ltr" style="line-height:1.2;text-align: justify;margin-top:10.15pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">User Interfaces</span></h3></li></ol><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">In our system, the user interface is one of the important keys to reduce complexity and increase ease of use of the system. We have designed a user-friendly and easy-to-access system in WebAI interfaces. Our system has the aim of achieving the most reliable and accurate result for users. In addition, the user must log into the system with a computer. On the other hand, our system will not support any custom interface on mobile. When the user logs in to the WebAI page, he or she can search for any link in the browser and reach the category/related categories. In addition, you can reach the feedback page to evaluate the result you are looking for, and the team and about us sections for detailed communication about the system with our easy On the WebAI home page, the user can run our reliable search engine in the system by copying the link URL address they want or typing the name of the website they are looking for. The Contact and About buttons at the top of the home page open new web pages where the purpose and scope of the WebAI project are introduced, and the team and contact information are included. When the WebAI logo in the upper right corner of each link entered in the system is clicked, the system redirects the user back to the home page to the search engine.</span></p><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">When the user adds the link or address to the search section, there are two possible web pages that may appear. A reliable web page displays the message</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> &quot;This website is safe, you can access&quot;</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, indicating that the user is safe, and the relevant categories are located below the message. If the user wants to reach an insecure link or address, the user will see the</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> &quot;This website is unsafe&quot; </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">message along with the relevant category title declared as harmful/banned according to the Information Technologies and Communication Authority and the Turkish Constitution. If you want to evaluate the user's search and give feedback, click the </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&quot;give feedback&quot; </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">button and an evaluation pop-up screen will appear. This rating can only be filled once to obtain accurate analysis for each webpage that users access.</span></p><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Our aim is to ensure that the user reaches the most reliable and accurate result and avoids digital content that may be damaged. The fact that the WebAI search engine has a fast and understandable interface can be described as user-friendly.</span></p><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:576px;height:323px;"><img src="https://lh5.googleusercontent.com/yDVKnv0r0u6YJa9fFz-RISU2cp7oO0mk7CMXKkDGVJOT-ivuXLpEqV4YLFxOFF7juItafpm_Np-_BsQY3egwhstdGu5JLLxf2WyTe-QK-QHL_v4XiQfbukUgpGb-1EQcsaiYCeQcd5kInvjveC9aKAHY5KFoa-Fqq2hWKdJAmpNLpxClyqPe86BG2MR7BDqZ" width="576" height="323" style="margin-left:0px;margin-top:0px;" /></span></span></p><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;Figure 1:</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> Home Page of WebAI</span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:574px;height:323px;"><img src="https://lh4.googleusercontent.com/Pg6KiDUKDcNc8Wmq59zg7hzFOm4v0QvlWOkdhWMZfWiCYotdcmBKab6bnfpj6auUt006l30qPuE8c7h9FYOqJ0EhGQBBtXnWBJ-zOvzGrAh4K_gzOfIvZJB_VuqAmalGTuXRCrc7eBwWUx8OvG2vp5cMKN7RwLnGewO7UknjtmgMHhysQ8yrEGMoSuuL0I3O" width="574" height="323" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;Figure 2:</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> About Interface of WebAI</span></p><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:576px;height:324px;"><img src="https://lh3.googleusercontent.com/l4r94fyWJVuJ_v82pHJi3E3mzLjP4bzyIG3BqyB_iWstXNaXOVYxKwzXkG20Ux-72DjEbJNsbVySE0UOfVPaYEOhcsVwhq7iJ0XJRT4FmMvL0BOdOzBnFp-h6d4ANKrGK-9rZstAO_zUe_8khgeTSuMY4XRpAgYDF11CvJpK3YnN00kidBj0cBAKl_epKkJk" width="576" height="324" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;Figure 3:</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> Team Page Interface</span></p><br /><p dir="ltr" style="line-height:0.072;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:577px;height:323px;"><img src="https://lh6.googleusercontent.com/gUfkHtGw4L0IcEq4ZcSl67XayfZk_tF1uRCbNRRmTz_p44Xje-3hATsJosWy2c85-jrAGy47gqr-60WNGbaAuSXstvlnjMVbKSs0IreXHKwzJxuZSfRkZjzbZhpNcBjojv5AcwRba_NO39vsUnbFlcuYkDgscjEZsEbhNU8iFAwDO67qfUHrp4ZYQd2XL1qM" width="577" height="323" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;Figure 4:</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> Contact Page Interface</span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:578px;height:325px;"><img src="https://lh6.googleusercontent.com/U6q0ZOv1UlJAl-IJybNmBmjXsuGjU6TiJP7Lop3ijdZBrP0oLUO9iPtEvcX2flJdJo18SXZuJ62413iHKGff9udpAsablQTa8BNRL2ZK_mpnufRzlAzMOi_KqG7kE-NCVZD37cr12l0bIJ-i_lRlrCYDJ9V2XlLBH8u23hXU5eR9hKh8Dam-pABKovo6V8Jc" width="578" height="325" style="margin-left:0px;margin-top:0px;" /></span></span></p><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Figure 5:</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> Safe Page Interface</span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:581px;height:327px;"><img src="https://lh3.googleusercontent.com/XDkfayv6DoPqAdJfHd2B2_jwMEUr5IrZq8KZF72dqMl16wOERtrpup50MhYkL_CoPDiDPexDDlq9olVLF2_qgK1-gYmOMlGXpZ9XtN3C5UmgtnZ8u-vmNRny6SisfSwP7nZC2RLZbHE-KGuP3C6ihXSh00-ZUrVzkLIkNZLil9NWXJdaJ1s29yNseiOu3qbM" width="581" height="327" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;Figure 6:</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> Unsafe Page Interface</span></p><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:580px;height:325px;"><img src="https://lh3.googleusercontent.com/oztEk4QD8jZtgWLAWMBZZIc9aH40taY9vmQaC--n8Yk5-ji5g3DxaLLgPO5ruKgp8MGyTzAmwoWgQU32nuC5I54IYfH3hU5LpqdPx07ANEryeLPwZpz8lIFfpDshs3bn360Ee6TiNbFQXg9IoSp0UGFn4_jnX5MXX_V-QHZSX2tQM4iRNhLNuR9FZ25ExUvs" width="580" height="325" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><span style="border:none;filter: opacity(0.23);display:inline-block;overflow:hidden;width:436px;height:436px;"><img src="https://lh6.googleusercontent.com/JEwunortk9QpHN67Q_0nEqC5BgQFgg6WiFsAv3WZ0Qfatfs4cjDiZrHtEe4ubrF0Hvhcp0UrUiKb22VspqZ2XbWkwjSxfOTxMBS7kEj4nzEvsVUNekJhmTLSDO7roh0pxILjJYGbU6PqYkifSpDZndgdpZrH0OI9k57Md0wyqenScsvs9frqoQRnjwIOqJeC" width="436" height="436" style="margin-left:0px;margin-top:0px;" /></span><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Figure 7:</span><span style="font-size:10pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> User Feedback Pop-up Interface</span></p><br /><br /><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 29.200000000000003pt;padding-left: 13.299999999999997pt;" aria-level="3"><p dir="ltr" style="line-height:1.2;margin-top:6.75pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Hardware Interfaces</span></p></li></ol><p dir="ltr" style="line-height:1.2;margin-top:6.75pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This web software runs on computers, unfortunately, mobile phones are not suitable for analyzing the links we run in our web interface, training and testing with Artificial Intelligence algorithms. Since our WebAI application runs on the web page, all servers must be connected to the internet.</span></p><p dir="ltr" style="line-height:1.2;margin-top:6.75pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Provided with internet, LAN and Ethernet CrossCables (server connected) for better and more stable connection. For cable users, the recommended cable length is at least 12 meters for the best experience.</span></p><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="3"><li dir="ltr" style="list-style-type:decimal;font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 29.200000000000003pt;padding-left: 13.299999999999997pt;" aria-level="3"><h3 dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Software Interfaces</span></h3></li></ol><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Since the system is computer supported, it is provided via a web browser. If you try to access the website from a mobile phone (via mobile application), the system does not allow access to the links you use in the search engine, because the software architecture is based on the web. Since our system aims to provide a secure search engine service, it can be easily accessed through up-to-date search engines. (Google Chrome, Microsoft Edge...)&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">In order for the user to reach the most reliable and accurate result, we develop the URL data we have as a result of prepare-train-test-validate processes with Machine Learning algorithms.</span></p><br /><br /><br /><br /><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="4"><li dir="ltr" style="list-style-type:decimal;font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 29.200000000000003pt;padding-left: 13.299999999999997pt;" aria-level="3"><h3 dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Communications Interfaces</span></h3></li></ol><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The user does not need to create any registration in order to log in to the system. When it reaches the WebAI search engine with an up-to-date browser, it can search as it wishes. The e-mail accounts registered on the browser that the user uses for access are stored with reliable access. In case the system prefers to give feedback to the user, it will create a popup automatic message via this button and display a screen for voting. When the user votes, he can also display the total rate.</span><span style="border:none;filter: opacity(0.23);display:inline-block;overflow:hidden;width:436px;height:436px;"><img src="https://lh6.googleusercontent.com/JEwunortk9QpHN67Q_0nEqC5BgQFgg6WiFsAv3WZ0Qfatfs4cjDiZrHtEe4ubrF0Hvhcp0UrUiKb22VspqZ2XbWkwjSxfOTxMBS7kEj4nzEvsVUNekJhmTLSDO7roh0pxILjJYGbU6PqYkifSpDZndgdpZrH0OI9k57Md0wyqenScsvs9frqoQRnjwIOqJeC" width="436" height="436" style="margin-left:0px;margin-top:0px;" /></span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">As the WebAI system is a reliable web search engine, it supports IEEE and ISO internet protocols, networks. It supports HTTP connections and categorizes those they do not find reliable thanks to Artificial Intelligence created with Machine Learning algorithms.</span></p><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span><span style="font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;2.3</span><span style="font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> </span><span style="font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Constraints</span></p><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 11.25pt;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0.45pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Hardware:</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> Users can use the Artificial Intelligence prediction system in search engines.</span></p></li></ul><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 11.25pt;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0.45pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Software: </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">System software is effective and usable for each user.&nbsp;</span></p></li></ul><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 11.25pt;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0.45pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Operating System: </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The web page system will be supported by all internet explorers.&nbsp;</span></p></li></ul><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 11.25pt;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0.45pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Submitted File Types and Size:&nbsp; </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system can accept csv, excel file format upload with max 2 MB storage.</span></p></li></ul><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 11.25pt;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0.45pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Privacy:</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> No user information will be needed and used in our system.</span></p></li></ul><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 11.25pt;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0.45pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Programming Language: </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">WebAI system uses HTML5, JavaScript, ASP .net and PHP as programming languages.&nbsp;</span></p></li></ul><br /><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 14.949999999999996pt;" aria-level="1"><h1 dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Specific Requirements</span></h1></li><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -14.299999999999997pt;padding-left: 4.549999999999997pt;" aria-level="2"><h2 dir="ltr" style="line-height:1.2;margin-top:10.65pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Functional Requirements</span></h2></li></ol></ol><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12.499999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 29.200000000000003pt;padding-left: 13.299999999999997pt;" aria-level="3"><h3 dir="ltr" style="line-height:1.2;margin-top:3.5pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">System and Web Page Requirements</span></h3></li></ol><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.1</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> The system should check if the URL addresses are safe or usable.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">If the connection is broken or invalid access message may be generated.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.2 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system reaches the pre-categorized and taught link to the machine with the search button.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">It gives a message to the user according to whether the web page is safe or not.</span></p><br /><span style="border:none;filter: opacity(0.23);display:inline-block;overflow:hidden;width:436px;height:436px;"><img src="https://lh6.googleusercontent.com/JEwunortk9QpHN67Q_0nEqC5BgQFgg6WiFsAv3WZ0Qfatfs4cjDiZrHtEe4ubrF0Hvhcp0UrUiKb22VspqZ2XbWkwjSxfOTxMBS7kEj4nzEvsVUNekJhmTLSDO7roh0pxILjJYGbU6PqYkifSpDZndgdpZrH0OI9k57Md0wyqenScsvs9frqoQRnjwIOqJeC" width="436" height="436" style="margin-left:0px;margin-top:0px;" /></span><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.3 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system must categorize and message the user before gaining access. Category is shown according to the message the user accessed.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.4 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system allows the user to evaluate the system and provides feedback button access.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Users can create a rate and view the total rate using a feedback button.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.5 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The user must receive messages from the system.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">If it gives feedback and uses the link in the system, it receives the relevant messages from the system.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.6 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The user can access the application details with the existing contact and about sections in the system.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.7</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> The user can experience a secure search with the web protocols used.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.8 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The user may encounter pop-ups in the system.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">In case of giving feedback, he/she can access this screen with user-friendly interfaces.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.9 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The user can access web pages related to the buttons on the contact page.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">When you click on the buttons of the contact addresses, you are directed to the relevant links.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The user can access the accuracy rate of the result while having a safe search opportunity.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.10 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The user can return to the homepage with the WebAI logo from any web page they are on.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.11 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system should analyze the feedback results accurately.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.12 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system should evaluate the votes in the feedback given by the users and create a percentage.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The votes given should be collected and the total rate should be calculated by the system and presented to the user in a popup.</span></p><br /><span style="border:none;filter: opacity(0.23);display:inline-block;overflow:hidden;width:436px;height:436px;"><img src="https://lh6.googleusercontent.com/JEwunortk9QpHN67Q_0nEqC5BgQFgg6WiFsAv3WZ0Qfatfs4cjDiZrHtEe4ubrF0Hvhcp0UrUiKb22VspqZ2XbWkwjSxfOTxMBS7kEj4nzEvsVUNekJhmTLSDO7roh0pxILjJYGbU6PqYkifSpDZndgdpZrH0OI9k57Md0wyqenScsvs9frqoQRnjwIOqJeC" width="436" height="436" style="margin-left:0px;margin-top:0px;" /></span><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.13 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system should give the percentage of success of the prediction algorithms developed with Machine Learning.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">If the user enters the URL link, this rate should be displayed in order to inform the user.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.14 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system gives a single response right to the user who gives feedback.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">For the reliability of the total rate generated in the system, the user can only cast one vote for each web search.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.15 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system creates prediction algorithms to categorize malicious websites.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.16 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system separates harmful websites into prohibited categories according to the Constitution of the Republic of Turkey.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.17 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system categorizes harmless websites according to the Machine Learning techniques it uses.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Creates related categories with keywords on the main pages of web pages.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.18 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Since the system does not contain a user login and registration system, it does not contain any extra data in the database.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.19 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">System can accept any csv/excel files.</span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Files size can be maximum 2 MB.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 47.25pt;margin-right: 25.4pt;margin-top:0.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1.1.20 </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">System can predict which upload csv files and into a database.</span></p><br /><br /><br /><br /><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 21.700000000000003pt;padding-left: 4.549999999999997pt;" aria-level="2"><h2 dir="ltr" style="line-height:1.2;margin-top:9.25pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13.5pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Non­Functional Requirements</span><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></h2></li></ol><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 29.200000000000003pt;padding-left: 13.299999999999997pt;" aria-level="3"><h3 dir="ltr" style="line-height:1.2;margin-top:7.15pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Usability</span></h3></li></ol><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 16.5pt;margin-top:7.1pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system should be easy to use. The user should reach the categorization and type (fraud or safe) of the website easily which means without performing lots of steps because one of the usability&rsquo;s metrics is timesaving.</span><span style="border:none;filter: opacity(0.23);display:inline-block;overflow:hidden;width:436px;height:436px;"><img src="https://lh6.googleusercontent.com/JEwunortk9QpHN67Q_0nEqC5BgQFgg6WiFsAv3WZ0Qfatfs4cjDiZrHtEe4ubrF0Hvhcp0UrUiKb22VspqZ2XbWkwjSxfOTxMBS7kEj4nzEvsVUNekJhmTLSDO7roh0pxILjJYGbU6PqYkifSpDZndgdpZrH0OI9k57Md0wyqenScsvs9frqoQRnjwIOqJeC" width="436" height="436" style="margin-left:0px;margin-top:0px;" /></span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 17.3pt;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system should inform the user about status of progress such as when the method is running in the background to search the website category.(Showing pop-up for Loading process)</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 17.3pt;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system should give a chance to users about existing or canceling options in case of their mistakes.(undo redo buttons)</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 17.3pt;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system should use traditional </span><a href="https://www.nngroup.com/articles/error-message-guidelines/" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">error message</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> visuals; such as bold, red text. Error messages need to be written in simple English, accurately describe the issue, and effectively provide a solution.</span></p><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 29.200000000000003pt;padding-left: 13.299999999999997pt;" aria-level="3"><h3 dir="ltr" style="line-height:1.2;margin-top:0.05pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Reliability</span></h3></li></ol><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 13.35pt;text-align: justify;margin-top:7.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The primary reliability issue is the consistency of the measurements made by the research tools, the findings of the data analyses, and the study conclusions.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 13.35pt;text-align: justify;margin-top:7.05pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Due to this software will be developed with machine learning, feature engineering and deep learning techniques; there is no certain reliable percentage that is measurable.</span></p><br /><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 17.6pt;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Also, user feedback will be used to improve the result of categorization and measure reliability. For example, after the search process is completed, there will be an option to confirm programs output like the result is related with content of the website or not.</span></p><br /><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="3"><li dir="ltr" style="list-style-type:decimal;font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 29.200000000000003pt;padding-left: 13.299999999999997pt;" aria-level="3"><h3 dir="ltr" style="line-height:1.2;text-align: justify;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Performance</span></h3></li></ol><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 17.95pt;text-align: justify;margin-top:7.1pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Calculation time and response time should be as little as possible, because one of the software&rsquo;s features is timesaving. Whole cycle of categorizing a page should not be more than 10 seconds.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 17.95pt;text-align: justify;margin-top:7.1pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Passing over of response time can be acceptable (20 seconds) if the website doesn&rsquo;t contain&nbsp;</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span></p><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 17.95pt;text-align: justify;margin-top:7.1pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">the keywords which our algorithm uses. To avoid any kind of weaknesses, algorithms should be trained with many different kinds of keywords/terms.</span></p><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="4"><li dir="ltr" style="list-style-type:decimal;font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 29.200000000000003pt;padding-left: 13.299999999999997pt;" aria-level="3"><h3 dir="ltr" style="line-height:1.2;text-align: justify;margin-top:3.25pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Supportability</span></h3></li></ol><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 17.55pt;text-align: justify;margin-top:7.1pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The system should require Python knowledge for maintenance. If any problem occurs in data science methods , it requires code knowledge and data science background to solve. Evaluating the feedback of users, algorithms/methods can be improved to optimize program results.</span></p><br /><p dir="ltr" style="line-height:1.2349999999999999;margin-left: 11.25pt;margin-right: 17.55pt;text-align: justify;margin-top:7.1pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Also, IronPython knowledge is required if there will be a need to change the GUI of the program. (To increase usability or fix any issue related with user interface)</span><span style="border:none;filter: opacity(0.23);display:inline-block;overflow:hidden;width:436px;height:436px;"><img src="https://lh6.googleusercontent.com/JEwunortk9QpHN67Q_0nEqC5BgQFgg6WiFsAv3WZ0Qfatfs4cjDiZrHtEe4ubrF0Hvhcp0UrUiKb22VspqZ2XbWkwjSxfOTxMBS7kEj4nzEvsVUNekJhmTLSDO7roh0pxILjJYGbU6PqYkifSpDZndgdpZrH0OI9k57Md0wyqenScsvs9frqoQRnjwIOqJeC" width="436" height="436" style="margin-left:0px;margin-top:0px;" /></span></p><br /><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="4"><li dir="ltr" style="list-style-type:decimal;font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 21.700000000000003pt;" aria-level="1"><h2 dir="ltr" style="line-height:1.2;text-align: justify;margin-top:9.3pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">. Data Model and Description</span></h2></li></ol><br /><br /><p dir="ltr" style="line-height:1.5;margin-left: 11.25pt;margin-right: 17.2pt;text-align: justify;margin-top:6.9pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Nowadays, categorizing websites has become a critical task in a variety of scenarios. Websites make a huge amount of information publicly available, which might be utilized, for instance, to conduct statistical surveys while saving money.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.5;margin-left: 11.25pt;margin-right: 17.2pt;text-align: justify;margin-top:6.9pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">However, it is necessary to filter through that huge amount of data to find the relevant information for the particular category. This proves to be a difficult challenge in real life. In this paper, we suggest a practical method for categorizing websites based on the automatic production of data records that contain a comprehensive summary of each website's content.</span></p><br /><p dir="ltr" style="line-height:1.5;margin-left: 11.25pt;margin-right: 17.2pt;text-align: justify;margin-top:6.9pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Web scraping and text recognition are used to get this, then there are a number of difficult text mining and feature engineering stages. When such records are created, we classify the websites based on the element of interest using classification algorithms. Convolutional neural networks, support vector machines, random forests, and logistic classifiers are all evaluated in this task.</span></p><br /><br /><br /><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12.499999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:697px;height:871px;"><img src="https://lh3.googleusercontent.com/qNttnxdpRqQ8E5B5y7vQ-pcxYYTxrfXeum5OC570CzXXqiwhWTIYU2wiYOScdllnQ2ljrP48OhM1EuNEvQbW6FUACATWvMPAZiL6fNFe3ND-gXNaiStw204B0tiLyy3TrYE5zUBDYcafbI_lcxO9UlpTLBi77Pa_fXwvzPsWGsEVFyxgC7ePQvp-bOA_1DaK" width="697" height="871" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12.499999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:12.499999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;</span><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;4.1 Activity Diagram</span><span style="font-size:12.499999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12.499999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:586px;height:834px;"><img src="https://lh4.googleusercontent.com/NDl7gpeokaUvMYtEZlldsfHQ86TN0nNJ5F3XJp6yHqty7d2C5fUuWNy1U-hB7Ol-iGOvliTFGHstUJi8auwxmv0q8zfWxPjGXiD5BbGU2nOoHOkf8n7lIH7H_hyayLl-r232xvAPOF6xeD-CQnF4ntqMnf8oou2pL1v0wwa3EtjxUbyou289wQs--W_b9Kmh" width="586" height="834" style="margin-left:0px;margin-top:0px;" /></span></span></p><p dir="ltr" style="line-height:1.2;margin-top:0.1pt;margin-bottom:0pt;"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:0.1pt;margin-bottom:0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.2 Data Science Lifecycle</span></p><br /><br /><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0.1pt;margin-bottom:0pt;"><span style="font-size:13pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:726px;height:541px;"><img src="https://lh3.googleusercontent.com/3xPH6vRIjCFSMEgnAgABy8lhFD9hzSMfofCkSJrRz0n6ufQzcKDwBb4YFb4FEZqeP2RqAM2p7mbuzM_yN7ux0_HtIQyMmCuJq5PI8Aixqd6YIC-UA4XAr4VrB3YSUn-q449srCMvsgd-pTSCSBfwQvg4PzMBQEnFpPPVyQ3uL2SJPmpopkK58IBRiegYdTzz" width="726" height="541" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="5"><li dir="ltr" style="list-style-type:decimal;font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 14.950000000000003pt;" aria-level="1"><h1 dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">. References</span></h1></li></ol><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -6.75pt;" aria-level="1"><p dir="ltr" style="line-height:1.5;margin-right: 27.1pt;margin-top:7.55pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">IEEE Guide for Software Requirements Specifications,&quot; in IEEE Std 830­1984 , vol., no., pp.1­26, Feb. 10 1984, doi: 10.1109/IEEESTD.1984.119205,</span></p></li></ol><p dir="ltr" style="line-height:1.2;margin-left: 11.25pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">URL: </span><a href="http://ieeexplore.ieee.org/stamp/stamp.jsp?tp&amp;arnumber=278253&amp;isnumber=6883" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#000080;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&amp;arnumber=278253&amp;isnumber=6883</span></a><span style="border:none;filter: opacity(0.23);display:inline-block;overflow:hidden;width:436px;height:436px;"><img src="https://lh6.googleusercontent.com/JEwunortk9QpHN67Q_0nEqC5BgQFgg6WiFsAv3WZ0Qfatfs4cjDiZrHtEe4ubrF0Hvhcp0UrUiKb22VspqZ2XbWkwjSxfOTxMBS7kEj4nzEvsVUNekJhmTLSDO7roh0pxILjJYGbU6PqYkifSpDZndgdpZrH0OI9k57Md0wyqenScsvs9frqoQRnjwIOqJeC" width="436" height="436" style="margin-left:0px;margin-top:0px;" /></span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -6.75pt;" aria-level="1"><p dir="ltr" style="line-height:1.5;margin-right: 14.05pt;margin-top:10.2pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Appendix C of Don Widrig, Dean Leffingwell, &ldquo;Managing Software Requirements: A Unified Approach,&rdquo; Addison­Wesley Professional, Release Date: October 1999, ISBN: 0201615932.</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -6.75pt;" aria-level="1"><p dir="ltr" style="line-height:1.5;margin-right: 14.05pt;margin-top:10.2pt;margin-bottom:0pt;" role="presentation"><a href="https://medium.com/kaveai/web-scraping-453e96a86195" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://medium.com/kaveai/web-scraping-453e96a86195</span></a></p></li><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -6.75pt;" aria-level="1"><p dir="ltr" style="line-height:1.5;margin-right: 14.05pt;margin-top:10.2pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Diri, B., Buber, E., (2019). </span><span style="font-size:12pt;font-family:Arial;color:#111111;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Web Page Classification Using RNN, Yıldız Technical University, Computer Science, 2019. </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">[</span><a href="https://www.researchgate.net/publication/334474452_Web_Page_Classification_Using_RNN" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://www.researchgate.net/publication/334474452_Web_Page_Classification_Using_RNN</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">]</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -6.75pt;" aria-level="1"><p dir="ltr" style="line-height:1.5;margin-right: 14.05pt;margin-top:10.2pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Suleymanzade, S., Abdullayeva, F., (2021). Full Content-based Web Page Classification Methods by using Deep Neural Networks, Institute of Information Technology of ANAS, 2021. [</span><a href="http://www.iapress.org/index.php/soic/article/view/1056" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">http://www.iapress.org/index.php/soic/article/view/1056</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">]</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -6.75pt;" aria-level="1"><p dir="ltr" style="line-height:1.5;margin-right: 14.05pt;margin-top:10.2pt;margin-bottom:0pt;" role="presentation"><a href="https://ieeexplore.ieee.org/author/37085847879" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Chanakitkarnchok</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, A., </span><a href="https://ieeexplore.ieee.org/author/38234900700" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Nakorn</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, K., </span><a href="https://ieeexplore.ieee.org/author/37427605700" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Rajiv Boonchai</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, K., Automatic keyword extraction system for Thai website categorization system, </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Phuket, Thailand, 2017.</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> [</span><a href="https://ieeexplore.ieee.org/document/8096209" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://ieeexplore.ieee.org/document/8096209</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">]</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -6.75pt;" aria-level="1"><p dir="ltr" style="line-height:1.5;margin-right: 14.05pt;margin-top:10.2pt;margin-bottom:0pt;" role="presentation"><a href="https://ieeexplore.ieee.org/author/37698268700" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Pudaruth</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, R., </span><a href="https://ieeexplore.ieee.org/author/37085387736" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Youven</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, A., </span><a href="https://ieeexplore.ieee.org/author/37085394955" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Keshav</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, S., Using a thesaurus-based approach for the categorisation of websites, </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Noida, India, 2014.</span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> [</span><a href="https://ieeexplore.ieee.org/document/6897245" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://ieeexplore.ieee.org/document/6897245</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">]</span></p></li></ol></b><!--EndFragment-->
</body>
</html>












































































































































































































































































































































































































































































































































































































































Product Functions
Major functions of the product and brief descriptions of these functions can be found in this section. Also detailed diagrams and descriptions can be found in subsections of this section.



ID
Function
Description
1
Check the category of a URL
Entering the URL of the website and searching the category 
2
Check the categories of multiple URLs
Entering the csv/excel URL lists of the websites and searching the categories
3
Predict the Categories
System predict the categories of the website(s) and return them
4
Give feedback about categorization service
User gives feedback
5
View Contact Info
User press the “Contact” button and system will return the “Contact” page
6
View Team
User press the “Team” Button and system will return the “Team” page
7
View the system details
User press the “About” button and system will return the system details

















Use­Case Model Survey
This section includes use case diagrams and their detailed descriptions of the functions that are mentioned in section 2.1.





Check the category of a URL

Use Case ID
1
Use Case
Check the category of a URL 
Description
Entering the URL of the website and searching the category 
Actor
User
Trigger
User enters the website URL and press the search button
Primary Scenario
User opens the WebAI
User enters a website URL 
User press the search button
Exceptional Scenario
 None




Check the categories of multiple URLs

Use Case ID
2
Use Case
Check the categories of multiple URLs
Description
Entering the csv/excel URL lists of the websites and searching the categories
Actor
User
Trigger
User enters the file and press the search button
Primary Scenario
User opens the WebAI
User enters the file
User press the search button


Exceptional Scenario


None


Predict the Categories

Use Case ID
3
Use Case
Predict the Categories
Description
System predict the categories of the website(s) and return them
Actor
System
Trigger
User press the search button
Primary Scenario
User opens the WebAI
User enters a website URL/file 
User press the search button
System will automatically run the prediction codes in backend and find the related categories 
Exceptional Scenario
None



Give Feedback about categorization service

Use Case ID
4
Use Case
Give Feedback about categorization service
Description
User gives feedback
Actor
User
Trigger
User gives feedback
Primary Scenario
User opens the WebAI
User enters the website URL 
User press the search button
System will return the related categories of the website
User press the give feedback button
System open a pop-up screen
User will give feedback from the pop-up


Exceptional Scenario
None






View Contact Info

Use Case ID
5
Use Case
View Contact Info 
Description
User press the “Contact” button and System will return the Contact page
Actor
User
Trigger
User press the “Contact” button
Primary Scenario
User opens the WebAI
User press the “Contact” button
The system return to the “Contact” page
Exceptional Scenario
None



View Team

Use Case ID
6
Use Case
View Team 
Description
User press the “Team” button and System will return the Team page
Actor
User
Trigger
User press the “Team” button
Primary Scenario
User opens the WebAI
User press the “Team” button
The system return to the “Team” page
Exceptional Scenario
None





View System Details

Use Case ID
7
Use Case
View System Details
Description
User press the “About” button and system will return the system details
Actor
User
Trigger
User press the “About” button
Primary Scenario
User opens the WebAI
User press the “About” button
The system return to the system details 
Exceptional Scenario
None































Interfaces 

User Interfaces


In our system, the user interface is one of the important keys to reduce complexity and increase ease of use of the system. We have designed a user-friendly and easy-to-access system in WebAI interfaces. Our system has the aim of achieving the most reliable and accurate result for users. In addition, the user must log into the system with a computer. On the other hand, our system will not support any custom interface on mobile. When the user logs in to the WebAI page, he or she can search for any link in the browser and reach the category/related categories. In addition, you can reach the feedback page to evaluate the result you are looking for, and the team and about us sections for detailed communication about the system with our easy interface.


On the WebAI home page, the user can run our reliable search engine in the system by copying the link URL address they want or typing the name of the website they are looking for. The Contact and About buttons at the top of the home page open new web pages where the purpose and scope of the WebAI project are introduced, and the team and contact information are included. When the WebAI logo in the upper right corner of each link entered in the system is clicked, the system redirects the user back to the home page to the search engine.


When the user adds the link or address to the search section, there are two possible web pages that may appear. A reliable web page displays the message "This website is safe, you can access", indicating that the user is safe, and the relevant categories are located below the message. If the user wants to reach an insecure link or address, the user will see the "This website is unsafe" message along with the relevant category title declared as harmful/banned according to the Information Technologies and Communication Authority and the Turkish Constitution. If you want to evaluate the user's search and give feedback, click the "give feedback" button and an evaluation pop-up screen will appear. This rating can only be filled once to obtain accurate analysis for each webpage that users access.


Our aim is to ensure that the user reaches the most reliable and accurate result and avoids digital content that may be damaged. The fact that the WebAI search engine has a fast and understandable interface can be described as user-friendly.



 
                                                   Figure 1: Home Page of WebAI



                                                   Figure 2: About Interface of WebAI





                                                   Figure 3: Team Page Interface





                                                   Figure 4: Contact Page Interface


                                                   
                                                  Figure 5: Safe Page Interface



                                                   Figure 6: Unsafe Page Interface




                                                  Figure 7: User Feedback Pop-up Interface




Hardware Interfaces
This web software runs on computers, unfortunately, mobile phones are not suitable for analyzing the links we run in our web interface, training and testing with Artificial Intelligence algorithms. Since our WebAI application runs on the web page, all servers must be connected to the internet.
Provided with internet, LAN and Ethernet CrossCables (server connected) for better and more stable connection. For cable users, the recommended cable length is at least 12 meters for the best experience.


Software Interfaces

Since the system is computer supported, it is provided via a web browser. If you try to access the website from a mobile phone (via mobile application), the system does not allow access to the links you use in the search engine, because the software architecture is based on the web. Since our system aims to provide a secure search engine service, it can be easily accessed through up-to-date search engines. (Google Chrome, Microsoft Edge...) 

In order for the user to reach the most reliable and accurate result, we develop the URL data we have as a result of prepare-train-test-validate processes with Machine Learning algorithms.






Communications Interfaces


The user does not need to create any registration in order to log in to the system. When it reaches the WebAI search engine with an up-to-date browser, it can search as it wishes. The e-mail accounts registered on the browser that the user uses for access are stored with reliable access. In case the system prefers to give feedback to the user, it will create a popup automatic message via this button and display a screen for voting. When the user votes, he can also display the total rate.

As the WebAI system is a reliable web search engine, it supports IEEE and ISO internet protocols, networks. It supports HTTP connections and categorizes those they do not find reliable thanks to Artificial Intelligence created with Machine Learning algorithms.





  2.3 Constraints

Hardware: Users can use the Artificial Intelligence prediction system in search engines.

Software: System software is effective and usable for each user. 

Operating System: The web page system will be supported by all internet explorers. 

Submitted File Types and Size:  The system can accept csv, excel file format upload with max 2 MB storage.

Privacy: No user information will be needed and used in our system.

Programming Language: WebAI system uses HTML5, JavaScript, ASP .net and PHP as programming languages. 




Specific Requirements
Functional Requirements

System and Web Page Requirements

3.1.1.1 The system should check if the URL addresses are safe or usable.
If the connection is broken or invalid access message may be generated.

3.1.1.2 The system reaches the pre-categorized and taught link to the machine with the search button.
It gives a message to the user according to whether the web page is safe or not.

3.1.1.3 The system must categorize and message the user before gaining access. Category is shown according to the message the user accessed.

3.1.1.4 The system allows the user to evaluate the system and provides feedback button access.
Users can create a rate and view the total rate using a feedback button.

3.1.1.5 The user must receive messages from the system.
If it gives feedback and uses the link in the system, it receives the relevant messages from the system.

3.1.1.6 The user can access the application details with the existing contact and about sections in the system.

3.1.1.7 The user can experience a secure search with the web protocols used.

3.1.1.8 The user may encounter pop-ups in the system.
In case of giving feedback, he/she can access this screen with user-friendly interfaces.

3.1.1.9 The user can access web pages related to the buttons on the contact page.
When you click on the buttons of the contact addresses, you are directed to the relevant links.
The user can access the accuracy rate of the result while having a safe search opportunity.

3.1.1.10 The user can return to the homepage with the WebAI logo from any web page they are on.

3.1.1.11 The system should analyze the feedback results accurately.

3.1.1.12 The system should evaluate the votes in the feedback given by the users and create a percentage.
The votes given should be collected and the total rate should be calculated by the system and presented to the user in a popup.

3.1.1.13 The system should give the percentage of success of the prediction algorithms developed with Machine Learning.
If the user enters the URL link, this rate should be displayed in order to inform the user.

3.1.1.14 The system gives a single response right to the user who gives feedback.
For the reliability of the total rate generated in the system, the user can only cast one vote for each web search.

3.1.1.15 The system creates prediction algorithms to categorize malicious websites.

3.1.1.16 The system separates harmful websites into prohibited categories according to the Constitution of the Republic of Turkey.

3.1.1.17 The system categorizes harmless websites according to the Machine Learning techniques it uses.
Creates related categories with keywords on the main pages of web pages.

3.1.1.18 Since the system does not contain a user login and registration system, it does not contain any extra data in the database.

3.1.1.19 System can accept any csv/excel files.
Files size can be maximum 2 MB.

3.1.1.20 System can predict which upload csv files and into a database.





Non­Functional Requirements 


Usability
The system should be easy to use. The user should reach the categorization and type (fraud or safe) of the website easily which means without performing lots of steps because one of the usability’s metrics is timesaving.

The system should inform the user about status of progress such as when the method is running in the background to search the website category.(Showing pop-up for Loading process)

The system should give a chance to users about existing or canceling options in case of their mistakes.(undo redo buttons)

The system should use traditional [error message](https://www.nngroup.com/articles/error-message-guidelines/) visuals; such as bold, red text. Error messages need to be written in simple English, accurately describe the issue, and effectively provide a solution.


Reliability
The primary reliability issue is the consistency of the measurements made by the research tools, the findings of the data analyses, and the study conclusions.

Due to this software will be developed with machine learning, feature engineering and deep learning techniques; there is no certain reliable percentage that is measurable.


Also, user feedback will be used to improve the result of categorization and measure reliability. For example, after the search process is completed, there will be an option to confirm programs output like the result is related with content of the website or not.



Performance
Calculation time and response time should be as little as possible, because one of the software’s features is timesaving. Whole cycle of categorizing a page should not be more than 10 seconds. 

Passing over of response time can be acceptable (20 seconds) if the website doesn’t contain 

the keywords which our algorithm uses. To avoid any kind of weaknesses, algorithms should be trained with many different kinds of keywords/terms.

Supportability

The system should require Python knowledge for maintenance. If any problem occurs in data science methods , it requires code knowledge and data science background to solve. Evaluating the feedback of users, algorithms/methods can be improved to optimize program results.

Also, IronPython knowledge is required if there will be a need to change the GUI of the program. (To increase usability or fix any issue related with user interface)



. Data Model and Description


Nowadays, categorizing websites has become a critical task in a variety of scenarios. Websites make a huge amount of information publicly available, which might be utilized, for instance, to conduct statistical surveys while saving money. 

However, it is necessary to filter through that huge amount of data to find the relevant information for the particular category. This proves to be a difficult challenge in real life. In this paper, we suggest a practical method for categorizing websites based on the automatic production of data records that contain a comprehensive summary of each website's content.

Web scraping and text recognition are used to get this, then there are a number of difficult text mining and feature engineering stages. When such records are created, we classify the websites based on the element of interest using classification algorithms. Convolutional neural networks, support vector machines, random forests, and logistic classifiers are all evaluated in this task.







         4.1 Activity Diagram       


   

       4.2 Data Science Lifecycle

















. References

IEEE Guide for Software Requirements Specifications," in IEEE Std 830­1984 , vol., no., pp.1­26, Feb. 10 1984, doi: 10.1109/IEEESTD.1984.119205,
URL: [http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=278253&isnumber=6883](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp&arnumber=278253&isnumber=6883)
Appendix C of Don Widrig, Dean Leffingwell, “Managing Software Requirements: A Unified Approach,” Addison­Wesley Professional, Release Date: October 1999, ISBN: 0201615932.
https://medium.com/kaveai/web-scraping-453e96a86195
 Diri, B., Buber, E., (2019). Web Page Classification Using RNN, Yıldız Technical University, Computer Science, 2019. [https://www.researchgate.net/publication/334474452_Web_Page_Classification_Using_RNN]
Suleymanzade, S., Abdullayeva, F., (2021). Full Content-based Web Page Classification Methods by using Deep Neural Networks, Institute of Information Technology of ANAS, 2021. [http://www.iapress.org/index.php/soic/article/view/1056]
[Chanakitkarnchok](https://ieeexplore.ieee.org/author/37085847879), A., [Nakorn](https://ieeexplore.ieee.org/author/38234900700), K., [Rajiv Boonchai](https://ieeexplore.ieee.org/author/37427605700), K., Automatic keyword extraction system for Thai website categorization system, Phuket, Thailand, 2017. [https://ieeexplore.ieee.org/document/8096209]
[Pudaruth](https://ieeexplore.ieee.org/author/37698268700), R., [Youven](https://ieeexplore.ieee.org/author/37085387736), A., [Keshav](https://ieeexplore.ieee.org/author/37085394955), S., Using a thesaurus-based approach for the categorisation of websites, Noida, India, 2014. [https://ieeexplore.ieee.org/document/6897245]