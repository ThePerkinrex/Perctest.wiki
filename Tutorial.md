# How to install Perctest
open up the terminal and run<br>
`$ pip3 install perctest`<br>
if you don't have `pip` installed, check out the [tutorial](https://pip.pypa.io/en/stable/installing/) on it.
# How to create tests
To do it you have to create a python file that starts with `test_`, for example `test_example.py`.<br>
In that file first import the `TestCase` class from the library and create a class that inherits from TestCase. This class can be named as you want. Inside the class you can add any method but only the ones that start with `test_` will be tested.  
Right now your code should look like this:
```python
from perctest.__main__ import TestCase

class exampleTest(TestCase):
       def test_1(self):
```
For each test you can add assertions, wich are inherited from the class `TestCase`. These are: 
* `assertEquals(a,b)`: This will check for `a == b`
* `assertSame(a,b)`: This will check for `a is b`
* `assertMore(a,b)`: This will check for `a > b`
* `assertLess(a,b)`: This will check for `a < b`
* `assertNone(a)`: This will check for `a is None`  
So an example test file could be:
```python
#  test_example.py
from perctest.__main__ import TestCase

class ExampleTests(TestCase):
       def test_add(self):
              self.assertEquals(1+2, 3)
              self.assertEquals(-1+2, 1)
              self.assertEquals(-1+(-2), 1)

       def test_sub(self):
              self.assertEquals(3-1, 2)
              self.assertEquals(-1-2, -3)
              self.assertEquals(-2-(-1), -1)
```

# How do run tests
Firstly, your test files should be all in one folder, it doesn't matter whatever else is in the folder. Then just run
```bash
$ cd <test-directory>
$ perctest
```
and it will say if the tests passed or not, how many test cases and tests did run and if there was an error, it will tell you where it happenned.  
If everything is correct this will appear:  
![OK image](https://github.com/ThePerkinrex/Perctest/blob/master/docs/OK.png?raw=true)  
If there is one failed test:  
![1Fail image](https://github.com/ThePerkinrex/Perctest/blob/master/docs/1fail.png?raw=true)   
It can handle and show various fails:
![2Fail image](https://github.com/ThePerkinrex/Perctest/blob/master/docs/2fails.png?raw=true)   