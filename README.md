### MauiAppTempoAgora

Aplicativo de clima em tempo real desenvolvido com **.NET MAUI**, utilizando a API OpenWeatherMap para consultar condições meteorológicas de qualquer cidade. O app permite pesquisar o clima por nome da cidade ou obter automaticamente a localização do usuário via GPS, exibindo temperatura, sensação térmica, mínima, máxima, horários de nascer e pôr do sol, ícone ilustrativo e um mapa interativo do Windy.

#### Principais funcionalidades

* Consulta de clima por cidade.
* Localização automática via GPS.
* Reverse geocoding para identificar a cidade atual.
* Exibição de dados meteorológicos completos.
* Ícones oficiais do OpenWeatherMap.
* Mapa interativo integrado via WebView.
* Tratamento de exceções relacionadas à geolocalização.

#### Tecnologias e conceitos utilizados

* Consumo de API REST com `HttpClient`.
* Parsing de JSON com Newtonsoft.Json (`JObject`).
* Geolocalização e reverse geocoding no .NET MAUI.
* Conversão de timestamps Unix para horário local.
* Carregamento dinâmico de imagens por URL.
* Integração de WebView com mapa Windy.
* Gerenciamento de permissões de localização no Android.
* Configuração de token do Bing Maps no Windows.

#### Estrutura do projeto

* **Models/Tempo.cs**: modelo de dados meteorológicos.
* **Services/DataService.cs**: comunicação com a API OpenWeatherMap.
* **MainPage.xaml(.cs)**: interface e lógica principal da aplicação.
