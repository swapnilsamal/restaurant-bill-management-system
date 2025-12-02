This C program is a restaurant billing system that allows customers to select food items from a menu, enter quantities, and finally generates a detailed bill that includes subtotal, GST, discount, and net payable amount.

🔎 Program Overview

The program defines a structure item to store information about each menu item:

name – Name of the dish

price – Price of one unit of the dish

quantity – Number of units ordered by the customer

An array of item structures is used to represent the restaurant menu.

🧾 Menu Display and User Input

When the program starts, it displays:

A welcome message

A numbered list of available dishes with their prices

Option 6 to generate the bill and exit

The program then enters a loop, repeatedly asking the user to:

Enter a choice (1–6)

Enter the quantity for the selected item

If the user selects 6, the loop ends and billing begins.

The program also validates user input:

If the choice is not between 1 and 6, an error message is shown and the user is asked again.

💰 Billing Calculation

After the user finishes ordering, the program prints a bill receipt.

For each item ordered:

The program calculates the item total = price × quantity

Displays the item name, quantity, price, and total

Adds the item total to the overall subtotal

Next, the program computes:

1. GST

GST is calculated at 8% of the subtotal:

gst = total * 0.08;

2. Discount

If the subtotal is greater than Rs. 500, the customer receives a 10% discount.

3. Net Amount

The amount payable by the customer is:

netAmount = total + gst - discount;

🧾 Bill Output

The bill shows:

Subtotal

GST amount

Discount (if applicable)

Final Net Amount

Finally, a thank-you message is printed.

🟩 Purpose of the Program

This code demonstrates:

Use of structures in C

Use of arrays of structures

Looping and conditional statements

User input handling

Formatted output

Arithmetic operations for billing

It simulates a simple, real-world billing system used in restaurants.
