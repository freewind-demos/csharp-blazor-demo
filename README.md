# Blazor WebAssembly Demo

## 简介

这是一个 Blazor WebAssembly 入门演示项目，展示了 Blazor 的核心功能，包括组件、页面、路由、数据绑定和事件处理。

## 基本原理

### 什么是 Blazor？

Blazor 是 Microsoft 开发的一个 Web 框架，允许使用 C# 而不是 JavaScript 来构建交互式 Web 应用程序。Blazor WebAssembly 在浏览器中运行 .NET 运行时，允许 C# 代码直接在客户端执行。

### 核心概念

1. **组件 (Components)**：Blazor 应用的基本构建块，每个 .razor 文件就是一个组件
2. **页面 (Pages)**：带有 `@page` 指令的组件，用于路由
3. **路由 (Routing)**：客户端路由，使用 `@page` 指令定义 URL 模式
4. **数据绑定 (Data Binding)**：单向绑定 `@variable` 和双向绑定 `@bind`
5. **事件处理 (Event Handling)**：使用 `@onclick`、`@oninput` 等指令处理事件

## 启动和使用

### 环境要求

- .NET 6.0 或更高版本
- 现代浏览器（Chrome、Firefox、Edge、Safari）

### 安装和运行

```bash
# 进入项目目录
cd csharp-blazor-demo

# 安装依赖（如需要）
dotnet restore

# 启动开发服务器
dotnet run
```

### 访问

打开浏览器访问：`http://localhost:5000`

## 教程

### 1. 组件基础

Blazor 组件以 `.razor` 为扩展名，每个组件包含：
- **HTML 模板**：定义 UI 结构
- **C# 代码**：使用 `@code` 块定义组件逻辑

示例 (`CounterComponent.razor`)：

```razor
<div class="counter-component">
    <h3>@Title</h3>
    <p>Count: <strong>@Count</strong></p>
    <button @onclick="Increment">+1</button>
</div>

@code {
    [Parameter]
    public string Title { get; set; } = "Counter";

    [Parameter]
    public int Count { get; set; }
}
```

关键点：
- `[Parameter]` 属性用于定义组件参数，允许父组件传入数据
- `@onclick` 绑定点击事件到处理方法

### 2. 路由

使用 `@page` 指令定义路由：

```razor
@page "/counter"
@page "/counter/{count:int}"  // 带参数的路由
```

路由参数通过 `[Parameter]` 属性接收：

```razor
@page "/counter/{Count:int}"

@code {
    [Parameter]
    public int Count { get; set; }
}
```

### 3. 数据绑定

**单向绑定**：数据从代码流向 UI

```razor
<p>Current time: @currentTime</p>
```

**双向绑定**：数据在 UI 和代码之间双向流动

```razor
<input @bind="userName" />
```

**实时双向绑定**：使用 `@bind:event="oninput"` 实现输入时立即更新

```razor
<input @bind="userAge" @bind:event="oninput" />
```

### 4. 事件处理

常用事件指令：
- `@onclick` - 点击事件
- `@oninput` - 输入事件
- `@onkeypress` - 键盘事件
- `@onchange` - 变化事件

```razor
<button @onclick="HandleClick">Click</button>
<input @oninput="HandleInput" @bind="text" />
<input @onkeypress="HandleKeyPress" />

@code {
    private void HandleClick() { }
    private void HandleInput(ChangeEventArgs e) { }
    private void HandleKeyPress(KeyboardEventArgs e) { }
}
```

### 5. 列表渲染

使用 `@foreach` 渲染列表：

```razor
@foreach (var item in items)
{
    <li>@item.Name</li>
}
```

### 6. 条件渲染

使用 `@if` 进行条件渲染：

```razor
@if (isVisible)
{
    <p>Show this</p>
}
```

## 关键代码详解

### Counter.razor - 事件处理

```razor
@page "/counter"

<h1>Counter</h1>
<p>Current count: <strong>@currentCount</strong></p>

<button @onclick="IncrementCount">+1</button>

@code {
    // 私有状态变量
    private int currentCount = 0;

    // 事件处理方法
    private void IncrementCount()
    {
        currentCount++;
    }
}
```

第 7 行：`@onclick="IncrementCount"` 将按钮的点击事件绑定到 `IncrementCount` 方法

### DataBinding.razor - 数据绑定

```razor
@page "/databinding"

// 单向绑定
<p>Time: @currentTime</p>
<button @onclick="UpdateTime">Update</button>

// 双向绑定
<input @bind="userName" />

// 实时双向绑定
<input @bind="userAge" @bind:event="oninput" />

@code {
    private string currentTime;
    private string userName = "";
    private int userAge = 0;

    private void UpdateTime()
    {
        currentTime = DateTime.Now.ToString();
    }
}
```

- 第 3 行：单向绑定，变量值显示在 UI 中
- 第 6 行：双向绑定，当输入框失去焦点时更新 `userName`
- 第 9 行：实时双向绑定，输入时立即更新 `userAge`

### Todos.razor - 综合示例

```razor
@page "/todos"

<ul>
@foreach (var todo in todos)
{
    <li>
        <input type="checkbox" @bind="todo.IsCompleted" />
        <span>@todo.Text</span>
        <button @onclick="() => DeleteTodo(todo)">Delete</button>
    </li>
}
</ul>

@code {
    private List<TodoItem> todos = new List<TodoItem>();

    private void AddTodo()
    {
        todos.Add(new TodoItem { Text = newTodoText });
    }

    private void DeleteTodo(TodoItem todo)
    {
        todos.Remove(todo);
    }
}
```

这个示例展示了：
- 使用 `@foreach` 渲染列表
- 使用 `@bind` 双向绑定复选框
- 使用 lambda 表达式传递参数的事件处理

## 项目结构

```
csharp-blazor-demo/
├── Pages/                    # 页面组件
│   ├── Index.razor          # 首页
│   ├── Counter.razor        # 计数器示例
│   ├── DataBinding.razor    # 数据绑定示例
│   └── Todos.razor         # 待办事项示例
├── Shared/                   # 共享组件
│   ├── MainLayout.razor    # 主布局
│   ├── NavMenu.razor       # 导航菜单
│   └── CounterComponent.razor  # 可重用计数器组件
├── wwwroot/                 # 静态资源
├── App.razor               # 应用根组件
├── Program.cs              # 程序入口
└── *.csproj               # 项目文件
```

## 注意事项

1. Blazor WebAssembly 需要下载 .NET 运行时到浏览器，首次加载较慢
2. 双向绑定默认在元素失去焦点时更新，使用 `@bind:event="oninput"` 实现实时更新
3. 组件参数使用 `[Parameter]` 属性标记
4. 事件处理方法可以接受特定的事件参数类型，如 `ChangeEventArgs`、`KeyboardEventArgs`
