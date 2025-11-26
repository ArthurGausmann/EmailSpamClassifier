# Email Spam Classifier
## This is a Spam Classifier machine learning project, based on a challenge from the 3 Chaprter of the book Hands-On Machine Learning - Aurélien Géron

Inicially I gathered the data from https://spamassassin.apache.org/old/publiccorpus/ an open-source repository that contains many datasets for training anti-spam projects. Containing 3000 email (2500 ham, 500 spam)

After that I familiarizaded my self with the data, I noticed most of the of spam emails had html text and multi parts while ham emails wore mainly just plain text and some had email authenticatian, then created transformers to clean up and process the data, first to extract the content and count the words contained in the email, then to vectorize this words in order so that the model could identify the patterns of spam and ham.

For training the models, firts I created a preprocessing pipeline to easily transform the data, my objective was to achive a Precision pretty close to 100% (every email classified as spam, would actually be a spam), with Recall the highest possible (every email classified as ham, would actually be ham). Then I tested a Logistic Regression model (uses sigmoid function to predict spam) which got Precision: 96.88%, Recall: 97.89% that is good but I can get a better trade off (less recall, more precision), with a Linear SVC model (finds optimal object to separate spam from ham) the Recall stayed the same but the Precision went down to ~92% so thats not a good model, now with a Random Forest Classifier (builds multiple decision trees, combine and compare their predictions), that is usually more conservative, the Precision is 100% meaning every email classified as spam is actually a spam, but the trade off was that the Recall got down to 92.63%, but for the objective the Random Forest Classifier is the best, as of now the hyperparameters can be fine tuned to try to pump up the Recall while keeping the Precison on 100%.

Pipeline Archtecture:
  Raw Email -> Text Extractor -> Word Counter -> Vectorize -> Classify
