This is the Axelrod Project ideas page for [Google Summer of Code 2017](https://summerofcode.withgoogle.com/).

# Further strategies

One ongoing and continuing project is the writing of new and old strategies (from the literature). This is has proven to be a good starting point for newcomers to open source. As a Google Summer of Code project this would involve writing a significant number of strategies that would further the value of the Axelrod Project. Note that a list of strategies from the literature are available at #379.

Desirable prerequisite: Python, git.

Mentors: @drvinceknight, ?

# Parallel processing on Windows

The Axelrod library includes the ability for parallel processing of plays of matches. This is particularly useful for large tournaments. Due to technical restrictions this is not currently supported on Windows. This Google Summer of Code project would implement parallel processing on Windows. More information is available at #718

Further avenues for this project idea would be further support and testing on Windows.

Desirable prerequisite: Python, git, Windows.

Level: All

Mentors: @drvinceknight, ?

# Code/test refactoring

There are a number of tests, for strategies in particular that can be refactored since a re write of the testing suite. In particular this would require re writing test matches between strategies that currently make impossible assumptions about a match history: a match history that could not actually happen between the two suggested players. This Google Summer of Code project would involve refactoring of the tests to make use of the [`responses_test`](http://axelrod.readthedocs.io/en/latest/tutorials/contributing/strategy/writing_test_for_the_new_strategy.html) method.

Further avenues for this project idea would be the strengthening of the test suite.

Desirable prerequisite: Python, git.

Level: Beginner-moderate

Mentors: @drvinceknight, ?

# RESTful API

An ongoing project involves the writing of a RESTful API that would allow for the use of the Axelrod library without Python. There has been some work already undertaken on this https://github.com/Axelrod-Python/axelrod-api

This project would involve making the relevant enhancements to the Axelrod library itself, writing of the API and relevant tests.

Desirable prerequisite: Python, git, RESTtul API frameworks: Django Rest Framework ideally.

Level: Advanced

Mentors: @drvinceknight, @meatballs

# GUI

The development of a graphical user interface to allow use of the library via the RESTful API.

Desirable prerequisite: Python, git, RESTtul API frameworks: Django Rest Framework ideally, UI Frameworks

Level: Advanced

Mentors: @meatballs, ?