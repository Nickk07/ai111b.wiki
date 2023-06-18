# Machine Learning (期中）
### Introduction
Machine learning (ML) is a branch of artificial intelligence (AI) that enables computers to “self-learn” from training data and improve over time, without being explicitly programmed.  It is an exciting field of technology that falls under the umbrella of artificial intelligence (AI). It involves creating computer programs that can learn and make predictions or decisions without explicit programming. In this report, we will explore types of machine learning, how its differs from AI, its applications, the challenges it faces, and the prospects it holds for the future.

***

### Differences with AI
While artificial intelligence and machine learning are often used interchangeably, they are two different concepts. AI is the broader concept – machines making decisions, learning new skills, and solving problems in a similar way to humans – whereas machine learning is a subset of AI that enables intelligent systems to autonomously learn new things from data.

Instead of programming machine learning algorithms to perform tasks, you can feed them examples of labeled data (known as training data, which helps them make calculations, process data, and identify patterns automatically.

Put simply, Google’s Chief Decision Scientist describes machine learning as a fancy labeling machine. After teaching machines to label things like apples and pears, by showing them examples of fruit, eventually they will start labeling apples and pears without any help – provided they have learned from appropriate and accurate training examples.

***

### Types of Machine Learning
(1) Supervised Learning -> In supervised learning, machines learn from labeled datasets, where they are provided with input-output pairs. They use this information to predict the output for new, unseen inputs. Examples of supervised learning tasks include classification (grouping things into categories) and regression (predicting numerical values).

(2) Unsupervised Learning -> Unsupervised learning involves training models with unlabeled datasets. The algorithms search for patterns or structures in the data without any predefined output. Clustering (grouping similar data points) and dimensionality reduction (simplifying data while retaining important information) are common applications of unsupervised learning.

(3) Semi-Supervised Learning -> It split the training data into two. A small amount of labeled data and a larger set of unlabeled data. In this case, the model uses labeled data as an input to make inferences about the unlabeled data, providing more accurate results than regular supervised-learning models.

(4) Reinforcement Learning -> In reinforcement learning, an agent learns by interacting with an environment. It receives feedback in the form of rewards or penalties based on its actions. Over time, the agent learns to take actions that maximize its cumulative reward.

(5) Deep Learning (DL) -> The models can be supervised, semi-supervised, or unsupervised (or a combination of any or all of the three). They’re advanced machine learning algorithms used by tech giants, like Google, Microsoft, and Amazon to run entire systems and power things, like self driving cars and smart assistants.

***

### Applications
This machine learning techniques are used in many types of application all across various field, such as ;

(1) Healthcare -> Machine learning techniques are used in healthcare to diagnose diseases, predict patient outcomes, aid in drug discovery, and personalize treatment plans.

(2) Finance -> Machine learning plays a vital role in credit scoring, fraud detection, algorithmic trading, and assessing financial risks.

(3) Marketing and Sales -> Machine learning is utilized for customer segmentation, personalized recommendations, predicting customer churn (when customers stop using a product or service), and forecasting demand for products or services.

(4) Image and Speech Recognition -> Machine learning is employed to develop systems for image and speech recognition. This enables applications like facial recognition, object detection, and voice assistants.

And more...

***

### Challenges in Machine Learning
(1) Data Quality and Quantity -> Machine learning algorithms require large, high-quality datasets to learn effectively and make accurate predictions. However, acquiring and labeling such datasets can be time-consuming and expensive.

(2) Bias and Fairness -> Machine learning models can unintentionally learn biases present in the training data, leading to unfair decisions or discriminatory outcomes. Ensuring fairness and reducing bias is a significant challenge.

(3) Interpretability and Transparency -> Some machine learning models, particularly deep neural networks, are complex and difficult to interpret. Understanding the reasons behind their predictions or decisions can be challenging, which raises concerns about their trustworthiness.

(4) Overfitting and Generalization -> Overfitting occurs when a model performs exceptionally well on the training data but fails to generalize to new, unseen data. Striking the right balance between model complexity and generalization is crucial.

***

### Future Prospects
The future of machine learning holds immense possibilities:

(1) Deep Learning Advancements -> Deep learning, a subset of machine learning, has achieved remarkable success in various fields. Continued advancements in deep learning architectures and algorithms are expected, enabling more sophisticated and accurate models.

(2) Federated Learning -> Federated learning allows training models on decentralized data sources while preserving data.

***

### Example From Machine Learning Implementation
I'll give a prime example to identify a spam email.

Imagine you want to build a system that can automatically distinguish between spam emails and legitimate emails. To do this, you would gather a large dataset of emails, including examples of both spam and non-spam (also known as "ham") emails.

Next, you would need to clean up the emails by removing unnecessary information like HTML tags and converting everything to lowercase. Then, you would extract useful features from the emails, such as the presence of certain keywords or the length of the email.

With the preprocessed data, you would train a machine learning algorithm called a Support Vector Machine (SVM). The SVM learns from the labeled examples in the dataset and looks for patterns that can help distinguish spam from non-spam emails.

After training the model, you would evaluate its performance using a separate set of emails that were not used during training. You would measure metrics like accuracy, precision, recall, and F1-score to see how well the model is doing in correctly classifying spam and non-spam emails.

If the model's performance is not satisfactory, you can fine-tune it by adjusting certain settings or trying different techniques.

Once the model is performing well, you can deploy it to automatically classify incoming emails in real-time. When a new email arrives, it goes through a similar cleaning and feature extraction process. The trained model then predicts whether the email is spam or non-spam based on the patterns it has learned.

To ensure the system remains effective, you would continuously monitor its performance and collect new data to retrain the model if needed. This helps keep up with any changes in spam email patterns over time.

Overall, this example demonstrates how machine learning can be used to develop a system that automatically analyzes emails and identifies whether they are spam or legitimate.

### References
[ChatGPT](https://chat.openai.com)
[MonkeyLearn](https://monkeylearn.com/machine-learning/)