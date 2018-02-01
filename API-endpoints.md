# List of API endpoints

## Public API endpoints

### /api/public-data/

- Authorization: Public
- HTTP Method: GET
- Returns: Data files that have been made publicly available by users.

### /api/public-data/sources-by-member/

- Authorization: Public
- HTTP Method: GET
- Returns: Which activities each member has joined.

### /api/public-data/members-by-source/

- Authorization: Public
- HTTP Method: GET
- Returns: Which members have joined each activity.

## OAuth2 Project Endpoints

These endpoints are only used by OAuth2 projects.

### /oauth2/token/

- Authorization: code + Client ID + Secret
- HTTP Method: POST
- Purpose: Creates a user-specific token and refresh token that can be used for ongoing authorization.
    - In an OAuth2 process, users are sent to `/direct-sharing/projects/oauth2/authorize/` with Client ID as a parameter. If they authorize, they are returned with a temporary code.
    - This endpoint exchanges this code for tokens, which can be used in other endpoints.
    - This endpoint is also used to exchange refresh tokens for new tokens, enabling ongoing authorization.

### /api/direct-sharing/project/exchange-member/

- Authorization: OAuth2-access-token
- HTTP Method: GET
- Returns: Data specific to this user, including Project Member ID and shared data files.