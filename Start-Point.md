# jsMyAdmin

jsMyAdmin is a modern, web-based MySQL administration tool built with Vue 3, TypeScript, and Node.js. It provides an intuitive interface for managing MySQL databases, similar to phpMyAdmin but with a more modern approach.

## Features

- 🔐 **Secure Authentication**: Session-based authentication with encrypted password storage
- 🗄️ **Database Management**: Create, modify, and delete databases
- 📊 **Table Management**: Full CRUD operations on tables and their structures
- 📝 **SQL Editor**: Execute custom SQL queries with syntax highlighting
- 👥 **User Management**: Manage MySQL users and their privileges
- 📈 **Server Status**: Monitor server performance and statistics
- 🔍 **Query History**: Track and review previously executed queries
- 🎨 **Modern UI**: Responsive design with dark/light theme support
- 🚀 **Fast Performance**: Optimized for speed with connection pooling
- 🔒 **HTTPS Support**: Built-in SSL/TLS support with flexible deployment options
- 🌐 **Multi-language**: Support for multiple languages (English, Portuguese)

## Tech Stack

- **Frontend**: Vue 3, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend**: Node.js, Express, MySQL2
- **Database**: MySQL 5.7+ / MariaDB 10.3+
- **Security**: Encrypted sessions, SQL injection protection, HTTPS support

## Screenshots

![Dashboard](gh-images/dashboard.png)
*Modern dashboard with database overview*

![Table Management](gh-images/tables.png)
*Intuitive table management interface*

![Records View](gh-images/records.png)
*Efficient data browsing and editing*

## Prerequisites

- Node.js 16+ 
- MySQL 5.7+ or MariaDB 10.3+
- A MySQL user with administrative privileges for initial setup
- SSL certificates (optional, for HTTPS)

### Project Structure

```
jsMyAdmin/
├── src/                    # Frontend source code
│   ├── components/         # Vue components
│   ├── pages/             # Page components
│   ├── services/          # API services
│   ├── context/           # React-style context providers
│   ├── hooks/             # Custom Vue hooks
│   └── locales/           # i18n translations
├── server/                # Backend source code
│   └── index.cjs          # Express server
├── dist/                  # Built frontend (auto-generated)
├── public/                # Static assets
├── docs/                  # Documentation
└── gh-images/            # Screenshots for README
```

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

## Security Features

- **Session-based Authentication**: Secure session management with encrypted passwords
- **SQL Injection Protection**: Parameterized queries throughout
- **CSRF Protection**: Proper header validation
- **Connection Pooling**: Prevents connection exhaustion attacks
- **Input Sanitization**: All user inputs are properly sanitized
- **HTTPS Support**: Built-in SSL/TLS support
- **Secure Headers**: Security headers in production configuration
- **File Permissions**: Proper file system permissions in deployment

### Performance Optimization

- Enable HTTP/2 in reverse proxy configuration
- Use connection pooling (already implemented)
- Enable gzip compression in proxy
- Set up proper caching headers for static assets
- Monitor memory usage and optimize queries

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow TypeScript best practices
- Maintain consistent code formatting
- Write meaningful commit messages
- Update documentation when needed
- Test changes thoroughly

## Documentation

- [HTTPS Setup Guide](HTTPS_SETUP.md) - Detailed HTTPS configuration
- [Production Setup](production-setup.md) - Complete production deployment guide
- [AI Rules](AI_RULES.md) - Development guidelines and best practices

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/tamadeu/jsMyAdmin/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/tamadeu/jsMyAdmin/discussions)
- 📧 **Email**: For security issues, contact directly

## Changelog

### Latest Updates
- ✅ Fixed system status endpoint for proper device detection
- ✅ Added comprehensive HTTPS support (built-in and proxy)
- ✅ Implemented flexible API URL detection
- ✅ Enhanced security with proper SSL configuration
- ✅ Added production deployment guides
- ✅ Improved error handling and debugging

---

**jsMyAdmin** - Making MySQL administration modern, secure, and enjoyable! 🚀

Disclaimer from the author
I hold phpMyAdmin in high regard and rely on it in every MySQL project I undertake. It is, without question, an outstanding database client and will likely remain a benchmark for a long time.

jsMyAdmin is my initiative to explore a different approach while striving to build something equally valuable. Perhaps, in the future, it may evolve to the point where comparisons with phpMyAdmin become relevant. At this stage, however, the objective is not to compare, but to focus on improving jsMyAdmin and allowing it to develop its own identity.