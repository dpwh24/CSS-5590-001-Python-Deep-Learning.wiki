# ICP3

## Employee

### Classes
Two classes were created Employee and FullTimeEmployee. Employees are initialized with:
* first name
* last name
* salary
* and department.

This class also uses a class variable `EMPLOYEE_COUNT` to track the number of employees, which is incremented anytime an employee is initialized.

The FullTimeEmployeeClass inherits from the Employee class and adds:
* medical plan
* and retirement contribution percent

Both classes make use of the standard getters and setters as well as to string functions to return information about the employee.

## Web Scraper
This small program makes use of the BeautifulSoup library to parse information taken from the Deep Learning wikipedia page.

```python
# Scrape data from the Deep_Learning wiki page
url = "https://en.wikipedia.org/wiki/Deep_learning"
source_code = requests.get(url)
plain_text = source_code.text

# Convert the plain text of the site into recognizable html
soup = BeautifulSoup(plain_text, "html.parser")
result_list = soup.find('title')  # grab the title tag since there should only be one
print(result_list.text)  # print out the text of the tag
```

It accesses the text of the `<title>` tag and displays it to the page, and gets a list of all the `<a>` tags. It iterates through the list, returns, and displays the external links. There is a check to ensure that the anchor tag contains an href attribute, else the program would crash when attempting to access a non-extant href attribute.

```python
links = soup.findAll('a')   # grab a list of all the anchor tags
for link in links:          # iterate over all the anchor tags
    if link.get('href'):        # proceed if the anchor tag contains a reference (will crash if a tag is missing href)
        if link.get('href').startswith("http"):     # get all the web links
            href = link.get('href')
            print(href)                             # display the links
```

## Numpy
This small program creates a vector of length 15 containing random integers from 0 to 20 inclusive, and sorts the list into ascending order.
```python
a = np.random.randint(0, 20 + 1, 15)
```
We then iterate over the list and count the occurrence of numbers; if the final count is greater than the max count, that is the current mode.
```python
y = a[0]
for x in a:
    if x > y:
        if count > nmax:
            nmax = count
            mode = y
        count = 1
        y = x
    else:
        count = count + 1

# Check for the final number since it isn't covered by the for loop
if count > nmax:
    nmax = count
    mode = y
```
We run one final check after the for loop ends to see if the last number meets the mode criteria.