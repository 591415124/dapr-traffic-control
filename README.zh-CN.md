# Dapr 交通管制示例

⚠️ **本仓库已不再积极维护，也不会更新到最新的 Dapr 和 .NET 版本！** ⚠️

| 属性                 | 详情                       |
| -------------------- | -------------------------- |
| Dapr 运行时版本      | v1.15.5                    |
| Dapr.NET SDK 版本    | v1.15.4                    |
| Dapr CLI 版本        | v1.15.1                    |
| 语言                 | C#                         |
| 平台                 | .NET 8                     |
| 环境                 | 自托管或 Kubernetes        |

本仓库包含一个使用 Dapr 模拟交通管制系统的示例应用。我采用了荷兰多条高速公路上常见的超速摄像头配置。在一段高速公路的起点和终点分别安装一组摄像头，利用这些摄像头的数据测量车辆的平均速度。如果平均速度超过该高速公路的限速，车辆驾驶员将收到一张罚单。

## 概览

这是我在此示例中模拟的虚构配置概览：

![Speed trap overview](img/speed-trap-overview.png)

每条车道有 1 个入口摄像头和 1 个出口摄像头。当车辆经过入口摄像头时，系统会记录车牌号和时间戳。

当车辆经过出口摄像头时，系统也会记录该时间戳。随后系统根据入口和出口时间戳计算车辆的平均速度。如果检测到超速违规行为，就会向中央罚款征收机构（荷兰语简称 CJIB）发送一条消息。他们会查询车辆车主的信息，并向其寄送罚单。

## 模拟

为了在代码中模拟这一过程，我创建了以下服务：

![Services](img/services.png)

- **摄像头模拟（Camera Simulation）** 是一个 .NET Core 控制台应用，用于模拟车辆经过。
- **交通管制服务（Traffic Control Service）** 是一个 ASP.NET Core WebAPI 应用，提供 2 个端点：`/entrycam` 和 `/exitcam`。
- **罚款征收服务（Fine Collection Service）** 是一个 ASP.NET Core WebAPI 应用，提供 1 个用于征收罚款的端点：`/collectfine`。
- **车辆登记服务（Vehicle Registration Service）** 是一个 ASP.NET Core WebAPI 应用，提供 1 个端点：`/vehicleinfo/{license-number}`，用于获取超速车辆的车辆及车主信息。

模拟的工作流程如下图所示：

![Sequence diagram](img/sequence.png)

1. 摄像头模拟生成一个随机车牌号，并向 TrafficControlService 的 `/entrycam` 端点发送一条 *VehicleRegistered* 消息（包含该车牌号、随机的入口车道（1-3）和时间戳）。
1. TrafficControlService 存储 VehicleState（车牌号和入口时间戳）。
1. 经过一段随机时间间隔后，摄像头模拟向 TrafficControlService 的 `/exitcam` 端点发送一条 *VehicleRegistered* 消息（包含第 1 步生成的车牌号、随机的出口车道（1-3）和出口时间戳）。
1. TrafficControlService 取出车辆进入时存储的 VehicleState。
1. TrafficControlService 根据入口和出口时间戳计算车辆的平均速度。它还会存储带有出口时间戳的 VehicleState 以便审计，但为保持时序图清晰，图中省略了这一步。
1. 如果平均速度超过限速，TrafficControlService 会调用 FineCollectionService 的 `/collectfine` 端点。请求体是一个 *SpeedingViolation*，其中包含车辆车牌号、道路标识符、超速值（KMh）以及违规时间戳。
1. FineCollectionService 计算该超速违规的罚款金额。
1. FineCollectionSerivice 使用超速车辆的车牌号调用 VehicleRegistrationService 的 `/vehicleinfo/{license-number}` 端点，以获取车辆及车主信息。
1. FineCollectionService 通过电子邮件将罚单发送给车主。

上述时序中描述的所有操作都会在运行时输出到控制台，方便你跟踪整个流程。

## Dapr

本示例使用 Dapr 来实现应用的多个方面。下图是配置的示意图：

![Dapr setup](img/dapr-setup.png)

