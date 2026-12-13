# AI Usage Log
## Entry 1 - Week 1 Lab
- Tool: GitHub Copilot Chat
- What I asked: Write a Python function average(grades) that returns the average
of a list of numbers.
- What it gave me: 
```python
def average(grades):
    return sum(grades) / len(grades)
```
- What was wrong or missing:

What was wrong was that the list was empty, which made `len(grades)` equal to 0. A number cannot be divided by 0, so it throws an error.

The missing part was:

```python
if len(grades) == 0:
    return 0
```

What this code does is check a condition. If the length of `grades` is equal to 0, it returns the value 0. 
- How I checked it: 

We already did something similar when I was a first year and it helped a lot understanding this problem.
- What I changed: 

I changed: 
```python
def average(grades):
    return sum(grades) / len(grades)
```
To:
```python
def average(grades):
    if len(grades) == 0:
        return 0
     
    return sum(grades) / len(grades)
```