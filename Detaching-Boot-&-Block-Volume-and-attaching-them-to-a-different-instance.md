# Steps to create a Block Volume & attach to a Compute Instance

## 1. Detach the Block Volume

1. Navigate to Burger Menu --> Compute --> Instances --> Select the Instance --> 



2. Enter the details - Block Volume Name, Compartment Name, Availability zone etc and click on "Create Block Volume".
   **Note** :- _Please ensure to create the Block volume in the same Compartment and Availability zone as the compute instance, so that it can be added to it._




3. New Block Volume has been created



-----------------------------------------------------------------------------------------------------------------

## 2. Delete the Compute Instance without deleting boot volume


1. Click on the newly created Block Volume --> Select "Attached Instance" option On the left side  --> Click on "Attach to Instance" --> Select Instance Name and click "Attach" --> Block volume is now attached to the Instance


-----------------------------------------------------------------------------------------------------------------

## 3. Create the New Compute Instance with New Shape


-----------------------------------------------------------------------------------------------------------------

## 4. Replace the Boot Volume


