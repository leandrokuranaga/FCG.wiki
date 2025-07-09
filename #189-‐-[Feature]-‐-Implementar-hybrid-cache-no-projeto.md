# Contexto

Ganhar performance na aplicação para as consultas de banco

Link da estória: https://github.com/users/leandrokuranaga/projects/5/views/1?pane=issue&itemId=118604975&issue=leandrokuranaga%7Cfiap-back%7C189

------

# Repositório

https://github.com/leandrokuranaga/fiap-back

------

# Implementação

## Criar uma biblioteca de classe na **camada Infra** com o nome **Fiap.Infra.CacheService**

Criar as abstrações **CacheService.cs** e **ICacheService.cs**

**CacheService.cs**

`using Microsoft.Extensions.Logging;`
`using StackExchange.Redis;`
`using System.Diagnostics.CodeAnalysis;`
`using System.Text.Json;`

`namespace Fiap.Infra.CacheService;`

`[ExcludeFromCodeCoverage]`
`public sealed class CacheService(HybridCache cache, IcconectionMultiplexer redis, ILogger<CacheService> logger) : ICacheService`
`{`
    `public Task SetAsync(string cacheTag, object cacheValue)`
    `{`
        `_logger.LogInformation("Creating cache\n\tTag: {0}", cacheTag);`

        `if (cacheTag is null || cacheValue is null)`
        `{`
            `_logger.LogWarning("Cache not created {0} {1} cannot be null", nameof(cacheTag), nameof(cacheValue));`
            `return Task.CompletedTask;`
        `}`

        `var bytes = JsonSerializer.SerializeToUtf8Bytes(cacheValue);`

        `if (bytes is null)`
        `{`
            `_logger.LogWarning("Cache not created {0} cannot be null", nameof(bytes));`
            `return Task.CompletedTask;`
        `}`

        `return _cache.SetAsync(cacheTag, bytes, CACHE_OPTIONS);`
    `}`

    `public async Task RemoveAsync(string cacheTag)`
    `{`
        `if (cacheTag is null)`
            `return;`

        `var database = _redis.GetDatabase();`

        `foreach (var endpoint in _redis.GetEndPoints())`
        `{`
            `var server = _redis.GetServer(endpoint);`

            `var keys = server.KeysAsync(pattern: $"{cacheTag}*");`

            `await foreach (var key in keys)`
            `{`
                `_logger.LogInformation("Deleting key: {0}\n", key);`

                `var deletedStatus = await database.KeyDeleteAsync(key);`

                `if (deletedStatus)`
                    `_logger.LogInformation("Deleted Key: {0}", key);`
                `else`
                    `_logger.LogWarning("NOT Deleted Key: {0}", key);`
            `}`
        `}`
    `}`

    `public Task RemoveAsync(params string[] cacheTags)`
    `{`
        `var taskArray = cacheTags.Select(tag => RemoveAsync(tag));`

        `return Task.WhenAll(taskArray);`
    `}`

    `public async Task<TResponse?> GetAsync<TResponse>(string cacheTag)`
    `{`
        `if (cacheTag is null)`
            `return default;`

        `_logger.LogInformation("Retrieving Cache\n\tTag: {0}\n", cacheTag);`

        `var bytesReponse = await _cache.GetAsync(cacheTag);`

        `if (bytesReponse is null)`
        `{`
            `_logger.LogInformation("Retrieving Cache\n\tTag: {0}\n\tSuccess: {1}\n", cacheTag, false);`

            `return default;`
        `}`

        `var response = await JsonSerializer.DeserializeAsync<TResponse>(new MemoryStream(bytesReponse));`

        `_logger.LogInformation("Retrieving Cache\n\tTag: {0}\n\tSuccess: {1}\n", cacheTag, true);`

        `return response;`
    `}`

    `public async Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<TResponse?> fallbackFunc)`
    `{`
        `var cachedResponse = await GetAsync<TResponse>(cacheTag);`

        `if (cachedResponse is null)`
        `{`
            `var queryResponse = fallbackFunc();`

            `if (queryResponse is not null)`
                `await SetAsync(cacheTag, queryResponse);`

            `return queryResponse;`
        `}`

        `return cachedResponse;`
    `}`

    `public async Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<ValueTask<TResponse>> fallbackFuncAsync)`
    `{`
        `var cachedResponse = await GetAsync<TResponse>(cacheTag);`

        `if (cachedResponse is null)`
        `{`
            `var queryResponse = await fallbackFuncAsync();`

            `if (queryResponse is not null)`
                `await SetAsync(cacheTag, queryResponse);`

            `return queryResponse;`
        `}`

        `return cachedResponse;`
    `}`

    `public async Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<Task<TResponse>> fallbackFuncAsync)`
    `{`
        `var cachedResponse = await GetAsync<TResponse>(cacheTag);`

        `if (cachedResponse is null)`
        `{`
            `var queryResponse = await fallbackFuncAsync();`

            `if (queryResponse is not null)`
                `await SetAsync(cacheTag, queryResponse);`

            `return queryResponse;`
        `}`

        `return cachedResponse;`
    `}`
