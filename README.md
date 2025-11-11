# Vibe Matcher – AI Fashion Recommendation Project

The **Vibe Matcher** project is something I built to make fashion searching more human and fun.  
Instead of typing product names, users can simply describe how they *feel* — like  
**“energetic urban chic”** or **“lazy cozy weekend”** — and the system will suggest the  
fashion products that best match that vibe.


##  About the Project
This project uses **AI embeddings** from Hugging Face to understand the *meaning* behind words.  
Every product description and user query is converted into numerical vectors (embeddings),  
and then compared using **cosine similarity** to find the most similar results.

It’s a small experiment to show how AI can understand emotions and connect them with fashion styles.  
The whole notebook works **offline**, so it doesn’t require any API key or payment.


##  Technologies Used
- **Python**  
- **Hugging Face SentenceTransformer** (`all-MiniLM-L6-v2`)  
- **NumPy** and **Pandas** for data handling  
- **Scikit-Learn** for cosine similarity  
- **Matplotlib** for simple visualizations  
- **Google Colab / Jupyter Notebook** for development


##  How It Works
1. A list of fashion products and their descriptions are loaded into the notebook.  
2. Each description is converted into an embedding (vector of numbers).  
3. The user enters a vibe, like *“energetic urban chic”*.  
4. The system converts the vibe into an embedding and compares it with the products.  
5. The top 3 matching products are shown with their similarity scores.



##  Example
**User Input:**  
> “Energetic urban chic”

**Top 3 Recommendations:**  
1. Urban Bomber Jacket – 0.84  
2. Sporty Joggers – 0.68  
3. Vintage Denim Jacket – 0.61  



##  What I Learned
While working on this, I learned how sentence embeddings capture meaning beyond words.  
Even simple text models like `all-MiniLM-L6-v2` can understand how *vibes* connect to real items.  
I also got better at using cosine similarity and structuring code in a clean way.



## Future Improvements
- Add image-based vibe matching using CLIP or Vision Transformers  
- Create a small Streamlit web app for users to try live  
- Integrate more products or categories for better variety  


## About Me
**Name:** Sakthi S  
**Degree:** B.Tech – Artificial Intelligence and Machine Learning  
**University:** Veltech University  

I enjoy working on projects that connect creativity and AI,  
and this project is a small step towards that direction.


##  Acknowledgements
- Thanks to **Hugging Face** for providing open-source models.  
- Thanks to **Google Colab** for the free environment to run this notebook.  
- And a shoutout to everyone who supports open-source learning!

