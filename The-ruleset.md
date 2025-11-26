## D010 Missing docstring
A docstring should be for a function/ class.

Example: 
```
def bad_func():
    pass

def good_func():
"""This function does weird things.
"""
    pass
```

## D020 Missing args section
A function with arguments should have an arguments section in the docstring.

Example:
```
def bad_func(arg1):
"""This function prints arg with style.
"""
    print(f"{arg1=}")

def good_func(arg1):
"""This function prints arg with style.

Args:
    arg1: This is the thing I print.
"""
    print(f"{arg1=}")
```

## D021 Extra args section
A function without any arguments should not have the arguments section in the docstring.

Example:
```
def bad_func():
"""This function doesn't do much.
Args:
    arg1: This is the thing I print.
"""
    print("I do so much work.")

def good_func():
"""This function doesn't do much.
"""
    print("I do so much work.")
```

## D022 Multiple args section
A function with args should have only 1 args section in the docstring.

Example:
```
def bad_func(arg1, arg2):
"""This function doesn't do much.
Args:
    arg1: This is the thing I print.

Args:
    arg2: This is the thing I don't want to print but have to :(.
"""
    print("f{arg1=}")
    print("f{arg2=}")

def good_func(arg1, arg2):
"""This function doesn't do much.
Args:
    arg1: This is the thing I print.
    arg2: This is the thing I don't want to print but have to :(.
"""
    print("f{arg1=}")
    print("f{arg2=}")
```

## D023 Missing argument in the section
An args section should include all the arguments of the function.

Example:
```
def bad_func(arg1, arg2):
"""This function doesn't do much.
Args:
    arg1: This is the thing I print.
"""
    print("f{arg1=}")
    print("f{arg2=}")

def good_func(arg1, arg2):
"""This function doesn't do much.
Args:
    arg1: This is the thing I print.
    arg2: This is the thing I don't want to print but have to :(.
"""
    print("f{arg1=}")
    print("f{arg2=}")
```

## D024 Mysterious argument in the section
An args section should only include the arguments of the function.

Example:
```
def bad_func(arg1):
"""This function doesn't do much.
Args:
    arg1: This is the thing I print.
    arg2: I don't know how I ended up here :(.
"""
    print("f{arg1=}")

def good_func(arg1):
"""This function doesn't do much.
Args:
    arg1: This is the thing I print.
"""
    print("f{arg1=}")
```

## D025 Duplicate arguments in the section
An args section should include an arguments only once.

Example:
```
def bad_func(arg1):
"""This function doesn't do much.
Args:
    arg1: This is the thing I print.
    arg1: This is the thing I print.
"""
    print("f{arg1=}")

def good_func(arg1):
"""This function doesn't do much.
Args:
    arg1: This is the thing I print.
"""
    print("f{arg1=}")
```

## D030 Missing returns section
A function that returns a value should have a returns section in the docstring.

Example:
```
def bad_func():
"""This function has the answer to everything.
"""
    return 42

def good_func():
"""This function has the answer to everything.

Returns:
    answer: This is THE ANSWER.
"""
    return 42
```

## D031 Extra returns section
A function that doesn't return any values should not have the returns section in the docstring.

Example:
```
def bad_func():
"""This function doesn't do much.

Returns:
    report: The proof that I do so much work.
"""
    print("I do so much work.")

def good_func():
"""This function doesn't do much.
"""
    print("I do so much work.")
```

## D032 Multiple returns section
A function that returns a value should have only 1 returns section in the docstring.

Example:
```
def bad_func():
"""This function has very funny numbers.

Returns:
    funny_number1: This is a very funny number.
Returns:
    funny_number2: This is another very funny number.
"""
    return 420, 69

def good_func():
"""This function has very funny numbers.

Returns:
    funny_number1: This is a very funny number.
    funny_number2: This is another very funny number.
"""
    return 420, 69
```


## D040 Missing yields section
A function that yields a value should have a yields section in the docstring.

Example:
```
def bad_func():
"""This function has the answer to everything.
"""
    yield 42

def good_func():
"""This function has the answer to everything.

Yields:
    answer: This is THE ANSWER.
"""
    yield 42
```

## D041 Extra yields section
A function that doesn't yield any values should not have the yields section in the docstring.

Example:
```
def bad_func():
"""This function doesn't do much.

Yields:
    report: The proof that I do so much work.
"""
    print("I do so much work.")

def good_func():
"""This function doesn't do much.
"""
    print("I do so much work.")
```

## D042 Multiple yields section
A function that yields a value should have only 1 yields section in the docstring.

Example:
```
def bad_func():
"""This function has very funny numbers.

Yields:
    funny_number1: This is a very funny number.
Yields:
    funny_number2: This is another very funny number.
"""
    yield 420, 69

def good_func():
"""This function has very funny numbers.

Yields:
    funny_number1: This is a very funny number.
    funny_number2: This is another very funny number.
"""
    yield 420, 69
```


## D050 Missing raises section
A function that raises an exception should have a raises section in the docstring.

Example:
```
def bad_func():
"""This function always complains.
"""
    raise ComfortException("It is too cold.")

def good_func():
"""This function always complains.

Raises:
    ComfortException: Can be thrown when it is uncomfortable.
"""
    raise ComfortException("It is too hot.")
```

