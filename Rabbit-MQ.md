## Command: Install RabbitMQ on docker
* docker run -p 15672:15672 -p 5672:5672 --name rabbit-image-name rabbitmq:management
* For next time use docker run -p 15672:15672 -p 5672:5672 rabbitmq:management
* default user name and password is guest
* Navigation : http://localhost:15672
## Producer Basic Code C#
* Nuget Package: RabbitMQ.Client

`public static void mainSender()`
        `{`
            `var random = new Random();`
            `var factory = new ConnectionFactory()`
            `{ HostName="localhost"};`
            `using (var connection = factory.CreateConnection())`
            `{`
                `using (var channel = connection.CreateModel())`
                `{`
                    `channel.QueueDeclare("BasicTest", false, false, false, null);`
                    `string message = "getting started with .net core rabbitMQ"+ random.Next();`
                    `var body=Encoding.UTF8.GetBytes(message);`
                    `channel.BasicPublish("","BasicTest",null,body);`
                    `Console.WriteLine("sent message {0}",message);`
                    `Console.Write("Press [enter] to exit the sender app");`
                    `Console.ReadLine();`
                `}`
            `}`
        `}`

## Consumer Basic Code C#
* Nuget Package: RabbitMQ.Client

`internal static void MainReciever()`
        `{`
            `var factory = new ConnectionFactory()`
            `{ HostName = "localhost" };`
            `using (var connection = factory.CreateConnection())`
            `{`
                `using (var channel = connection.CreateModel())`
                `{`
                    `channel.QueueDeclare("BasicTest", false, false, false, null);`
                    `var consumer = new EventingBasicConsumer(channel);`
                    `consumer.Received += (model, ea) =>`
                    `{`
                        `var body = ea.Body;`
                        `var message = Encoding.UTF8.GetString(body.Span);`
                        `Console.WriteLine($"Received message {message}");`
                    `};`
                    `channel.BasicConsume("BasicTest",true,consumer);`
                    `Console.Write("Press [enter] to exit the sender app");`
                    `Console.ReadLine();`
                `}`
            `}`
        `}`