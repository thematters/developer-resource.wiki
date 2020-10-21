In the traditional [client-server model](https://en.wikipedia.org/wiki/Client%E2%80%93server_model), client's request hits server for data retrieving and modifying. Under this framework, modern architecture has many additional roles like gateway, proxy, and cache server. Matters [does the same](https://github.com/thematters/developer-resource#architecture), for high performance and availability. 

## Public & Private Query
To increase the API cache hit rate, we break GraphQL queries into public and private. The public query acts as an anonymous user to retrieve public data while the private query for user-related private data. More technically, only private queries are [cookies-included](https://github.com/thematters/matters-web/blob/v3.16.0/src/common/utils/withApollo.ts#L110).

Take the homepage as an example, the user & data flow will be:

<img src="/thematters/developer-resource/wiki/images/data-flow.png" width="70%" />

1) Open [matters.news](https://matters.news);
2) SSR (server-side rendering) server fires [a public query](https://github.com/thematters/matters-web/blob/v3.16.0/src/views/Home/Feed/index.tsx#L101-L112) for the main feed, which includes fields like `Article.title`;
3) Client fires [a private query](https://github.com/thematters/matters-web/blob/v3.16.0/src/components/Root/index.tsx#L78-L105) for viewer info, which determines whether more private fetch should be fired or not;
4) Client fires [a private query](https://github.com/thematters/matters-web/blob/v3.16.0/src/views/Home/Feed/index.tsx#L120-L146) if the viewer is a logged-in user, which includes fields like `Article.subscribed`;

**Note:** protected routes are [login required and SSR skipped](https://github.com/thematters/matters-web/blob/v3.16.0/src/components/Protected/index.tsx) (above step 2).

## CSR & SSR

## API & Caching

### Cookies

#### Token

#### User Grouping