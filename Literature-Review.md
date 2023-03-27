
 # CATEGORIZING WEBSITE WITH DATA SCIENCE


_Beril ERKEN, Gözde ATAÇ and Yasmin ÇINAR_

_{c1928015, c1911010, c1928009}@student.cankaya.edu.tr_

_Department of Computer Engineering and Software Engineering, University of Çankaya_

_Nov, 2022_






## Abstract


Nowadays, the internet and it’s usage have many treatments. Since there are so many harmful contents and crime based websites, especially young people can be affected. The aim of our research project is to clarify and categorizing the contents of the websites via using Machine Learning methods. We research some kind of common techniques from pre-works such as RNN, Naive Bayes, NLP and so on. With the results of these researches, we defined that depending on the machine learning algorithm the success rate is changing. With the academic project we planned to increase the success rate with the best machine learning method. There may be some kind of issues and challenges such as language structure problems and low success rate. For these problems we have some kind of backup plans. 


**keywords: Website classification, Data Science, Machine Learning, Website categorization**




## Öz


Günümüzde internetin ve kullanımının birçok zararlı yönleri bulunmaktadır. Zararlı içerikler ve suç teşkil eden siteler çok fazla olduğu için özellikle gençler etkilenebilmektedir. Araştırma projemizin amacı, web sitelerinin içeriklerini Makine Öğrenimi yöntemlerini kullanarak netleştirmek ve kategorize etmektir. RNN, Naive Bayes, NLP vb. gibi ön çalışmalardan bazı ortak teknikleri yeniden araştırıyoruz. Bu araştırmaların sonuçlarıyla, makine öğrenmesi algoritmasına bağlı olarak başarı oranının değiştiğini gözlemledik. Akademik proje ile başarı oranını en iyi makine öğrenmesi yöntemiyle artırmayı planladık. Dil yapısı sorunları ve düşük başarı oranı gibi bazı sorunlar ve zorluklar olabilir. Bu sorunlar için bir tür alternatif planlarımız bulunmaktadır.


**Anahtar Kelimeler: Website kategorizasyonu, Veri Bilimi, Makine Öğrenmesi**




## 1.Introduction


The growth of the Internet and its widespread use for new purposes day by day cause the number of websites with different content to increase rapidly. There are many web pages with harmful content as well as those with useful content. Since new ones are added to these web pages every day, people cannot determine the types of content manually, and administrative measures are insufficient to protect these sites from harm or waste of time. In addition, such categories constitute a crime in Turkey.


Every Internet service provider serving in our country offers a number of secure internet solutions in order to take precautions against this situation. However, these solutions are neither comprehensive nor customizable.


Another use case for website classification is marketing. For example, an advertiser can classify potential publishers into categories and then select those websites for placement of ads that are in the same category as the client which wants to place ads.
The study aims to classify websites based on text using machine learning methods. This way, harmful web pages will be blocked, and the category structure will enable easier access to the searched result on the internet.


## 2.Paper Recommendation Methods


In this literature review, pre-works are divided into 6 categories according to the type of Machine Learning Algorithms used and their success rates.


###  2.1 Website Categorization with 8 different Machine Learning Techniques


