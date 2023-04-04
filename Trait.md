### DbTrait
DbTrait.php use for data pagination
> Available methods
- _setDefaultLimit(limit)_
  - set default limit pagination data
- _limiter(model , defaultLimit = 10)_
    - set limit record for model
    - **@param** Illuminate\Database\Eloquent\Builder model
    - **@param** int defaultLimit
    - **@return** Illuminate\Database\Eloquent\Builder

> Example use

```
use App\Traits\DbTrait;

class BlogService {
    use DbTrait;

    /** function to get data blogs */
    ...
        $blogs = Blog::where('title', 'like','%lumen%');
        $this->limiter($blogs);
        $results = $blogs->get();
    ...
}

```

### StaticResponseTrait
StaticResponseTrait.php use for generalization response code, actually extend function from [App\Libraries\ApiResponse](https://github.com/Bataxdev/lumen-base-app/wiki/Library#apiresponse)

> Available methods
- _fakeResponse(status = 200, message, data)_
    - To make fake response for testing
    - **@param** *status* code
    - **@param** *message* message response
    - **@param** *data* data response
    - **@return** array
- _response301(appendText, appendTextdir)_
    - To make response 301 (move permanently)
    - **@param** *appendText* append text direction to response
    - **@param** *appendTextDir* text
    - **@return** array
- _response400(appendText, appendTextdir)_
    - To make response 400 (bad request)
    - **@param** *appendText* append text direction to response
    - **@param** *appendTextDir* text
    - **@return** array
- _response401()_
    - To make response 401 (error Unauthorized)
    - **@param** array
- _response404(appendText, appendTextdir)_
    - To make response 404 (error not found)
    - **@param** *appendText* append text direction to response
    - **@param** *appendTextDir* text
    - **@return** array
- _response500(appendText, data)_
    - To make response 404 (server error)
    - **@param** *appendText*append text to response
    - **@return** array
> Example use

```
use App\Traits\StaticResponseTrait;

class BlogService {
    use StaticResponseTrait;

    /** function to get data blog by id */
    ...
        $result = Blog::findOrFail($req->id);
        if(empty($result) $this->response400('Sorry, data request not found')
    ...
}

```
### UploadTrait
UploadTrait.php use for Upload Image,File,Video into server
> Available methods
- _uploadImage(Request req,array options)_
     * @param req Illuminate\Http\Request;
     * @param options array, options available:
        - file: string - Attribute image request, default: image
        - size: array - final size [x,y] default: [300,300]
        - path: string - Destination path
        - permission: integer - set permission folder of destination path, default: 777,
        - rules: string - Laravel validation format
     * @return array Image Attributes
- _uploadFile(Request req,array options)_
     * @param req Illuminate\Http\Request;
     * @param options array, options available:
        - file: string - Attribute request, default: file
        - path: string - Destination path
        - permission: integer - set permission folder of destination path, default: 777,
     * @return array
- _listPath(path, flag)_
     get list directory or file in path
     * path string
     * flag integer, available :
       - GLOB_ONLYDIR
       - GLOB_MARK
     * @return array

### TerbilangTrait
TerbilangTrait.php use for convert an integer,double into string spelling based on Indonesian
> Available methods
- _terbilang(value)_
  * @param value integer,double convert into string
  * @return string
