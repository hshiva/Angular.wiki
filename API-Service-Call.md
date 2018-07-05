private HttpResponseMessage RetrySaveData(dynamic adData)
{
   HttpResponseMessage respnose =null;
var _serverEndPoint ="http://localHost:2000/api/"
   var uriBuilder = new UriBuilder(_serverEndPoint);
uriBuilder.Path += "/COntrollerName";

var baseRequest = new BaseRequest(_accessTokenResponse.AccessToken, uriBuilder.ToString(), "application/json");
            response = new Retry<HttpResponseMessage>().RetryWithDelay(_adServiceClient.SaveAnalyticalDataTransfer(analyticalDataContract, baseRequest, HttpMethod.Post));
            return response;
}


-------------------------
public BaseRequest(string authorization, string baseUrl, string contentType)
        {
            Authorization = authorization;
            BaseUrl = baseUrl;
            ContentType = contentType;
            Validate();
        }
---------------------

private void Validate()
        {
            if (string.IsNullOrWhiteSpace(Authorization))
            {
                throw new ArgumentNullException(nameof(Authorization));
            }

            if (string.IsNullOrWhiteSpace(BaseUrl))
            {
                throw new ArgumentNullException(nameof(BaseUrl));
            }

            if (string.IsNullOrWhiteSpace(ContentType))
            {
                throw new ArgumentNullException(nameof(ContentType));
            }
        }
    }


