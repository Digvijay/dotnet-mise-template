# STAGE 1: Base
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS dev-base

# STAGE 2: Development (Includes Mise)
FROM dev-base AS dev
RUN curl https://mise.run | sh
ENV PATH="/root/.local/bin:$PATH"
RUN echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
WORKDIR /workspace

# STAGE 3: Build
FROM dev-base AS build
WORKDIR /src
COPY . .
RUN dotnet publish "App.csproj" -c Release -o /app/publish

# STAGE 4: Production (Minimal, No Mise)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "App.dll"]
