# API Reference 

## Overview

Use the APIs to {access | customize | program} the {features | functionality}.

### Base URL

The Plone site with plonerestapi itself is the URL endpoint.


### Authorization

Authentication and authorization is required for certain content. Supported authentication methods are [Basic Authentication & JWT Authentication](https://plonerestapi.readthedocs.io/en/latest/usage/authentication.html).


### Pagination

Due to the potentially very large result sets from API calls, responses from folders, collections, or search results endpoints are returned as shorter pages. See the [Plone REST API Docs on Batching to understand better](https://plonerestapi.readthedocs.io/en/latest/usage/batching.html).

### Endpoints

Endpoints are [based on Content Type (Document, Image, FIle, Link, Collection).](https://plonerestapi.readthedocs.io/en/latest/endpoints/content-types.html#plone-folder). Sinar uses dexterity content types in which documentation are to be added. 
```