`}`


**ICacheService.cs**

`namespace Fiap.Infra.CacheService;`

`public interface ICacheService`
`{`
    `Task SetAsync(string cacheTag, object cacheValue);`

    `Task RemoveAsync(string cacheTag);`

    `Task RemoveAsync(params string[] cacheTags);`

    `Task<TResponse?> GetAsync<TResponse>(string cacheTag);`

    `Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<TResponse?> fallbackFunc);`

    `Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<ValueTask<TResponse>> fallbackFuncAsync);`

    `Task<TResponse?> GetOrSetAsync<TResponse>(string cacheTag, Func<Task<TResponse>> fallbackFunc);`
`}`

Criar **enums **na camada de **domain **dentro de **seedwork** com o nome **EnumCacheTag**

**EnumCacheTag.cs**

`public static class EnumCacheTags`
`{`
    `public static string FiapPrefix => "Fiap:";`

    `// Users`
    `public static string UsersPrefix => $"{FiapPrefix}Users:";`
    `public static string AllUsers => $"{UsersPrefix}All";`
    `public static string UserId => $"{UsersPrefix}Id:";`
`}`

Obs.: Fazer para os demais caches também **games**, **promotions**.

Na camada de **application **deve usar o cache service no construtor do método e usar o nome da tag do cache na instância no início do método, a ideia é que todos os gets sejam cacheados e os métodos de **POST**, **PATCH **e **DELETE **invalidem as chaves e setem um novo valor.

**UserService.cs**

`public class UsersService(INotification notification, IUserRepository userRepository, IUnitOfWork unitOfWork, ICacheService cache, ILogger<UsersService> logger) : BaseService(notification), IUsersService`
`{`
    `private const string AllUsers = "all_users";`

    `public Task<List<UserResponse>> GetAllAsync() => ExecuteAsync(async () =>`
    `{`
        `var cachedUsers = await cache.GetOrCreateAsync(AllUsers, async cancellationToken =>`
        `{`
            `logger.LogInformation("Cache miss for all users. Fetching from database.");`
            `var users = await userRepository.GetAllAsync();`
            `return users;`
        `});`
        
        `var allUsers = cachedUsers`
            `.Select(user => (UserResponse)user)`
            `.ToList();`
            
        `return allUsers;`
    `});`
`}`

OBS.: para o método **POST **usar   
`            await cache.RemoveAsync(AllUsers);`

Para o método **PATCH**

`            await cache.RemoveAsync(AllUsers);`  
            `await cache.RemoveAsync(UserId(id));`


Para o método **DELETE**

`   await cache.RemoveAsync(AllUsers);`   
   `await cache.RemoveAsync(UserId(id));`

Para o método **GET by ID** Seguir exemplo na poc

` [HttpGet]`
        `[Route("{id:int}")]`
        `public async Task<ActionResult<Products>> GetProduct(int id)`
        `{`
            `var cacheKey = GetProductCacheKey(id);`

            `var cachedProduct = await cache.GetOrCreateAsync(cacheKey, async cancellationToken =>`
            `{`
                `logger.LogInformation("Cache miss for product {ProductId}. Fetching from database.", id);`
                `var product = await context.Products.FirstOrDefaultAsync(p => p.Id == id, cancellationToken);`
                `return product;`
            `});`

            `if (cachedProduct == null)`
            `{`
                `return NotFound("Product not found");`
            `}`

            `logger.LogInformation("Retrieved product {ProductId}", id);`
            `return Ok(cachedProduct);`
        `}`

**OBS.: o exemplo da poc não está 100% precisa ajustar conforme o primeiro **GET****

Para a injeção de dependência na camada **Fiap.Infra.CrossCutting.Ioc** na classe **NativeInjector.cs** criar a seguinte dependência

`services.AddSingleton<ICacheService, CacheService>();`

verificar se é possível colocar as configuração do banco cache dentro de um novo método para não poluir o Program.cs

`        public static void AddRedisDatabase(this IServiceCollection services, IConfiguration configuration)`

e adicionar na classe **Program.cs**

Corrigir os testes unitários que irão quebrar.

# Sugestão de quebra de atividades

Criar abstração na camada de infra  
Criar as tags do cache  
Refatorar a application layer para todos os métodos  
Adicionar as dependências na DI  
Refatorar os testes unitários  


