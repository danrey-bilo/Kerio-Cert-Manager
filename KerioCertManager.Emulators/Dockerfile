# Демо-стенд: эмулятор Key Manager Plus и серверов Kerio Connect. Контекст сборки — корень репозитория.
# ⚠ Не для боя: учебный УЦ, известные пароли.
FROM mcr.microsoft.com/dotnet/sdk:11.0@sha256:65f3c7c6a25a239ab3e6719f2896147e7b68242ff2d8818dd70498bde6ef8bea AS build
WORKDIR /src
COPY ["Directory.Build.props", "Directory.Packages.props", "global.json", "./"]
COPY ["KerioCertManager.Emulators/", "KerioCertManager.Emulators/"]
RUN dotnet publish "KerioCertManager.Emulators/KerioCertManager.Emulators.csproj" -c Release -o /publish /p:UseAppHost=false

# Не chiseled: эмулятору нужен системный пакет корней, чтобы собрать пакет доверия для сервиса.
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble@sha256:446dbac5f41166b69462c29c109999b5bfc893993c4fe112cfe4a25e953272c5
WORKDIR /app
COPY --from=build /publish .
ENV EMULATOR_DATA=/data
RUN mkdir -p /data && chown "$APP_UID" /data
VOLUME ["/data"]
USER $APP_UID
EXPOSE 8080 6565 4041 4042 993 995
ENTRYPOINT ["dotnet", "KerioCertManager.Emulators.dll"]
