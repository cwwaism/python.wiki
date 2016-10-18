## Converting a String of Words into a list

myString="String1 String2 String3 String4"

myString.split('<separator>')

e.g. separator for myString is ' ', therefore we would do 

myString=myString.split(' ')

## Looping through and displaying a numbered listing

for index,value in enumerate(myString):
   print(str(index+1)+'.',value)

## Example for a list of fruits

    >>> myList="Apples Oranges Grapes Mangoes Pineapples Watermelon Guavas Carrots"
    >>> myList
    'Apples Oranges Grapes Mangoes Pineapples Watermelon Guavas Carrots'
    >>> myList.split(' ')
    ['Apples', 'Oranges', 'Grapes', 'Mangoes', 'Pineapples', 'Watermelon', 'Guavas', 'Carrots']
    >>> myList=myList.split(' ')
    >>> myList
    ['Apples', 'Oranges', 'Grapes', 'Mangoes', 'Pineapples', 'Watermelon', 'Guavas', 'Carrots']
    >>> for index,value in enumerate(myList):
	    print(str(index+1)+'.',value)

	
    1. Apples
    2. Oranges
    3. Grapes
    4. Mangoes
    5. Pineapples
    6. Watermelon
    7. Guavas
    8. Carrots
    >>>
