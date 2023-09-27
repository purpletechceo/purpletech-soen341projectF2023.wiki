![](https://github.com/purpletechceo/purpletech-soen341projectF2023/blob/main/Wiki/Wiki%20Header%20-%20Home.png)

# **Description**


# **Objective**


# **Core Features**

**User Story 1:**

Home buyer Property Search “As a home buyer, I want to be able to search for properties with specific criteria so that I can find the perfect home”.

The user story revolves around a home buyer's objective to efficiently search for their ideal property seeking a platform that gives them the ability to filter properties based on various criteria such as location, price range, number of bedrooms, and amenities. Additionally, the home buyer expects the search results to be presented in a user-friendly and easily navigable format, additionally to enhance the user’s experience, there shall be an option for users to save properties as favorites, ensuring they can revisit and consider their preferred options later.

Acceptance Criteria:

- The user can filter properties by location, price range, number of bedrooms, and amenities.
- The search results should be displayed in a user-friendly and easily navigable format.
- The user should have the option to save properties as favorites.

**User Story 2:**

Broker Property Listing Management: "As a broker, I want to manage my property listings, including adding, editing, and removing properties, to keep my listings up-to-date."

The user story revolves around the broker’s objective to efficiently manage their property listings to ensure that they remain up to date. The broker requires a user-friendly dashboard accessible upon login. This dashboard should offer clear options to add new property listings, edit existing ones, and remove listings as needed. When adding a new property, the broker shall be able to input property details, streamlining the process of keeping their listings up-to-date for potential buyers and renters.

Acceptance Criteria:

- The broker can log in and access their dashboard.
- The dashboard includes options to add new property listings, edit existing ones, and remove listings.
- When adding a new listing, the broker can provide property details and images.

**User Story 3:**

Property Visit Request As a home buyer, I want to request a visit to a property I'm interested in, so that I can inspect it in person.

This user story revolves around the home buyer's objective of arranging a visit to a property of interest for an in person inspection. The user expects a straightforward process where they can choose a specific property, provide their preferred date and time for the visit, and submit a visit request. Upon submission, the system is responsible for sending a confirmation email to the user, ensuring they are aware of their scheduled visit while notifying the property owner or broker, facilitating coordination and communication between the parties involved in the property visit.

Acceptance Criteria:

- The user can select a property and submit a visit request.
- The request includes the preferred date and time for the visit.
- The system sends a confirmation email to the user and notifies the property owner or broker.

**User story 4:**

As an administrator, I want to have the ability to control brokers’/homeowners’ account/activity so that I can remove or ameliorate unusual/inappropriate behavior from their accounts.

As an administrator of the web application, this user wants to have complete control of the brokers. They prefer to review and verify information for every account that is signed up. Moreover, they need to have the ability to approve a listing before it is posted to avoid spams, fraud and inappropriate behavior from the advertisements. Once any unusual activity is detected, the administrators can warn/notify the brokers. If the problem is persistent from an account, the administrator shall have the ability to delete the account completely.

Acceptance Criteria:

- Add brokers onto the application once an account is signed up (When brokers sign up for an account, I want to be able to access their information that they have input by clicking on their profiles and details about their profile)
- The properties listed by brokers can be approved before posting (Given that a broker lists a property, when I perform an approval, then the advertisement is posted)
- The brokers can be notified or warned
- The brokers’ account or listed property can be accessed and suspended/deleted if any activity is inappropriate

# Team Members and Roles
* **Product Owner**:  
* **Scrum Master & Full-Stack Developer**: 
* **Front-End Developer**: 
* **Front-End Developer**: 
* **Back-End Developer**: 
* **Full-Stack Developer**: 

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

