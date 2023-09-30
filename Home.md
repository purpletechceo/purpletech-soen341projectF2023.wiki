![](https://github.com/purpletechceo/purpletech-soen341projectF2023/blob/main/Wiki/Wiki%20Header%20-%20Home.png)

# **Description**


# **Objective**


# **Core Features**
### USER STORY 1
**Home Buyer Property Search**
*As a home buyer, I want to be able to search for properties with specific criteria so that I can find the perfect home.*

**Acceptance Criteria:**
- I want to efficiently search for my ideal property seeking a platform that gives me the ability to filter properties based on various criteria such as location, price range, number of bedrooms, and amenities.
- Additionally, I expect the search results to be presented in a user-friendly and easily navigable format.
- Additionally, to enhance my experience, there should be an option for me to save properties as favorites, ensuring that I can revisit and consider my preferred options later.

**Task Breakdown:**
- The user can filter properties by location, price range, number of bedrooms, and amenities.
- The search results should be displayed in a user-friendly and easily navigable format.
- The user should have the option to save properties as favorites.

### USER STORY 2
**Broker Property Listings Management**
*As a broker, I want to manage my property listings, including adding, editing, and removing properties, to keep my listings up-to-date.*

**Acceptance Criteria:**
- I want to efficiently manage my property listings to ensure that they remain up to date. I require a user-friendly dashboard accessible upon login.
- This dashboard should offer clear options to add new property listings, edit existing ones, and remove listings as needed.
- When adding a new property, I shall be able to input property details, streamlining the process of keeping their listings up-to-date for potential buyers and renters.

**Task Breakdown:**
- The broker can log in and access their dashboard.
- The dashboard includes options to add new property listings, edit existing ones, and remove listings.
- When adding a new listing, the broker can provide property details and images.

### USER STORY 3
**Property Visit Request**
*As a home buyer, I want to request a visit to a property I'm interested in, so that I can inspect it in person.*

**Acceptance Criteria:**
- I want to arrange a visit to a property of interest for an in-person inspection.
- I expect a straightforward process where I can choose a specific property, provide my preferred date and time for the visit, and submit a visit request.
- Upon submission, the system is responsible for sending me a confirmation email, ensuring that I am aware of my scheduled visit while notifying the property owner or broker, facilitating coordination and communication between the parties involved in the property visit.

**Task Breakdown:**
- The user can select a property and submit a visit request.
- The request includes the preferred date and time for the visit.
- The system sends a confirmation email to the user and notifies the property owner or broker.

### USER STORY 4
**Administrator Broker Accounts Management**
*As an administrator, I want to have the ability to control brokers’ account/activity so that I can remove or ameliorate inappropriate behavior from their accounts.*

**Acceptance Criteria:**
- I want to have control over the brokers’ accounts. I prefer to review and verify information for every account that is signed up.
- Moreover, I need to have the ability to approve a listing before it is posted to avoid spams, fraud, and inappropriate behavior from the advertisements.
- Once any unusual activity is detected, I can warn the brokers.
- If a problem is persistent from an account, I shall have the ability to remove the account completely.

**Task Breakdown:**
- Upon request, this user will have full access to brokers’ information.
- Once created, property listings will be sent to this user for approval.
- This user will have an option to send a warning message to brokers.
- This user can delete broker(s)’ accounts from the application.



# Team Members and Roles
- Lead Front-end Developer: Huy Minh Le 
- Front-end Developer/Secretery: Oyeyimika Adeoye
- Scrum Master/Front-end Developer: Allaye Dicko
- Lead Backend Developer: Shad Murshed
- Backend Developer: Sadee Shadman
- Backend Developer: Grecia O'Brien

# Technology

<html><body>
<!--StartFragment--><p><strong>Project Approach and Technology Stack Rationale:</strong></p>
<p>For our real estate web app project, we're using Streamlit for the front-end and potentially Django for the back-end. Here's why:</p>
<ol>
<li>
<p><strong>Streamlit for Front-End:</strong></p>
<ul>
<li><em>Simplicity and Speed:</em> Streamlit is known for being simple and fast, making it ideal for quickly creating a middle-fidelity prototype, which is our goal.</li>
<li><em>Interactive Data Display:</em> Streamlit excels at making data engaging, which is crucial for showcasing property information effectively.</li>
<li><em>Python-Friendly:</em> It's based on Python, which is widely used in data and web development, making it easy to leverage existing Python resources.</li>
</ul>
</li>
<li>
<p><strong>Django for Back-End:</strong></p>
<ul>
<li><em>Strong and Secure:</em> Django is a well-established, secure framework, which is essential for handling sensitive user data.</li>
<li><em>Scalability:</em> Its architecture supports future expansion, crucial for turning our prototype into a marketable product.</li>
<li><em>Built-in Tools:</em> Django comes with built-in features for authentication, admin functions, and database management, saving development time.</li>
</ul>


Aspect | Streamlit for Front-End | Django for Back-End
-- | -- | --
Simplicity and Speed | ✓ |  
Interactive Data Display | ✓ |  
Python-Friendly | ✓ |  
Strong and Secure |   | ✓
Scalability |   | ✓
Built-in Tools |   | ✓


</li>
</ol>
<!--EndFragment-->
</body>
</html>


**Qualitative Assessment of Frameworks:**

*Front-End Frameworks:*

1. **Streamlit:**
    - *Excellent (5/5):* Great for simplicity, quick development, and Python compatibility.
    - *Pros:*
        - **Easy to Learn:** Streamlit is beginner-friendly, perfect for rapid prototyping.
        - **Python-Powered:** It integrates well with Python's extensive ecosystem.
        - **Interactive Data:** Ideal for visualizing real estate data.
    - *Cons:*
        - **Limited Customization:** Not the best for complex interfaces.
        - **Scalability Limits:** Not the top choice for very large projects.
2. **React:**
    - *Good (4/5):* Offers high interactivity and flexibility but comes with a learning curve.
    - *Pros:*
        - **Interactivity:** Creates dynamic and responsive UIs.
        - **Large Community:** Abundant resources and components.
        - **Reusability:** Promotes code reusability.
    - *Cons:*
        - **Learning Curve:** Requires more JS knowledge.
        - **Initial Setup:** More setup compared to Streamlit.
3. **Vue.js:**
    - *Good (4/5):* Simple and flexible, but smaller community and limited scalability.
    - *Pros:*
        - **Flexibility:** Easy integration with existing projects.
        - **Ease of Learning:** Gentle learning curve.
        - **Reactivity:** Simplifies data management.
    - *Cons:*
        - **Small Community:** Fewer resources compared to React.
        - **Limited Scalability:** Best for smaller projects.

*Back-End Frameworks:*

1. **Django:**
    - *Excellent (5/5):* Robust, secure, and scalable, great for transitioning from prototype to product.
    - *Pros:*
        - **Robust Security:** Strong for handling sensitive data.
        - **Scalability:** Supports growth into a marketable product.
        - **Built-in Features:** Saves development effort.
    - *Cons:*
        - **Learning Curve:** Moderate learning curve.
        - **Overhead:** May be too complex for small projects.
2. **Flask:**
    - *Good (4/5):* Lightweight but lacks some built-in features.
    - *Pros:*
        - **Lightweight:** Ideal for simplicity.
        - **Modularity:** Pick and choose components.
    - *Cons:*
        - **Lacks Features:** Less built-in functionality.
        - **Scalability Challenges:** Requires more manual scaling.
3. **Express.js (Node.js):**
    - *Good (4/5):* Fast and suitable for high-traffic apps but introduces a different tech stack.
    - *Pros:*
        - **Speed:** Known for performance.
        - **JavaScript-Based:** Consistency for full-stack development.
    - *Cons:*
        - **Complexity:** More complex compared to Python.
        - **Lack of Built-in Features:** Requires additional libraries for some functions.

<html><body>
<!--StartFragment--><p><em>Front-End Frameworks:</em></p>


Aspect | Streamlit | React | Vue.js
-- | -- | -- | --
Overall Rating (Out of 5) | Excellent (5) | Good (4) | Good (4)
Easy to Learn | ✓ |   |  
Python-Powered | ✓ |   |  
Interactive Data | ✓ |   |  
Limited Customization | ✓ |   |  
Scalability Limits | ✓ |   |  


<html><body>
<!--StartFragment--><p><em>Back-End Frameworks:</em></p>


Aspect | Django | Flask | Express.js
-- | -- | -- | --
Overall Rating (Out of 5) | Excellent (5) | Good (4) | Good (4)
Robust Security | ✓ |   |  
Scalability | ✓ |   |  
Built-in Features | ✓ |   |  
Learning Curve | Moderate | Moderate | Complex
Overhead |   |   |  
Lacks Features |   | ✓ |  
Scalability Challenges |   | ✓ |  
JavaScript-Based |   |   | ✓
Complexity |Moderate   |Moderate   | Complex
Lack of Built-in Features |   | ✓ | ✓


<!--EndFragment-->
</body>
</html>


<p>In summary, for our real estate web app project, Streamlit and Django are strong choices due to their alignment with our goals. Other frameworks are viable options, however, for the scope of this project we believe the simple implementation of Streamlit and Django will be ideal</p>
<!--EndFragment-->
</body>
</html>

