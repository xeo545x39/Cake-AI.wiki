# Remarks

<ins>This artictle does **not** contain **complete** solution</ins>. It's just a view on some layers while building a system.

Use menu on the right [→] to navigate through sections.

# Business considerations

## Target
According to UK market in 2012 there were 139 million kilograms of cake sold. Assuming that a medium-size typical weight is around 2kg it gives us almost 70 millions of cakes per year = about 6 million per month = about 200 thousands per day.

For our example let's consider that our company want to share much many bigger market (x10) from which 30% are internet sales. It gives us about 600k orders per day, so about **416 per minute in average**. Per year it would be **219 million of orders**. We should be ready for peaks on some celebrations like Mother's Day or 8th March. This means that we need to scale our solution on that peaks.

We are assuming that a number of 600k orders is a result of **6 million visitors**, so 10% of site visitors will be our customers. A lot of logs, a lot of data.

Also we know that baking process will start only for fixed amount of orders, when ovens are about to be full, so we can use **maximum eco-approach for power compsumption**. 

Order retention is not critical as it's not something important, let's say we want to keep orders in history for 1 year.

Customers should be able to easily create account. No one want's to fill their data once again just to order a cake. Let's allow people to use their existing accounts, so we are going to use B2C authentication in parallel with standard accounts.

# Mind map
Let's consider the overall considerations and ideas first.

```mermaid
mindmap
  root((Cake AI))
    Notifications
    ::icon(fa fa-sms)
        Email
        SMS
    Baking cakes
    ::icon(fa fa-cake)
      IoT
        Handling baking process
      Process orchestration  
      Ingredients ordering  
    Ordering
    ::icon(fa fa-cart-shopping)
      Payments
      Sweet UI
    Delivery
    ::icon(fa fa-truck)
      Courier integration
      

```

# Use cases

Now, let's make some user scenarios possible in the application.

```mermaid
%%{
  init: {
    "flowchart": {
      "htmlLabels": false
    }
  }
}%%
flowchart LR
    customer(("Customer 🧑"))
    employee(("Employee 👷‍♂️"))

    receive_notifications("Receive notifications")

    creating_orders("Creating orders")
    editing_orders("Editing orders")
    pay_order("Pay for order")
    canceling_order("Canceling order")
    
    create_account("Creating account")
    managing_account("Managing account")
    login("Login")
    deleting_account("Deleting account")
    editing_account("Editing account")
    
    managing_orders("Managing orders")
    managing_orders-->creating_orders
    managing_orders-->pay_order
    managing_orders-->editing_orders
    
    editing_orders-->canceling_order
    
    customer-->receive_notifications
    customer-->managing_orders
    customer-->create_account
    customer-->managing_account

    managing_account-->login
    managing_account-->editing_account
    managing_account-->|if customer|deleting_account
    managing_account-->create_account
        
    employee-->managing_orders
    employee-->managing_account


```

# States

Let's take a look at state diagram for our system:

```mermaid
stateDiagram-v2
    PaymentError: Payment error
    Unpaid: Unpaid
    DeliveryProblem: Delivery problem

    [*] --> Ordered
    Ordered --> Paid
    Ordered --> Unpaid
    Unpaid --> [*]
    Ordered --> PaymentError
    PaymentError --> Ordered
    Paid  --> Baking
    Baking --> Ready
    Ready --> Delivering
    Delivering --> DeliveryProblem
    DeliveryProblem --> Delivering
    Delivering --> Done
    Done --> [*]
```

## Flow

