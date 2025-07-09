# Contexto

Criar paginação para filtrar o número de dados que virá do backend

Link da estória: https://github.com/users/leandrokuranaga/projects/5/views/1?pane=issue&itemId=113518919&issue=leandrokuranaga%7Cfiap-back%7C61

# Repositório

https://github.com/leandrokuranaga/fiap-back

# Implementação

## Criar uma abstração de paginação na camada de domínio na pasta common

### PagedResult.cs

```csharp
namespace Fiap.Domain.Common
{
    public class PagedResult<T>
    {
        public int PageNumber { get; set; }
        public int PageSize { get; set; }
        public int TotalItems { get; set; }
        public int TotalPages { get; set; }
        public ICollection<T>? Items { get; set; }
        public bool HasPreviousPage => PageNumber > 1;
        public bool HasNextPage => PageNumber < TotalPages;

        public PagedResult(int pageNumber, int pageSize)
        {
            PageNumber = pageNumber;
            PageSize = pageSize;
        }

        public PagedResult(ICollection<T>? items, int totalItems, int pageNumber, int pageSize)
        {
            PageNumber = pageNumber;
            PageSize = pageSize;
            TotalItems = totalItems;
            TotalPages = (int)Math.Ceiling(totalItems / (double)pageSize);
            Items = items;
        }
    }
}
```

### PagedRequest.cs

```csharp
namespace Fiap.Domain.Common
{
    public class PagedRequest
    {
        public int PageNumber { get; set; } = 1;
        public int PageSize { get; set; } = 10;

        public PagedRequest()
        {
        }

        public PagedRequest(int pageNumber, int pageSize)
        {
            PageNumber = pageNumber > 0 ? pageNumber : 1;
            PageSize = pageSize > 0 ? Math.Min(pageSize, 100) : 10; // Limita máximo de 100 itens por página
        }
    }
}
```

## Criar Extension Method para facilitar a paginação

### QueryableExtensions.cs

```csharp
using Microsoft.EntityFrameworkCore;
using Fiap.Domain.Common;

namespace Fiap.Infra.Data.Extensions
{
    public static class QueryableExtensions
    {
        public static async Task<PagedResult<T>> PaginateAsync<T>(
            this IQueryable<T> query, 
            int pageNumber, 
            int pageSize, 
            CancellationToken cancellationToken = default)
        {
            pageNumber = pageNumber > 0 ? pageNumber : 1;
            pageSize = pageSize > 0 ? Math.Min(pageSize, 100) : 10;

            var totalItems = await query.CountAsync(cancellationToken);
            
            var items = await query
                .Skip((pageNumber - 1) * pageSize)
                .Take(pageSize)
                .ToListAsync(cancellationToken);

            return new PagedResult<T>(items, totalItems, pageNumber, pageSize);
        }
    }
}
```

## Implementação nos Repositórios

### IUserRepository.cs - Interface

```csharp
public interface IUserRepository : IRepository<User>
{
    Task<PagedResult<User>> GetPagedAsync(int pageNumber, int pageSize, string? name = null, string? email = null);
    // outros métodos...
}
```

### UserRepository.cs - Implementação

```csharp
using Fiap.Domain.Common;
using Fiap.Infra.Data.Extensions;

public class UserRepository : Repository<User>, IUserRepository
{
    public UserRepository(ApplicationDbContext context) : base(context)
    {
    }

    public async Task<PagedResult<User>> GetPagedAsync(int pageNumber, int pageSize, string? name = null, string? email = null)
    {
        var query = dbSet.AsNoTracking();

        if (!string.IsNullOrEmpty(name))
            query = query.Where(u => u.Name.ToLower().Contains(name.ToLower()));

        if (!string.IsNullOrEmpty(email))
            query = query.Where(u => u.Email.ToLower().Contains(email.ToLower()));

        return await query.PaginateAsync(pageNumber, pageSize);
    }
}
```

### GameRepository.cs - Exemplo para Games

```csharp
public class GameRepository : Repository<Game>, IGameRepository
{
    public GameRepository(ApplicationDbContext context) : base(context)
    {
    }

    public async Task<PagedResult<Game>> GetPagedAsync(int pageNumber, int pageSize, string? title = null, string? category = null)
    {
        var query = dbSet.AsNoTracking();

        if (!string.IsNullOrEmpty(title))
            query = query.Where(g => g.Title.ToLower().Contains(title.ToLower()));

        if (!string.IsNullOrEmpty(category))
            query = query.Where(g => g.Category.ToLower().Contains(category.ToLower()));

        return await query.PaginateAsync(pageNumber, pageSize);
    }
}
```

