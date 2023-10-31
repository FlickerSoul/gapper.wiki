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

## Command Line Interface 

Once `gapper` is installed, you can invoke it through either `gap`, `gapper`, or `gradescope-autograder-packer`. 

```shell
❯ gapper --help
                                                                                                                                                                                                                                                                                                                                                                 
 Usage: gapper [OPTIONS] COMMAND [ARGS]...                                                                                                                                                                                                                                                                                                                       
                                                                                                                                                                                                                                                                                                                                                                 
╭─ Options ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --install-completion        [bash|zsh|fish|powershell|pwsh]  Install completion for the specified shell. [default: None]                                                                                                                                                                                                                                      │
│ --show-completion           [bash|zsh|fish|powershell|pwsh]  Show completion for the specified shell, to copy it or customize the installation. [default: None]                                                                                                                                                                                               │
│ --help                                                       Show this message and exit.                                                                                                                                                                                                                                                                      │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ Commands ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ check                                                Check if the problem is defined correctly again the gap_check fields.                                                                                                                                                                                                                                    │
│ gen                                                  Generate the autograder for a problem.                                                                                                                                                                                                                                                                   │
│ run                                                  Run the autograder on an example submission.                                                                                                                                                                                                                                                             │
│ run-in-prod                                          Run the autograder in production mode.                                                                                                                                                                                                                                                                   │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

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
from gapper import problem, test_case, test_cases, param

@test_cases.param_iter((i, i + 1) for i in range(10))
@test_cases.params([1, 2] param(1, b=1), param(1, b=3))
@test_case(1, b=4)
@problem()
def fn(a, b):
    ...
```

### Specify Parameters 

Given a function `def fn()`, arguments specified in `@test_case()` will be unfolded to parameters of fn when testing. That is, for instance, the input of `a`, `args`, `kw=1`, and `kwargs` in `@test_case(a, *args, kw=1, **kwargs)` will result in `fn(a, *args, kw=1, **kwargs)` when testing. 

When using `@test_cases()` one has to choose a flavor of `test_cases` before proceeding. The options currently are `params`, `param_iter`, `singular_params`, and `singular_param_iter`. To use choose the option, one specify by using `@test_cases.<option>()`. For example, `@test_cases.params()`. The following is the explanation of the effect of each option. 

- `params` takes in __any__ number of `Sequence` or `param`. Each `Sequence` or `param` is equivalent to a specifying a `@test_case()`. For example, `@test_cases.params([1, 2], param(1, b=1))` is equivalent to specifying two tests cases, `@test_case(1, 2)` and `@test_case(1, b=1)`. 
- `param_iter` takes in __a__ `Iterable` object of `Sequence` or `param`. `@test_cases.param_iter(iter)` is equivalent to `@test_cases.params(*iter)`. 
- `singular_params` is similar to `params` except it does not unfold `Sequence` like `params`. That is, `@test_cases.singular_params([1, 2], param(1, b=1))` is equivalent to specifying two tests cases, `@test_case([1, 2])` and `@test_case(1, b=1)`.
- `singular_param_iter` is similar to `param_iter`. `@test_cases.singular_param_iter(iter)` is equivalent to `@test_cases.singular_params(*iter)`. 

### Specify Test Options

You can configure test cases' properties by using keyword arguments start with `gap_`. For test case, the supported options are 

```python
gap_expect: The expected output of the test case.
gap_expect_stdout: The expected stdout of the test case.
gap_hidden: Whether the test case is hidden.
gap_name: The name of the test case.
gap_extra_points: The extra credit of the test case.
gap_override_check: The custom equality check function.
gap_override_test: The custom test function.
gap_description: The description of the test case.
gap_is_pipeline: Whether the test case is a pipeline.
gap_max_score: The max score of the test case.
gap_weight: The weight of the test case.
```

### Override Equality Checks

You can override tests' equality checks by passing a comparator function to `gap_override_check` keyword. 

For example, suppose the you want to compare answers from students' submissions with the solution but do not care about ordering, you can pass 
`gap_override_check=set_equality` to `@test_case()` where `set_equality` is pre-defined in your script as 

```python
def set_equality(solution_answer: Any, submission_answer: Any) -> bool:
    return set(solution_answer) == set(submission_answer)
```

### Override Test 

You can override entire test by passing a custom function to `gap_override_test` parameter, similar to override equality checks. For example, you not only want to check the answers, but also ensure the function is recursive. You can define `custom_test` as the following and pass it as `gap_override_test=custom_test` in your `@test_case()`. Note that you have to run the test and equality check by yourself, for the entire test process is overridden. 

```python
def check_recursive_ast(fn):
    tree = ast.parse(inspect.getsource(fn))
    for node in ast.walk(tree):
        if isinstance(node, ast.Call):
            if isinstance(node.func, ast.Name):
                if node.func.id == fn.__name__:
                    return True
    return False

def custom_test(test_case, result_proxy, solution, submission) -> bool:
    soln_ans = solution(*test_case.args, *test_case.kwargs)
    subm_ans = submission(*test_case.args, *test_case.kwargs)
    assert soln_ans == subm_ans  # equivalent to `test_case.assertEqual(soln_ans, subm_ans)`
    # test_case.assertTrue(check_recursive_ast(submission))  # equivalent to `assert check_recursive_ast(submission)`
    if not check_recursive_ast(submission):
        result_proxy.set_score(result_proxy.max_score // 2)
```

### Examples

You can notice that the `@test_case` and `@test_cases` decorators take in parameters that should be passed into the function under test. 

```python
from gapper import problem, test_case, test_cases

@test_cases.params([5, 6], [7, 8])  # test_cases is a decorator that takes in a list of test cases
@test_case(3, 4)                    # test_case is a decorator that takes in a single test case
@test_case(1, 2)                    # they together generate 4 tests, where the parameters are 
@problem()                          # x=1,y=2; x=3,y=4; x=5,y=6; x=7,y=8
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

@test_cases.param_iterm(randomly_generate_numbers(10), gap_max_score=1) # the first two lines have the same semantics, which is creating 
@test_cases.params(*randomly_generate_numbers(10), gap_max_score=1)     # 10 random generated numbers, each worth 1 point 
@test_cases.params(param([1, 2]), param([3, 4], gap_max_score=2))       # `param` is a helper that allows you to specify parameters, in a more 
@test_cases.params([[5, 6]], [[7, 8]], gap_hidden=[True, False])        # readable way. This problem has 6 test cases, where the parameters 
@problem()                                                              # are [1,2]; [3,4]; [5,6]; [7,8]. The three ways of specifying 
def sum_many(args: Iterable[int]) -> int:                               # parameters are equivalent. Note that @test_cases.params([5, 6], [7, 8])  
    return sum(args)                                                    # doesn't work because will treat [x, y] as two parameters instead of a list.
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






