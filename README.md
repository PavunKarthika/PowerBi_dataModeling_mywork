📊 **Sales Analysis Project**

🔍 **Overview**
      This project involves a complete sales data analysis workflow using Excel, SQL, and Power BI. The goal is to clean, explore, and visualize sales data from multiple sources including product, region, and salesperson performance.
--------------------------------------------
🧹 **Data Preparation**

**Excel was used for:**

Data cleaning

Removing inconsistencies

Standardizing table structure

**SQL was used for:**

Data exploration

Extracting required tables and relationships for analysis

📈 **Power BI Analysis**
Power BI was used to create an interactive dashboard.

The Excel files were imported into Power BI as separate tables: Sales, Products, Regions, and SalesPerson.

⚙️ **Relationship Setup**
⚠️ Before creating relationships, Auto Detect Relationships was turned off in Power BI settings to ensure clean manual setup.

Relationships were created manually as:

**Cardinality**: Many-to-One (e.g., many sales entries → one product, one region, one salesperson)

**Cross Filter Direction**: Single

This structure ensures:

Accurate filtering across visuals

Clean and controlled data model without circular relationships

🔢 **📊 DAX Formula 1 – Creating a Category Dimension Table**

"Category = GROUPBY('Product', 'Product'[Category ID], 'Product'[Category])"

**✅ What It Does**
This formula is creating a new table called Category by grouping rows from the 'Product' table based on:

'Product'[Category ID]

'Product'[Category]

So you end up with one row per unique combination of Category ID and Category.

or

**🧠 How it works:**
GROUPBY() scans the Product table and returns one row per group of:

'Product'[Category ID]

'Product'[Category]

This avoids duplicate category entries and supports star schema modeling.

**💡 When to Use**
When the original 'Product' table has repeating category values, and you want to extract a distinct list of categories.

Useful for creating a dimension table in a star schema model.

Helps to simplify relationships and filters in Power BI.

or

**✅ Use Case:**
Used as a dimension table in the Power BI data model.

Allows for cleaner many-to-one relationships between Product and Category.

Enables filtered visuals and slicers by category.

**🧠 Tip
You can also use SUMMARIZE for similar outcomes, but GROUPBY is slightly more efficient when you're not adding calculated columns or measures.**

🔢 **📊 DAX Formula 2 – Creating a Subcategory Dimension Table**

"Subcategory = GROUPBY('Product', 'Product'[Subcategory ID], 'Product'[Category ID], 'Product'[Subcategory])"

**🔎 Purpose:**
This DAX formula creates a new table named xSubcategory, which contains unique combinations of:

Subcategory ID

Category ID

Subcategory Name

It’s essentially a dimension table for product subcategories, including a reference to the parent category.

**✅ Use Case:**
Enables hierarchical filtering from Category → Subcategory → Products.

Helps define clear relationships between:

xSubcategory and Product

xSubcategory and Category (via Category ID)

Supports clean data modeling in Power BI with better filter propagation.

**🧠 How It Works:**
GROUPBY() scans the Product table.

It groups rows based on:

Subcategory ID → unique identifier

Category ID → to associate subcategories with their categories

Subcategory → subcategory name for display

So if your Product table has many rows with repeated subcategories, this formula extracts only the unique combinations.






