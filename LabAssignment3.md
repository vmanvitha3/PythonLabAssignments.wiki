                                                     # # # Assignment 3


## Source Code Links:

<a href = "https://github.com/vmanvitha3/PythonLabAssignments/tree/master/LabAssignment3/Src/NLTK">NLTK Source Code Link</a>

<a href = "https://github.com/vmanvitha3/PythonLabAssignments/tree/master/LabAssignment3/Src/Source">Other Code</a>


## Q-1)

**Objective:  **

To model a prediction model using Linear Discriminant Analysis

**Features:**

It helps in separating features linearly into n classes and it is a supervised reduction of discriminants
a)	Used iris dataset
b)	Used digits dataset

**Implementation with code snippets:**

* Import Libraries and dataset
* Split data into training and testing datasets to check if a model is trained properly using cross-validation 
* Using training data we develop a model

lda = LinearDiscriminantAnalysis(n_components=9)
X_train = lda.fit_transform(X_train,y_train)
X_test = lda.transform(X_test)

* Using test data we test predict results and compare against our test results and check for accuracy score.
cm = confusion_matrix(y_test,y_predmodel)
accuracy_score(y_test,y_predmodel

* Then we visualize results using matplotlib library

**Output Screenshots:**

**Using iris dataset**
 
* It gives accuracy of 96.6% and there is one misclassification.

<img src = "https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q1_Code1.JPG"> 

<img src = "https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q1_Output1.JPG"> 

**Using Digits dataset:**
 
* It gives accuracy of 96.6% and there is one misclassification.

<img src = "https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q1_Code1a_1.JPG"> 


<img src = "https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q1_Output1_2.JPG">

 
**Configuration:**

* Use Anaconda virtual environment with python version3.6 and import required dataset and classification model

**Limitations:**

* Couldn’t apply feature scaling

**References:**

* http://scikit-learn.org/0.15/auto_examples/decomposition/plot_pca_vs_lda.html#example-decomposition-plot-pca-vs-lda-py
* http://scikit-learn.org/0.15/modules/generated/sklearn.lda.LDA.html

## a)	Difference of Logistic regression and LDA

* In Logistic Regression assumptions are not made for the data distribution where as in LDA is used for the distributed variables.
* LDA is used to categorize data and is used when there are more than 2 classes whereas Logistic regression is used even when categorizing is not required and is used when we need to classify two classes by creating a linear boundary.
* LDA is a supervised feature extraction model used to extract the independent variables that separate the most of the classes related to the dependent variable.

## Q-2)

**Objective:**

To use SVM models i.e., linear or rbf kernel to check which one is better for the dataset we are using

**Features:**

SVM algorithm is used mostly for classification problems and for regression problems. It is best when we have lot of training data and features.
* We use linear kernel since its more faster and it works better when we have more features than observations.
* We use rbf kernel when we have more observations than features. It’s more accurate when used correctly

**Implementation with code snippets:**

* Import Libraries and dataset(iris)
* Split data into training and testing datasets to check if model is trained properly using cross-validation 
* Using training dataset we develop a model with two different kernels
* * Linear kernel

clf_linear = svm.SVC(kernel='linear')
clf_linear.fit(X_train, y_train)
y_pred_linear = clf_linear.predict(X_test)

* * Rbf kernel

rbf_model = svm.SVC(kernel='rbf')
rbf_model.fit(X_train, y_train)
y_pred_rbf = rbf_model.predict(X_test)

* Using test data we test predict results and compare against our test results and check for accuracy score.

cmatrix_linear = confusion_matrix(y_test,y_pred_linear))
accScore_linear = accuracy_score(y_test,y_pred_linear)


* Then we check accuracy score of both kernels to see which one is better for this dataset.

if accScore_linear<accScore_rbf:
    print("rbf is a better model")
elif accScore_linear>accScore_rbf:
    print("Linear is a better model")
else:
    print("Both has same accuracy. You can choose any model")

**Output Screenshots:**
 
* Rbf kernel works better than linear model for iris dataset since it has less features. It gives 100% accuracy. 


<img src = "https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q2_Code.JPG"> 

<img src = "https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q2_Output.JPG"> 

**Configuration:**

* Use Anaconda virtual environment with python version3.6 and import required dataset and classification model

**Limitations:**

* Didn’t implement hyperplane visualization which shows classification

**References:**

* https://stats.stackexchange.com/questions/73032/linear-kernel-and-non-linear-kernel-for-support-vector-machine
* http://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html
* http://scikit-learn.org/stable/modules/svm.html

## Q-3)

**Objective:**

To summarize the data read from a file applying lemmatization, bigrams and finally concatenate the sentences containing most common 5 bigrams and print it

**Features:**

Used various inbuilt features of nltk package like wordNetLemmatizer, ngrams and counter

**Implementation with code snippets:**

* Read data from text file and convert it into tokens
* Use lemmatization to group words together 
lemmatizer = WordNetLemmatizer()
for word in words:
    print word + ":" + lemmatizer.lemmatize(word)


* Then apply bigrams so group 2 words 
nltk.Counter(izip(newWords, islice(newWords, 1, None)))

* Print 5 most repeated bigrams
counts = nltk.Counter(izip(newWords, islice(newWords, 1, None))).most_common(5)

* Use most repeated bigrams to find concatenate the sentences which contains such bigrams and summarize the text data
bi_list = []
for count in counts:
    bi_list.append(count[0])

matching = ""
countFreq = dict()
for i in bi_list:
    for item in list:
        if i[0] in item:
            if i[1] in item:
                if item not in countFreq:
                    countFreq[item] = 1 #To avoid printing same sentence again
                    matching = matching + item.strip() +". "

**Output Screenshots:**
 
<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q3_Code1.JPG">


<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q3_Code2.JPG">


<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q3_Output1.JPG">


<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q3_Output2.JPG">


<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment3/Documentation/Q3_Output3.JPG">
 
 
**Configuration:**

* Use Anaconda virtual environment with python version 2.7 and import nltk libraries and their inbuilt methods.

**Limitations:**

* Tried on python version 3.6 but many methods didn’t work. Most of them are working only on version 2.7 

**References:**

* https://stackoverflow.com/questions/12488722/counting-bigrams-pair-of-two-words-in-a-file-using-python?noredirect=1&lq=1
* https://stackoverflow.com/questions/4843158/check-if-a-python-list-item-contains-a-string-inside-another-string
* https://pythonspot.com/category/nltk/

## Q-4)
In K Nearest neighbor’s algorithm, the value of k decides the complexity of the model. Usually, the model with k=1 will be more complex and k >>1 will be less complex. The complexity is determined by the decision boundaries of the groups. When k== 1 boundaries are not simple they are irregular and like patches. When k>>1 the decision boundaries are smoother and results in better model. But depending on the model and data, the k is increased until the cross-validation error is minimized.  

