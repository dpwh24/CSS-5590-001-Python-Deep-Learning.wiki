# Lab 1

## Introduction
The first lab assignment covers some introductory topics in the Python language; these topics include command line input processing, creating a dictionary from a list of tuples and using a list as the paired value, using sets to determine similar and exclusive membership in input entered lists, string manipulation to determine the longest substring without any repeating characters, creating a program demonstrating class implementation including single and  multiple inheritance, and using the Requests library to download information from a webpage and processing it with the BeautifulSoup libray.

Josh Reeves prepared programs 1-4, David Walsh prepared programs 5 & 6, and edited program 1 to accept multiple lines of input. 

## 1. Bank Account

### Objectives
Process a bank transaction log:
* By pasting the log to the console
* Process the transactions to determine and display the final balance

### Approach
To begin, the balance is initialized to 0 and an empty list is prepared to accept lines of input from the console.
```python 
balance = 0
lines = []
```

Next, the console prompts the user to paste a transaction log. The log is terminated by entering a blank line.
```python
while True:
    line = input()
    if line == '':
        break
    else:
        lines.append(line)
```

The list of lines is iterated over, and split by a space character. If the first string in the transaction is Withdraw, the amount specified in the second part of the log is coerced to a floating point number and subtracted from the balance.
```python
for x in lines:

    transaction = x
    current = transaction.split(' ')

    # If withdraw, remove amount from balance
    if current[0] == "Withdraw":
        balance -= float(current[1])
```

If the first string in the transaction is Deposit, the amount specified in the second part of the log is coerced to a floating point number and added to the balance.
```python
    elif current[0] == "Deposit":
        balance += float(current[1])
```

Finally, the account balance is printed to the console.
```python
print("Total Balance: $%.2f" % balance)
```
### Input
```text
Deposit 300
Deposit 250
Withdraw 100
Deposit 50
```

## 2. Tuples List

### Objectives
Convert list of tuples to a dictionary
* Keys must be the name of students
* Values must be a list of tuples (subject, mark)

### Approach
Begin by creating the list of tuples
```python
tuple_list = list()
tuple_list.append(('John',('Physics', 80)))
tuple_list.append(('Daniel',('Science', 90)))
tuple_list.append(('John',('Science', 95)))
tuple_list.append(('Mark',('Maths', 100)))
tuple_list.append(('Daniel',('History', 75)))
tuple_list.append(('Mark',('Social', 95)))
```

Next create the empty dictionary
```python
dictionary = {}
```
Iterate through each item in the list of tuples
```python
for entry in tuple_list:
```
If the name hasn't been added to the dictionary, add it to the dictionary with a value of a list containing the second tuple value
```python
    if entry[0] not in dictionary.keys():
        dictionary[entry[0]] = [entry[1]]

```
If the name is already added to the dictionary, append the second tuple value to the list associated with the name
```python
    else:
        dictionary[entry[0]].append(entry[1])
```
Finally, print the dictionary.
```python
print(dictionary)
```


## 3. Students

### Objectives
Accept input from console to create lists of students attending "Python" class and "Web Application" class

Find list of students attending both courses

Find list of students who are not common in the courses

### Approach
First, save the course rosters by splitting the user input string by spaces
```python
string = input("Please enter Python students separated by a space.\n")
python = string.split(" ")
string = input("Please enter Web Application students separated by a space.\n")
web_application = string.split(" ")
```
Second, to make finding the students in both or only one course easier, convert each list to a set.
```python
set_python = set(python)
set_web_application = set(web_application)
```
Use set operations to find the intersection and symmetric difference.
```python
set_both = set_python & set_web_application
set_not_common = set_python ^ set_web_application
```
Lastly, convert back to lists and print the results.
```python
both = list(set_both)
not_common = list(set_not_common)

print("Python Students: ", python)
print("Web Application Students: ", web_application)
print("Both Course Students: ", both)
print("Students in One Course: ", not_common)
```



## 4. Substring

### Objectives 
Given a string, find the longest substring with no repeating characters

### Approach
Accept an input string from the console
```python
string = input("Please enter a string:\n")
```
Initialize all necessary variables
*  First character by itself is taken as best substring and length is 1 initially
```python
best_chars = [string[0]]
current_chars = [string[0]]
current_length = 1
best_length = 1
```
Iterate through all remaining letters of the given string
```python
for i in range(1, len(string)):
```
If the next character is not included in the current substring, add it to the current substring and increase length by one. 
```python
    if string[i] not in current_chars:
        current_length += 1
        current_chars.append(string[i])
```
If the next character is included in the current substring, first update the best substring if necessary. Then remove characters from the beginning of the current substring until the next character is not included anymore. Lastly, add the next character and increase length.
```python
    else:
        if current_length > best_length:
            best_chars = current_chars
            best_length = current_length
        # While the current character is in the current substring, remove letters from the beginning
        while string[i] in current_chars:
            current_chars = current_chars[1:]
            current_length -= 1
        # Finally add the current character to the substring and increase length
        current_chars.append(string[i])
        current_length += 1
```
Finally, convert the best list of characters into a string, and print.
```python
best_string = ""
for char in best_chars:
    best_string += char

=print("Longest Substring with No Repeating Characters:", best_string)
print("Length: ", best_length)
```

## AirLine
### Objectives
Create a simple program with:
* At least 5 classes
* contain `__init__` constructor in all classes
* demonstrate inheritance
* use private data members at least once
* use self
* use multiple inheritance at least once
* use a super call
* instantiate all classes and show relationship between them

