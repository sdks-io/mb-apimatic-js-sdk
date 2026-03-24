
# Getting Started with MINDBODY Public API

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install mb-apimatic-sdk@1.0.0
```

For additional package details, see the [Npm page for the mb-apimatic-sdk@1.0.0 npm](https://www.npmjs.com/package/mb-apimatic-sdk/v/1.0.0).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| customHeaderAuthenticationCredentials | [`CustomHeaderAuthenticationCredentials`](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The credential object for customHeaderAuthentication |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import { Client } from 'mb-apimatic-sdk';

const client = new Client({
  customHeaderAuthenticationCredentials: {
    'API-Key': 'API-Key'
  },
  timeout: 0,
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'mb-apimatic-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'mb-apimatic-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/environment-based-client-initialization.md) section for details.

## Authorization

This API uses the following authentication schemes.

* [`API-Key (Custom Header Signature)`](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)

## List of APIs

* [Appointment](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/appointment.md)
* [Class](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/class.md)
* [Client](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/client.md)
* [Cross Site](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/cross-site.md)
* [Enrollment](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/enrollment.md)
* [Payroll](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/payroll.md)
* [Pick a Spot](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/pick-a-spot.md)
* [Pricing Option](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/pricing-option.md)
* [Sale](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/sale.md)
* [Site](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/site.md)
* [Staff](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/staff.md)
* [User Token](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/controllers/user-token.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/environment-based-client-initialization.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/mb-apimatic-js-sdk/tree/1.0.0/doc/api-error.md)