![flow drawio](https://github.com/xeo545x39/Cake-AI/assets/10615919/50489f51-b301-453c-bc88-cde0cc0084a3)

# Architecture

## Parameters
We can extract some key architecture parameters according to business requirements:
1. Maintainability and Extensibility
   - as baking process is not constant - it can change in any time due to new food components, due to machinery replacement or just recipes for pre-ingredients are changed - the system should be adjustable to these conditions. Also adding new features like interactive decorating etc. The system should be able to have new features even on big throughput without disaster. Clean architecture is needed and can be achieved by early conventions forced by development teams and a valid software architecture approach. On that scale Domain-Driven Design would be a good practice to respect all business rules and keep architecture clean as possible.
2. Security
   - because we act with food and meals the system should be secured enough to prevent some unauthorized access and operations. Also a fail during peaks would be a disaster. Let's consider a case in which we have an isolated environment (by network). Also we need 
   - we don't want to be our unfair competitors affect our process - let's consider some DDoS protection and popular attacks by introducing WAF.
3. Performance
   - when talking about real world machinery and production process of cakes we should take care of our system be fast enough to not block physical devices. Using some cache approaches, async programming and properly using messaging and store technologies would be enough.
4. Scalability
   - knowing the fact that there are some periods in which customer order more than usual (e.g. celebrations etc.), the system should handle scalability properly to handle all customers requests. We need to properly balance traffic and scale workstation.
5. Resiliency
   - Broken order or even workstation should not affect others. We need a consistent process with error handling on each step and have some plan B for every case. No physical machines left available in a current factory? Let's delegate baking to another instance.


## Technology

Such good scalability needs a good cloud provider. Azure would be a good choice.

Our stack for existing .NET teams could be as below:

**Infrastructure**
* multi-regions (disaster fallback)
* multi-instance for scalability
* proper IAM for cloud resources
* network isolation (aka ASE)

**Backend**:
* API - ASP.NET Core - as one of industry standards for building API, we are assuming that we have already teams in this technology. It's good enough for such complex solution for it's clearness and predictability.
* Cache - Redis - a modern cache provider
* Database - MS SQL - we assume only structured data. Mentioned 200 millions of orders per year, assuming that 1 order is 10 columns * 100 bytes record = 200 GiB only for orders for 1 year retention. We need also space for other entites like local accounts (not B2C) etc. 
* Authentication - OAuth2/Azure Entra (B2C) - as one of industry standards for authentication and authorization
* Queue - Azure Service Bus - scalable service bus
* Resiliency - Polly - a popular framework for resiliency

**Frontend**:
* Angular - for web app development
* SignalR - for real-time notifications like statuses

**Other**:
* Observability - Grafana Cloud - a great solution for logs, metrics, analytics

## System context

Let's see what is in the system context - an abstract view on all parts.

![c4-context](https://github.com/xeo545x39/cake-ai/assets/10615919/d8e944b6-0be9-4e58-a617-e9590a5d90e3)

## Containers

### Ordering System
In a little deeper layer we can see one of systems - Ordering System - a system in which customer can make an order.

![c4-container](https://github.com/xeo545x39/Cake-AI/assets/10615919/a2b652b6-149e-42ed-85fd-df738b1c0b7b)

### Baking system
Now let's focues on Baking System. Here operations connected with real world processes are performed like baking, storing things, instrumenting robots.

![c4-container2 drawio](https://github.com/xeo545x39/cake-ai/assets/10615919/de3e0426-48ec-4bdb-a3dd-836a3323b52b)

## Components

### Baking API

We consider such a model for integration with AI Chef service:

![baking-api-ai-chef-integration](https://github.com/xeo545x39/Cake-AI/assets/10615919/00a14e2f-e0cd-402e-ac84-1561bf1f37b1)

## Code

### Ordering API

Let's take a look on Ordering API Order controller:

```csharp
public class OrderController : CakeController
{
    [HttpGet("{id:int}")]
    public async Task<IActionResult> Get(int id)
        => await this.Validator<GetOrderInValidator>(id)
            .Catch<InvalidRequestException>()
            .WithResult(BadRequest())
            .Act( 
                _orderService.GetOrderAsync(id)) // Act takes a Task, so no await needed
            .HasValidator<GetOrderOutValidator>, result => result)
            .Catch<MissingDataException>()
            .WithResult(NotFound())
            .WithFinalResult(Ok());
            
    [HttpPost]
    public async Task<IActionResult> Post(Order order)
        => await this.Validator<CreateOrderInValidator>(order)
            .Catch<InvalidRequestException>()
            .WithResult(BadRequest())
            .Act(
                _orderService.CreateOrderAsync(order))
            .HasValidator<CreateOrderOutValidator>, result => result)
            .Catch<UnauthorizedException>()
            .WithResult(Unauthorized())
            .WithFinalResult(Created());
}
```
### Baking API

#### Database

![baking-api-db](https://github.com/xeo545x39/cake-ai/assets/10615919/79d59091-7c46-4cb8-beef-e7af264b8089)

#### Orchestrator

Here is an implementation of `AiChefOrchestrator` which manage cooking process with remote robots. We send some events after specific steps completed to achieve something like this on UI:

![order-status](https://github.com/xeo545x39/Cake-AI/assets/10615919/dff2f5bd-ce2a-4b24-bee0-1ffacebd015c)

```csharp
public class AiChefOrchestrator(ILogger logger, GrpcChannel channel, IPublishEndpoint publishEndpoint)
    : IAiChefOrchestrator
{
    public async Task BakeAsync(Cake cake)
    {
        Guard.Against.Null(cake, nameof(cake));

        var successfulResponses = new Stack<CookingResponse>();
        var aiChefService = new AiChefService.AiChefServiceClient(channel);

        // we have gRPC retry policy, but here we catch fatal errors
        try
        {
            using var stream = aiChefService.Execute();

            await stream.RequestStream.WriteAsync(
                CreateRequest(cake));
        
            await foreach (var response in stream.ResponseStream.ReadAllAsync())
            {
                logger.ForInfoEvent()
                    .Message($"Baking process step - {response.TypeCase.ToString()}")
                    .Property("cake", cake.Id)
                    .Log();

                if (!response.IsSuccessful)
                {
                    await HandleFailureAsync(cake, stream, response, successfulResponses);
                }

                await SendEventsAsync(cake, response);

                successfulResponses.Push(response);
            }
        }
        catch (RpcException e)
        {
            // logger is injected with contextual correlationId, no need to pass additional values
            logger.ForFatalEvent()
                .Message("Fatal error occured during communication with AI chef")
                .Exception(e)
                .Property("debug-info", e.Trailers)
                .Property("details", e.Status.Details)
                .Log();

            HandleRollbackAsync(aiChefService, successfulResponses);

            throw;
        }
    }

    private CookingRequest CreateRequest(Cake cake)
    {
        var request = new CookingRequest()
        {
            StartCooking = new StartCooking(),
            CakeId = cake.Id,
        };

        request.StartCooking.Ingredient.AddRange(
            cake.Ingredients.Select(
                _mapper.Map<Ingredient>);

        return request;
    }

    private async Task HandleFailureAsync(
        Cake cake,
        AsyncDuplexStreamingCall<CookingRequest, CookingResponse> stream,
        CookingResponse response,
        Stack<CookingResponse> successfulResponses)
    {
        await stream.RequestStream.WriteAsync(
            new CookingRequest()
            {
                StopCooking = new StopCooking(),
                CakeId = cake.Id
            });

        logger.ForErrorEvent()
            .Message($"Error occured in baking process - {response.FailedReason}")
            .Property("successful-steps", successfulResponses)
            .Log();

        throw new BakingException(response.FailedReason);
    }

    private void HandleRollbackAsync(AiChefServiceClient aiChefService, Stack<CookingResponse> successfulResponses)
    {
        using var stream = aiChefService.Rollback();

        while (successfulResponses.Count > 0)
        {
            stream .RequestStream.WriteAsync(
                new RollbackRequest
                {
                    OriginRequest = successfulResponses.Pop()
                });
        }
    }

    private async Task SendEventsAsync(Cake cake, CookingResponse response)
    {
        var stepChangedEvent =
            new CookingStepChanged
            {
                CakeId = cake.Id
            };

        stepChangedEvent.Step = _mapper.Map<CookingStep>(response.TypeCase);

        await publishEndpoint.Publish(stepChangedEvent);
    }
}

public record struct CookingStepChanged { ... }
```