### Classes
The persons boarding a plane are divided into two primary classes: Employee and Passenger. Each of these classes is a child of the parent class Person.

The Person class has the following attributes:
* First name
* Last name
* Luggage
 
The Employee class adds the position of the person in the crew.

The Passenger class adds the seating class (First Class, Business, Economy, etc.) as well as the seat associated with the passenger.

The list of all crew and passengers makes up the Manifest class which also tracks the number of souls on board the aircraft.

Each Flight is composed of a Route, a Plane, and the Manifest. The Flight class inherits from all three of these classes. Route contains the following attributes:
* Starting airport
* Destination airport
* Departure time stamp
* Arrival time stamp

Plane is comprised of two attributes: model and capacity (in terms of souls on board).

A flight is instantiated with a random flight id as well.

![](https://github.com/Viral1101/CSS-5590-001-Python-Deep-Learning/blob/master/Lab1/Documentation/AirLine_Class_Diagram.png)

### Implementation
A flight is instantiated with the route details and plane information first; the manifest is generated containing empty lists of both Crew and Passengers.
```python
a = Flight("MCI", "LAX", "15:34 14Feb2019", "17:14 14Feb2019", "Airbus A319", 160)
```
Crew members can be added to the flight using the add_crew method, and passing in their first name, last name, luggage tag, and their crew position to generate a new Employee (and Person).
```python
a.add_crew("Jim", "Jones", 1423, "Pilot")
a.add_crew("Larry", "Llewynn", 1687, "Pilot")
a.add_crew("Cathy", "Catzman", 3416, "Flight Attendant")
a.add_crew("Tom", "Thomas", 1463, "Flight Attendant")
a.add_crew("Frank", "Franklin", 8142, "Flight Attendant")
```

Passengers are added similarly except the employee position is replaced by seat class and seat.
```python
a.add_passenger("Lucy", "Liu", 2875, "First Class", "1A")
a.add_passenger("Bernie", "Sanders", 1684, "Economy", "17C")
```

Flight information can be printed out by using the python to string method `print(a.__str__())`. This will fetch various bit of information from the involved classes.
Person offers a concatenation utility to display names as "Last, First"
```python
    def get_name(self):
        return "%s, %s" % (self.last_name, self.first_name)
```
Employee displays the employee's name and position.
```python
    def __str__(self):
        return "%s is serving as %s for this flight." % (self.get_name(), self.position)
```
Passenger displays the passenger's name, seating class, and seat.
```python
    def __str__(self):
        return "%s is flying %s in seat %s" % (self.get_name(), self.seat_class, self.seat)
```
Manifest displays the number of souls on board and iterates over the list of crew and passengers to display the above information.
```python
    def __str__(self):
        crew_string = ""
        passenger_string = ""

        for x in self.__crew:
            crew_string = crew_string + "%s\n" % x.__str__()

        for y in self.__passengers:
            passenger_string = passenger_string + "%s\n" % y.__str__()

        return "There are %d souls on board.\n\nServing as crew:\n%s\n\nPassenger list:\n%s" % \
               (Manifest.ON_BOARD, crew_string, passenger_string)
```
Route returns the starting airport, destination airport, departure time, and scheduled arrival time.
```python
    def __str__(self):
        return "departs from %s at %s and is due to arrive in %s at %s." % \
               (self.__start, self.__departure_stamp, self.__destination, self.__arrival_stamp)
```
Plane returns the model of the aircraft and the manifest capacity.
```python
    def __str__(self):
        return "Plane model: %s carrying capacity: %d persons" % (self.__model, self.__capacity)
```
Flight returns the flight id as well as collecting all of the above information for display.
```python
    def __str__(self):
        return "Flight No: %d\n%s\n%s\n%s" % (self.__id, Route.__str__(self), Plane.__str__(self), Manifest.__str__(self))
```



## BeautifulSoup Table
### Objectives
Download the wikipedia page for the List of state and territories of the US using the Request library. Parse the page using BeautifulSoup and extract information about the states and capitals to save in a file.

### Method
The source code of the wikipedia page was downloaded and converted into plain text using the requests library.
```python
url = "https://en.wikipedia.org/wiki/List_of_states_and_territories_of_the_United_States"
source_code = requests.get(url)
plain_text = source_code.text
```
The plain text is then parsed by the BeautifulSoup library. The `<table>` tag can then be searched for and all instances collected into a list. We're only interested in the first table, so we can look for the `<tbody>` tag within the first index to get the information for the States and their Capitals.
```python
soup = BeautifulSoup(plain_text, "html.parser")
wiki_table = soup.findAll('table')  # grab the table tag
table_body = wiki_table[0].find('tbody')  # we're only interested in the first table in the list collected
```
We can then gather a list of all rows using the `<tr>` tag, iterate over those rows, and subsequently locate and iterate over all the cells in that row using the `<td>` tag. Each extraction has extraneous whitespace removed and is concatenated on to the building result string separated by a tab character. At the end of each row, a new line character is concatenated on to the building string.
```python
rows = table_body.findAll('tr')
row_string = ""
for row in rows:
    cols = row.findAll('td')
    for col in cols:
        row_string = row_string + "\t" + col.text.rstrip()
    row_string = row_string + "\n"
```
Finally, a file is opened for writing, which has the constructed string written to it, and then closed so it can be accessed.
```python
file2 = open('states.txt', 'w')
file2.write(row_string)
file2.close()
```
