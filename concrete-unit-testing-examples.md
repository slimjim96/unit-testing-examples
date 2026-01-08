# Concrete Unit Testing Examples (Non-TDD Pipeline)

This document provides concrete, minimal examples that align with the stated standards and expectations for unit testing across tSQLt/Flyway, .NET Core, and Node/React/Angular stacks.

## 1) tSQLt + Flyway (Tables, Views, Procedures, Functions)

### Example: Flyway migration (table + view + function + procedure)
```sql
-- V20250101_001__customer_schema.sql
CREATE TABLE dbo.Customer (
  CustomerId INT IDENTITY(1,1) PRIMARY KEY,
  Email NVARCHAR(256) NOT NULL,
  IsActive BIT NOT NULL DEFAULT(1)
);

CREATE VIEW dbo.v_active_customer AS
SELECT CustomerId, Email
FROM dbo.Customer
WHERE IsActive = 1;
GO

CREATE FUNCTION dbo.fn_customer_email(@CustomerId INT)
RETURNS NVARCHAR(256)
AS
BEGIN
  DECLARE @Email NVARCHAR(256);
  SELECT @Email = Email FROM dbo.Customer WHERE CustomerId = @CustomerId;
  RETURN @Email;
END;
GO

CREATE PROCEDURE dbo.usp_activate_customer
  @CustomerId INT
AS
BEGIN
  UPDATE dbo.Customer
  SET IsActive = 1
  WHERE CustomerId = @CustomerId;
END;
GO
```

### Example: tSQLt tests (isolation via FakeTable)
```sql
EXEC tSQLt.NewTestClass 'test_customer';
GO

CREATE PROCEDURE test_customer.[test_view_returns_only_active]
AS
BEGIN
  EXEC tSQLt.FakeTable @TableName = 'dbo.Customer';

  INSERT INTO dbo.Customer (CustomerId, Email, IsActive)
  VALUES (1, 'active@example.com', 1),
         (2, 'inactive@example.com', 0);

  SELECT CustomerId, Email INTO #Actual FROM dbo.v_active_customer;
  SELECT 1 AS CustomerId, 'active@example.com' AS Email INTO #Expected;

  EXEC tSQLt.AssertEqualsTable '#Expected', '#Actual';
END;
GO

CREATE PROCEDURE test_customer.[test_function_returns_email]
AS
BEGIN
  EXEC tSQLt.FakeTable @TableName = 'dbo.Customer';

  INSERT INTO dbo.Customer (CustomerId, Email, IsActive)
  VALUES (10, 'user10@example.com', 1);

  DECLARE @Actual NVARCHAR(256) = dbo.fn_customer_email(10);
  EXEC tSQLt.AssertEqualsString 'user10@example.com', @Actual;
END;
GO

CREATE PROCEDURE test_customer.[test_proc_activates_customer]
AS
BEGIN
  EXEC tSQLt.FakeTable @TableName = 'dbo.Customer';

  INSERT INTO dbo.Customer (CustomerId, Email, IsActive)
  VALUES (7, 'user7@example.com', 0);

  EXEC dbo.usp_activate_customer @CustomerId = 7;

  SELECT CustomerId, Email, IsActive INTO #Actual
  FROM dbo.Customer WHERE CustomerId = 7;

  SELECT 7 AS CustomerId, 'user7@example.com' AS Email, 1 AS IsActive
  INTO #Expected;

  EXEC tSQLt.AssertEqualsTable '#Expected', '#Actual';
END;
GO
```

**Unit vs integration distinction:** these tests isolate each DB object using `tSQLt.FakeTable` and avoid real tables or data dependencies. Integration tests would omit `FakeTable` and validate end-to-end migrations with real data.

---

## 2) .NET Core Web Services (unit vs integration)

### Example: service + controller (production code)
```csharp
// Services/CustomerService.cs
public class CustomerService
{
    private readonly ICustomerRepository _repo;

    public CustomerService(ICustomerRepository repo)
    {
        _repo = repo;
    }

    public async Task<CustomerDto> GetCustomerAsync(int id)
    {
        var customer = await _repo.GetByIdAsync(id);
        if (customer == null) throw new KeyNotFoundException();

        return new CustomerDto { Id = customer.Id, Email = customer.Email };
    }
}

// Controllers/CustomerController.cs
[ApiController]
[Route("api/customers")]
public class CustomerController : ControllerBase
{
    private readonly CustomerService _service;

    public CustomerController(CustomerService service)
    {
        _service = service;
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<CustomerDto>> GetCustomer(int id)
    {
        try
        {
            var dto = await _service.GetCustomerAsync(id);
            return Ok(dto);
        }
        catch (KeyNotFoundException)
        {
            return NotFound();
        }
    }
}
```

