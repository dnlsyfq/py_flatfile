


```
opened_file = open('AppleStore.csv')

from csv import reader
read_file = reader(opened_file)
print(read_file) # return object

apps_data = list(read_file)
print(apps_data) # return list 
```


```
from csv import reader

with open('children.csv') as file:
    read_file = reader(file)
    children = list(read_file)

children = children[1:]


The with statement creates a block where the file is open using the same lines of code as our previous method. The main difference is that when we exit this block, Python automatically closes the file for us. This is considered a Python best practice as it ensures more reliable file handling by automatically managing resources, reducing the risk of leaving files open unintentionally.
```
