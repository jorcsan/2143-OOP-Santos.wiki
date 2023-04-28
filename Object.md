A object is a instance of a class.When a class is defined, no memory is allocated but 
when it is instantiated (i.e. an object is created) memory is allocated.
Below we have a class "Dice" and in main we can see an instance of the class being 
initialized, this instance is called a object.

Example:

```python

class Dice:
  def __init__(self,sides=None,num_dice=1):
    if not sides:
      print("Need to pass in sides!!!")
      sys.exit()
    elif isinstance(sides, str):
      print("sides is now a str (like 4.d.8)")
      parts = sides.split(".")
      num_dice = int(parts[0])
      sides = int(parts[2])
    self.sides = sides
    
    # create a container
    self.dice = []
    
    for die in range(num_dice):
      self.dice.append(Die(sides))

  #will roll all the dice and put each result in a list
  #Then we find the biggest roll result using the max() function
  def sum(self):
    total = 0
    for d in self.dice:
      total += d.roll()
      
    return total

  #will roll all the dice and put each result in a list
  #Then we find the biggest roll result using the max() function
  def max(self):
    maxval = 0
    rolls = []
    
    for d in self.dice:
      rolls.append(d.roll())
      
    maxval = max(rolls)
    
    return maxval

  #will roll all the dice and put each result in a list
  #Then we find the smallest roll result using the min() function
  def min(self):
    minval = 0
    rolls = []
    
    for d in self.dice:
      rolls.append(d.roll())
      
    minval = min(rolls)
    
    return minval

  #will roll all the dice and put each result in a list
  #Then we find the average roll result using the sum() function
  # then dividing it by the length of the list
  def avg(self):
    average = 0
    rolls = []
    
    for d in self.dice:
      rolls.append(d.roll())
      
    average = sum(rolls)/len(rolls)

    return average

  #will roll all the dice 
  #There are different types of roll
  def roll(self,rollType=None):

    if rollType =='max':
      return self.max()
    elif rollType == 'min':
      return self.min()
    elif rollType == 'avg':
      return self.avg()
    else:
      return self.sum()

  def __str__(self):
    s = "Dice:[\n"
    for d in self.dice:
      s = s + str(d)
    s = s+"\n]\n"
    return s



if __name__ == '__main__':
  
  
  d3 = Dice(10, 5)
  d4 = Dice("8.d.20")

```


![image](https://user-images.githubusercontent.com/123038198/235229152-059938a3-7755-40a1-bcfe-acd2639fd909.png)