### Example: unit tests (mock repository)
```csharp
public class CustomerServiceTests
{
    [Fact]
    public async Task GetCustomerAsync_ReturnsDto_WhenFound()
    {
        var repo = new Mock<ICustomerRepository>();
        repo.Setup(r => r.GetByIdAsync(5))
            .ReturnsAsync(new Customer { Id = 5, Email = "user5@example.com" });

        var service = new CustomerService(repo.Object);

        var result = await service.GetCustomerAsync(5);

        Assert.Equal(5, result.Id);
        Assert.Equal("user5@example.com", result.Email);
    }

    [Fact]
    public async Task GetCustomerAsync_Throws_WhenMissing()
    {
        var repo = new Mock<ICustomerRepository>();
        repo.Setup(r => r.GetByIdAsync(99)).ReturnsAsync((Customer?)null);

        var service = new CustomerService(repo.Object);

        await Assert.ThrowsAsync<KeyNotFoundException>(() => service.GetCustomerAsync(99));
    }
}
```

### Example: integration test idea (real database)
```csharp
// Integration tests use a real database provider and test container.
// Arrange: spin up SQL Server container and apply migrations.
// Act: call CustomerService with real repository.
// Assert: validate actual rows in DB.
```

**Unit vs integration distinction:** unit tests mock repositories and external APIs, while integration tests use a real DB/provider and run migrations.

---

## 3) NodeJS + ExpressJS + React + Angular

### ExpressJS (backend) unit test
```js
// controllers/customerController.js
exports.getCustomer = async (req, res, service) => {
  const customer = await service.getById(req.params.id);
  if (!customer) return res.status(404).json({ message: 'Not found' });
  return res.json({ id: customer.id, email: customer.email });
};

// tests/customerController.test.js
const { getCustomer } = require('../controllers/customerController');

test('returns 404 when missing', async () => {
  const service = { getById: jest.fn().mockResolvedValue(null) };
  const res = { status: jest.fn().mockReturnThis(), json: jest.fn() };
  const req = { params: { id: 123 } };

  await getCustomer(req, res, service);

  expect(res.status).toHaveBeenCalledWith(404);
  expect(res.json).toHaveBeenCalledWith({ message: 'Not found' });
});
```

### React component unit test
```jsx
// CustomerEmail.jsx
export function CustomerEmail({ email }) {
  return <span data-testid="email">{email}</span>;
}

// CustomerEmail.test.jsx
import { render, screen } from '@testing-library/react';
import { CustomerEmail } from './CustomerEmail';

test('renders email text', () => {
  render(<CustomerEmail email="user@example.com" />);
  expect(screen.getByTestId('email')).toHaveTextContent('user@example.com');
});
```

### Angular service unit test
```ts
// customer.service.ts
@Injectable()
export class CustomerService {
  constructor(private http: HttpClient) {}

  getCustomer(id: number) {
    return this.http.get(`/api/customers/${id}`);
  }
}

// customer.service.spec.ts
it('calls API endpoint', () => {
  const http = TestBed.inject(HttpTestingController);
  const service = TestBed.inject(CustomerService);

  service.getCustomer(5).subscribe();

  const req = http.expectOne('/api/customers/5');
  expect(req.request.method).toBe('GET');
  req.flush({ id: 5, email: 'user5@example.com' });
});
```

**Unit vs integration distinction:** unit tests mock services or HTTP, while integration tests run Express with a real DB and validate frontend + backend flows in E2E tools.

---

## Standards Reinforcement (applied across all stacks)

- **Coverage**: minimum 80% and continuous improvement.
- **CI**: Jenkins runs tests and produces coverage reports for every build.
- **Developer discipline**: run tests locally and fix broken tests immediately.
- **Structure**: test files per class/module, isolated with mocks/stubs.
- **Manual tests**: separate, documented steps and results in the specified format.
