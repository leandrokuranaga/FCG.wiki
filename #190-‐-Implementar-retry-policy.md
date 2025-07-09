# Contexto

Para aumentar a resiliência da aplicação é importante fazermos uma política de retry robusta

Link da estória: https://github.com/users/leandrokuranaga/projects/5/views/1?pane=issue&itemId=118605001&issue=leandrokuranaga%7Cfiap-back%7C190

# Repositório

https://github.com/leandrokuranaga/fiap-back

# Implementação

Para implementação do circuit breaker isso deve resolver 

Para o postgresql

`// Program.cs`
`var dbRetryPolicy = GetDatabaseRetryPolicy();`
`var dbCircuitBreakerPolicy = GetDatabaseCircuitBreakerPolicy();`

`builder.Services.AddDbContext<ApplicationDbContext>(options =>`
`{`
    `options.UseNpgsql(connectionString);`
`});`

`// Registra as políticas para uso nos repositories`
`builder.Services.AddSingleton(dbRetryPolicy);`
`builder.Services.AddSingleton(dbCircuitBreakerPolicy);`

`static IAsyncPolicy GetDatabaseRetryPolicy()`
`{`
    `return Policy`
        `.Handle<NpgsqlException>()`
        `.Or<TimeoutException>()`
        `.WaitAndRetryAsync(`
            `retryCount: 3,`
            `sleepDurationProvider: retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)),`
            `onRetry: (outcome, timespan, retryCount, context) =>`
            `{`
                `Console.WriteLine($"Database retry {retryCount} after {timespan}ms");`
            `});`
`}`

`static IAsyncPolicy GetDatabaseCircuitBreakerPolicy()`
`{`
    `return Policy`
        `.Handle<NpgsqlException>()`
        `.Or<TimeoutException>()`
        `.CircuitBreakerAsync(`
            `exceptionsAllowedBeforeBreaking: 3,`
            `durationOfBreak: TimeSpan.FromSeconds(30),`
            `onBreak: (exception, duration) =>`
            `{`
                `Console.WriteLine($"Database circuit breaker opened for {duration}");`
            `},`
            `onReset: () =>`
            `{`
                `Console.WriteLine("Database circuit breaker reset");`
            `});`
`}`

Verificar a possibilidade de usar o NativeInjector.cs com algum método do tipo        
 
`public static void AddDatabase(this IServiceCollection services, IConfiguration configuration) { }`

Talvez precise ajustar os repositories também talves o baseRepository ja funcione? precisa testar

`public class UserRepository : IUserRepository`
`{`
    `private readonly ApplicationDbContext _context;`
    `private readonly IAsyncPolicy _retryPolicy;`
    `private readonly IAsyncPolicy _circuitBreakerPolicy;`

    `public UserRepository(ApplicationDbContext context, `
                         `IAsyncPolicy retryPolicy, `
                         `IAsyncPolicy circuitBreakerPolicy)`
    `{`
        `_context = context;`
        `_retryPolicy = retryPolicy;`
        `_circuitBreakerPolicy = circuitBreakerPolicy;`
    `}`

    `public async Task<List<User>> GetAllAsync()`
    `{`
        `var combinedPolicy = Policy.WrapAsync(_retryPolicy, _circuitBreakerPolicy);`
        
        `return await combinedPolicy.ExecuteAsync(async () =>`
        `{`
            `return await _context.Users.ToListAsync();`
        `});`
    `}`
`}`

E para o redis 


`// Program.cs`
`var redisRetryPolicy = GetRedisRetryPolicy();`
`var redisCircuitBreakerPolicy = GetRedisCircuitBreakerPolicy();`

`builder.Services.AddStackExchangeRedisCache(options =>`
`{`
    `options.Configuration = redisConnectionString;`
`});`

`// Registra as políticas para o cache service`
`builder.Services.AddSingleton("RedisRetryPolicy", redisRetryPolicy);`
`builder.Services.AddSingleton("RedisCircuitBreakerPolicy", redisCircuitBreakerPolicy);`

`static IAsyncPolicy GetRedisRetryPolicy()`
`{`
    `return Policy`
        `.Handle<RedisException>()`
        `.Or<TimeoutException>()`
        `.WaitAndRetryAsync(`
            `retryCount: 2,`
            `sleepDurationProvider: retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)));`
`}`

`static IAsyncPolicy GetRedisCircuitBreakerPolicy()`
`{`
    `return Policy`
        `.Handle<RedisException>()`
        `.Or<TimeoutException>()`
        `.CircuitBreakerAsync(`
            `exceptionsAllowedBeforeBreaking: 3,`
            `durationOfBreak: TimeSpan.FromSeconds(15));`
`}`

Tentar colocar na classe NativeInjector.cs com o seguinte nome

`public static void AddRedis(this IServiceCollection services, IConfiguration configuration) { }`

E no cache service utilizar o serviço de resiliência

`public class CacheService : ICacheService`
`{`
    `private readonly IDistributedCache _cache;`
    `private readonly IAsyncPolicy _retryPolicy;`
    `private readonly IAsyncPolicy _circuitBreakerPolicy;`

    `public CacheService(IDistributedCache cache,`
                       `[FromKeyedServices("RedisRetryPolicy")] IAsyncPolicy retryPolicy,`
                       `[FromKeyedServices("RedisCircuitBreakerPolicy")] IAsyncPolicy circuitBreakerPolicy)`
    `{`
        `_cache = cache;`
        `_retryPolicy = retryPolicy;`
        `_circuitBreakerPolicy = circuitBreakerPolicy;`
    `}`

    `public async Task<T> GetOrCreateAsync<T>(string key, Func<CancellationToken, Task<T>> factory)`
    `{`
        `var combinedPolicy = Policy.WrapAsync(_retryPolicy, _circuitBreakerPolicy);`
        
        `return await combinedPolicy.ExecuteAsync(async () =>`
        `{`
            `var cachedValue = await _cache.GetStringAsync(key);`
            `if (cachedValue != null)`
            `{`
                `return JsonSerializer.Deserialize<T>(cachedValue);`
            `}`

            `var result = await factory(CancellationToken.None);`
            `await _cache.SetStringAsync(key, JsonSerializer.Serialize(result));`
            `return result;`
        `});`
    `}`
`}`

Obs.: Necessário uso da biblioteca **Polly**

Talvez precise usar esses pacotes  

`<PackageReference Include="Polly" Version="7.2.4" />`  
`<PackageReference Include="Polly.Extensions.Http" Version="3.0.0" />`  
`<PackageReference Include="Microsoft.Extensions.Http.Polly" Version="7.0.0" />`  

Sugestão de quebra

Criar no native injector as dependências do banco postgresql e redis com os retries e adicionar a dependência na classe **Program.cs**
Refatorar o repositório  
Refatorar a classe **CacheService.cs**  
Verificar se os testes rodam normais, caso contrário refatorar
