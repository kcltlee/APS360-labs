# APS360 (Deep Learning) Labs

## Lab 1: PyTorch and ANNs
This lab is a warm up to get you used to the PyTorch programming environment used in the course, and also to help you review and renew your knowledge of Python and relevant Python libraries.

By the end of this lab, you should be able to:
1. Be able to perform basic PyTorch tensor operations.
2. Be able to load data into PyTorch
3. Be able to configure an Artificial Neural Network (ANN) using PyTorch
4. Be able to train ANNs using PyTorch
5. Be able to evaluate different ANN configuations

## Lab 2: Cats vs Dogs
In this lab, you will train a convolutional neural network to classify an image into one of
two classes: "cat" or "dog". The code for the neural networks you train will be written for
you, and you are not (yet!) expected to understand all provided code. However, by the
end of the lab, you should be able to:
1. Understand at a high level the training loop for a machine learning model.
2. Understand the distinction between training, validation, and test data.
3. The concepts of overfitting and underfitting.
4. Investigate how different hyperparameters, such as learning rate and batch size,
affect the success of training.
5. Compare an ANN (aka Multi-Layer Perceptron) with a CNN.

## Lab 3: Gesture Recognition using Convolutional Neural Networks
In this lab you will train a convolutional neural network to make classifications on different hand gestures. By the end of the lab, you should be able to:
1. Load and split data for training, validation and testing
2. Train a Convolutional Neural Network
3. Apply transfer learning to improve your model

## Lab 4: Data Imputation using an Autoencoder
In this lab, you will build and train an autoencoder to impute (or "fill in") missing data. We will be using the Adult Data Set provided by the UCI Machine Learning Repository [1], available at https:/ archive.ics.uci.edu/ml/datasets/adult. The data set contains census record files of adults, including their age, martial status, the type of work they do, and other features.

Normally, people use this data set to build a supervised classification model to classify
whether a person is a high income earner. We will not use the dataset for this original intended purpose. Instead, we will perform the task of imputing (or "filling in") missing values in the dataset. For example, we may be missing one person's martial status, and another person's age, and a third person's level of education. Our model will predict the missing features based on the information that we do have about each person. We will use a variation of a denoising autoencoder to solve this data imputation problem.

Our autoencoder will be trained using inputs that have one categorical feature artificially removed, and the goal of the autoencoder is to correctly reconstruct all features, including the one removed from the input.

In the process, you are expected to learn to:
1. Clean and process continuous and categorical data for machine learning.
2. Implement an autoencoder that takes continuous and categorical (one-hot) inputs.
3. Tune the hyperparameters of an autoencoder.
4. Use baseline models to help interpret model performance.

## Lab 5: Spam Detection
In this assignment, we will build a recurrent neural network to classify a SMS text message as "spam" or "not spam". In the process, you will:

1. Clean and process text data for machine learning.
2. Understand and implement a character-level recurrent neural network.
3. Understand batching for a recurrent neural network, and develop custom Dataset
and DataLoaders with collate_fn to implement RNN batching.