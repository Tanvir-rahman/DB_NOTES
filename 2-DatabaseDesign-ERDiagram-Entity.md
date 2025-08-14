
  

## 2) Database Design Process, ER Diagram Drawing tool and Entity Relationship Model

### Persona
A brief description of what this project does and who it's for.
This is basically a fictional but realistic profile representing a type of end-user or stakeholder who will interact with the system.

It’s used so the team can think about:
- What that type of person needs from the database
- How they will query, update, or manage data
- Their technical skill level and constraints
- Their pain points and priorities


Before Development ->
- Requirement Collection And Analysis
- Conceptual Data Model
- Logical Data Model


**Entity**

- Entity types are the basic building blocks of an ER model. (**Box Shape)**

- **Strong entities** can exist independently and have a primary key. (Rectangle)

- **Weak entities** depend on a strong entity for their existence and do not have a primary key. (Double Rectangle)

- Entity Type: Collection of Entities with same attribute (Ex: Products, Customers)

- Entity Set: Collection of Entities at a point of time and optionally with some condtions (Ex: Featured Courses)

  

**Attributes**
Properties that describes an Entity. **(Round Shape)**

- **Simple Atrribute:** Cannot be divided (Ex: Age, Height)
- **Composite Attribute:** Can be divided into some parts (Ex: Name, Address)
- **Single Valued:** (Ex: Age)
- **Multi Valued:** (Ex: Educational Certificate) - **Double Round**
- **Complex Attribute:** Composite + MultiValued (Ex: Address(Title, District, Thana, Vill, Post, Road))
- **Stored Attribute:** Independent Information (Ex: Date of Birth)
- **Derived Attribute:** Can be calculated from other attribute (Ex: Age) - **Round Dashed**
- #### **Key Attribute:** Attribute that identifies Entity Uniquely - (Ex: NID, Roll Number)
	- Primary Key: Refer an Entity uniquely (Ex: NID)
	- Candidate Key: Key Attributes other than the Primary Key
	- Composite Key: Primary Key that was build with multiple attributes (Ex: ISBN+Member-ID)
