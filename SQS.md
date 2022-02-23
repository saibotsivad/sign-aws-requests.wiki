[AWS Documentation for `SendMessage`](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessage.html)

Here is a simple function you can copy+paste into your project:

```js
import { createAwsSigner } from 'sign-aws-requests'
import { post } from 'httpie'

export const initializeSqs = credentials => {
	const sign = createAwsSigner({
		config: {
			service: 'sqs',
			...credentials
		}
	})
	return async (action, body) => {
		const request = {
			url: `https://sqs.${credentials.region}.amazonaws.com`,
			method: 'POST',
			headers: {
				'Content-Type': 'application/x-www-form-urlencoded',
				'Host': `sqs.${credentials.region}.amazonaws.com`,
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
const sqs = initializeSqs({
	region: 'us-east-1',
	secretAccessKey: 'wJalrXUtnFEMI/K7MDENG+bPxRfiCYEXAMPLEKEY',
	accessKeyId: 'AKIDEXAMPLE'
})
// ...
const response = await sqs('SendMessage', {
	MessageBody: 'this is a test message'
})
```
