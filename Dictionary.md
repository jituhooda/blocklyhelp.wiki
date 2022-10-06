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

<img width="394" alt="image" src="https://user-images.githubusercontent.com/42730609/194403819-ae2d7139-549f-4e7d-9f17-0b2c082c0d8d.png">

GetValueOfKey block first dropdown shows all the existing dictionaries defined in that workspace. It also list all the [Variables](https://github.com/google/blockly/wiki/Variables) which has been set as dictionary. User can select any dictionary to get/set/delete from first dropdown.

<img width="387" alt="image" src="https://user-images.githubusercontent.com/42730609/194408164-f2279bc9-d2bf-41b0-9578-6950cdd5b385.png">

User can select different operations by clicking on second dropdown:
1. Get : Get the value of provided key from the selected dropdown
2. Set : Set the value of provided key in the selected dropdown
3. Delete : Delete the item (key and value pair) with provided key from the selected dropdown

<img width="388" alt="image" src="https://user-images.githubusercontent.com/42730609/194408250-c59b6f4a-8155-4004-9ef0-476b86fff530.png">

**Set Operation:**

User can select Set operation from second dropdown and set the provided value in the dictionary selected in first dropdown. Since setting the value of key in the dictionary does not return any input, the shape of the block changes from input block to statement block.

<img width="421" alt="image" src="https://user-images.githubusercontent.com/42730609/194408400-74648dcb-7014-4525-85b5-f3900a66fad3.png">

**Delete Operation:**

User can select Delete operation from second dropdown and delete the item from the dictionary selected in first dropdown. Since deleting the value of key in the dictionary does not return any input, the shape of the block changes from input block to statement block.

<img width="423" alt="image" src="https://user-images.githubusercontent.com/42730609/194408474-06ca8522-2705-43f9-9a94-58f0e9470f3f.png">


## DictionaryToJSONBlock
Returns dictionary converted to selected option

<img width="220" alt="image" src="https://user-images.githubusercontent.com/42730609/194403893-633e9ce7-e6b1-4f97-8090-843351ccd0c5.png">


## GetAllKeysOrValues
Returns a list of keys/values of selected dictionary

<img width="269" alt="image" src="https://user-images.githubusercontent.com/42730609/194403926-0364646b-20e8-4e2b-9a41-60eb1cf86434.png">


## SizeOfDictionary
Returns the count of all key-vaue pairs in selected dictionary

<img width="183" alt="image" src="https://user-images.githubusercontent.com/42730609/194404020-eb13fa3d-e99a-465f-a199-ecc3c76bf8a5.png">


## IsKeyPresentInDictionary
Returns true/false based on dictionry having the given (input) key

<img width="290" alt="image" src="https://user-images.githubusercontent.com/42730609/194403974-435b85b3-b699-43c1-9c12-222157aac303.png">
