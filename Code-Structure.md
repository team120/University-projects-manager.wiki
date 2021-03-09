## src modules
### api
No business logic should be placed here

Just invokes functions from services layer and handles endpoint logic

### services
Coordinates utils function execution

### utils 
Implements business logic

Functions here may involve data access or not

### middlewares 
Generic functions that are usually required in most requests

Quite related to api layer
