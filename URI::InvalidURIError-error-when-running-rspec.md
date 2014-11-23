If you get a large number of failures when running `script/test` that look something like:

```
URI::InvalidURIError: bad URI(is not URI?): http://ohanapi.herokuapp.com/api/locations/521d33a01974fcdb2b0026a9?api_token=<API_TOKEN>
```

It may mean that the environmental variable `<API_TOKEN>` is not configured properly. 

Check that you have `/config/application.yml` present in the project directory and that it is configured per the instructions at [https://github.com/codeforamerica/ohana-web-search/blob/master/INSTALL.md#configure-environment-variables](https://github.com/codeforamerica/ohana-web-search/blob/master/INSTALL.md#configure-environment-variables)