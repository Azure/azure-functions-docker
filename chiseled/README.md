# Azure Functions Chiseled images

Chiseled images let you build a smaller, purpose-built Azure Functions container. They are built on Microsoft's [.NET Ubuntu Chiseled images](https://github.com/dotnet/dotnet-docker/blob/main/documentation/ubuntu-chiseled.md), with the Functions host, selected language worker, and extension bundles added. You add your application, its language runtime (for example, Node.js 26 or .NET 11), and any additional dependencies it needs.

See the [Dockerfile examples](dockerfiles.md) to add a runtime and package your existing app. If you run into problems, [open a GitHub issue](https://github.com/Azure/azure-functions-docker/issues).

## Available images

Use the tag matching your app's runtime version. Each runtime links to its MCR page for image details and additional tags.

| Runtime | Chiseled tags |
|---|---|
| [Node.js](https://mcr.microsoft.com/en-us/product/azure-functions/node/tags) | `4-node24-chiseled`, `4-node26-chiseled` |
| [Python](https://mcr.microsoft.com/en-us/product/azure-functions/python/tags) | `4-python3.14-chiseled`, `4-python3.15-chiseled` |
| [.NET isolated](https://mcr.microsoft.com/en-us/product/azure-functions/dotnet-isolated/tags) | `4-dotnet-isolated10.0-chiseled`, `4-dotnet-isolated11.0-chiseled` |
| [Java](https://mcr.microsoft.com/en-us/product/azure-functions/java/tags) | `4-java25-chiseled` |
| [PowerShell](https://mcr.microsoft.com/en-us/product/azure-functions/powershell/tags) | `4-powershell7.6-chiseled` |

## What changes with Chiseled?

For .NET 11, Node.js 26, and Python 3.15, use the Chiseled runtime tags listed above. Standard floating tags such as `4-node26` and `4-dotnet-isolated11.0` are not published. The comparison below explains what changes when moving from a Standard image.

| | Standard | Chiseled |
|---|---|---|
| Functions host and language worker | Included | Included |
| Application language runtime | Included | Customer supplies it |
| OS and packages | Fuller distribution | Minimal Ubuntu packages; no shell or package manager. Customer can add packages and tools. |
| Application dependencies | Customer supplies them | Customer supplies them |

Moving to Chiseled requires adding your language runtime and any libraries your app needs in addition to changing the `FROM`. See the [Dockerfile examples](dockerfiles.md) for more details.

## Add a language runtime

Copy the runtime from another image into the Functions base. For example, these steps add Node.js 26 and its required `libatomic` library:

```dockerfile
FROM node:26-bookworm AS runtime
FROM mcr.microsoft.com/azure-functions/node:4-node26-chiseled
COPY --from=runtime /usr/local/bin/node /usr/local/bin/node
COPY --from=runtime /usr/lib/x86_64-linux-gnu/libatomic.so.1* /usr/lib/x86_64-linux-gnu/
ENV PATH="/usr/local/bin:${PATH}"
```

The [complete Node.js example](dockerfiles.md#nodejs-26) also builds and copies your application. The same page includes examples for [.NET](dockerfiles.md#net-11-isolated), [Python](dockerfiles.md#python-315), [Java](dockerfiles.md#java-25), and [PowerShell](dockerfiles.md#powershell-76).

## Add OS packages and tools

Choose the approach that fits what you need:

- **Chisel package slices** add selected files from Ubuntu packages and their required dependencies. For example, `bash_bins` adds Bash. The [complete Chisel example](dockerfiles.md#add-bash-with-chisel) selects the Ubuntu release from the Functions image and preserves its package inventory and startup settings.
- **BusyBox** adds a shell and basic commands such as `ls` and `cat`; it does not install Ubuntu packages or provide a full Bash environment. Uncomment these steps in any of the [runtime examples](dockerfiles.md):

```dockerfile
COPY --from=busybox:uclibc /bin/busybox /bin/busybox
RUN ["/bin/busybox", "--install", "-s", "/bin"]
```

## Control your dependencies and updates

You own the language runtime, libraries, and application packages you add, giving you control over their versions and patch schedule. When a fix is available for one of those components, you can update, rebuild, and deploy your image without waiting for a new Functions base image. Microsoft continues to update the Functions host and OS components included in the base.

For deployment steps, use the [Functions custom-container guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container?pivots=azure-functions). Check [Functions language support](https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions) to see whether your language version is in preview or generally available.
