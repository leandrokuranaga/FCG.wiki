## 🚀 Performance e Resiliência

Para garantir um sistema robusto e de alta performance, implementamos as seguintes estratégias:

* **Cache Híbrido**: Adotamos um sistema de cache híbrido que integra **cache em memória** com **cache distribuído (Redis)**. Essa arquitetura, inspirada no conceito "HybridCache", otimiza significativamente o acesso aos dados e reduz a carga sobre o banco de dados, elevando a agilidade do sistema.

    ![Hybrid cache](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/285jnhjmzwqxlv6rvbz6-1.webp)
    *Fonte: [https://dev.to/dorinandreidragan/hybridcache-redis-cache-smarter-not-harder-for-aspnet-apis-48cb](https://dev.to/dorinandreidragan/hybridcache-redis-cache-smarter-not-harder-for-aspnet-apis-48cb)*

    Para facilitar o uso e gerenciamento do cache na camada de aplicação, foi criada uma abstração (`CacheService` e `ICacheService`). As estratégias de invalidação e cache são as seguintes:
    * **Invalidadores**:
        * Chamadas **POST**: Invalidam todas as chaves associadas à consulta "GET ALL".
        * Chamadas **PATCH** e **DELETE**: Invalidam tanto a chave "GET ALL" quanto a chave "GET BY ID" correspondente.
    * **Cache de Consultas**:
        * Consultas **GET ALL** e **GET BY ID** são cacheadas para acesso rápido.

    A configuração do Redis e do HybridCache foi realizada conforme o trecho de código abaixo:

    ```csharp
    public static void AddRedisDatabase(this IServiceCollection services, IConfiguration configuration)
    {
        var connectionString = configuration.GetConnectionString("Redis");

        services.AddStackExchangeRedisCache(options =>
        {
            options.Configuration = connectionString;
            options.ConfigurationOptions = ConfigurationOptions.Parse(connectionString);
            options.ConfigurationOptions.AbortOnConnectFail = false;
            options.ConfigurationOptions.ConnectTimeout = 10000;
            options.ConfigurationOptions.SyncTimeout = 10000;
            options.ConfigurationOptions.ConnectRetry = 5;
            options.ConfigurationOptions.ReconnectRetryPolicy = new ExponentialRetry(5000);
        });

        services.AddSingleton<IConnectionMultiplexer>(provider =>
        {
            return ConnectionMultiplexer.Connect(connectionString);
        });

        services.AddHybridCache(options =>
        {
            options.DefaultEntryOptions = new HybridCacheEntryOptions
            {
                LocalCacheExpiration = TimeSpan.FromMinutes(5),
                Expiration = TimeSpan.FromMinutes(60)
            };
        });
        services.AddSingleton<ICacheService, CacheService.CacheService>();
    }
    ```

* **Políticas de Retry**: Para aumentar a resiliência do sistema, adicionamos **políticas de retry** para operações de banco de dados e comunicação com o Redis. Isso assegura que falhas transitórias de conexão não comprometam a disponibilidade e a estabilidade do serviço.

    * **PostgreSQL**: A configuração de retry para o PostgreSQL foi habilitada diretamente no DbContext, com um número máximo de 5 tentativas e um atraso de até 30 segundos:

        ```csharp
        builder.Services.AddDbContext<Context>(options =>
            options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection"),
                npgsqlOptionsBuilder =>
                {
                    npgsqlOptionsBuilder.EnableRetryOnFailure(
                        maxRetryCount: 5,
                        maxRetryDelay: TimeSpan.FromSeconds(30),
                        errorCodesToAdd: null);
                }));
        ```

    * **Redis**: O Redis também foi configurado com uma política de retry de conexão de 5 tentativas e uma política de reconexão exponencial, conforme o trecho de código do `AddRedisDatabase` acima, especificamente nas linhas:
        ```csharp
        options.ConfigurationOptions.ConnectRetry = 5;
        options.ConfigurationOptions.ReconnectRetryPolicy = new ExponentialRetry(5000);
        ```