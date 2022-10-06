# Dictionary
Dictionary is a representation of key and value pairs. All the keys and values are of type Text. Dictionary can be realized in different programming languages differently. For example:
* In Java, it can be re-presented as Map as part of Java Collection framework
* in C#, its used with same as Dictionary

Dictionary is a useful block since it can allow users to store multiple key and values. Then user can use them in different blocks. Dictionary can also store a row from a table, enabling it to be useful as part of Table operations. For more information on Table blocks, please read here.

Dictionary can also be useful in API execution blocks. It can be used to form Headers, Body or Params as part of a REST API call. For more information on API blocks, please read here.

# Blocks

## KeyValuePair
KeyValuePair block enables users to create an item which then can be used to create a Dictionary block. Both Key and Value are of type Text. Both Key and Value can also be formed with [Variables](https://github.com/google/blockly/wiki/Variables) or GetProperty blocks.

<img width="359" alt="image" src="https://user-images.githubusercontent.com/42730609/194403607-fa347ca3-3a21-41cb-bebe-45631db559f1.png">
<video width="320" height="240" controls>
  <source src="https://www.dropbox.com/s/wnkn2abkdqnnuqo/MeghaLaxHouse.m4v?dl=0" type="video/mp4">
Your browser does not support the video tag.
</video>

## Dictionary
This Dictionary block helps in creating a dictionary. This dictionary can then be used to add as input to any required block. 

<img width="207" alt="image" src="https://user-images.githubusercontent.com/42730609/194403774-03939c2a-6369-4921-b3c8-a56102b259f8.png">

A dictionary can be made with one/more key and Value pairs. For this above KeyValuePair blocks can be used. Clicking on settings icon will open the mutator box. User can add or remove dictionary items (essentially Key/Value pair) as shown below.

<img width="233" alt="image" src="https://user-images.githubusercontent.com/42730609/194404739-e6523a17-6e04-4afc-a909-6c72a71108e8.png">

This is how a final dictionary block looks like while adding two items.

<img width="526" alt="image" src="https://user-images.githubusercontent.com/42730609/194404843-40464017-bb34-482a-a9a0-8ff4c7b3dfcd.png">


## GetValueOfKey
GetValueOfKey block is a multi dimensional block which can be used to do many operations by selecting operation type from second dropdown. It supports get value of a key, set value for a key or delete item with given key. 

**Get Operation:**

It can be used to get value of a key from an existing dictionary or a [Variable](https://github.com/google/blockly/wiki/Variables) which has been set as dictionary. Following block gets the value of the given key from EmployeeData dictionary. This value than can be used as input to any required block for consumption.

<img width="386" alt="image" src="https://user-images.githubusercontent.com/42730609/194413265-d25d9e61-6810-426f-84fa-25bae4d5e3f0.png">

GetValueOfKey block first dropdown shows all the existing dictionaries defined in that workspace. It also list all the [Variables](https://github.com/google/blockly/wiki/Variables) which has been set as dictionary. User can select any dictionary to get/set/delete from first dropdown.

<img width="387" alt="image" src="https://user-images.githubusercontent.com/42730609/194408164-f2279bc9-d2bf-41b0-9578-6950cdd5b385.png">

User can select different operations by clicking on second dropdown:
1. **Get** : Get the value of provided key from the selected dropdown
2. **Set** : Set the value of provided key in the selected dropdown
3. **Delete** : Delete the item (key and value pair) with provided key from the selected dropdown

<img width="388" alt="image" src="https://user-images.githubusercontent.com/42730609/194408250-c59b6f4a-8155-4004-9ef0-476b86fff530.png">

**Set Operation:**

User can select Set operation from second dropdown and set the provided value in the dictionary selected in first dropdown. Since setting the value of key in the dictionary does not return any input, the shape of the block changes from input block to statement block.

<img width="421" alt="image" src="https://user-images.githubusercontent.com/42730609/194408400-74648dcb-7014-4525-85b5-f3900a66fad3.png">

**Delete Operation:**

User can select Delete operation from second dropdown and delete the item from the dictionary selected in first dropdown. Since deleting the value of key in the dictionary does not return any input, the shape of the block changes from input block to statement block.

<img width="423" alt="image" src="https://user-images.githubusercontent.com/42730609/194408474-06ca8522-2705-43f9-9a94-58f0e9470f3f.png">


## DictionaryToJSONBlock
DictionaryToJSONBlock block enables user to generate JSON string from the dictionary selected from first dropdown. This JSON string can then be used in other blocks for consumption.  

<img width="354" alt="image" src="https://user-images.githubusercontent.com/42730609/194416715-dc180ecb-e9a7-4cd5-bc4e-1230a6afb6e1.png"><br>
<img width="357" alt="image" src="https://user-images.githubusercontent.com/42730609/194416639-b3de744f-ef0c-4b81-8a37-3a93fe692350.png"><br>


## GetAllKeysOrValues
GetAllKeysOrValues block provides options to either: 
1. Get all the values of selected dictionary (from second dropdown)
2. Get all the keys of selected dictionary (from second dropdown)
The output of this block becomes a list of keys/values (depending on option selected). The list items are all texts/strings.

<img width="415" alt="image" src="https://user-images.githubusercontent.com/42730609/194416395-5f211610-01b4-4491-bb1f-2c1085be8a0c.png"><br>
<img width="426" alt="image" src="https://user-images.githubusercontent.com/42730609/194416449-d94feec5-cba3-4dc8-aaeb-beea2d5b3a3a.png"><br>


## SizeOfDictionary
SizeOfDictionary returns the size of dictionary (count of all items) selected from drondown. It returns an integer number which is exactly how many items selected dictionary has.

<img width="282" alt="image" src="https://user-images.githubusercontent.com/42730609/194415372-5522d895-25ac-43ef-a06b-7f5083e695b3.png"><br>


## IsKeyPresentInDictionary
IsKeyPresentInDictionary block checks the availability of an item with the specified key in the dictionary selected in dropdown. It returns a boolean value which will be either True (if item is present with given key) or False (if there is no item with given key).

<img width="370" alt="image" src="https://user-images.githubusercontent.com/42730609/194415929-e20b46c0-6581-4176-934b-123622926620.png"><br>
