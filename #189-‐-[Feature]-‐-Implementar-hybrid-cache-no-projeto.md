# Contexto

Ganhar performance na aplicação para as consultas de banco

Link da estória: https://github.com/users/leandrokuranaga/projects/5/views/1?pane=issue&itemId=118604975&issue=leandrokuranaga%7Cfiap-back%7C189

---

# Repositório

https://github.com/leandrokuranaga/fiap-back

---

# Implementação

## Criar uma biblioteca de classe na **camada Infra** com o nome **Fiap.Infra.CacheService**

Criar as abstrações **CacheService.cs** e **ICacheService.cs**

### CacheService.cs

```csharp
using Microsoft.Extensions.Logging;
using StackExchange.Redis;
using System.Diagnostics.CodeAnalysis;
using System.Text.Json;

namespace Fiap.Infra.CacheService;

[ExcludeFromCodeCoverage]
public sealed class CacheService(HybridCache cache, IConnectionMultiplexer redis, ILogger<CacheService> logger) : ICacheService
{
    private static readonly HybridCacheEntryOptions CACHE_OPTIONS = new()
    {
        Expiration = TimeSpan.FromMinutes(30),
        LocalCacheExpiration = TimeSpan.FromMinutes(5)
    };

    public Task SetAsync(string cacheTag, object cacheValue)
    {
        logger.LogInformation("Creating cache\n\tTag: {0}", cacheTag);

        if (cacheTag is null || cacheValue is null)
        {
            logger.LogWarning("Cache not created {0} {1} cannot be null", nameof(cacheTag), nameof(cacheValue));
            return Task.CompletedTask;
        }

        var bytes = JsonSerializer.SerializeToUtf8Bytes(cacheValue);

        if (bytes is null)
        {
            logger.LogWarning("Cache not created {0} cannot be null", nameof(bytes));
            return Task.CompletedTask;
        }

        return cache.SetAsync(cacheTag, bytes, CACHE_OPTIONS);
    }

    public async Task RemoveAsync(string cacheTag)
    {
        if (cacheTag is null)
            return;

        var database = redis.GetDatabase();

        foreach (var endpoint in redis.GetEndPoints())
        {
            var server = redis.GetServer(endpoint);

            var keys = server.KeysAsync(pattern: $"{cacheTag}*");

            await foreach (var key in keys)
            {
                logger.LogInformation("Deleting key: {0}\n", key);

                var deletedStatus = await database.KeyDeleteAsync(key);

                if (deletedStatus)
                    logger.LogInformation("Deleted Key: {0}", key);
                else
                    logger.LogWarning("NOT Deleted Key: {0}", key);
            }
        }
    }

    public Task RemoveAsync(params string[] cacheTags)
    {
        var taskArray = cacheTags.Select(tag => RemoveAsync(tag));

        return Task.WhenAll(taskArray);
    }

    public async Task<TResponse?> GetAsync<TResponse>(string cacheTag)
    {
        if (cacheTag is null)
            return default;

        logger.LogInformation("Retrieving Cache\n\tTag: {0}\n", cacheTag);

        var bytesResponse = await cache.GetAsync(cacheTag);

        if (bytesResponse is null)
        {
            logger.LogInformation("Retrieving Cache\n\tTag: {0}\n\tSuccess: {1}\n", cacheTag, false);

            return default;
        }

        var response = await JsonSerializer.DeserializeAsync<TResponse>(new MemoryStream(bytesResponse));

        logger.LogInformation("Retrieving Cache\n\tTag: {0}\n\tSuccess: {1}\n", cacheTag, true);

        return response;
    }

    public async Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<TResponse?> fallbackFunc)
    {
        var cachedResponse = await GetAsync<TResponse>(cacheTag);

        if (cachedResponse is null)
        {
            var queryResponse = fallbackFunc();

            if (queryResponse is not null)
                await SetAsync(cacheTag, queryResponse);

            return queryResponse;
        }

        return cachedResponse;
    }

    public async Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<ValueTask<TResponse>> fallbackFuncAsync)
    {
        var cachedResponse = await GetAsync<TResponse>(cacheTag);

        if (cachedResponse is null)
        {
            var queryResponse = await fallbackFuncAsync();

            if (queryResponse is not null)
                await SetAsync(cacheTag, queryResponse);

            return queryResponse;
        }

        return cachedResponse;
    }

    public async Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<Task<TResponse>> fallbackFuncAsync)
    {
        var cachedResponse = await GetAsync<TResponse>(cacheTag);

        if (cachedResponse is null)
        {
            var queryResponse = await fallbackFuncAsync();

            if (queryResponse is not null)
                await SetAsync(cacheTag, queryResponse);

            return queryResponse;
        }

        return cachedResponse;
    }
}
```

