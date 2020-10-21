# **DefaultNovaPoshtaGateway**

This class allows to create requests to **Nova Posta** API and implements **INovaPoshtaGateway** interface fields.
## Properties:
* ApiKey - store your own API key;
* Url - API domain;
* Version - supported API version;
* SerializationHelper - determinates client serialization type. Current version 1.0.7 support only JSON serialization, which implemented via **JsonSerializationHelper** from _Baroque.NovaPoshta.Client.Serialization_ namespace.
* HttpRequestHelper - HTTP request helper. Allow gateway class creates HTTP requests. Default gateway use **HttpRequestHelper** from _Baroque.NovaPoshta.Client.Http_;

## Methods:
* SetVersion - change supported API version;
* SetSerializationHelper - set another serialization helper. **JsonSerializationHelper** serialization helper are using by default;
* CreateRequest - Create request to Nova Poshta API. Receive requests in request envelope and return API response in response envelope. To show you how to do request via **DefaultNovaPoshtaGateway **we'll use `GetCargoTypes() `method from **CommonService**.

            `var request = new RequestEnvelope<EmptyRequest>()`
            `{`
                `ApiKey = _novaPoshtaGateway.ApiKey,`
                `CalledMethod = "getCargoTypes",`
                `ModelName = MODEL`
            `};`

            `var response = _novaPoshtaGateway.CreateRequest<EmptyRequest, GetCargoTypesResponse>(request);`
            `return response;`
* CreateRequest - create request to Nova Poshta API. Receive serialized request and returns serialized API response.

## Events:
* RequestSerialized - runs added methods after request serialization. Implements **RequestSerialized** delegate.

`public delegate void RequestSerialized(object request, ref string serialized);`
* ResponseArrived - runs added methods after successful request creation and response arriving. Implements **ResponseArrived** delegate;

`public delegate void ResponseArrived(ref string data);`
* ResponseDeserialized - runs added methods after successfully response deserialization. Implements **ResponseDeserialized** delegate.

`public delegate void ResponseDeserialized(object deserialized, ref string response);`