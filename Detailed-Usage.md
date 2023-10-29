# Detailed Usage

## Installation

The python version required is `>=3.12.0`. 

You can either install from PyPI
```bash
pip install gapper
```

or install from source
```bash
git clone https://github.com/FlickerSoul/gapper.git
pip install -e gapper
```

## Prerequisite 

You need a solution to the assignment for which you'd like to create a autograder, no matter it being a function, or a class. 

If you want a brief of the whole process, please refer to the workflow brief in the [home page](Home). 

## Create A Problem 

We first import `problem` from `gapper` and apply it as an decorator. Examples are provided at the end of this section. 

```python
from gapper import problem

@problem()
def ...
```

The `problem` has two over loads: 

```python
is_script: bool = False,
context: Iterable[str] = (),
```
and 
```python
check_stdout: Optional[bool] = None,
mock_input: Optional[bool] = None,
context: Iterable[str] = (),
```

`is_script` is used to indicate if the assignment is a script, which is something like the following 

```python
i = input("give me a number: ")
print(f"the square of the number is {i ** 2}")
```
Leaving the `is_script` to `False`, the `@problem()` decorator treat decorated entity without extra interpretation. 

`check_stdout` asks the autograder to compare stdout output (e.g. from the `print` function)

`mock_input` feeds test case arguments into `input` call when the submission is run. 

`context` is used to capture variables in submissions. In the following example, the `GasStation` in student's submission will become available to the autograder. 

```python
class GasStation:
    """A gas station implementation."""

@problem(context=['GasStation'])
class Car:
    "The car uses GasStation."
```

### Examples

- Example 1, autograder sees script 
> Problem:
> ```python
> @problem(is_script=True)
> def distance():
>     x1 = float(input("Location x-coordinate? "))
>     y1 = float(input("Location y-coordinate? "))
>     x2 = float(input("Classroom x-coordinate? "))
>     y2 = float(input("Classroom y-coordinate? "))
>     dx = x2-x1
>     dy = y2-y1
>     d = (dx*dx+dy*dy)**0.5
>     print("Distance:")
>     print(d)
> ```
> Submission:
> ```python
> x1 = float(input("Location x-coordinate? "))
> y1 = float(input("Location y-coordinate? "))
> x2 = float(input("Classroom x-coordinate? "))
> y2 = float(input("Classroom y-coordinate? "))
> dx = x2-x1
> dy = y2-y1
> d = (dx*dx+dy*dy)**0.5
> print("Distance:")
> print(d)
> ```
- Example 2, autograder sees a function 
> Problem: 
> ```python
> @problem()
> def coins(cents):
>     q = cents // 25
>     cents = cents % 25
>     d = cents // 10
>     cents = cents % 10
>     n = cents // 5
>     p = cents % 5
>     return q + d + n + p
> ```
> Submission:
> ```python
> def coins(cents):
>     q = cents // 25
>     cents = cents % 25
>     d = cents // 10
>     cents = cents % 10
>     n = cents // 5
>     p = cents % 5
>     return q + d + n + p
> ```
- Example 3, autograder sees a class 
> Problem: 
> ```python
> @problem()
> class LinkedList:
>     ...
> ```
> Submission: 
> ```python
> class LinkedList:
>     ...
> ```

## Create test case(s)

You can import `test_case` and `test_cases` to help the generation of tests. The two helpers are treated as decorators and should be applied after the `@problem()` decorator. For example, 

```python
from gapper import problem, test_case, test_cases

@test_cases()
@test_case()
@problem()
def ...
```

### Examples

You can notice that the `@test_case` and `@test_cases` decorators take in parameters that should be passed into the function under test. 

```python
from gapper import problem, test_case, test_cases

@test_cases.params([5, 6], [7, 8])  # test_cases is a decorator that takes in a list of test cases
@test_case(3, 4)                    # test_case is a decorator that takes in a single test case
@test_case(1, 2)                    # they together generate 4 tests, where the parameters are 
@problem()                            # x=1,y=2; x=3,y=4; x=5,y=6; x=7,y=8
def add(x: int, y: int) -> int:
    return x + y
```

The following are several ways to specify test cases. 

This is how you can specify a test cases with one iterable parameter.

```python
from gapper import problem, test_cases, param
from typing import Iterable, Generator
import random

def randomly_generate_numbers(times: int) -> Generator[param, None, None]:
    for _ in range(times):
        yield param([random.randint(0, 100) for _ in range(random.randint(0, 100))])

@test_cases.param_iterm(randomly_generate_numbers(10), gap_max_score=1)
@test_cases.params(*randomly_generate_numbers(10), gap_max_score=1)
@test_cases.params(param([1, 2]), param([3, 4]))       # param is a helper that allows you to specify parameters, in a more 
@test_cases.params([[5, 6]], [[7, 8]])                 # readable way. This problem has 6 test cases, where the parameters are 
@problem()                                             # [1,2]; [3,4]; [5,6]; [7,8]. The three ways of specifying 
def sum_many(args: Iterable[int]) -> int:              # parameters are equivalent. Note that @test_cases.params([5, 6], [7, 8])  
    return sum(args)                                   # doesn't work because will treat [x, y] as two parameters instead of a list.
```

This is how you can specify a test cases with keyword arguments.

```python
from gapper import problem, test_cases, test_case, param

@test_cases(param(0, x = 1, y = 2), param(3, x = 4, y = 5))  # You can also specify kwargs in the param or test_case 
@test_case(6, x = 7, y = 8)                                  # decorator. Note that using param is the only way to 
@test_case(9, x = 10)                                        # specify kwargs in test_cases.
@problem()                                                   
def add(a: int, x: int, y: int = 20) -> int:
    return a * x + y
```

This is how you can override the equality check between the solution and the submission.

```python
from gapper import problem, test_cases, test_case  
from typing import Iterable

def override_check(solution_ans, submission_ans) -> bool:
    return set(solution_ans) == set(submission_ans)

@test_cases(11, 12, 13, gap_override_check=override_check)
@test_case(10, gap_override_check=override_check)
@problem()
def generate_numbers(x: int) -> Iterable[int]:
    return range(x)
```

This is how you can override how the submission should be tested.

```python
from gapper import problem, test_case, test_cases
from gapper.core.unittest_wrapper import TestCaseWrapper
from gapper.core.test_result import TestResult

def override_test(tc: TestCaseWrapper, result: TestResult, solution, submission):
    solution_answer = solution(*tc.test_param.args)
    student_answer = submission(*tc.test_param.args)
    tc.assertEqual(solution_answer, student_answer)
    
    result.set_pass_status("failed")


@test_cases([3, 4], [5, 6], gap_override_test=override_test)
@test_case(1, 2, gap_override_test=override_test)
@problem()
def add(x: int, y: int) -> int:
    if x < 0 or y < 0:
        raise ValueError("x and y must be positive")
    return x + y
```






