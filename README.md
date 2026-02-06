


```
opened_file = open('AppleStore.csv')

from csv import reader
read_file = reader(opened_file)
print(read_file) # return object

apps_data = list(read_file)
print(apps_data) # return list 
```
