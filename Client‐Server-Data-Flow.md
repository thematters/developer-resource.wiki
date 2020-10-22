In the traditional [client-server model](https://en.wikipedia.org/wiki/Client%E2%80%93server_model), client's request hits server for data retrieving and modifying. Under this framework, modern architecture has many additional roles like gateway, proxy, and cache server. Matters [does the same](https://github.com/thematters/developer-resource#architecture), for high performance and availability. 

## Public & Private Query
To increase the API cache hit rate, we break GraphQL queries into public and private. The public query acts as an anonymous user to retrieve public data while the private query for user-related private data. More technically, only private queries are [cookies-included](https://github.com/thematters/matters-web/blob/v3.16.0/src/common/utils/withApollo.ts#L110).

Take the homepage as an example, the user & data flow will be:

<img src="/thematters/developer-resource/wiki/images/data-flow.png" width="70%" />

1) Open [matters.news](https://matters.news);
2) SSR (server-side rendering) server fires [a public query](https://github.com/thematters/matters-web/blob/v3.16.0/src/views/Home/Feed/index.tsx#L101-L112) for the main feed, which includes fields like `Article.title`;
3) Client fires [a private query](https://github.com/thematters/matters-web/blob/v3.16.0/src/components/Root/index.tsx#L78-L105) for viewer info, which determines whether more private fetch should be fired or not;
4) Client fires [a private query](https://github.com/thematters/matters-web/blob/v3.16.0/src/views/Home/Feed/index.tsx#L120-L146) if the viewer is a logged-in user, which includes fields like `Article.subscribed`;

**Note:** protected routes are [login required and SSR skipped](https://github.com/thematters/matters-web/blob/v3.16.0/src/components/Protected/index.tsx) (Step 2).


## Cookies
When the user tries to log in, the API server will [set cookies](https://github.com/thematters/matters-server/blob/eed54cf46a70fc88ebb2065f1f99e98ef5360300/src/common/utils/cookie.ts#L51-L56) with token and user group, they have slightly different:

* **Token** (`__token`) is used to identify the viewer and included by private queries, which is **HttpOnly on**.
* **User Group** (`__user_group`) is used to store the viewer's group and [injected into a custom HTTP header `x-user-group`](https://github.com/thematters/matters-web/blob/1f3b199f1ae3db66244927535e00114b3a4fbce8/src/common/utils/withApollo.ts#L130-L144), which is **HttpOnly off**, otherwise client won't be able to access it.


## Caching
We have two caching components: CDN (CloudFront) in front of the SSR server and Redis (ElasticCache) behind the API server.

### CDN
CDN will be hit when the user initially opens the website (Step 1 & 2), which caches the response from the SSR server based on `x-user-group` HTTP header. 

Let's say we split users into groups `A` and `B`, there will be 3 cache copies: one for `A`, one for `B`, and one for requests without `x-user-group`. 

<img src="/thematters/developer-resource/wiki/images/cdn-caching.png" width="70%" />

### Redis 
Since CDN only caches public queries from the SSR server and the vast amount of others are hit the API server directly, we have put a Redis to back it, which is managing by [an Apollo plugin](https://github.com/thematters/apollo-response-cache) we built.

There will be 4 cache copies. For public queries, it splits caches into three based on the [user group](https://github.com/thematters/matters-server/blob/eed54cf46a70fc88ebb2065f1f99e98ef5360300/src/routes/graphql.ts#L120), just like CDN does. For private queries (Step 4 & 5), based on [`viewer.id`](https://github.com/thematters/matters-server/blob/eed54cf46a70fc88ebb2065f1f99e98ef5360300/src/routes/graphql.ts#L119).

<img src="/thematters/developer-resource/wiki/images/redis-caching.png" width="70%" />
