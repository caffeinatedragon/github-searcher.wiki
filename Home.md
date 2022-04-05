GitHub’s publicly available API contains powerful tools for gathering information about GitHub’s users. By using the search functionality and compiling the results into an easy-to-use format, you can create a ranked list of top GitHub users.

“Top users” can mean a lot of things. In this tutorial, let’s focus on searching for GitHub users based on 3 criteria:
* The minimum number of followers a user has
* The minimum number of public repos a user has
* The programming language in a user’s public repos

By combining these data points, you can search for “1000 users with at least 1000 followers, 5 public repos, and who use JavaScript” or “4 users with at least 10 public repos who use Python.”

By the end of this tutorial, you will be able to:

1. Write a query string to search for GitHub users matching specific criteria.
2. Send customizable requests to GitHub’s Search API using Python.
3. Return all search results as a pandas DataFrame.

Let’s use GitHub’s API to gather data on top users!