## Implementação na Camada de Application

### UserService.cs

```csharp
public class UsersService(INotification notification, IUserRepository userRepository, IUnitOfWork unitOfWork, ICacheService cache, ILogger<UsersService> logger) : BaseService(notification), IUsersService
{
    public Task<PagedResult<UserResponse>> GetPagedAsync(int pageNumber, int pageSize, string? name = null, string? email = null) => ExecuteAsync(async () =>
    {
        var pagedUsers = await userRepository.GetPagedAsync(pageNumber, pageSize, name, email);
        
        var userResponses = pagedUsers.Items?
            .Select(user => (UserResponse)user)
            .ToList();

        return new PagedResult<UserResponse>(userResponses, pagedUsers.TotalItems, pagedUsers.PageNumber, pagedUsers.PageSize);
    });

    // Manter o método GetAllAsync para casos que não precisam de paginação
    public Task<List<UserResponse>> GetAllAsync() => ExecuteAsync(async () =>
    {
        var cachedUsers = await cache.GetOrSetAsync(EnumCacheTags.AllUsers, async () =>
        {
            logger.LogInformation("Cache miss for all users. Fetching from database.");
            var users = await userRepository.GetAllAsync();
            return users;
        });
        
        var allUsers = cachedUsers
            .Select(user => (UserResponse)user)
            .ToList();
            
        return allUsers;
    });
}
```

## Implementação na Controller

### UsersController.cs

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController(IUsersService usersService) : ControllerBase
{
    [HttpGet("paged")]
    public async Task<ActionResult<PagedResult<UserResponse>>> GetPagedUsers(
        [FromQuery] int pageNumber = 1,
        [FromQuery] int pageSize = 10,
        [FromQuery] string? name = null,
        [FromQuery] string? email = null)
    {
        var result = await _usersService.GetPagedAsync(pageNumber, pageSize, name, email);

        return Ok(result);
    }

    [HttpGet]
    public async Task<ActionResult<List<UserResponse>>> GetAllUsers()
    {
        var result = await _usersService.GetAllAsync();

        return Ok(result);
    }
}
```

## Request/Response Models

### GetPagedUsersRequest.cs

```csharp
namespace Fiap.Application.DTOs.Requests
{
    public class GetPagedUsersRequest : PagedRequest
    {
        public string? Name { get; set; }
        public string? Email { get; set; }

        public GetPagedUsersRequest(int pageNumber = 1, int pageSize = 10) : base(pageNumber, pageSize)
        {
        }
    }
}
```

## Validações

### PagedRequestValidator.cs

```csharp
using FluentValidation;

namespace Fiap.Application.Validators
{
    public class PagedRequestValidator : AbstractValidator<PagedRequest>
    {
        public PagedRequestValidator()
        {
            RuleFor(x => x.PageNumber)
                .GreaterThan(0)
                .WithMessage("Page number must be greater than 0");

            RuleFor(x => x.PageSize)
                .GreaterThan(0)
                .WithMessage("Page size must be greater than 0")
                .LessThanOrEqualTo(100)
                .WithMessage("Page size cannot exceed 100");
        }
    }
}
```

## Exemplo de uso com Cache

### CacheService integrado com paginação

```csharp
public Task<PagedResult<UserResponse>> GetPagedAsync(int pageNumber, int pageSize, string? name = null, string? email = null) => ExecuteAsync(async () =>
{
    // Criar chave de cache baseada nos parâmetros
    var cacheKey = $"{EnumCacheTags.UsersPrefix}Paged:{pageNumber}:{pageSize}:{name ?? "null"}:{email ?? "null"}";
    
    var cachedResult = await cache.GetOrSetAsync(cacheKey, async () =>
    {
        logger.LogInformation("Cache miss for paged users. Fetching from database.");
        return await userRepository.GetPagedAsync(pageNumber, pageSize, name, email);
    });
    
    var userResponses = cachedResult.Items?
        .Select(user => (UserResponse)user)
        .ToList();

    return new PagedResult<UserResponse>(userResponses, cachedResult.TotalItems, cachedResult.PageNumber, cachedResult.PageSize);
});
```

# Sugestão de quebra

1. Criar abstração no repositório (PagedResult, PagedRequest, Extensions)
2. Criar método específico para cada repositório que precisa de um GetPaged
3. Substituir na camada de application os métodos específicos do repo paginado
4. Validar testes unitários e correção
5. Documentar o swagger