# Dockerfile examples

These Chiseled Dockerfile examples package an existing Functions application. See the [Functions custom-container guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container?pivots=azure-functions) for build and deployment instructions.

Most examples prepare the app in a full SDK or runtime image, then copy it and the language runtime into the Functions base. The PowerShell example copies the app directly.

Use a `.dockerignore` to exclude `local.settings.json`, secrets, and local build output.

## Node.js 26

For a Node.js project with a `package-lock.json` checked into source control:

```dockerfile
# Build stage: install dependencies and prepare the application.
FROM node:26-bookworm AS build
WORKDIR /app
COPY . .
RUN npm ci
RUN npm run build --if-present && npm prune --omit=dev

# Final image: add Node.js and the application to the Functions base.
FROM mcr.microsoft.com/azure-functions/node:4-node26-chiseled
COPY --from=build /usr/local/bin/node /usr/local/bin/node
# Required by the official Node.js 26 binary.
COPY --from=build /usr/lib/x86_64-linux-gnu/libatomic.so.1* /usr/lib/x86_64-linux-gnu/

# Optional: uncomment to add a shell and basic tools.
# For additional OS packages, see README.md#how-to-add-os-packages-and-tools.
# COPY --from=busybox:uclibc /bin/busybox /bin/busybox
# RUN ["/bin/busybox", "--install", "-s", "/bin"]

ENV PATH="/usr/local/bin:${PATH}" \
    AzureFunctionsJobHost__Logging__Console__IsEnabled=true
WORKDIR /home/site/wwwroot
COPY --from=build /app/ ./
```

Packages containing compiled native code may require additional Linux libraries in the final image.

## .NET 11 isolated

Use this in a project directory containing one `.csproj`.

```dockerfile
# Build stage: compile and publish the application.
FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish *.csproj -c Release -o /app/publish

# Final image: add the .NET runtime and published application to the Functions base.
FROM mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated11.0-chiseled
COPY --from=mcr.microsoft.com/dotnet/aspnet:11.0 /usr/share/dotnet/ /usr/share/dotnet/

# Optional: uncomment to add a shell and basic tools.
# For additional OS packages, see README.md#how-to-add-os-packages-and-tools.
# COPY --from=busybox:uclibc /bin/busybox /bin/busybox
# RUN ["/bin/busybox", "--install", "-s", "/bin"]

ENV AzureFunctionsJobHost__Logging__Console__IsEnabled=true
WORKDIR /home/site/wwwroot
COPY --from=build /app/publish/ ./
```

## Python 3.15

Use your existing app's `requirements.txt`.

Copying `/usr/local` adds Python. The additional library copy keeps commonly used standard-library modules such as `ctypes`, `sqlite3`, and `bz2` working.

```dockerfile
# Build stage: install dependencies and prepare the application.
FROM python:3.15-slim-bookworm AS build
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir --target=/app/.python_packages/lib/site-packages -r requirements.txt
COPY . .

# Final image: add Python, required libraries, and the application to the Functions base.
FROM mcr.microsoft.com/azure-functions/python:4-python3.15-chiseled
COPY --from=build /usr/local/ /usr/local/
# Native libraries for compression, ctypes, SQLite, readline, and database modules.
COPY --from=build /usr/lib/x86_64-linux-gnu/libbz2.so.1.0* \
    /usr/lib/x86_64-linux-gnu/libffi.so.8* \
    /usr/lib/x86_64-linux-gnu/liblzma.so.5* \
    /usr/lib/x86_64-linux-gnu/libsqlite3.so.0* \
    /usr/lib/x86_64-linux-gnu/libreadline.so.8* \
    /usr/lib/x86_64-linux-gnu/libtinfo.so.6* \
    /usr/lib/x86_64-linux-gnu/libncursesw.so.6* \
    /usr/lib/x86_64-linux-gnu/libpanelw.so.6* \
    /usr/lib/x86_64-linux-gnu/libgdbm.so.6* \
    /usr/lib/x86_64-linux-gnu/libdb-5.3.so \
    /usr/lib/x86_64-linux-gnu/libuuid.so.1* \
    /usr/lib/x86_64-linux-gnu/

# Optional: uncomment to add a shell and basic tools.
# For additional OS packages, see README.md#how-to-add-os-packages-and-tools.
# COPY --from=busybox:uclibc /bin/busybox /bin/busybox
# RUN ["/bin/busybox", "--install", "-s", "/bin"]

ENV PATH="/usr/local/bin:${PATH}" \
    LD_LIBRARY_PATH="/usr/local/lib" \
    PYTHONPATH="/home/site/wwwroot/.python_packages/lib/site-packages" \
    AzureFunctionsJobHost__Logging__Console__IsEnabled=true
WORKDIR /home/site/wwwroot
COPY --from=build /app/ ./
```

