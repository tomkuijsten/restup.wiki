## Controller creation types
You can choose to have one instance of your rest controller for the whole application cycle, or one per call. This is controlled by the RestController class attribute.

    [RestController(InstanceCreationType.Singleton)]
    [RestController(InstanceCreationType.PerCall)]

## REST verb
The return type of your method is used to determine the verb of the REST request it will respond to. There are four (duh!) available verb types:
* GetResponse (get)
* PostResponse (create)
* PutResponse (update)
* DeleteResponse (delete)

## Url matching
You can use the `UriFormatAttribute` on your method to define the uri you want to match on. All strings between `{` and `}` will be handled as input parameter and should have a corresponding method parameter.

## FromBody
You can use the `FromBodyAttribute` on a method parameter. Restup will deserialize the http body  and use that as value for the parameter.

*Note: there can only be one `FromBodyAttribute` per method and it should always be the last parameter.*

## Methods used for REST request
All public methods in the controller which have the `UriFormatAttribute` and one of the verb responses as return type will be indexed as REST method.

## Serializing/deserializing
There are two content types supported: xml and json. The .NET internal xml serializer is used for XML. For Json I've used the incredible lib from Newtonsoft. By default all your types are serializable by both serializers. Just createa class/struct with properties and it will be serialized correctly.
### Http request
If your http request has a body, the "Content-Type" header is used to determine the serializer.
### Http response
If your controller method returns a GetResponse, the http request header "Accept" is used to determine the serializer.

*Note: all serializers default to Json if headers are missing.*