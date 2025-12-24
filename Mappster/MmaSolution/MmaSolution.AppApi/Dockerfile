# See https://aka.ms/customizecontainer to learn how to customize your debug container and how Visual Studio uses this Dockerfile to build your images for faster debugging.

# This stage is used when running from VS in fast mode (Default for Debug configuration)
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080
EXPOSE 8081


# This stage is used to build the service project
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["MmaSolution/MmaSolution.AppApi/MmaSolution.AppApi.csproj", "MmaSolution/MmaSolution.AppApi/"]
COPY ["MmaSolution/MmaSolution.EntityFramework/MmaSolution.EntityFramework.csproj", "MmaSolution/MmaSolution.EntityFramework/"]
COPY ["MmaSolution/MmaSolution.Core/MmaSolution.Core.csproj", "MmaSolution/MmaSolution.Core/"]
COPY ["MmaSolution/MmaSolution.Common/MmaSolution.Common.csproj", "MmaSolution/MmaSolution.Common/"]
COPY ["MmaSolution/MmaSolution.Services/MmaSolution.Services.csproj", "MmaSolution/MmaSolution.Services/"]
COPY ["MmaSolution/MmaSolution.ProxyServices/MmaSolution.ProxyServices.csproj", "MmaSolution/MmaSolution.ProxyServices/"]
RUN dotnet restore "./MmaSolution/MmaSolution.AppApi/MmaSolution.AppApi.csproj"
COPY . .
WORKDIR "/src/MmaSolution/MmaSolution.AppApi"
RUN dotnet build "./MmaSolution.AppApi.csproj" -c $BUILD_CONFIGURATION -o /app/build

# This stage is used to publish the service project to be copied to the final stage
FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./MmaSolution.AppApi.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

# This stage is used in production or when running from VS in regular mode (Default when not using the Debug configuration)
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "MmaSolution.AppApi.dll"]