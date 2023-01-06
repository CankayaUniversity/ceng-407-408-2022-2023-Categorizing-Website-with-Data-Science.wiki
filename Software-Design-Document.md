- [Sample_SDD.docx (1).pdf](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/files/10333457/Sample_SDD.docx.1.pdf)



ÇANKAYA UNIVERSITY




 


Software Design Document


WebAI: Website Categorization with Data Science 
		
					Sevgi Koyuncu Tunç Supervisor
Nurdan Saran Co-Supervisor


            Team Members 
                                                         Beril Erken ­     201928015  
                                                         Gözde Ataç ­    201911010
   Yasmin Çınar ­ 201928009




 
Table of Contents

1.	[I](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Design-Document/_edit#_heading=h.gjdgxs)[ntroduction](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Design-Document/_edit#_heading=h.gjdgxs)	3
1.1	Purpose	3
1.2	Scope	4
1.3	Glossary 	5
1.4	Overview of Document	5
2.	Architecture Design	6
2.1	WebAI Design Approach                                                                                       6
2.2	UML Diagram                                                                                                       13
               2.2.1 Sequenced Diagram                                                                                            13
               2.2.2 Activity Diagram                                                                                                   14
               2.2.3 Database Design and Model                                                                                15
3.	Usecase and Realization                                                                                             16 
  [ 3](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Design-Document/_edit#_heading=h.gjdgxs).1     Interface                                                                                                                16
4.	Conclusion                                                                                                                   21
5.	References                                                                                                                   22  
List of Figures

Figure 1 - Data Scraping
          Figure 2 - Plotly’s Python Graphing library 
Figure 3 - Bokeh library 
Figure 4 - TF-IDF method
Figure 5 - RandomForestClassifier method
Figure 6 - Word2Vec Modeling
Figure 7 -  TSNE Algorithm
Figure 8 - TextScatter Python library
Figure 9 - Sequence Diagram of WebAI
Figure 10 - Activity Diagram of WebAI  
1.	Introduction
1.1	Purpose 


The growth of the Internet and its widespread use for new purposes day by day cause the number
of websites with different content to increase rapidly. There are many web pages with harmful
content as well as those with useful content. Since new ones are added to these web pages every
day, people cannot determine the types of content manually, and administrative measures are
insufficient to protect these sites from harm or waste of time. In addition, such categories
constitute a crime in the Republic of Turkey.

Every Internet service provider serving in our country offers a number of secure internet solutions
in order to take precautions against this situation. However, these solutions are neither
comprehensive nor customizable. Another use case for website classification is marketing. For
example, an advertiser can classify potential publishers into categories and then select those
websites for placement of ads that are in the same category as the client which wants to place
ads.

As the WebAI project, our aim is to provide the user with the most reliable search engine service.
Our project scope aims to reach the most accurate result by categorizing the websites accessed in
Turkey. With the machine learning algorithms we use, we categorize the websites with various
methods and design an interface that can be easily accessed by the user. With these categories,
the user will be able to see the reliability of the URL address they want to access, give feedback to
the search engine and access accuracy rates analysis. Thus, with WebAI, they will be able to see
categories such as suicide and fraud, which constitute crimes according to the Constitution of the
Republic of Turkey, and avoid them in digital environments. In the 21st century, where the digital
world has developed so much, anyone who does not have media literacy and does not have
sufficient knowledge about cyber security will be able to provide reliable and accurate access,
regardless of age and region. As WebAI, our mission is to create a web platform where everyone
can have equal and reliable access.
 


1.2	Scope
        

              In this study, we aim to classify websites based on text using machine learning methods. This way,  
              harmful web pages will be blocked, and the category structure will enable easier access to the  7              
              searched results on the internet.  
                
              There are harmful contents that the internet offers to the user on digital platforms day by day. 2 In  
              In addition, these contents, which are legally considered a crime in Turkey, are specified in the Law  
              No. 5651. These;
● Suicide
● Child sexual abuse
● Facilitating the use of drugs or stimulants
● Supply of substances harmful to health
● Obscenity
● Prostitution
● Providing a place and opportunity for gambling

The WebAI project aims to identify these categories and present them to the user, giving messages that it would be beneficial not to access these categories. Thus, the user will be protected from harmful content on the internet.

WebAI project provides a secure and reliable web search engine and for this purpose we will develop a categorization system using Machine Learning. First of all, we searched related Literature works and more data sets. After that, we prepared Software Requirements Specification and WebAI webpage interface. In this study our aim is to define data and architecture requirements.

Web categorization can be many different ways using Artificial Intelligence so we don’t know how to be successful in which methods. We try to best approach the success rate of WebAI and use Machine Learning algorithms. According to this purpose, we will try KNN, NLP, Doc2vec and other techniques to succeed on WebAI scope.



 



1.3	Glossary 

Term	Definition
Deep Learning	A machine learning method that stimulates the neural network in  
human brain
Python	One of the most commonly used programming languages.
Bokeh	 visualization library that provides high-level graphics for interactive data visualization. It is designed to help users create visualizations that are easy to read and interpret, and it is particularly well-suited for creating interactive plots and charts that can be explored by the user.
          Beautiful soup	Python library for parsing and navigating HTML and XML documents.
Classifier	An algorithm used in Statistics and Machine Learning areas to divide the data in two or more classes.
Word2Vec	A matrix representation of words 
and their meaning similarities.
Data Scraping	technique for extracting data from websites and other online sources

1.4	Overview of Document

In this study, we define the design for our WebAI project. We planned Architecture Design and Diagrams, decided to Database Model and create new interfaces. WebAI aims to be the most reliable search engine and this way we created a website for Software Design Document.
WebAI interface has many features like feedback, search engine and about page, main goal is categorization page. We decided to create a user-friendly interface for best user experience and users can give feedback for this project. In this document, we explain the design and database system, more detailed interface and architecture specialization. 

2.	[A](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Design-Document/_edit#_heading=h.3dy6vkm)[rchitecture Design](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Design-Document/_edit#_heading=h.3dy6vkm)

               2.1. WebAI Design Approach
                   
2.1.1 Libraries 


              Data Scraping
                There is a lot of data on the web. In Data scraping, this automates the data collection process. 
                 It presents the distributed data in a more uniform way. Many studies can be done with the data 
                 scraped from the Internet.
               
            Figure 1: Data Scraping



                  In order to understand web scraping operations, it is important to understand that web pages 
                  are created with text-based markup languages first. (the most common is HTML.)

                  A markup language defines the structure of a website's content. Since universal components
                  and markup languages have tags, it becomes much easier for web cutters to get the informa-
                  tion they need.

                  Parsing with HTML is only half of web scraping. After that, scraper then retrieves and stores
                  the necessary data.

                  We will use Python's BeautifulSoup library for the Data Scraping stage. BeautifulSoup is a 
                  powerful and fast library created for processing HTML or XML files. With this library, the html 
                  codes of the pages are downloaded first, these codes are broken down and the data is scraped.

	
                  Visualization and Analysis of Data

                 One of the most essential tasks in the field of text mining is the visual representation of a text   
                 document's content. Data scientists or NLP experts can summarize a document, display the 
                 words and subjects, identify activities, and generate storylines in addition to exploring the 
                 content of documents from different perspectives and levels of detail.

                 To explore and visualize the data , Plotly’s Python Graphing library and Bokeh Visualization 
                 library can be used.




                  
Figure 2: Plotly’s Python Graphing library 

                 
                 Plotly's Python Graphing library makes interactive, publication-quality graphs. Examples of 
                 how to make line plots, scatter plots, area charts, bar charts, error bars, box plots, histograms,   
                 heatmaps, subplots, multiple-axes, polar charts, and bubble charts.

               
                 Bokeh is a Python library for creating interactive visualizations for modern web browsers. 
                 It helps you build beautiful graphics, ranging from simple plots to complex dashboards with 
                 streaming datasets.

               
Figure 3: Bokeh library 
	
           Classification by Categories

Our text dataset will become ready for modeling using the TF-IDF method.
TD-IDF is a weight factor calculated by statistical method that shows the importance of a
term in a document.

And what kind of benefit will be provided to us ? 

●	Search engines can use it during ranking and scoring.
●	Stop Words can be used in filtering. (Stop word: Conjunction, punctuation marks, etc., 
            which are used a lot in the sentence.. words that are not terms)
●	It can be used in text summarization and classification.

 
Figure 4: TF-IDF method


The dataset is split into two groups, train and test, after it has been updated in 
according to the model. The RandomForest technique is then applied to find a 
solution to the multi-classification problem. The relevance score produced by the RandomForest 
method lets users know which variable is crucial for modeling. We can examine the terms 
that are significant to us when modeling based on this knowledge.

 
Figure 5:  RandomForestClassifier method


A classification system made up of several decision trees is called the Random Forest . 			It attempts to produce an uncorrelated forest of trees whose forecast by committee is 			more accurate than that of any individual tree by using bagging and feature 			randomness when generating each individual tree.

After all these modeling processes, Word2Vec Modeling is done using all the text data			 we have, for some keywords the network is visualized with the TSNE algorithm.

Word2Vec is an unsupervised (no labels) and prediction-based model that tries to express 		words in vector space.

 
Figure[ 6](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Design-Document/_edit#_heading=h.3dy6vkm): Word2Vec Modeling



After the Word2vec model is established, the words around it are visualized by using 			the TSNE algorithm for the determined keywords.
 
Figure 7: TSNE Algorithm


Manifold learning algorithms are mainly used for data visualization. 					t-SNE (t-Distributed Stochastic Neighbor Embedding) is one of the most useful manifold 			learning algorithms. The main idea of the t-SNE algorithm is to find a low-dimensional 		representation in a way that preserves the distances between points as much as possible.		 t-SNE starts with a random low-dimensional representation for each data point and tries to 		keep points close together in the original space and distant points far apart. t-SNE places		 more emphasis on points that are close together rather than maintaining the distance between 		points that are far apart.

Eventually, a thorough and in-depth category-based word analysis is carried out using the 	TextScatter library.

 
Figure 8: TextScatter Python library


With the help of spacy, the open-source Scattertext python library produces fascinating		 visualizations showing which words and sentences fall into a particular category the 			most frequently.

2.2.2. Streamlit

Streamlit is an open-source Python library that allows to build interactive web-based data visualization and machine learning tools easily. It is designed to be simple and easy to use, so you can focus on building your app or tool rather than worrying about the underlying technology.

Streamlit, can allow to create interactive plots, charts and dashboards using a variety of popular Python libraries such as Matplotlib, Seaborn and so on.  Streamlit can also used to build machine learning models and deploy them as web applications, without having to deal with the complexity of setting up a web server or using any framework such as Flask or Django.

One of the key benefits of Streamlit is that it allows you to build and deploy your app or tool in a matter of minutes, without having to write any markup languages such as HTML and CSS. It is simple to write an app using Python and Streamlit, and the library will take care of rendering it as a web application.

Overall, Streamlit is an easy-to-use tool that can help to build interactive data visualization and machine learning tools quickly and easily.









          2.2. UML Diagram

          2.2.1 Sequence Diagram

























                                                       Figure 9: Sequence Diagram of WebAI

Figure 9 shows how the WebAI works when interacting with the user. When the user first opens the WebAI website, she/he can do several things. These can be listed as searching websites via URL, viewing Contact Page and viewing About Page. If a user decides to search a website, should enter the link of the website and click the button. Then, the categorization process will be completed and shown to the user. According to the result of categorization, users can rate the outcome of the process. If the user decides to view the Contact Page, should click the button and the Contact Page will be shown to the user. As a last choice user can view About Page , again should click the button and About Page will be shown to the user. From this page users can also click another button to see Team details, if clicks Team Page will be opened and team information will be shown to the user. Also, from all options users can click the Logo button all the time to go to the home page and repeat the processes how she/he wants. 
              2.2.2  Activity Diagram
                                 

Figure 10: Activity Diagram of WebAI

2.2.3 Database Design and Model 

           Entity Relationship Diagram



 



We have 3 tables. These are URL, Category, and SearchHistory tables. In the URL table, there is a url_id of int type as the primary key, category_id in the int value we pulled from the category table as the foreign key, and a char type url_text of the url table. In the category table, there is a category_id of type int, which is the primary key, and a category_name of type char. In the SearchHistory table, there is search_id in int type which is primary key, url_text in char type and search_date in date type as foreign key. They are connected to each other by a "has" relationship. As for the relations, for example, 1 or many Categories can has/have 1 or many URLs. 
3.	Use Case Realizations
                   
                  
 
                3.1 Interface
    
 WebAI interface has many features for user-friendly interface. In our system, the user interface is one of the important keys to reduce complexity and increase ease of use of the system. We have designed a user-friendly and easy-to-access system in WebAI interfaces. Our system has the aim of achieving the most reliable and accurate result for users. In addition, the user must log into the system with a computer. On the other hand, our system will not support any custom interface on mobile. When the user logs in to the WebAI page, he or she can search for any link in the browser and reach the category/related categories.

In addition, you can reach the feedback page to evaluate the result you are looking for, and the team and about us sections for detailed communication about the system with our easy interface. On the WebAI home page, the user can run our reliable search engine in the system by copying the link URL address they want or typing the name of the website they are looking for. The Contact and About buttons at the top of the home page open new web pages where the purpose and scope of the WebAI project are introduced, and the team and contact information are included. When the WebAI logo in the upper right corner of each link entered in the system is clicked, the system redirects the user back to the home page to the search engine. When the user adds the link or address to the search section, there are two possible web pages that may appear. A reliable web page displays the message "This website is safe, you can access", indicating that the user is safe, and the relevant categories are located below the message. If the user wants to reach an insecure link or address, the user will see the "This website is unsafe" message along with the relevant category title declared as harmful/banned according to the Information Technologies and Communication Authority and the Turkish Constitution. If you want to evaluate the user's search and give feedback, click the "give feedback" button and an evaluation pop-up screen will appear. This rating can only be filled once to obtain accurate analysis for each webpage that users access. Our aim is to ensure that the user reaches the most reliable and accurate result and avoids digital content that may be damaged. The fact that the WebAI search engine has a fast and understandable interface can be described as user-friendly. 

            
            We designed a sample website using wix templates and WebAI features. You can access to  
            our WebAI website from this address. [1]
                   
                    

3.1.1	Homepage Design

Homepage designed according to our SRS documentation plan and we aim to be a more user-friendly homepage. WebAI website provides the most reliable and easy search engine and if a user opens the WebAI, the user see this webpage. Users can easily search for define the categories and About, Contact page thanks to WebAI homepage.


                      


3.1.2	About & Team Design
                      
                 If a user presses the About button, the user can see WebAI’s history and read our  
                 mission. However, users can access our Team webpage by using About homepage. In  
                 our.Team page, user can access our personal social media account, contact mails and 
                 our mission statement at WebAI.
            
                    
   
                    
                  

                   


3.1.3	Contact Design
           
            As we mentioned before, WebAI have many features for being user-friendly like button 
           specials. If user click the WebAI logo in any webpage on the right-upper corner, user 
           directed to the homepage. In WebAI Contact page, user or customer can access our 
           WebAI services. If they buy this service for as a personal/ institution, also contact us 
           with using communication information.

                    








3.1.4	Categorization Page Design

WebAI project aims to reliable categorization in search engines and users click the search button, be directed to this page. Users can access this website’s related categories, WebAI provide system success rate for best user experience also, users give feedback for the can be proved WebAI system after the searching. WebAI categorization is divided into two main part, If website is safe user can see safe pop-up and related categories for this website but if website is unsafe than user can directed unsafe or treatment pop-up and warning category.


                 

                 




3.1.5	Feedback Design

As a WebAI project team, we find it important to feedback culture. According to user 
experience we develop our website and project features. That’s why, we prepare 
feedback pop-up page, when the click feedback button after the searching in 
categorization page. User can give a feedback and see the total rate for other user 
feedback.
       
4.	Conclusion

	
               As a result, software design documents are a significant tool for involving everyone who will be 
               working on the final product in the process. Everyone needs to be aware of what is feasible, 
               what is not feasible, and the system that will be created. 

               To coordinate the activities of a huge team, provide them with a reliable reference point, and 
               describe every component of the software and how it will operate, design papers are produced. 
               It guarantees that the product is created to meet needs and is in accordance with what was 
               decided upon before the product/software was created. 

                Software design documentation forces you to consider the overall system architecture in 
                addition to assisting others in understanding your system and providing documentation for 
                upcoming developments. This ensures that you go through any obstacle or difficulty you might 
                face, revealing any weaknesses in your reasoning.

                In a nutshell, this document mentions all related subjects/topics about WebAI that has to be 
                covered in SDD and explains how implementation will be performed.  
                                                            [R](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Design-Document/_edit#_heading=h.3whwml4)[eferences](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Software-Design-Document/_edit#_heading=h.3whwml4) 

[1]	https://webaitr.wixsite.com/webai
[2]	https://towardsdatascience.com/a-complete-exploratory-data-analysis-and-visualization-for-text-data-29fb1b96fb6a
[3]	https://medium.com/kaveai/web-scraping-453e96a86195
[4]	https://github.com/JasonKessler/scattertext
[5]	[https://www.google.com/url?sa=i&url=https%3A%2F%2Ftowardsdatascience.com%2Fvisualizing-word-embedding-with-pca-and-t-sne-961a692509f5&psig=AOvVaw0Qwqr3rf1Rpta3WOcmNpZG&ust=1671729104156000&source=images&cd=vfe&ved=0CBEQjhxqFwoTCJD2tY-ei_wCFQAAAAAdAAAAABAD](https://towardsdatascience.com/visualizing-word-embedding-with-pca-and-t-sne-961a692509f5)
[6]	[https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.datatechnotes.com%2F2020%2F11%2Ftsne-visualization-example-in-python.html&psig=AOvVaw3WvwMu4PC77iVtTsqrY0y3&ust=1671729018376000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCLil7Zuei_wCFQAAAAAdAAAAABAD](https://www.datatechnotes.com/2020/11/tsne-visualization-example-in-python.html)
[7]	[https://www.google.com/url?sa=i&url=https%3A%2F%2Ftowardsdatascience.com%2Ftf-idf-a-visual-explainer-and-python-implementation-on-presidential-inauguration-speeches-2a7671168550&psig=AOvVaw1CaEU6RP_XlQYqgA-oyFYk&ust=1671728702436000&source=images&cd=vfe&ved=0CBEQjhxqFwoTCNj6w6Oei_wCFQAAAAAdAAAAABAD](https://towardsdatascience.com/tf-idf-a-visual-explainer-and-python-implementation-on-presidential-inauguration-speeches-2a7671168550)
[8]	https://docs.bokeh.org/en/latest/
[9]	https://plotly.com/python/