### ICacheService.cs

```csharp
namespace Fiap.Infra.CacheService;

public interface ICacheService
{
    Task SetAsync(string cacheTag, object cacheValue);

    Task RemoveAsync(string cacheTag);

    Task RemoveAsync(params string[] cacheTags);

    Task<TResponse?> GetAsync<TResponse>(string cacheTag);

    Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<TResponse?> fallbackFunc);

    Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<ValueTask<TResponse>> fallbackFuncAsync);

    Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<Task<TResponse>> fallbackFunc);
}
```

## Criar **enums** na camada de **domain** dentro de **seedwork** com o nome **EnumCacheTag**

### EnumCacheTag.cs

```csharp
public static class EnumCacheTags
{
    public static string FiapPrefix => "Fiap:";

    // Users
    public static string UsersPrefix => $"{FiapPrefix}Users:";
    public static string AllUsers => $"{UsersPrefix}All";
    public static string UserId(int id) => $"{UsersPrefix}Id:{id}";

    // Games
    public static string GamesPrefix => $"{FiapPrefix}Games:";
    public static string AllGames => $"{GamesPrefix}All";
    public static string GameId(int id) => $"{GamesPrefix}Id:{id}";

    // Promotions
    public static string PromotionsPrefix => $"{FiapPrefix}Promotions:";
    public static string AllPromotions => $"{PromotionsPrefix}All";
    public static string PromotionId(int id) => $"{PromotionsPrefix}Id:{id}";
}
```

## Na camada de **application** deve usar o cache service

### UserService.cs - Exemplo de uso

```csharp
public class UsersService(INotification notification, IUserRepository userRepository, IUnitOfWork unitOfWork, ICacheService cache, ILogger<UsersService> logger) : BaseService(notification), IUsersService
{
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

    public Task<UserResponse> GetByIdAsync(int id) => ExecuteAsync(async () =>
    {
        var cacheKey = EnumCacheTags.UserId(id);
        
        var cachedUser = await cache.GetOrSetAsync(cacheKey, async () =>
        {
            logger.LogInformation("Cache miss for user {UserId}. Fetching from database.", id);
            var user = await userRepository.GetByIdAsync(id);
            return user;
        });

        if (cachedUser == null)
        {
            AddNotification("User not found");
            return null;
        }

        return (UserResponse)cachedUser;
    });

    public Task<UserResponse> CreateAsync(CreateUserRequest request) => ExecuteAsync(async () =>
    {
        // Lógica de criação...
        var user = await userRepository.CreateAsync(newUser);
        await unitOfWork.CommitAsync();

        // Invalidar cache
        await cache.RemoveAsync(EnumCacheTags.AllUsers);

        return (UserResponse)user;
    });

    public Task<UserResponse> UpdateAsync(int id, UpdateUserRequest request) => ExecuteAsync(async () =>
    {
        // Lógica de atualização...
        var user = await userRepository.UpdateAsync(existingUser);
        await unitOfWork.CommitAsync();

        // Invalidar cache
        await cache.RemoveAsync(EnumCacheTags.AllUsers);
        await cache.RemoveAsync(EnumCacheTags.UserId(id));

        return (UserResponse)user;
    });

    public Task DeleteAsync(int id) => ExecuteAsync(async () =>
    {
        // Lógica de exclusão...
        await userRepository.DeleteAsync(id);
        await unitOfWork.CommitAsync();

        // Invalidar cache
        await cache.RemoveAsync(EnumCacheTags.AllUsers);
        await cache.RemoveAsync(EnumCacheTags.UserId(id));
    });
}
```

## Para a injeção de dependência

Na camada **Fiap.Infra.CrossCutting.Ioc** na classe **NativeInjector.cs** criar as seguintes dependências:

```csharp
public static void AddRedisDatabase(this IServiceCollection services, IConfiguration configuration)
{
    var connectionString = configuration.GetConnectionString("Redis");
    
    services.AddStackExchangeRedisCache(options =>
    {
        options.Configuration = connectionString;
    });

    services.AddSingleton<IConnectionMultiplexer>(provider =>
    {
        return ConnectionMultiplexer.Connect(connectionString);
    });

    services.AddHybridCache();
    services.AddSingleton<ICacheService, CacheService>();
}
```

E adicionar na classe **Program.cs**:

```csharp
builder.Services.AddRedisDatabase(builder.Configuration);
```

## Sugestão de quebra de atividades

1. Criar abstração na camada de infra  
2. Criar as tags do cache  
3. Refatorar a application layer para todos os métodos  
4. Adicionar as dependências na DI  
5. Refatorar os testes unitários