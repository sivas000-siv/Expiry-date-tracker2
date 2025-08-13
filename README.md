# Expiry Date Tracker Web Application

A comprehensive full-stack web application for tracking items with expiry dates, built with Spring Boot backend and React frontend.

## Features

### Backend (Spring Boot)
- **REST API** with comprehensive endpoints for item management
- **Spring Data JPA** with H2 in-memory database
- **Item Management**: Add, view, update, delete items
- **Expiry Tracking**: Get items expiring within specific timeframes
- **Category Management**: Organize items by categories
- **Recipe Integration**: Get recipe suggestions from external API
- **Comprehensive Unit Tests** with JUnit and Spring Boot Test
- **API Documentation** with Swagger/OpenAPI

### Frontend (React)
- **Modern React** with functional components and hooks
- **Bootstrap UI** for responsive design
- **Item Management Forms** for adding and editing items
- **Category-based Item Display** with search functionality
- **Expiry Notifications** with visual indicators
- **Recipe Suggestions** for expiring items
- **Real-time Updates** with API integration

### Key Functionalities
- ✅ Add items with name, expiry date, and category
- ✅ View items grouped by category
- ✅ Mark items as used
- ✅ Track items expiring within next 3 days (or custom timeframe)
- ✅ Get recipe suggestions for expiring items
- ✅ Search and filter items
- ✅ Delete expired or unwanted items
- ✅ Responsive mobile-friendly design

## Project Structure

```
├── backend/                    # Spring Boot application
│   ├── src/main/java/com/vibetracker/expiry/
│   │   ├── entity/            # JPA entities
│   │   ├── repository/        # Spring Data repositories
│   │   ├── service/           # Business logic
│   │   ├── controller/        # REST controllers
│   │   ├── dto/              # Data Transfer Objects
│   │   └── config/           # Configuration classes
│   ├── src/main/resources/
│   │   ├── application.properties
│   │   └── data.sql          # Sample data
│   └── src/test/             # Unit tests
├── frontend/                  # React application
│   ├── public/
│   ├── src/
│   │   ├── components/       # React components
│   │   ├── services/         # API service layer
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
└── README.md
```

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js 16 or higher
- Maven 3.6 or higher

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```

3. The backend will start on `http://localhost:8080`

4. Access API documentation at: `http://localhost:8080/swagger-ui.html`

5. Access H2 database console at: `http://localhost:8080/h2-console`
   - JDBC URL: `jdbc:h2:mem:testdb`
   - Username: `sa`
   - Password: `password`

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the React development server:
   ```bash
   npm start
   ```

4. The frontend will start on `http://localhost:3000`

### Running Tests

#### Backend Tests
```bash
cd backend
mvn test
```

#### Frontend Tests
```bash
cd frontend
npm test
```

## API Endpoints

### Item Management
- `GET /api/items` - Get all items
- `POST /api/items` - Add new item
- `GET /api/items/{id}` - Get item by ID
- `PUT /api/items/{id}` - Update item
- `DELETE /api/items/{id}` - Delete item
- `PATCH /api/items/{id}/mark-used` - Mark item as used

### Category & Search
- `GET /api/items/category/{category}` - Get items by category
- `GET /api/items/grouped` - Get items grouped by category
- `GET /api/items/categories` - Get all categories
- `GET /api/items/search?name={name}` - Search items by name

### Expiry Tracking
- `GET /api/items/expiring-soon` - Get items expiring within 3 days
- `GET /api/items/expiring-within/{days}` - Get items expiring within N days
- `GET /api/items/expired` - Get expired items

### Recipe Suggestions
- `GET /api/recipes/by-ingredient/{ingredient}` - Get recipes by ingredient

## Configuration

### Database Configuration
The application uses H2 in-memory database by default. To use a persistent database, update `application.properties`:

```properties
# For MySQL
spring.datasource.url=jdbc:mysql://localhost:3306/expiry_tracker
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
```

### External API Configuration
To use Spoonacular API for real recipe suggestions:

1. Get API key from [Spoonacular](https://spoonacular.com/food-api)
2. Update `application.properties`:
   ```properties
   spoonacular.api.key=your_actual_api_key
   ```

## Sample Data

The application comes with sample data including:
- Various food items across different categories
- Items with different expiry dates for testing
- Common categories like Dairy, Meat, Fruits, Vegetables, etc.

## Technologies Used

### Backend
- **Spring Boot 3.2.0** - Framework
- **Spring Data JPA** - Database abstraction
- **Spring Web** - REST API
- **H2 Database** - In-memory database
- **Spring WebFlux** - HTTP client for external APIs
- **JUnit 5** - Testing framework
- **Swagger/OpenAPI** - API documentation
- **Maven** - Build tool

### Frontend
- **React 18** - Frontend framework
- **React Router** - Navigation
- **Bootstrap 5** - UI framework
- **Axios** - HTTP client
- **date-fns** - Date manipulation
- **React Testing Library** - Testing

## Development Notes

### Code Quality
- Comprehensive unit tests with >80% coverage
- Proper error handling and validation
- RESTful API design
- Responsive UI design
- Clean code structure with separation of concerns

### Security Considerations
- Input validation on both frontend and backend
- CORS configuration for cross-origin requests
- SQL injection prevention with JPA

### Performance
- Efficient database queries with JPA
- Component-based React architecture
- Optimized API calls with proper loading states

## Future Enhancements

- [ ] User authentication and authorization
- [ ] Email notifications for expiring items
- [ ] Barcode scanning for easy item addition
- [ ] Mobile app development
- [ ] Advanced analytics and reporting
- [ ] Integration with grocery store APIs
- [ ] Recipe planning and meal suggestions

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support or questions, please create an issue in the repository.
