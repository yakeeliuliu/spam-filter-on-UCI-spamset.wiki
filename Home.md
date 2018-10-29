Welcome to the spam-filter-on-UCI-spamset wiki!
3.1.1 Naiv Bayes
The Naive Bayesian method is a classification method based on Bayes' theorem and a strong( simplified) assumption: attributes are conditionally independent (i.e., no dependence relation between attributes) .A more descriptive term for the underlying probability model would be "independent feature model". The two major Bayesian classification models are the Decision Trees Model and the Naive Bayesian Model (NBM).
 Bayesian classifiers assign the most likely class to a given example described by its feature vector. Learning such classifiers can be greatly simplified by assuming that features are independent given class, that is,  	 , where X=(X1,X2,X3...Xn)is a feature vector and C is a class.
Advantages: 
Because of the simplified assumptions, Naive Bayes classifiers is easy to imply
it often works much better in many complex real-world situations than one might expect. 
Disadvantages:
also because of the oversimplified assumption,it therefore losses accuracy in domains with strong dependencies among attributes
dependencies are very common in real life data and dependencies among these cannot be modeled by Naïve Bayesian Classifier 
 Applications:
       text classification, medical diagnosis, and systems performance management
Applied on spam classification
The attributes to classify a observations into spam or non-spam in spam emails are the independent keywords, phrase or other features like domains related and Naive Bayes classifier would be an appropriate candidate for spam filter.
   Sahami et al. published an article about Bayesian(Naive Bayes) spam filtering  in 1998.The paper showed that “by considering domain-specific features of this problem in addition to the raw text of Email messages, we can produce much more accurate filters” and argued that “this technology is mature enough for deployment”.
   Many modern mail clients implement Bayesian spam filtering. Users can also install separate email filtering programs. Server-side email filters, such as DSPAM, SpamAssassin, SpamBayes, Bogofilter and ASSP, make use of Bayesian spam filtering techniques, and the functionality is sometimes embedded within mail server software itself. 
Steps for Building a Bayesian Classifier
data split：Divide the data set into training data(3680) and testing data(921)
Means and standard deviations for training dataset: Because the data set values are continuous, we have to calculate mean and standard deviations based on Gaussian distribution for P(Xi|C). Loop through each column of the training dataset and calculate the mean and standard deviations of each feature given that it's spam/not-spam. Place the results in a matrix.

figure ‘ mean_sd_matrix’ for mean and standard deviation group by spam(1)/not-spam(0). As to not mess up future calculations, if there are any features with 0.0 for their means and/or standard deviations, replace those values

Calculate the Gaussian based probability density function (PDF) likelihood P(X|Ci) for each feature of each sample(observation) in the testing dataset and store the result respectively in ‘conditional spam’ and ‘conditional not spam’ matrices and sum(because of log, other wise it should be product) the PDF results(by column) for each sample and store sum result in probability matrix.



fig ‘conditional spam’ and ‘conditional not spam’ matrixes. The values in these two matrices have been converted into their log value to reduce the computation costs and avoid buffer overflow.


figure P(X|Ci) for each sample(921 total) in training dataset 
 
Estimate class a priori probabilities: Calculate the spam & not-spam priors(0.3952226, 0.6047774), take the log of the spam & non-spam priors and add it to their corresponding log sums for P(X|Ci)*P(Ci).

 
figure P(X|Ci)*P(Ci)

Result:
Compare  the values of the P(X|Ci)*P(Ci) by row and assign the greater one to either spam or not-spam as prediction result. Combine the prediction result with testing dataset and compares the prediction of each data sample in the probability matrix with the target sample.

figure confusion matrix
Accuracy= (TP+TN) / (TP+FP+FN+TN) * 100=80.23887
Sensitivity=TP/ (TP+ FN)*100=95.05495
Specifity=TN / (FP + TN)*100=70.55655
