[AWS Documentation for `GetItem`](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_GetItem.html)

> Note: this functionality is also wrapped up in [@saibotsivad/dynamodb](https://github.com/saibotsivad/dynamodb).

Here is a simple function you can copy+paste into your project:

```js
import { createAwsSigner } from 'sign-aws-requests'
import { post } from 'httpie'

export const dynamodb = credentials => {
	const sign = createAwsSigner({
		config: {
			service: 'dynamodb',
			...credentials
		}
	})
	return async (action, body) => {
		const request = {
			url: `https://dynamodb.${credentials.region}.amazonaws.com`,
			method: 'POST',
			headers: {
				'Accept-Encoding': 'identity',
				'Content-Type': 'application/x-amz-json-1.1',
				'X-Amz-Target': `DynamoDB_20120810.${action}`,
				'Host': `dynamodb.${credentials.region}.amazonaws.com`,
			},
			body,
		}
		const { authorization, bodyString } = await sign(request)
		request.headers.Authorization = authorization
		request.body = bodyString
		return post(request.url, request)
	}
}
```

Then you would use it like this:

```js
const db = dynamodb({
	region: 'us-east-1',
	secretAccessKey: 'wJalrXUtnFEMI/K7MDENG+bPxRfiCYEXAMPLEKEY',
	accessKeyId: 'AKIDEXAMPLE'
})

const value = await db('GetItem', {
	TableName: 'my-cool-table',
	Key: {
		id: { S: 'abc123' }
	}
})
```