1. FineCollectionService 与 VehicleRegistrationService 之间采用请求/响应式通信，使用了 **服务调用（service invocation）** 构建块。
1. 向 FineCollectionService 发送超速违规信息，使用了 **发布与订阅（publish and subscribe）** 构建块。消息代理使用 RabbitMQ。
1. 存储车辆状态使用了 **状态管理（state management）** 构建块。状态存储使用 Redis。
1. 罚单通过电子邮件发送给超速车辆车主。发送邮件使用了 Dapr 的 SMTP **输出绑定（output binding）**。
1. Dapr 的 MQTT **输入绑定（input binding）** 用于将模拟车辆信息发送给 TrafficControlService。MQTT 代理使用 Mosquitto。
1. FineCollectionService 需要连接 SMTP 服务器的凭据，以及罚款计算组件的许可证密钥。它使用 **密钥管理（secrets management）** 构建块配合本地文件组件来获取凭据和许可证密钥。
1. TrafficControlService 还有一个基于 Dapr **Actor** 的替代实现。运行方式见[使用 Dapr actors 运行应用](#使用-dapr-actors-运行应用)。

下面再次给出时序图，这次标注了所有的 Dapr 构建块和组件：

![Sequence diagram with Dapr building blocks](img/sequence-dapr.png)

## 以 Dapr 自托管模式运行应用

在自托管模式下，一切都会运行在你的本地机器上。为避免端口冲突，所有服务使用不同的 HTTP 端口。使用 Dapr 运行服务时，还需要额外的端口用于与 sidecar 进行 HTTP 和 gRPC 通信。默认情况下这些端口是 `3500` 和 `50001`。但为了避免混淆，练习中你会使用完全不同的端口号。服务将使用以下端口：

| 服务                       | 应用端口 | Dapr sidecar HTTP 端口 | Dapr sidecar gRPC 端口 |
| -------------------------- | -------- | ---------------------- | ---------------------- |
| TrafficControlService      | 6000     | 3600                   | 60000                  |
| FineCollectionService      | 6001     | 3601                   | 60001                  |
| VehicleRegistrationService | 6002     | 3602                   | 60002                  |

在使用 Dapr CLI 启动服务时，可以在命令行上指定端口。可以使用以下命令行参数：

- `--app-port`
- `--dapr-http-port`
- `--dapr-grpc-port`

某些杀毒软件会阻止 mDNS（我们确实在 Sophos 上遇到过这种情况）。在自托管模式下，Dapr 使用 mDNS 进行名称解析。阻止 mDNS 会导致服务调用出现问题。Dapr 也可以使用 Consul 进行名称解析。本示例应用默认使用 Consul。

你可以通过在 Dapr 配置文件中指定来让 Dapr 使用 Consul。`src/dapr/config` 目录中有一个配置文件，用于将 Dapr 配置为使用 Consul。你可以使用 `--config` 命令行参数指定要使用的配置文件（下面的说明中包含该参数）。你可以通过查看日志来确认 Dapr 是否使用 Consul 进行名称解析。在 Dapr 日志中应该能找到一行表明所使用命名服务的内容：

```bash
...
INFO[0000] Initialized name resolution to consul app_id=vehicleregistrationservice instance=192.168.2.16 scope=dapr.runtime type=log ...
...
```

执行以下步骤，以自托管模式运行示例应用：

### 启动基础设施组件

1. 确保已按照 [Dapr 文档](https://docs.dapr.io/getting-started/install-dapr/)中的说明，在机器上以自托管模式安装了 Dapr。
1. 打开一个新的命令行窗口。
1. 将当前目录切换到本仓库的 `src/infrastructure` 目录。
1. 执行 `start-all.ps1` 或 `start-all.sh` 脚本启动基础设施服务。该脚本会启动 Consul、Mosquitto（MQTT 代理）、RabbitMQ（发布/订阅代理）和 Maildev。Maildev 是一个开发用 SMTP 服务器，实际上（默认情况下）不会真的发送电子邮件。相反，它提供了一个 Web 前端，充当电子邮件收件箱，显示发送到 SMTP 服务器的邮件。这对于演示或测试场景非常方便。
1. 执行 `stop-all.ps1` 或 `stop-all.sh` 脚本可以停止基础设施服务。

### 启动服务

1. 打开一个新的命令行窗口。

1. 将当前目录切换到本仓库的 `src/VehicleRegistrationService` 目录。

1. 执行以下命令（使用 Dapr CLI）运行 VehicleRegistrationService：

    ```console
    dapr run --app-id vehicleregistrationservice --app-port 6002 --dapr-http-port 3602 --dapr-grpc-port 60002 --config ../dapr/config/config.yaml --resources-path ../dapr/components dotnet run
    ```

    > 或者也可以运行 `start-selfhosted.ps1` 或 `start-selfhosted.sh` 脚本。

1. 打开一个新的命令行窗口。

1. 将当前目录切换到本仓库的 `src/FineCollectionService` 目录。

1. 执行以下命令（使用 Dapr CLI）运行 FineCollectionService：

    ```console
    dapr run --app-id finecollectionservice --app-port 6001 --dapr-http-port 3601 --dapr-grpc-port 60001 --config ../dapr/config/config.yaml --resources-path ../dapr/components dotnet run
    ```

    > 或者也可以运行 `start-selfhosted.ps1` 或 `start-selfhosted.sh` 脚本。

1. 打开一个新的命令行窗口。

1. 将当前目录切换到本仓库的 `src/TrafficControlService` 目录。

1. 执行以下命令（使用 Dapr CLI）运行 TrafficControlService：

    ```console
    dapr run --app-id trafficcontrolservice --app-port 6000 --dapr-http-port 3600 --dapr-grpc-port 60000 --config ../dapr/config/config.yaml --resources-path ../dapr/components dotnet run
    ```

    > 或者也可以运行 `start-selfhosted.ps1` 或 `start-selfhosted.sh` 脚本。

1. 打开一个新的命令行窗口。

1. 将当前目录切换到本仓库的 `src/Simulation` 目录。

1. 执行以下命令运行摄像头模拟：

     ```console
     dotnet run
     ```

现在你应该能在各个窗口中看到类似下面的日志：

**摄像头模拟：**  

![Simulation logging](img/logging-simulation.png)

**TrafficControlService：**  

![TrafficControlService loggin](img/logging-trafficcontrolservice.png)

**FineCollectionService：**  

![FineCollectionService logging](img/logging-finecollectionservice.png)

**VehicleRegistrationService：**  

![VehicleRegistrationService logging](img/logging-vehicleregistrationservice.png)

要查看 FineCollectionService 发送的电子邮件，打开浏览器访问 [http://localhost:4000](http://localhost:4000)。你应该会看到邮件不断进来：

![Mailbox](img/mailbox.png)

## 可视化摄像头模拟

本仓库还包含一个图形化版本的摄像头模拟：

![Visual simulation](img/visualsim.png)

所有车辆以不同速度行驶，模拟使用不同的“人设”（personas）来模拟比其他司机开得更快的驾驶员。他们还会尽可能尝试超车。这些司机最有可能收到超速罚单。

模拟运行在 Web 浏览器中。要启动 Web 应用宿主并运行模拟，请执行以下步骤：

1. 打开一个新的命令行窗口。

1. 将当前目录切换到本仓库的 `src/VisualSimulation` 目录。

1. 执行以下命令运行可视化摄像头模拟：

     ```console
     dotnet run
     ```

1. 打开浏览器窗口，访问 [http://localhost:5000](http://localhost:5000)。

1. 使用方向键滚动和缩放。

## 使用 Dapr actors 运行应用

TrafficControlService 有一个基于 Dapr actors 的替代实现。

TrafficControlService 中的 `TrafficController` 对 `VehicleEntry` 和 `VehicleExit` 方法各有两个实现。上面两个方法包含处理车辆登记和使用状态管理构建块存储车辆状态的全部代码。下面两个方法则使用 `VehicleActor` 来完成所有工作。每登记一辆车都会创建一个新的 `VehicleActor` 实例。actor 不使用状态管理构建块，而是使用其内置的 `StateManager`。

你可以在文件 `src/TrafficControlService/Actors/VehicleActor.cs` 中找到 actor 的代码。

要使用基于 actor 的实现，请取消控制器顶部定义 `USE_ACTORMODEL` 符号那一行语句的注释：

```csharp
#define USE_ACTORMODEL
```

现在你可以像之前一样重新启动应用。行为完全相同，但你会看到 TrafficControlService 的日志由 `VehicleActor` 输出：  

![](img/logging-trafficcontrolservice-actors.png)

## 在 Kubernetes 上运行应用

执行以下步骤，在 Kubernetes 上运行示例应用：

1. 确保已按照 [Dapr 文档](https://docs.dapr.io/operations/hosting/kubernetes/kubernetes-deploy/)中的说明，在 Kubernetes 集群上安装了 Dapr。

1. 打开一个新的命令行窗口。

1. 将当前目录切换到本仓库的 `src/k8s` 目录。

1. 运行 `build-docker-images.ps1` 脚本。该脚本会为所有服务构建 Docker 镜像，并构建一个在 Kubernetes 上运行时使用的自定义 Mosquitto 镜像。

1. 执行 `start.ps1` 脚本。所有服务都会在 `dapr-trafficcontrol` 命名空间中创建。

你可以通过查看容器日志来检查一切是否正常运行。有多种方法可以做到这一点。这里使用 Docker CLI：

1. 找出服务的容器 Id：

    ```console
    docker ps
    ```

  > 每个服务会运行 2 个容器：服务本身和 Dapr sidecar。请确保选择的是运行 .NET 服务的容器 Id，而不是 Dapr sidecar 的。

1. 查看每个服务的日志（将 Id 替换为你的某个服务的 Id）：

    ```console
    docker logs e2ed262f836e
    ```

要查看 FineCollectionService 发送的电子邮件，打开浏览器访问 [http://localhost:30000](http://localhost:30000)。

要停止应用并从 Kubernetes 集群中移除所有内容，执行 `stop.ps1` 脚本。

## 故障排查

### 保留端口问题

如果你在启用了 Hyper-V 的 Windows 上，可能会遇到无法使用服务所用端口（一个或多个）的问题。这可能与 Hyper-V 过于激进的端口保留有关。你可以执行以下命令来检查是否属于这种情况：

```powershell
netsh int ipv4 show excludedportrange protocol=tcp
```

如果你在输出中看到一个或多个端口显示为保留状态，请在管理员终端中执行以下命令来修复：

```powershell
dism.exe /Online /Disable-Feature:Microsoft-Hyper-V
netsh int ipv4 add excludedportrange protocol=tcp startport=6000 numberofports=3
netsh int ipv4 add excludedportrange protocol=tcp startport=3600 numberofports=3
netsh int ipv4 add excludedportrange protocol=tcp startport=3700 numberofports=3
dism.exe /Online /Enable-Feature:Microsoft-Hyper-V /All
```

### 在 Kubernetes 中运行

如果你在尝试于 Kubernetes 上运行应用时遇到任何错误，请仔细确认是否已将 Dapr 安装到 Kubernetes 集群中。你可以在命令行窗口中执行命令 `dapr status -k` 来检查。你应该会看到类似下面的内容：

```console
  NAME                   NAMESPACE    HEALTHY  STATUS   REPLICAS  VERSION  AGE  CREATED
  dapr-placement-server  dapr-system  True     Running  1         1.5.0    14d  2021-11-17 20:40.01
  dapr-operator          dapr-system  True     Running  1         1.5.0    14d  2021-11-17 20:40.00
  dapr-sidecar-injector  dapr-system  True     Running  1         1.5.0    14d  2021-11-17 20:40.00
  dapr-sentry            dapr-system  True     Running  1         1.5.0    14d  2021-11-17 20:40.00
  dapr-dashboard         dapr-system  True     Running  1         0.9.0    14d  2021-11-17 20:40.00
```

如果你的集群中未正确安装 Dapr，你会看到这条消息：

```console
No status returned. Is Dapr initialized in your cluster?
```

在这种情况下，在命令行窗口中执行命令 `dapr init -k` 安装 Dapr。

## 面向 .NET 开发者的 Dapr

如果你想进一步了解 Dapr，可以阅读这本由本示例应用作者之一合著的书籍：

![Dapr for .NET Developers](img/dapr-for-net-devs-cover-thumb.png)

[下载 PDF](https://aka.ms/dapr-ebook)  |  [在线阅读](https://docs.microsoft.com/dotnet/architecture/dapr-for-net-developers/?WT.mc_id=DT-MVP-5001823)

虽然本书面向 .NET 开发者，但它涵盖了 Dapr 的所有概念和通用 API。因此对于使用其他技术栈的开发者应该同样有用。

## 免责声明

本仓库中的代码并非生产级别，也缺少任何自动化测试。它有意保持尽可能简单（KISS）。其主要目的是演示若干 Dapr 概念，而不是作为一个可以直接投入生产的完整应用。

作者不对因使用本代码而直接或间接造成的损害承担任何责任。
