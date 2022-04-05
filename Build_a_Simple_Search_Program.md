# Building a Simple Search Program
Now that you know how to search for users with GitHub’s API using Python, it’s time to write a program to run customizable search queries.

We want to search based on 3 criteria:
* The minimum number of followers a user has
* The minimum number of public repos a user has
* The programming language in a user’s public repos

Let’s change our code into a simple class with a parameter for each criteria:

```python
import requests
import urllib.parse


class UserSearcher:
    BASE_URL = 'https://api.github.com'
    GITHUB_HEADER = {
        'Accept': 'application/vnd.github.v3+json'
    }

    def __init__(self, min_followers: int = None, min_repos: int = None, language: str = None):
        '''
        If no search parameters are specified, will raise ValueError.

        Keyword Arguments:
            min_followers - user's minimum follower count (default: None)
            min_repos     - user's minimum number of repos (default: None)
            language      - programming language in user's repos (default: None)

        Attributes:
            _search_query - the query string used to search for users matching
                            the input criteria from Keyword Arguments
        '''
        # check for missing args
        if all(v is None for v in {min_followers, min_repos, language}):
            raise ValueError('Must specify at least one search parameter.')

        # Build a query string to search GitHub Users based on input
        # parameters. If any parameter is unspecified (left as None),
        # it will not be included in the search query.
        query = []
        if min_followers:
            query.append(f'followers:>={min_followers}')
        if min_repos:
            query.append(f'repos:>={min_repos}')
        if language:
            query.append(f'language:{language}')

        self._search_query = '+'.join(query)

    def search(self, num_results: int):
        '''
        Search for all GitHub Users matching specified criteria.

        Keyword Arguments:
            num_results    - total search results to return
        '''
        payload = {
            'q': self._search_query,
            'page': 1,
            'per_page': num_results,
            'type': 'user',
            # 'sort': 'followers',
            # 'order': 'desc'
        }

        # encoding the special characters in the query string (q)
        # causes requests to fail. urlencode lets us bypass
        payload_str = urllib.parse.urlencode(payload, safe=':+=')
        resp = requests.get(f'{UserSearcher.BASE_URL}/search/users',
                            headers=UserSearcher.GITHUB_HEADER,
                            params=payload_str)

        print(resp.url)
        print(resp.text)


if __name__ == '__main__':
    searcher = UserSearcher(
        min_followers=1000, min_repos=10, language='python')
    # get the first 5 search results
    searcher.search(5)
```

Now you can run different searches based on the input values when you create a `UserSearcher` object and call the `UserSearcher.search` method.

But what happens if you want to get a lot of results?

If you search for more than 100 results, the request will go through but the response will only contain 100 items. This is because the GitHub Search API is purposely limiting the maximum number of results returned. To get around this, use the **page** parameter to make one request per 100 results and add them together.

Change `UserSearcher.search` to iterate over each search result page in order to return the correct number of responses:

First, let’s import json to load the search results.

```python
import json
```

Next, let’s create a utility method to calculate how many pages are needed in order to get all requested search results.

```python
def _get_pages(self, num_results: int, max_results: int) -> int:
        '''
        Utility to figure out how many pages of max_results length
        need to be found in order to get the total num_results.

        Keyword Arguments:
            num_results - the total results to get across all pages
            max_results - the maximum results allowed per page

        Returns:
            num_pages - how many pages are required to view all results

        Examples:
            10 results  / 100 max results = 1 page
            100 results / 100 max results = 1 page
            150 results / 100 max results = 2 pages
            201 results / 100 max results = 3 pages
            200 results / 100 max results = 2 pages
        '''
        # the total number of pages should be (num_results / max_results).
        # +1 if there's a remainder.
        return (num_results // max_results) + (num_results % max_results > 0)
```

Now, let’s update search to use the utility method and iterate over each required page. Once you reach the last page, you should only grab the remaining results needed.

```python
    def search(self, num_results: int) -> [dict]:
        '''
        Search for all GitHub Users matching specified criteria.

        Keyword Arguments:
            num_results    - total search results to return

        Returns:
            search_results - list of each search response object per page

        If num_results is greater than 100, GitHub requires multiple calls
        to the API to get all results. This function will make all calls and
        return all search results.
        '''
        # GitHub Search API limits to 100 results per page
        max_results = 100
        num_pages = self._get_pages(num_results, max_results)

        # placeholder for response
        search_results = []

        for i in range(num_pages):
            payload = {
                'q': self._search_query,
                'page': i + 1,
                'per_page': min(num_results, max_results),
                'type': 'user'
            }

            # encoding the special characters in the query string (q)
            # causes requests to fail. urlencode lets us bypass
            payload_str = urllib.parse.urlencode(payload, safe=':+=')
            resp = requests.get(f'{UserSearcher.BASE_URL}/search/users',
                                headers=UserSearcher.GITHUB_HEADER,
                                params=payload_str)
            results = json.loads(resp.text)

            # how many results should be grabbed from the last page?
            if i + 1 == num_pages:
                final_res = num_results % max_results or max_results
                del results['items'][final_res:]

            search_results.append(results)

        return search_results
```

Done! Let’s test it by searching for 150 users.

```python
if __name__ == '__main__':
    searcher = UserSearcher(
        min_followers=1000, min_repos=10, language='python')
    # get the first 150 search results
    users = searcher.search(150)
    print(sum([len(i['items']) for i in users]))
```

Expected Output
```
150
```