## D051 Extra raises section
A function that doesn't throw any exceptions should not have the raises section in the docstring.

Example:
```
def bad_func():
"""This function never complains.

Raises:
    ComfortException: Can be thrown when it is uncomfortable.
"""
    return "All good!"

def good_func():
"""This function always complains.
"""
    return "All good!"
```

## D052 Multiple raises section
A function that raises an exception should have only 1 raises section in the docstring.

Example:
```
def bad_func():
"""This function always complains.

Raises:
    ComfortException: Can be thrown when it is uncomfortable.
Raises:
    ComfortException: Can be thrown when it is uncomfortable.
"""
    raise ComfortException("It is too hot.")

def good_func():
"""This function always complains.

Raises:
    ComfortException: Can be thrown when it is uncomfortable.
"""
    raise ComfortException("It is too cold.")
```

## D053 Missing exception in the section
A raises section should include all the exceptions of the function.

Example:
```
def bad_func(arg1):
"""This function always complains.

Args:
    arg1: The rooms temperature
Raises:
    ColdException: Can be thrown when it is too cold.
"""
    if arg1 <= 26:
        raise ColdException("It is too cold.")
    if arg1 > 27:
        raise HotException("It is too hot.")

def good_func(arg1):
"""This function always complains.

Args:
    arg1: The rooms temperature
Raises:
    ColdException: Can be thrown when it is too cold.
    HotException: Can be thrown when it is too hot.
"""
    if arg1 <= 26:
        raise ColdException("It is too cold.")
    if arg1 > 27:
        raise HotException("It is too hot.")
```

## D054 Mysterious exception in the section
A raises section should only include the exceptions of the function.

Example:
```
def bad_func(arg1):
"""This function always complains.

Args:
    arg1: The rooms temperature
Raises:
    ColdException: Can be thrown when it is too cold.
    HotException: Can be thrown when it is too cold.
"""
    if arg1 <= 26:
        raise ColdException("It is too cold.")

def good_func(arg1):
"""This function always complains.

Args:
    arg1: The rooms temperature
Raises:
    ColdException: Can be thrown when it is too cold.
"""
    if arg1 <= 26:
        raise ColdException("It is too cold.")
```

## D055 Missing re-raised exception in the section
An exception that has been re-raised should be described in the raises section.

Example:
```
def bad_func(arg1):
"""This function doesn't do much.
"""
    raise
def good_func(arg1):
"""This function doesn't do much.

Raises:
    ColdException: Can be thrown when it is too cold.
"""
    raise
```

## D056 Duplicate exception in the section
An exception should only be described once in the raises section.

Example:
```
def bad_func(arg1):
"""This function always complains.

Args:
    arg1: The rooms temperature
Raises:
    ColdException: Can be thrown when it is too cold.
    ColdException: Can be thrown when it is too cold.
"""
    if arg1 <= 26:
        raise ColdException("It is too cold.")

def good_func(arg1):
"""This function always complains.

Args:
    arg1: The rooms temperature
Raises:
    ColdException: Can be thrown when it is too cold.
"""
    if arg1 <= 26:
        raise ColdException("It is too cold.")
```


## D060 Missing attributes section
A class with attributes should have the attributes section in the docstring.

Example:
```
class BadClass:
"""This class has some problems.
"""
    problem

class GoodClass:
"""This class has some problems.

Attrs:
    problem: A big problem.
"""
    problem
```

## D061 Extra attributes section
A class without attributes should not have the attributes section in the docstring.


Example:
```
class BadClass:
"""This class has no problem.

Attrs:
    problem: A big problem.
"""

class GoodClass:
"""This class has no problem.
"""
```

## D062 Multiple attributes section
A class with attributes should have only one attributes section in the docstring.

Example:
```
class BadClass:
"""This class has a lot of problems.

Attrs:
    problem1: A big problem.
Attrs:
    problem2: Another big problem.
"""
    problem1
    problem2

class GoodClass:
"""This class has a lot of problems.
Attrs:
    problem1: A big problem.
    problem2: Another big problem.
"""
    problem1
    problem2
```

## D063 Missing attributes in the section
A class with attributes should have the attributes in the attributes section.

Example:
```
class BadClass:
"""This class has a lot of problems.

Attrs:
    problem1: A big problem.
"""
    problem1
    problem2

class GoodClass:
"""This class has a lot of problems.
Attrs:
    problem1: A big problem.
    problem2: Another big problem.
"""
    problem1
    problem2
```

## D064 Mysterious attribute in the section
An attributes section should only include the attributes of the class.

Example:
```
class BadClass:
"""This class has a lot of problems.

Attrs:
    problem1: A big problem.
    problem2: Mysterious problem.
"""
    problem1

class GoodClass:
"""This class has a lot of problems.
Attrs:
    problem1: A big problem.
"""
    problem1
```

## D065 Duplicate attributes in the section
An attribute should not section should only include the attributes of the class.

Example:
```
class BadClass:
"""This class has a lot of problems.

Attrs:
    problem1: A big problem.
    problem1: The same problem again.
"""
    problem1

class GoodClass:
"""This class has a lot of problems.
Attrs:
    problem1: A big problem.
"""
    problem1
```
