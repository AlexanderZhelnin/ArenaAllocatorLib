Этот проект представляет собобой Pool Arena, для быстрого выделения блоков Memory<T> и освобожения всей Arena за один Dispose. Это даёт существенный прирост производительности, подобный подход часто применяется например в языке Golang

[Проект который использует Arena](https://github.com/AlexanderZhelnin/CSharp-test)

```cs
app.MapGet("/mapJSONBlazing", async (HttpContext context, double x = 0, double y = 0) =>
{
 var dA = ArenaAllocator<double>.Get();
 var oA = ArenaAllocator<ObrazResultBlazing>.Get();
 var lA = ArenaAllocator<LayerResultBlazing>.Get();

 try
    {
        // Это моя фукнция которая производит вычисления и внутри выделяет блоки Memory<T>
        var result = Init.ls.BuildBlazing(
            dA,
            oA,
            lA);

        // Результат, в котором есть блоки Memory<T> сериализуется, например через JsonConverter
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsJsonAsync(result);
    }
    finally
    {
        // Арены возвращаются в Pool
        dA.Dispose();
        oA.Dispose();
        lA.Dispose();
    }
}
```

Использование Arena allocator позволило ускорить вызовы от 30% до 60%, в зависимости от задачи
