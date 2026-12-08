---
title: 使用Commerce CLI同步馈送
description: 了解如何使用Commerce CLI命令管理Adobe Commerce SaaS服务中[!DNL data export extension]的馈送和同步进程。
autotag-review: '2026-06-17T15:08:59.000Z'
exl-id: 1ebee09e-e647-4205-b90c-d0f9d2cac963
TQID: 'https://experienceleague.adobe.com/Vi8hMKOBjTPkSQp0t8DCkjZsJ8s3Q5GSbSXyX2gmWRo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 69371fbfb89e5ac26d4d75275df4ec5fb511b828
workflow-type: tm+mt
source-wordcount: '833'
ht-degree: 0%
---
# 使用Commerce CLI同步馈送

使用`saas:resync` CLI命令可以管理[!DNL Adobe Commerce] SaaS服务的数据同步。

>[!NOTE]
>
>`saas:resync`命令还适用于[!DNL Adobe Commerce Optimizer Connector]源，如`products`、`categories`和`priceBooks`。 有关连接器馈送和索引器名称的完整列表，请参阅[支持的馈送](../aco-connector/reference/connector-reference.md#supported-feeds)。

Adobe不建议定期使用`saas:resync`命令。 使用该命令的典型情况包括：

- 初始同步
- 更改[SaaS数据空间ID](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/config/services/saas)后，将数据同步到新数据空间
- 故障排除

监视`var/log/saas-export.log`文件中的同步操作。

## 初始同步

>[!NOTE]
>
>启用实时搜索或产品推荐后，初始同步会自动运行。 不需要手动命令。
>
>对于[!DNL Adobe Commerce Optimizer Connector]部署，`aco:config:init`命令通过使所有连接器馈送索引器失效来计划初始完全同步。 请参阅[启用 [!DNL Commerce Optimizer] 集成](../aco-connector/get-started.md#enable-the-adobe-commerce-optimizer-integration)和[管理与 [!DNL Commerce Optimizer]](../aco-connector/data-sync-status.md)的同步。

当从命令行触发`saas:resync`时，根据目录大小，数据更新可能需要几分钟到几小时的时间。

馈送同步可以按任意顺序运行 — 它们之间没有硬依赖关系。 以下序列首先从范围数据开始，这是一个逻辑起点，因为范围定义了其他馈送引用的存储视图。

```shell
bin/magento saas:resync --feed scopesWebsite
bin/magento saas:resync --feed scopesCustomerGroup
bin/magento saas:resync --feed productAttributes
bin/magento saas:resync --feed categories
bin/magento saas:resync --feed products
bin/magento saas:resync --feed prices
bin/magento saas:resync --feed variants
bin/magento saas:resync --feed productoverrides
```

>[!NOTE]
>
>您的环境可能不包括此序列中的每个馈送。 有关完整信息源列表、CLI信息源名称和模块要求，请参阅[支持的信息源](reference/feed-table-reference.md#supported-feeds)。

## 命令选项

`saas:resync`命令支持各种同步操作：

- 按SKU进行部分同步
- 恢复中断的同步
- 在不同步的情况下验证数据

查看所有命令选项和标志：

```shell
bin/magento saas:resync --help
```

有关选项说明和示例，请参阅以下部分。

>[!NOTE]
>
>有关管理导出处理的高级选项，请参阅[自定义导出处理](customize-export-processing.md)。

## `--feed`

必需。 指定要重新同步的馈送实体。

`bin/magento saas:resync --help`文档命令选项和标志。 它不会列出您环境中可用的每个馈送。 有关包含CLI馈送名称、索引器ID和馈送表的完整馈送列表，请参阅[支持的馈送](reference/feed-table-reference.md#supported-feeds)。

>[!NOTE]
>
>已安装的模块决定了可以重新同步哪些馈送。 例如，`productOverrides`需要云、内部部署或Commerce as a Cloud Service上的[!DNL Adobe Commerce]，而`orders`需要销售订单模块。

>[!NOTE]
>
>`saas:resync`命令仅传输新项目、更新的项目和以前无法导出的项目。 跳过自上次导出以来内容哈希未更改的项目。

**示例：**

```shell
bin/magento saas:resync --feed products
```

## `--by-ids`

按其ID部分重新同步特定实体。 支持`products`、`productAttributes`、`productOverrides`、`prices`、`variants`和`categoryPermissions`馈送。

默认情况下，在使用`--by-ids`选项时，您会使用产品SKU值指定值。 要使用产品ID，请添加`--id-type=productId`选项。

>[!NOTE]
>
>与标准重新同步不同，`--by-ids`绕过哈希验证并强制将指定的实体提交到连接的Commerce服务，无论其内容在上次导出后是否发生更改。

**示例：**

```shell
bin/magento saas:resync --feed products --by-ids='ADB102,ADB111,ADB112'

bin/magento saas:resync --feed products --by-ids='1,2,3' --id-type='productId'
```

## `--cleanup-feed`

在重新索引并将数据发送到SaaS之前，请清理馈送索引器表。 仅支持`products`、`productAttributes`、`productOverrides`、`prices`、`variants`和`categoryPermissions`。

如果与`--dry-run`选项一起使用，则该操作将对所有项目执行试运行重新同步操作。

>[!WARNING]
>
>使用带有`cleanup-feed`选项的resync命令会清除本地馈送导出状态，这可能会导致同步不完整。 例如，[!DNL Adobe Commerce]中的实体删除可能未反映在连接的Commerce Services中，或者即使过时实体在[!DNL Adobe Commerce]中被删除或更新，它们仍可能保留在远程Commerce Services索引中。 此选项仅用于完全环境重建，例如在清理SaaS数据空间之后。

**示例：**

```shell
bin/magento saas:resync --feed products --cleanup-feed
```

## `--continue-resync`

恢复中断的重新同步操作。 仅支持`products`、`productAttributes`和`productOverrides`馈送。

命令没有检查点。 它在信息源表中已存在的最高实体ID之后继续，因此仅在有限的情况下可靠。

>[!WARNING]
>
>此选项适用于在后台未发生实体更新（例如，通过cron作业）时的初始重新同步。 具有较高ID的已更新实体会添加到馈送表中，并且命令会跳过该ID下的所有未同步实体。 在其他情况下，再次运行完全重新同步。

**示例：**

```shell
bin/magento saas:resync --feed productAttributes --continue-resync
```

## `--dry-run`

在不将馈送提交到SaaS且不保存到馈送表的情况下，运行馈送重新索引过程。 此选项对于识别数据集的任何问题很有用。

添加`EXPORTER_EXTENDED_LOG=1`环境变量以将有效负载保存到`var/log/saas-export.log`。

**示例：**

```shell
EXPORTER_EXTENDED_LOG=1 bin/magento saas:resync --feed products --dry-run
```

### 测试特定信息源项目

通过将`--by-ids`选项与扩展日志集合一起添加来测试特定馈送项目，以查看`var/log/saas-export.log`文件中生成的有效负载。

**示例：**

```shell
EXPORTER_EXTENDED_LOG=1 bin/magento saas:resync --feed products --dry-run --by-ids='ADB102,ADB111,ADB112'
```

### 测试所有馈送项目

默认情况下，在`resync --dry-run`操作期间提交的信息源仅包含新项目，或以前无法导出的项目。 要在要处理的信息源中包含所有项，请使用`--cleanup-feed`选项。

**示例：**

```shell
bin/magento saas:resync --feed products --dry-run --cleanup-feed
```

## `--force`

强制重新同步馈送项目，而不考虑其数据是否已更改，而不清除馈送导出状态。

>[!NOTE]
>
>需要[数据导出扩展](manage-extension.md#update-a-module-to-a-specific-version)的版本103.4.30或更高版本。

**示例：**

```shell
bin/magento saas:resync --feed products --force
```

## `--no-reindex`

将现有目录数据重新提交到[!DNL Commerce Services]而不重新编制索引。 与产品相关的信息源不支持。

行为因[导出模式](sync-overview.md#synchronization-modes)而异：

- 旧版模式：重新提交所有数据而不截断。
- 立即模式：忽略选项，仅同步更新/失败。

**示例：**

```shell
bin/magento saas:resync --feed productAttributes --no-reindex
```

>[!MORELIKETHIS]
>
> - [查看日志并排除故障](troubleshooting/logging.md) — 诊断数据导出和SaaS导出错误。
> - [疑难解答方案](troubleshooting/troubleshooting-scenarios.md) — 解决配置错误和意外的同步结果。
> - [同步的工作方式](sync-overview.md) — 了解同步模式和重试行为。