In this study, the data sets of **30 thousand websites** were categorized by passing through the preprocessing stages. These categories belong to **17 tags** and **8 different Machine Learning Techniques** were used; Logistic Regression, Support Vector Machines, Decision Trees, Random Forest, Naive Bayes, Neural Networks, Nearest Neighborhood and One vs. All. Each technique has been tested with cross validation. In the study, relations between classes against correlation and overfitting problems were also examined. The success rate of this study was ** 84%**, and it was noted that the rate could be improved with deep learning and natural language processing techniques. However, this study analyzed experimental results according to the different Machine Learning Techniques as given in Figure 1.1 [[1]](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Literature-Review#references).



![image](https://user-images.githubusercontent.com/74555279/201429924-07b3e528-4265-4041-b041-5f8c2d8fc938.png)


                                                       Figure 1.1



###  2.2 Text classification of web based using with Turkish grammatical features


In this study, a study was conducted that classifies news articles according to the Turkish language and it is stated that the success rate will **reach 92.73%** if the Naive Bayes method is used in the study [[2]](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Literature-Review#references).



###  2.3 Web Page classification using RNN


n this study, a deep learning-based system has been developed for the classification of web pages. The meta tag information contained in the web page is used to classify a web page. The meta tags used are title, description and keywords. RNN based deep learning architecture was used during the tests. Transfer learning is the name given to the approach to building a machine learning model with the use of pre-trained parameters to solve a problem. The effect of using transfer learning on the system has also been examined. According to the results obtained, the success rate of the web page classification system is **approximately 85%**. It is not observed that transfer learning has a significant contribution to the success rates. However, the use of transfer learning has reduced the consumed system resources [[3]](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Literature-Review#references).


###  2.4 Web Page classification using with Deep Neural Networks


In this study, there are other options such as a convolutional neural network for text classification combination of multichannel neural networks or more complex solutions with RNN. For the real-time system that gathers webpages and works continuously in the background the simple and efficient class computation with accuracy is **95%** [[4]](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Literature-Review#references).


###  2.5 Automatic keyword extraction system for Thai website categorization system


In this research, categorized Thai text aim is to extract keywords, they have to understand the structure of the language. For Thai language, one of the challenges is word segmentation. While this study focuses on the automatic keyword extraction and categorization system, they use Inspica text analysis API to segment Thai sentences which outperforms the other services they have found.

Thai website tested the various number of categories in which each word can be categorized to only one category until all of 34 categories. The average precision of the word belonging to only one category is only 72.61% because the vector of the bag of words will consist of the specific keywords only. The main point is that the accuracy after each word belonging to more than 18 categories is hardly increased and the **average precision is 85.61%**. The accuracy after that is increased but it highly consumes computation resources [[5]](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Literature-Review#references).


###  2.6 Website Categorization using with a thesaurus-based approach


In this research work, we have developed an automated system which takes a list of websites and categorizes them into 7 different categories. system exploited the important features of the homepage such as the domain name, meta tag, title tag, heading tags, hyperlinks and the content to classify the websites. They have developed an efficient and effective algorithm whereby each website was given a score for each category and the scores were then compared to classify the websites. system yielded an **approximately accuracy of 95%** with the huge number of websites, search engines need to produce results which are both highly relevant and precise [[6]](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Literature-Review#references).


## Comparisons of Common Techniques


Various attempts have been made to measure how machine learning algorithms used in some research studies affect the success rate. In the study made with Text Classification ( [Section 2.2.](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Literature-Review#22-text-classification-of-web-based-using-with-turkish-grammatical-features) ), the structure of Turkish grammar words was analyzed and the success rate was calculated with Naive Bayes. Also, it is aimed to solve the word segmentation problems by making a study in accordance with the Thai language of web categorization ( [Section 2.5.](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Literature-Review#25-automatic-keyword-extraction-system-for-thai-website-categorization-system) ). Although various studies have been carried out in the literature on categorization, as the algorithm used has changed, the success rate has changed as well as the language and categories used.


Generally, the number of categories was low and the success rate was higher in the studies in which each of the machine learning algorithms was tried. In addition, among these algorithms, RNN and Naive Bayes were able to obtain more successful results in web categorization. 


We have designed the categorization for the harmful content of web pages and our aim is to achieve a high success rate on Turkish websites with the most accurate machine learning algorithm method. Our study differs from other studies in this respect.


## Open Issues and Challenges


In some of the previous studies, the success rate was not as desired and estimated rates are presented. However, in some studies it has been examined how this success rate can change statistically when the algorithm method used is changed. Similar issues and challenges apply to our project as well. The situations that we may encounter in this process are as follows:


* Different languages have different structures. That's why stemming the words for both English and Turkish is a challenge for us.


* Most website content can be inappropriate, and websites need to be well categorized in order to avoid them by users. In particular, we will analyze Turkish websites in detail and perform a clean categorization process in line with tools which are related to Data Science. If there is not enough clarity, this will be an issue for this research.


* Our first goal is to achieve an 80% success rate, but if we achieve this success, we aim to make it 90%. For web categorization, there are many methods in Machine Learning so, we may choose wrong methods and we can’t access this rate. If we cannot access this rate and all the Turkish websites that we want to search, we may change the content of this project as determined for English websites.



## Incremental Dataset


In this research work, we will develop a system which takes links(URL’s) of websites as an input .
According to the format of the website link, the required parsing processes will be done over the website URL’s. After that, web scraping techniques will be used to extract data from websites. Our aim and difference is to determine the context of Turkish websites and categorize them according to fields that we’ve decided. We plan to categorize as much as possible the number of websites that we have access to.


This project is related to Data Science, Machine Learning, information retrieval, and Data Mining which are subfields of Computer Science.
References to existing solutions (methods, algorithms)


**Stemming:** The main component of text-based classification is the words that make up the text. However, even though these words often have the same root, they are considered different words in the feature extraction step due to the suffixes they take. Stemming algorithms determine all the suffixes and transformations that can be found in a word by considering the defined suffix lists and trying to find the most meaningful roots of the words.


**Vectorization:** Raw texts cannot be understood by computers. It is only possible for texts to make sense in computer language with a numerical representation. Machine learning is a field that deals with statistical data and algorithms, and therefore texts need to be converted into numbers.


**Doc2Vec:** Doc2Vec is to create a numerical representation of a document regardless of its length. However, unlike words, documents do not come in logical structures like words, so another method has to be found. The doc2vec models can be used as follows: a set of documents is required for training. A word vector V is generated for each word and a document vector D is generated for each document. The model also trains the weights for the softmax hidden layer. In the extraction phase, a new document can be submitted and all weights fixed to calculate the document vector.


**Bag of words:** The Bag of Word Model is used to convert text documents into numeric features. Thus, the text becomes a bag of words and each word is studied as a separate object. While considering the frequency of occurrence of words, features such as order, grammar and meaning are ignored.


Pre-works methods like that:

* Logistic Regression 
* SVM
* Decision Tree
* Random Forest
* KNN Classifier



## 3.Conclusion


Natural language processing and machine learning both heavily rely on website classification. It offers a wide variety of application cases, from online store categorizations to health. Extraction of relevant material from websites (by eliminating unnecessary components) is a critical component of website classification, and for this task, specific machine learning models/methods can be implemented. A broad variety of machine learning models, from simple ones like SVM to more complicated ones like LSTM or transformer models, may be employed for text classification itself. Also, one of the distinctive features of our project is,we are planning to show content of websites to the users which means it's not going to be only a program or application. The application will have a user interface part and usage. We will associate both technical and user interface parts together [[7]](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Categorizing-Website-with-Data-Science/wiki/Literature-Review#references).




## REFERENCES

[1] Aydın, K., (2020). Web içerik sınıflandırması için Makine öğrenmesi, İstanbul Teknik Üniversitesi, Bilgisayar Mühendisliği Bilimleri-Bilgisayar ve Kontrol, Aydın, 2020.
[https://tez.yok.gov.tr/UlusalTezMerkezi/tezDetay.jsp?id=ElQL3k3qrpQhcsvMmA9ifA&no=NcwZqp-TcKOtiQd4GQjHKw]

[2] Tüfekci, P., Uzun, E. and Sevinç, B. (2012). Text classification of web based news articles by using Turkish grammatical features, 20th Signal Processing and Communications Applications Conference (SIU), Mugla, 2012, pp. 1-4. [https://ieeexplore.ieee.org/abstract/document/6204565]

[3] Diri, B., Buber, E., (2019). Web Page Classification Using RNN, Yıldız Technical University, Computer Science, 2019. [https://www.researchgate.net/publication/334474452_Web_Page_Classification_Using_RNN]

[4] Suleymanzade, S., Abdullayeva, F., (2021). Full Content-based Web Page Classification Methods by using Deep Neural Networks, Institute of Information Technology of ANAS, 2021. [http://www.iapress.org/index.php/soic/article/view/1056]

[5] [Chanakitkarnchok](https://ieeexplore.ieee.org/author/37085847879), A., [Nakorn](https://ieeexplore.ieee.org/author/38234900700), K., [Rojviboonchai](https://ieeexplore.ieee.org/author/37427605700), K., Automatic keyword extraction system for Thai website categorization system, Phuket, Thailand, 2017. [https://ieeexplore.ieee.org/document/8096209]

[6] [Pudaruth](https://ieeexplore.ieee.org/author/37698268700), R., [Youven](https://ieeexplore.ieee.org/author/37085387736), A., [Keshav](https://ieeexplore.ieee.org/author/37085394955), S., Using a thesaurus-based approach for the categorisation of websites, Noida, India, 2014. [https://ieeexplore.ieee.org/document/6897245]

[7] https://medium.com/website-categorization/website-categorization-api-ca6c3e0f6c4d

[8] https://medium.com/@toprakucar/bert-modeli-ile-t%C3%BCrk%C3%A7e-metinlerde-s%C4%B1n%C4%B1fland%C4%B1rma-yapmak-260f15a65611

