# Summary
Congratulations! You’ve successfully written a Python program that searches GitHub for top users. You’ve learned how to:

* Write a query string to search for GitHub users matching specific criteria.
    * The minimum number of followers a user has
    * The minimum number of public repos a user has
    * The programming language in a user’s repo
* Send customizable requests to GitHub’s Search API using Python.
* Return all search results as a pandas DataFrame.


## Recommended Next Steps
If you wanted to expand this tool, some natural next steps would be to look at:

### Adding More Search Criteria
The code currently only supports searching for our 3 criteria. The GitHub Search API contains many more options to search for users that you could add. You could also add parameters for setting different search result orders instead of always using GitHub’s best match.

### Authenticating Requests
GitHub limits the number of unauthenticated API calls that can be made to 60 an hour. If you run the code a lot or make large search requests, you will exceed that limit. If you do, API calls will return a message like the one below.

```json
{
  "message": "API rate limit exceeded for X.X.X.X. (But here's the good news: Authenticated requests get a higher rate limit. Check out the documentation for more details.)",
  "documentation_url": "https://docs.github.com/rest/overview/resources-in-the-rest-api#rate-limiting"
}
```

To improve the code and allow for bigger or more frequent searches, you could look at modifying the GitHub API requests to use authentication as described in [GitHub’s docs](https://docs.github.com/en/rest/guides/getting-started-with-the-rest-api#authentication).

### Saving Search Results
The code can handle small searches (<=1000 results) very well. The pandas DataFrame does not require a lot of memory to store search results. However, if you wanted to search for a large number of users, you would eventually run into storage problems.

To improve the code, you might look at other ways to store our results instead of using an in-memory pandas DataFrame, such as using a database. By having a saved record of previous search results, you could also compare new search results to see if any new users match the search criteria since the last time you ran the program.

### Adding More Detailed User Data
The code currently returns only the ranked list of usernames and GitHub URLs of matching users. You could look at gathering more information such as email addresses or users’ locations.

For example, you could use the [Get User GitHub API endpoint](https://docs.github.com/en/rest/reference/users#get-a-user) that returns detailed information given a username. One potential issue with this method is that much of this information is optional or set to private when creating a GitHub account, so you may not get any additional information for many users even if you used this endpoint. You would also need to consider the added memory overhead and impacts to the rate limit the extra API calls would cause.
