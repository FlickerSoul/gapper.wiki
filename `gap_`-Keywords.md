This post discusses the effect of each `gap_` keyword and how they can be used. 

## `gap_` Keyword Listing

We list the possible `gap_` keywords below. 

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
gap_max_score: The max score of the test case. This and gap_weight cannot be specified as the same time. 
gap_weight: The weight of the test case. This and gap_max_score cannot be specified as the same time. 
```

## How To Specify Them In `@test_case()` And `@test_cases`

- In `@test_case()`, `gap_` keywords are specified as ordinary keyword arguments. For example, `@test_case(1, 2, gap_expect=3, gap_name="secret test", gap_max_score=5)`. 
- In `@test_cases()`, `gap_` keywords are also specified as keyword arguments but accept one single value or a `Sequence` of values. For example, `@test_cases.params([1,2], [3,4], gap_max_score=2, gap_name=["test 1", "test 2"])`. When a single value is passed, it will be duplicated to every test cases. When a sequence is passed, the length of the sequence has to be the same as the number of test cases, and will be applied to each test case in order. 

## `gap_expect` 

This serves as sanity check to the correctness of the defined problem. When specified in a test case, it's value equals the expected outcome of executing the test case. For example, 

```python
# add_num.py
@test_case(2, 2, gap_expect=3)
@test_case(1, 2, gap_expect=3)
@problem()
def add(a: int, b: int) -> int:
    return a + b
```

Using the command line, we invoke `gapper check add_num.py` ad we will see 

```shell
❯ gapper check add_num.py
Test (1, 2) passed: True
Test (2, 2) passed: False
  result: 4
  expected result: 3
  output: None
  expected output: None
```

## `gap_expect_stdout`

It is similar to `gap_expect` except it expects output from the `stdout`. 

## `gap_hidden` 

It accepts `True` or `False` and indicates if the test case can be seen by student. 

## `gap_name` 

A custom name of the autograder beside showing the argument passed to the test. 

## `gap_extra_points`

Extra points specified in a test is a number and will be granted to student if they passed to test. 

## `gap_description`

Description of the test that will be shown to the students. For example, the following code will produce the result below. 

```python
```

![image](https://github.com/FlickerSoul/gapper/assets/13360148/4a15fe41-b652-4dbd-8139-b0e28b841e1b)


## `gap_max_score` 

The max score this test is worth. This cannot coexist with `gap_weight`. 

## `gap_weight`

The weight of the max score this test is worth. This cannot coexist with `gap_max_score`. The calculation of the max score is 

```
max_score_of_the_test = gap_weight * (totoal_score_of_the_assignment - sum(gap_max_score in all tests)) / sum(gap_weight in all tests) 
```

### `gap_override_check`

You can override tests' equality checks by passing a comparator function to `gap_override_check` keyword. 

For example, suppose the you want to compare answers from students' submissions with the solution but do not care about ordering, you can pass 
`gap_override_check=set_equality` to `@test_case()` where `set_equality` is pre-defined in your script as 

```python
def set_equality(solution_answer: Any, submission_answer: Any) -> bool:
    return set(solution_answer) == set(submission_answer)
```

### `gap_override_test`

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
