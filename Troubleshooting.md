# Troubleshooting
If you’re running into problems with the code snippets in this tutorial, copy the code into a new Python file, create a new virtual environment, and try running it from there.

If you’re still having problems, first determine if your issue comes from the GitHub API call or the Python program. Try making the same API call by pasting the URL into your browser. If you get the expected response, then your problem is most likely with the Python code. If you do not get the expected response, you’ll need to fix the GitHub API call.

## Python Common Problems
* Make sure you are using Python 3. The code was written using Python 3.9.7, and it should work for Python 3.6+.
    * To check your Python version:
        ```bash
        $ python --version
        ```
* Make sure you've activated the virtual environment.
    ```bash
    $ conda activate github-search
    ```
* Make sure you've installed the `requests` and `pandas` packages before running the code.
    * To list all installed packages:
        ```bash
        $ conda list
        ```
    * To check specifically for requests and pandas:
        ```bash
        $ conda list | grep 'requests\|pandas'
        ```

## GitHub Common Problems
* Make sure your Internet connection is stable.
* Make sure you’re using https not http.
* Make sure you’re not encoding the `:` and `+` characters in your query string.
* Make sure you haven’t exceeded GitHub’s hourly rate limit.

If the search results don’t seem like they match your criteria, you can test out different query strings using GitHub’s website. You can use GitHub’s Search feature to view query string results, like this:

https://github.com/search?q=followers:%3E=1000+repos:%3E=10+language:python&type=users.

[[/images/sample-search-results.png]]

Check out GitHub’s [Search API Troubleshooting](https://docs.github.com/en/search-github/getting-started-with-searching-on-github/troubleshooting-search-queries) and [Searching Users](https://docs.github.com/en/search-github/searching-on-github/searching-users) documentation for more information and tips.
