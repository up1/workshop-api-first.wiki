# Postman workshop

## Mock server
* [How a Postman mock server matches requests to saved examples](https://learning.postman.com/docs/designing-and-developing-your-api/mocking-data/matching-algorithm/)
   * Use x-mock-response-name

## Use [newman](https://www.npmjs.com/package/newman) to run in command line
* [HTML extra report](newman-reporter-htmlextra)
```
$npm i -g newman
$newman run <your collection file>
```

## Example of test scripts with Postman
* Manage flow
* Reuse request
* Retry fail case

### Reuse function in pre-request-script

Login and save token into env
```
MyHelpers = {
    login(pm, username, password) {
        const config = {
            method: 'POST',
            url: 'https://dummyjson.com/auth/login',
            header: {
                'Content-Type': 'application/json'
            },
            body: {
                mode: 'raw',
                raw: JSON.stringify({
                    username: 'kminchelle',
                    password: '0lelplR'
                })
            }
        };
         pm.sendRequest(config, (err, response) => {
            if (err) {
                console.log('Error:', err);
            } else {
                console.log('Pre-request script response:', response.json());
                pm.collectionVariables.set("USER_TOKEN", response.json().token);
            }
        });
    }
}
```

Use function
```
MyHelpers.login(pm,'','')
```

## Reuse function from Global variable
* Use [eval function !!](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval)
```
eval(postman.getGlobalVariable("SHARED_CODE"));
MyHelpers.login(pm, '', '');
```

## Convert Postman collection to Open API/Swagger
```
const res = pm.response.json();
const collection = JSON.stringify(res.collection);

pm.sendRequest({
    url: `https://demo.postmansolutions.com/postman2openapi`,
    method: 'POST',
    header: 'Content-Type:application/json',
    body: {
        mode: 'raw',
        raw: collection
    }
}, (err, res) => {
    pm.visualizer.set(`<textarea style="width: 100vw; height: 100vh; font-family: monospace;">${res.text()}</textarea>`);
});
```

### Reference websites
* [Adding External Libraries in Postman](https://blog.postman.com/adding-external-libraries-in-postman/)
* [Postman to K6](https://github.com/apideck-libraries/postman-to-k6)