Packages containing compiled native code may require additional Linux libraries; prepare them in the build stage and copy them into the final image.

## Java 25

Use this in a Maven-based Azure Functions project configured to compile for Java 25, for example with `<maven.compiler.release>25</maven.compiler.release>` in `pom.xml`.

This example uses Maven. For Gradle projects, use a Gradle build image or run `./gradlew azureFunctionsPackage` with JDK 25, then copy the packaged app from `build/azure-functions/<app-name>` instead of `target/azure-functions`.

```dockerfile
# Build stage: resolve dependencies and package the Functions application.
FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /src
COPY pom.xml ./
RUN mvn -B dependency:go-offline
COPY . .
RUN mvn -B clean package \
    && mkdir -p /app \
    && cp -a target/azure-functions/*/. /app/

# Final image: add Java 25 and the packaged application to the Functions base.
FROM mcr.microsoft.com/azure-functions/java:4-java25-chiseled
COPY --from=mcr.microsoft.com/openjdk/jdk:25-ubuntu \
    /usr/lib/jvm/msopenjdk-25-amd64/ /usr/lib/jvm/msopenjdk-25-amd64/

# Optional: uncomment to add a shell and basic tools.
# For additional OS packages, see README.md#how-to-add-os-packages-and-tools.
# COPY --from=busybox:uclibc /bin/busybox /bin/busybox
# RUN ["/bin/busybox", "--install", "-s", "/bin"]

ENV JAVA_HOME=/usr/lib/jvm/msopenjdk-25-amd64 \
    PATH="/usr/lib/jvm/msopenjdk-25-amd64/bin:${PATH}" \
    AzureFunctionsJobHost__Logging__Console__IsEnabled=true
WORKDIR /home/site/wwwroot
COPY --from=build /app/ ./
```

If the project produces more than one directory under `target/azure-functions`, replace the wildcard copy with the intended function app directory.

## PowerShell 7.6

```dockerfile
# Runtime donor stage: use the .NET version required by PowerShell 7.6.
FROM mcr.microsoft.com/dotnet/aspnet:10.0-resolute-chiseled-extra AS powershell-dotnet-runtime

# Final image: add the application to the PowerShell Functions base.
FROM mcr.microsoft.com/azure-functions/powershell:4-powershell7.6-chiseled

# Optional for PowerShell 7.6 because this Functions base already includes .NET 10.
# For another PowerShell version, use the .NET runtime version that it requires.
COPY --from=powershell-dotnet-runtime /usr/share/dotnet /usr/share/dotnet

# Optional: uncomment to add a shell and basic tools.
# For additional OS packages, see README.md#how-to-add-os-packages-and-tools.
# COPY --from=busybox:uclibc /bin/busybox /bin/busybox
# RUN ["/bin/busybox", "--install", "-s", "/bin"]

ENV AzureFunctionsJobHost__Logging__Console__IsEnabled=true
WORKDIR /home/site/wwwroot
COPY . .
```

Add a compatible PowerShell CLI separately only if your function explicitly starts a `pwsh` process.

## Add Bash with Chisel

Save this as `Dockerfile.bash`. It adds Bash to the public Node.js 26 base.

