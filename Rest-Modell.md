Rest Modell basierend auf erarbeiteten Anforderungen und Funktionalitäten


## `/search`
<table>
  <tr>
    <td>Path</td>
    <th>/search?query={query}</th>
  </tr>
  <tr>
    <td>Method</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Query parameters</td>
    <td>query : string</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>Array of components</td>
  </tr>
  <tr>
    <td>Response codes</td>
    <td>200, 400, 404, 500</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Search the db for components by search term</td>
  </tr>
</table>

## `/workflow`
<table>
  <tr>
    <td>Path</td>
    <th>/workflows/{id}</th>
  </tr>
  <tr>
    <td>Method</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>Workflow</td>
  </tr>
  <tr>
    <td>Response codes</td>
    <td>200, 404, 500</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Get a shared workflow by id</td>
  </tr>
</table>

<table>
  <tr>
    <td>Path</td>
    <th>/workflows/{id}</th>
  </tr>
  <tr>
    <td>Method</td>
    <td>POST</td>
  </tr>
  <tr>
    <td>Body</td>
    <td>Workflow to share</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>Shared workflow with id/url</td>
  </tr>
  <tr>
    <td>Response codes</td>
    <td>201, 400, 500</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Save a workflow so it can be shared</td>
  </tr>
</table>

## `/categories`
<table>
  <tr>
    <td>Path</td>
    <th>/categories?type={type}</th>
  </tr>
  <tr>
    <td>Method</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>Array of categories</td>
  </tr>
  <tr>
    <td>Response codes</td>
    <td>200, 404, 500</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Get all available categories. Use type query to display categories where their components match the requested type.</td>
  </tr>
</table>

<table>
  <tr>
    <td>Path</td>
    <th>/categories/{id}?compatible={compatible}</th>
  </tr>
  <tr>
    <td>Method</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Query parameters</td>
    <td>compatible (optional): boolean</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>A Category with it's components</td>
  </tr>
  <tr>
    <td>Response codes</td>
    <td>200, 404, 500</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Get a category (and its components) by id. Get only compatible ones/not compatibles ones with the optional query param</td>
  </tr>
</table>

## `/components`
<table>
  <tr>
    <td>Path</td>
    <th>/components/{id}</th>
  </tr>
  <tr>
    <td>Method</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>A component</td>
  </tr>
  <tr>
    <td>Response codes</td>
    <td>200, 404, 500</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Get a single component by id</td>
  </tr>
</table>

<table>
  <tr>
    <td>Path</td>
    <th>/components?ids={ids}</th>
  </tr>
  <tr>
    <td>Method</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Query parameters</td>
    <td>ids : string</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>Array of components</td>
  </tr>
  <tr>
    <td>Response codes</td>
    <td>200, 400, 404, 500</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Get multiple components by their ids</td>
  </tr>
</table>
