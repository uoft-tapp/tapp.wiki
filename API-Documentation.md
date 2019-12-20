Design Choices


| File               | Comments                                                                                                                                                                                                               |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `config/routes.rb` | `POST "create"` for the path `api/v1/admin/assignments/offers` intentional. Since the API deviates from the conventional Rails CRUD verbs, we need to explicitly define that we want a `create` route. This is accomplished using a string rather than a symbol.   |