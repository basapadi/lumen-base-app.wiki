### ApiResponse
> Available methods
- _make(status, message = 'OK', data)_
    - Make array data into json response
    - **@param**  *status* status code
    - **@param**  *message* message
    - **@param**  *data* data
    - **@return** array
- _setIncludeData(data)_
    - Append additional data to response
    - **@param** *data* array data
    - **@return** array
- _setStatusCode(httpStatusCode, withHttpMessage = true)_
    - Set status code response
    - **@param**  *data* array data
- _setMessage(httpMessage)_
    - Set message response
    - **@param** *httpMessage* string message
- _setAppendMessage(appendMsg, direction = 'list')_
    - set http status message by http status code
    - **@param** *appendMsg* string message
- _setAppendMessageDir(direction)_
    - set http status message with direction by http status code
    - **@param** *direction* string message

> Example use

```
use App\Traits\StaticResponseTrait;

class BlogService {
    use StaticResponseTrait;

    /** function to get data blogs */
    ...
        $results = Blog::all();
        return ApiResponse::make(true, 'Data loaded', $results);
    ...
}

```