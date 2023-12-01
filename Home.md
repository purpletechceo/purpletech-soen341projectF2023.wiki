![](https://github.com/purpletechceo/purpletech-soen341projectF2023/blob/main/Wiki/Home.png)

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

**Acceptance Tests (AT):**  

Test 1: Search Accuracy  
The user should be able to find the desired property by entering the correct search criteria. The search results should be accurate and relevant to the user’s search criteria.

Input: 
- Data into the required fields with specific search requirements  

Tests:  

- Tests for data validity satisfying proper input for the search requirements
- Tests for search matching a property name or location  

Output:  

- Properties matched are displayed or error message indicating a missing field, invalid data or no properties found  

Test 2: Filtering  
The user should be able to filter and sort the results based on their preferences.  

Input:  

- Selection of data (e.g property type) from checkboxes based on criteria
- Data (e.g number of rooms, bathrooms) into the required fields with specific requirements
- Selection of price from a bar of different price ranges  

Tests: 
- Tests for data displayed with chosen filter
- Tests for input data being too high   

Output:
- Properties matched are displayed or error message indicating invalid data or no properties match the filter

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

**Acceptance Tests (AT):**  

Test 1: Property Creation   
The user should be able to create a new property listing by filling out the required fields. The website should validate the input data and provide helpful error messages if any fields are missing or invalid. The user should be able to upload images of the property and view them in the listing.  

Input: 
- Data into the required fields with specific requirements
- Images into the required image fields  

Tests: 
- Tests for data validity satisfying proper input for the requirements
- Tests for size of the total number of images being too big   

Output:
- OK or error message indicating a missing field, invalid data or image size too big  

Test 2: Property Update  
The user should be able to update an existing property listing by editing the relevant fields. The website should validate the input data and provide helpful error messages if any fields are missing or invalid. The user should be able to delete or add images of the property and view them in the updated listing.  

Input: 
- Updated data into the required fields with specific requirements
- Updated images into the required image fields
- A button to delete or add images 
- A button to delete the listing  

Tests: 
- Tests for updated data validity satisfying proper input for the requirements
- Tests for updated size of the total number of images being too big
- Tests for delete button successfully deleting pre-existing data  

Output:
- OK or error message indicating a missing field, invalid data or image size too big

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

**Acceptance Tests (AT):**    

Test 1: Request Submission   
The user should be able to submit a visit request by filling out the required fields. The website should validate the input data and provide helpful error messages if any fields are missing or invalid. The user should receive a confirmation message after submitting the request.  

Input:   
- Data into the required fields with specific requirements
- A submission button issuing a confirmation email to the user  

Tests: 
- Tests for data validity satisfying proper input for the requirements
- Tests for multiple requests at the same time
- Tests for multiple requests to the same property
- Tests for confirmation email being sent with visit information  

Output:
- OK or error message indicating a missing field, invalid data, multiple requests or unsent email (e.g invalid email address)  

Test 2: Request Management  
The user should be able to view and manage their visit requests. The website should display all the relevant information about the request, such as the date, time, and name of the visitor. The user should be able to cancel or reschedule the visit if necessary.  

Input: 
- A button to display all visit requests
- A button to cancel a visit request (if the property is sold before the visit date)
- A button to reschedule a visit request  

Tests: 
- Tests for all data displayed 
- Tests for visit requests cancelled at the last hour
- Tests for multiple consecutive reschedules  
 
Output:  
- OK or message indicating a no visit requests
- OK or error message indicating - cannot cancel now or cannot reschedule this visit request 

### USER STORY 4
**Administrator Broker Accounts Management**
*As an administrator, I want to have the ability to control brokers’ account/activity so that I can remove or ameliorate inappropriate behavior from their accounts.*

**Acceptance Criteria:**
- I want to have control over the brokers’ accounts. When I click on a broker's profiles, I can review and verify information for the selected account.
- When I click on approve, a pending listing goes live on the website for everyone to view. This is done to avoid spams or frauds.
- Once any unusual activity is detected, I can warn the brokers.
- If a problem is persistent from an account, I shall have the ability to remove the account completely.

**Task Breakdown:**
- Upon request, this user will have full access to brokers’ information.
- Once created, property listings will be sent to this user for approval.
- This user will have an option to send a warning message to brokers.
- This user can delete broker(s)’ accounts from the application.

**Acceptance Tests (AT):**  

Test 1: User Management  
The administrator should be able to create, edit, and delete broker accounts. The website should validate the input data and provide helpful error messages if any fields are missing or invalid. The administrator should be able to assign different roles and permissions to users based on their responsibilities.  

Input: 
- New or updated data into the required fields with specific requirements
- A checkbox to select different permissions given to a users
- A button to suspend/delete a broker  

Tests: 
- Tests for data validity satisfying proper input for the requirements
- Tests for new user data being same as a pre-existing user
- Tests for users having access to features as a result of permissions
- Tests for deleted user not being able to login
- Test for suspended user not being able to post a listing  

Output:
- OK or error message to administrator indicating missing field, invalid data or user already exists
- OK or error message to users indicating access denied, account restricted or not found (during login)  

Test 2: Property Management  
The administrator should be able to manage all the properties listed on the website. The website should display all the relevant information about each property, such as its status, price, and location. The administrator should be able to edit or delete any property listing if necessary.  

Input:   
- A button to approve a listing to make it available to public
- A button to delete a listing   

Tests: 
- Tests for approve successfully making a listing public
- Tests for delete deleting a pending or approved property  

Output:
- OK or error message indicating property not found

### USER STORY 5

**Title:** Search for Brokers

**Description:**
As a user, I want to search for brokers by keywords such as their name or last name so I can select my preferred broker. When I select a broker from the search results, I expect to see their complete information, including phone, email, license number, and agency. Additionally, there should be a form to request information from the selected broker, and a link to view the active property listings on the website associated with that broker.

**Acceptance Criteria:**

1. The system should provide a search feature where I can enter keywords (name or last name) to find brokers.

2. When I select a broker from the search results, the system should display their complete information, including phone, email, license number, and agency.

3. There should be a form to request information from the selected broker.

4. The broker's profile should also include a link to view their active property listings on the website.

**Task Breakdown:**

1. Implement a keyword search functionality for brokers' names and last names.

2. Display the complete information of a selected broker, including phone, email, license number, and agency.

3. Create a form for users to request information from the selected broker.

4. Add a link to display the active property listings associated with the selected broker.

**Acceptance Tests (AT):** 

Test 1: Search and Display Broker Information\
The user can search and select for brokers. The system should display a list of brokers matching the search and show complete information upon selection.

Input:
- User enters “John” in the search bar.
- User selects “John Doe” from the search results.

Tests:
- The system searches for brokers with the name “John”.
- The system displays the complete information of “John Doe” including phone, email, license number, and agency.

Output:
- The system should display a list of brokers with the name “John”.
- The system should display the complete information of “John Doe”.

Test 2: Request Information and View Property Listings\
On a broker's profile page, a user should be able to request more information and views active listings. The system should confirm the request and display the broker's active listings.

Input:
- User is on the profile page of “John Doe”.
- User fills out the form to request more information.
- User clicks on the link to view active property listings.

Tests:
- The system displays a form for the user to request more information.
- The system sends the user’s request to “John Doe”.
- The system redirects the user to the page with active property listings of “John Doe”.

Output:
- The system should confirm that the request has been sent.
- The system should display the active property listings of “John Doe”.

### USER STORY 6

**Title:** Submit an Offer (Promise to Purchase)

**Description:**
As a user, I want the ability to submit an offer (promise to purchase) for a property listed on the website so I can purchase a desired property. This option should be available only for properties that are for sale. The promise to purchase form should include specific information such as the buyer broker's details, buyer's name, address, emails, property address (auto-filled when selecting a property), offered price, deed of sale date, and occupancy date.

**Acceptance Criteria:**

1. Brokers should have the option to submit a promise to purchase for properties listed on the website, but this option should only be available for properties that are for sale.

2. The promise to purchase form should collect the following information:
   - Buyer broker's information (Name, license number, Agency)
   - Buyer's name, address, and email details
   - Property address (auto-filled when a property is selected)
   - Offered price
   - Deed of sale date
   - Occupancy date

**Task Breakdown:**

1. Implement the option for brokers to submit a promise to purchase for properties on sale.

2. Create a promise to purchase form that includes fields for all required information.

3. Develop an automatic filling mechanism for the property address when a broker selects a property.

4. Ensure that the form captures and saves the submitted promise to purchase details for further processing.

**Acceptance Tests (AT):** 

Test 1: Submit Promise to Purchase\
The broker should be able to select a property that is for sale and fills out the promise to purchase form with the required information. The system should display a confirmation message that the promise to purchase has been submitted.

Input:
- Broker selects a property that is for sale.
- Broker fills out the promise to purchase form with the required information.

Tests:
- The system displays the promise to purchase form when a broker selects a property that is for sale.
- Test for whether any data is missing 
- Test for whether any data is invalid (e.g non-negative price)
- The system saves the submitted promise to purchase details for further processing.

Output:
- The system should display a confirmation message that the promise to purchase has been submitted.
- OK or error message indicating missing fields or invalid data

Test 2: Auto-fill Property Address\
The broker should be able to select a property that is for sale. The system should auto-fill the property address in the promise to purchase form and display the correct property address.

Input:
- Broker selects a property that is for sale.

Tests:
- The system auto-fills the property address in the promise to purchase form.

Output:
- The system should display the correct property address in the promise to purchase form.

### USER STORY 7
**Offer Management by Selling Broker**
*As a real estate broker, I want to manage offers on my property listings so that I can efficiently handle buyer inquiries and facilitate property transactions.*

**Acceptance Criteria:**
- Given that I am logged in as a broker, when I navigate to my active property listings tab, then I should be able to view details of each offer made on any of my properties.
- When I review an offer and decide to accept it then the property status changes to “Sold” and update the offer status to “Accepted” and the property should no longer appear in the homebuyer search menu.
- When I review an offer and decide to reject it then the property listing status remains unchanged and the offer status is updated to “Rejected”.

**Task Breakdown:**
- In the active listings section, the broker can see all the offers made to any of their properties
- The broker can select an offer and choose to accept it or reject it
- Clicking the buttons shall behave according to the acceptance criteria

**Acceptance Tests (AT):**  

Test 1: Accept Offer  
The user should be able to click a button to accept a selected offer. Upon clicking, the property is sold by having an offer status as "Accepted" that shall be visible to both the selling broker and the buying broker. Properties with an accepted purchase request is taken away from viewing from the main search page. 

Input: 
- A button to select an offer
- A button to accept the offer 

Tests: 
- Test for whether the property is still visible on the main page
- Test for whether "Sold" appears on the property listed by the selling broker
- Test for offer being accepted shown on the offers list for both the selling broker and buying broker  

Output:
- OK 

Test 2: Reject Offer  
The user should be able to click a button to reject a selected offer. Upon clicking, the purchase request is rejected by having an offer status as "Rejected" that shall be visible to both the selling broker and the buying broker. Properties with a rejected purchase request is unchanged at the main search page. 

Input: 
- A button to select an offer
- A button to reject the offer 

Tests: 
- Test for whether property remains unchanged on the main page as well as the selling broker's active properties page
- Test for offer being rejected shown on the offers list for both the selling broker and buying broker  

Output:
- OK 

### USER STORY 8
**Mortgage Calculator**
*As a home buyer, I want to be able to calculate my mortgage estimate so that I can have an idea of my expenses on the property of my interest and plan accordingly.

**Acceptance Criteria:**
- Given the mortgage calculator interface, when I enter the principal loan amount (P), monthly interest rate (r), and the number of payments (n), then the system should validate that all input values are non-negative and within reasonable ranges.
- Given valid input values, when I click the “Calculate” button, then the system should compute the total monthly mortgage payment (M) using the formula provided.
- Given a calculated monthly mortgage payment, when the calculation is successful, then the system should display the result to the me.

**Task Breakdown:**
- Create an user interface for entering loan details
- Develop the backend logic to compute the mortgage payment using the provided formula.
- Implement input validation logic to handle non-numeric or negative values.

**Acceptance Tests (AT):**  

Test 1: Input Validation  
The user should be able to input data into fields and each of which is tested for validation. Invalid data or unrealistic data is tested and notified to the user. Calculation follows the appropriate formula to display the month mortgage estimate to the user. 

Input: 
- A number for the principal loan amount
- A number for the monthly interest rate
- A number for the number of payments

Tests: 
- Test for whether each of the values are non-negative
- Test for whether all the fields have been filled with data
- Test for whether each of the values are too high or too low

Output:
- OK or warning message indicating input data is invalid, an empty field or data out of range

Test 2: Monthly Mortgage Calculation  
The user clicks a button to calculate their monthly payments after they have filled out all the fields with appropriate data. The system calculated and returns the monthly mortgage.

Input: 
- A button to calculate the mortgage

Tests: 
- Test for whether the monthly payment returned is correct following the provided formula

Output:
- OK 

# Team Members and Roles
- Lead Front-end Developer: Huy Minh Le 
- Front-end Developer/Secretary: Oyeyimika Adeoye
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

