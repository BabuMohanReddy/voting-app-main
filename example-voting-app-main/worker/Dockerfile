FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build

WORKDIR /source

# copy csproj and restore
COPY Worker.csproj .
RUN dotnet restore Worker.csproj

# copy everything else
COPY . .

# publish (point to csproj explicitly)
RUN dotnet publish Worker.csproj -c Release -o /app --no-restore

# final image
FROM mcr.microsoft.com/dotnet/runtime:7.0 AS runtime
WORKDIR /app
COPY --from=build /app ./
ENTRYPOINT ["dotnet", "Worker.dll"]

