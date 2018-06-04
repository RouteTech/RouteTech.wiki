RouteTech uses a five stage algorithm to calculate the revenue distribution.

## Step 1: Collections/Receipts

* receipts are collected by location/sublocation either physically or electronically.
* the collections are totaled by account (one account can have many locations/sublocations)
* Day counts and various averages are computed.

## Step 2: Deductions/Adjustments
There are 2 main methods the gross collected is affected, deductions and adjustments.  

### Standard Deductions
Standard deductions are excluded from the gross collected amount.
* Refunds
* Test money.

### Adjustments
The adjustments processor is capable of much more complex calculations that affect the gross amount.
Adjustments are deductions that apply under certain conditions. Adjustments have a frequency and a calculation method. Frequencies are by collection, day, month etc. whereas the methods are by activity.

For example, 
* an amount is deducted per collection as a collection fee. 
* an amount is deducted per year for annual taxes
* a percentage of gross is deducted for coin processing
* service calls are deducted
* an amount per machine per day.

## Step 3: Calculation

* There are three main classes of distribution(splits). Simple (Fixed rate amount, Percentages etc), Sliding Scale and Progressive) See section on Distrubution/Splits.
* The payment amount due to the vendor is calculated 

## Step 4: Withholding Adjustments

* Some adjustments are applicable only after the payment amount is calculated and an amount is withheld if specified.
* Guaranteed adjustments are deducted.

## Step 5: Balances

* Each account may/may not have a balance amount.
* The results of the previous steps are applied to the balance amounts.