Each project applies machine learning, NLP, and network analysis techniques to solve real-world problems involving toxic comment detection, AI ethics network analysis, and mental health misinformation.

Project	Description	Key Techniques:

1. Toxic Comment Classification

   Built and compared transformer-based and traditional ML models to classify toxic comments.	RoBERTa, Random Forest, TF-IDF, SMOTE, Focal Loss. This project compares RoBERTa (a transformer-based NLP model) and Random Forest to classify online comments as toxic or non-toxic. The dataset was highly imbalanced, requiring SMOTE for Random Forest and Focal Loss for RoBERTa to improve minority-class detection.

   Highlights:
   
   1. Preprocessing: text cleaning, tokenization, TF-IDF feature extraction.
   2. RoBERTa achieved superior recall (69.5%) and F1-score (67.4%) vs. Random Forest.
   3. Demonstrated transformer models’ superiority for nuanced toxic language detection.
  
2. Wikipedia Network Analysis
  
   Ethics of AI	Constructed a Wikipedia hyperlink network to explore relationships between AI ethics topics. Web Scraping, NetworkX, PageRank, Louvain Community Detection, Gephi. Built a directed network of Wikipedia articles to study interconnections between AI ethics topics such as fairness, governance, and transparency. Applied PageRank to identify influential topics and Louvain clustering to uncover thematic communities.

   Highlights:
   
   1. Extracted 748 nodes and 1,275 edges representing AI ethics articles and their links.
   2. Identified Machine Learning, Artificial Intelligence, and NLP as central hubs.
   3. Visualized the network using Gephi and Matplotlib.
  
      
3. Misinformation and Virality in Mental Health Advice
  
   Identified patterns of misleading mental health advice on Reddit using NLP and sentiment analysis.	TF-IDF, Logistic Regression, LDA Topic Modeling, N-gram Analysis, Sentiment & Emotion Detection. Analyzed misleading mental health advice across Reddit communities such as r/ADHD and r/depression. Trained a Logistic Regression classifier (80% accuracy) to identify misinformation and examined engagement, sentiment, and emotional patterns.

   Highlights:

   1. Combined TF-IDF and SMOTE for misinformation detection.
   2. Used LDA Topic Modeling to identify recurring misinformation themes.
   3. Found that emotionally charged, anecdotal, or anti-medication posts were more likely to go viral.
  
Tools & Technologies:

Languages: Python, SQL

Libraries: Scikit-learn, Hugging Face Transformers, NetworkX, Gephi, Pandas, Matplotlib, Seaborn, NLTK, NRCLex

Techniques: NLP, Sentiment Analysis, Topic Modeling, Data Visualization, Community Detection

Platforms: Jupyter Notebook, GitHub, Gephi, Hugging Face
