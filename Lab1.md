# Lab 1

## Introduction

## Bank Account
### Objectives

## Tuples List
### Objectives

## Students
### Objectives

## Substring
### Objectives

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
