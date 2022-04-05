# Saving Useful Search Results
Your code currently finds a given number of GitHub users that match the search criteria. Now, let’s focus on turning the search results into a usable format that you could potentially pass to another program or give to a human.

Instead of returning the entire GitHub Search API JSON response, let’s only save:
* The search result order
* Username
* GitHub URL

There are many different ways to save this information. This tutorial will use a [pandas DataFrame](https://pandas.pydata.org/docs/). Pandas is a widely used Python tool for large datasets, so it will work well even if you searched for 1000 results.

Pandas was already installed during the initial setup, so let’s go ahead and import it.

```python
import pandas as pd
```

Use the `DataFrameFromDict` utility as described [here](https://karllorey.medium.com/keeping-pandas-dataframes-clean-when-importing-json-348d3439ed67) to remove unneeded columns from the GitHub Search API JSON response.

```python
class DataFrameFromDict:
    '''
    A very helpful utility to clean up unwanted columns from pandas DataFrames.
    Temporarily imports data frame columns and deletes them afterwards.

    Usage:
        with DataFrameFromDict(JSON_TO_NORMALIZE) as df:
            df['key1'] = df['thing-to-keep-from-json']
            df['key2'] = df['another-thing-to-keep-from-json']

        after exiting Context Manager (with/as):
        df is only the remapped 'key1' & 'key2' columns from original DataFrame

    From: https://karllorey.medium.com/keeping-pandas-dataframes-clean-when-importing-json-348d3439ed67
    '''
    def __init__(self, data):
        self.df = pd.json_normalize(data)
        self.columns = list(self.df.columns.values)

    def __enter__(self):
        return self.df

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.df.drop([c for c in self.columns], axis=1, inplace=True)
```

Update the `UserSearcher.search` method to save the data from each results page into a single pandas DataFrame. The `concat` method will preserve the GitHub API best match result order.

```python
def search(self, num_results: int) -> pd.DataFrame:
    '''
    Search for all GitHub Users matching specified criteria.

    Keyword Arguments:
        num_results    - total search results to return

    Returns:
        search_results - pandas DataFrame of User info in the format:
                         [{"username": str, "github_url": str}]

    If num_results is greater than 100, GitHub requires multiple calls
    to the API to get all results. This function will make all calls and
    return all search results.
    '''
    # GitHub Search API limits to 100 results per page
    max_results = 100
    num_pages = self._get_pages(num_results, max_results)
    # placeholder for response
    search_results = pd.DataFrame({'username': pd.Series(dtype='str'),
                                   'github_url': pd.Series(dtype='str')})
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
        records = json.loads(resp.text)

        # read the GitHub response, grab only what we need
        with DataFrameFromDict(records['items']) as df:
            df['username'] = df['login']
            df['github_url'] = df['html_url']

        # how many results should be grabbed from the last page?
        if i + 1 == num_pages:
            final_res = num_results % max_results or max_results
            df = df.iloc[0:final_res, :]

        # add the new info to the final search_results DataFrame
        # by using concat with ignore_index, each page should
        # be added in the correct order to maintain GitHub's best match
        search_results = pd.concat([search_results, df],
                                   ignore_index=True,
                                   copy=False)
    return search_results
```

Call our updated method using a small search size to validate:

```python
if __name__ == '__main__':
    searcher = UserSearcher(
        min_followers=1000, min_repos=10, language='python')
    users = searcher.search(10)
    print(users)
```

Expected Output:
```
https://api.github.com/search/users?q=followers:%3E=1000+repos:%3E=10+language:python&page=1&per_page=10&type=user
        username                        github_url
0     llSourcell     https://github.com/llSourcell
1    michaelliao    https://github.com/michaelliao
2       karpathy       https://github.com/karpathy
3   kennethreitz   https://github.com/kennethreitz
4   buckyroberts   https://github.com/buckyroberts
5             ry             https://github.com/ry
6         geohot         https://github.com/geohot
7   taylorotwell   https://github.com/taylorotwell
8  rafaballerini  https://github.com/rafaballerini
9     MorvanZhou     https://github.com/MorvanZhou


[10 rows x 2 columns]
```
