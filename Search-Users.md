# Searching Users with GitHub's Search API

[GitHub’s Search API](https://docs.github.com/en/rest/reference/search) works by finding matches to a **query string** passed in the API request. All users that match the criteria in the query string will be returned in JSON format. You can combine multiple query strings in one request by using `+` (the plus character).

You can use **additional parameters** to more narrowly tailor your search results, such as to only grab a certain number of results.

[[/images/search-api.png|Diagram of GitHub Search API parts]]

For more information about how to format the query string and additional parameters, see the [GitHub Search User Docs](https://docs.github.com/en/rest/reference/search#search-users).

## Searching by Follower Count
Let’s try looking for 3 users with at least 1000 followers. Use the query string: `q=followers:>=1000`.

To limit our search results to 3 users, use the **page** and **per_page** parameters to get the top 3 results, and the **type** parameter to exclude organizations from the search results.

The Search API will default to returning the best matches in descending order, but you could add the optional **sort** and **order** parameters to the request to change how the results are sorted.

Run the following code to search for 3 users with at least 1000 followers:

```python
import requests

GITHUB_HEADER = {
    'Accept': 'application/vnd.github.v3+json'
}

if __name__ == '__main__':
    min_followers = 1000
    payload = {
        'q': f'followers:>={min_followers}',
        'page': 1,
        'per_page': 3,
        'type': 'user',
        # 'sort': 'followers',
        # 'order': 'desc'
    }

    resp = requests.get('https://api.github.com/search/users',
                        headers=GITHUB_HEADER, params=payload)

    print(resp.url)
    print(resp.text)
```

Expected Output:
```json
https://api.github.com/search/users?q=followers%3A%3E%3D1000&page=1&per_page=3&type=user
{
  "total_count": 3804,
  "incomplete_results": false,
  "items": [
    {
      "login": "torvalds",
      ...
    },
    {
      "login": "yyx990803",
      ...
    },
    {
      "login": "gaearon",
      ...
    }
  ]
}
```

If you check the 3 users’ profiles, they all have more than 1000 followers:

[[/images/popular-users.png]]


## Searching by Multiple Values
How would you search for 5 users that have more than 2000 followers and have at least one public Python repository? Use the query string: `q=followers:>=2000+language:python`.

Based on the previous example, this should work:

```python
import requests

GITHUB_HEADER = {
    'Accept': 'application/vnd.github.v3+json'
}

if __name__ == '__main__':
    min_followers = 2000
    payload = {
        'q': f'followers:>={min_followers}+language:python',
        'page': 1,
        'per_page': 5,
        'type': 'user'
    }

    resp = requests.get('https://api.github.com/search/users',
                        headers=GITHUB_HEADER, params=payload)

    print(resp.url)
    print(resp.text)
```

However, when you run the code, you will see:
```json
https://api.github.com/search/users?q=followers%3A%3E%3D2000%2Blanguage%3Apython&page=1&per_page=5&type=user
{
  "message": "Validation Failed",
  "errors": [
    {
      "message": "\"1000+language:python\" is not a numeric value - please provide an integer value",
      "resource": "Search",
      "field": "q",
      "code": "invalid"
    }
  ],
  "documentation_url": "https://docs.github.com/v3/search/"
}
```

What’s going on here? The `requests.get` call is encoding the special characters in the search query - that’s why characters like `%3A` are in the URL. However, the GitHub API is looking specifically for the `+` character to do complex searches. To make sure those characters stay in the request URL, use `urllib.parse.urlencode`.

```python
import requests
import urllib.parse

GITHUB_HEADER = {
    'Accept': 'application/vnd.github.v3+json'
}

if __name__ == '__main__':
    min_followers = 2000
    payload = {
        'q': f'followers:>={min_followers}+language:python',
        'page': 1,
        'per_page': 5,
        'type': 'user'
    }
    payload_str = urllib.parse.urlencode(payload, safe=':+=')
    resp = requests.get('https://api.github.com/search/users',
                        headers=GITHUB_HEADER, params=payload_str)

    print(resp.url)
    print(resp.text)
```

When you run this version, urlencode’s safe characters stay as-is in the URL, and the request goes through successfully!

```json
https://api.github.com/search/users?q=followers:%3E=2000+language:python&page=1&per_page=5&type=user
{
  "total_count": 219,
  "incomplete_results": false,
  "items": [
    {
      "login": "llSourcell",
      ...
    },
    {
      "login": "michaelliao",
      ...
    },
    {
      "login": "karpathy",
      ...
    },
    {
      "login": "kennethreitz",
      ...
    },
    {
      "login": "buckyroberts",
      ...
    }
  ]
}
```