For background on small package slices and the package name and version information used by security scanners, see [.NET's guide to adding packages to Chiseled images](https://github.com/dotnet/dotnet-docker/blob/main/documentation/ubuntu-chiseled.md#how-do-i-install-additional-packages-on-chiseled-images).

The current Functions Chiseled images documented here use Ubuntu 26.04 (Resolute), so the following discovery commands use the `ubuntu-26.04` Chisel release.

Slice names generally use `<package>_<slice>`. For example, `bash_bins` selects the `bins` slice from the `bash` package. It adds the Bash executables and automatically includes essential slices such as the Bash configuration, copyright information, C library, and terminal library.

Use the [Chisel Releases Navigator](https://canonical.github.io/chisel-releases-navigator/) or `chisel find --release ubuntu-26.04 bash` to discover names. Run `chisel info --release ubuntu-26.04 bash_bins` to inspect the files and essential slices before adding it.

```dockerfile
# Select the Functions Chiseled image to extend.
# Docker build argument documentation: https://docs.docker.com/build/building/variables/
ARG FUNCTIONS_BASE=mcr.microsoft.com/azure-functions/node:4-node26-chiseled
FROM ${FUNCTIONS_BASE} AS functions-base

# Use a full Ubuntu image to acquire Chisel and assemble the additional package slices.
FROM buildpack-deps:resolute-curl AS packages
# Find the latest Chisel releases: https://github.com/canonical/chisel/releases
ARG CHISEL_VERSION=v1.5.1
# Find the latest chisel-wrapper releases: https://github.com/canonical/rocks-toolbox/releases
ARG CHISEL_WRAPPER_VERSION=v1.2.1
# Install Chisel's dependencies.
RUN apt-get update && apt-get install -y --no-install-recommends file \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /tmp
# Install Chisel and chisel-wrapper.
RUN curl -fSLO "https://github.com/canonical/chisel/releases/download/${CHISEL_VERSION}/chisel_${CHISEL_VERSION}_linux_amd64.tar.gz" \
    && curl -fsSL "https://github.com/canonical/chisel/releases/download/${CHISEL_VERSION}/chisel_${CHISEL_VERSION}_linux_amd64.tar.gz.sha384" | sha384sum -c - \
    && tar -xzf "chisel_${CHISEL_VERSION}_linux_amd64.tar.gz" -C /usr/local/bin chisel \
    && curl -fsSL "https://raw.githubusercontent.com/canonical/rocks-toolbox/${CHISEL_WRAPPER_VERSION}/chisel-wrapper" -o /usr/local/bin/chisel-wrapper \
    && chmod +x /usr/local/bin/chisel-wrapper

# Read the Ubuntu version and preserve the base image's package list.
COPY --from=functions-base /etc/os-release /tmp/functions-os-release
COPY --from=functions-base /var/lib/dpkg/status /rootfs/var/lib/dpkg/status
# Install the Bash slice and update the package list used by security scanners.
RUN . /tmp/functions-os-release && test "$ID" = ubuntu \
    && chisel-wrapper --generate-dpkg-status /rootfs/var/lib/dpkg/status -- \
        --release "ubuntu-${VERSION_ID}" --root /rootfs bash_bins

# Copy the assembled filesystem into the Functions image while preserving its startup and configuration.
FROM functions-base
COPY --from=packages /rootfs/ /
```

Build the extended base:

```bash
docker build --platform linux/amd64 -f Dockerfile.bash -t functions-node26-with-bash .
```

Then replace the final Functions `FROM` in the Node.js example with `FROM functions-node26-with-bash` and build your app as usual.

For another runtime, pass its image reference with `--build-arg FUNCTIONS_BASE=<image-reference>`. Chisel selects packages using the Ubuntu version of the Functions image, not the temporary tools image. Chisel must have slice definitions for the selected release. For other packages, replace `bash_bins` with the required [slice names](https://github.com/canonical/chisel-releases).

## Build and run

From your project directory:

```bash
docker build --pull --platform linux/amd64 -t my-functions-app .
docker run --rm -p 127.0.0.1:8080:80 my-functions-app
```

Omit `--pull` when using the locally built `functions-node26-with-bash` as the base.

Invoke your app's HTTP route at `http://localhost:8080/api/<route>`.
