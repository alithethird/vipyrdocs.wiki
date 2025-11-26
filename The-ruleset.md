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
