## API Endpoints

### System Endpoints
- `GET /api/system/status` - Check system initialization status
- `POST /api/system/initialize` - Initialize system tables
- `POST /api/system/test-root-connection` - Test root database connection
- `POST /api/system/create-database` - Create system database
- `POST /api/system/create-user` - Create system user
- `POST /api/system/finalize-setup` - Complete setup process

### Authentication
- `POST /api/login` - User authentication
- `POST /api/logout` - End user session
- `GET /api/session/validate` - Validate current session

### Database Management
- `GET /api/databases` - List all databases
- `POST /api/databases` - Create new database
- `GET /api/databases/:db/tables` - List tables in database
- `POST /api/databases/:db/tables` - Create new table
- `DELETE /api/databases/:db/tables/:table` - Delete table

### Data Operations
- `GET /api/databases/:db/tables/:table/data` - Get table data
- `POST /api/databases/:db/tables/:table/row` - Insert row
- `PUT /api/databases/:db/tables/:table/row` - Update row
- `DELETE /api/databases/:db/tables/:table/row` - Delete row
- `PUT /api/databases/:db/tables/:table/cell` - Update single cell

### Query Operations
- `POST /api/query` - Execute SQL query
- `GET /api/query-history` - Get query history
- `POST /api/query-history` - Save query to history

### User Management
- `GET /api/users` - List MySQL users
- `GET /api/users/:user/:host/privileges` - Get user privileges
- `POST /api/users/:user/:host/privileges` - Update global privileges
- `POST /api/users/:user/:host/database-privileges` - Update database privileges

### Server Information
- `GET /api/status` - Get server status and statistics