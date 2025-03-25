### 각 서비스 엔드포인트

| 서비스 이름     | 엔드포인트 |
|-----------------|------------|
| User Service    |  `/api/users/**`, `/api/users/signup`, `/api/users/getuser`, `/api/users/roles/{userId}`, `/api/users/search`, `/api/users/getusers`,  `/api/delivery-users/**`, `/api/delivery-users/assign`, `/api/delivery-users/init-dummy-data`,  `/api/delivery-users/add`,  `/api/delivery-users/admin/serarch`|
| Company Service | `/companies`, `/companies/{id}`, `/companies/hub/{hubId}/{companyId}`, `/companies/hub/{hubId}`, `/products`, `/products/{id}`, `/products/hub/{hubId}` |
| Hub Service     | `/hubs`,`/hubs/{id}` ,`/hubs/companies/{id}` ,`/hubs/products/{id}` ,`/hub-routes` ,`/hub-routes/{id}` ,`/hub-routes/cache` |
| Auth Service    | `/api/auth/signin` |
| Order Service    | `/api/orders/**`, `/api/orders/{orderId}`, `api/orders/search`, `api/orders/search/reset` |
| Delivery Service  | `/api/deliveries`, `/api/deliveries/search`, `/api/deliveries/{deliveryId}`, `/api/delivery-routes`, `/api/delivery-routes/{deliveryRouteId}`,  |
| Message Service | `/api/slack/**`, `/api/slack/messages`, `/api/slack/messages/delivery-route`, `/api/slack/messages/search`, `/api/slack/messages/{messageId}` |