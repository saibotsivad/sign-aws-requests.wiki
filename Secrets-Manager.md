[AWS Documentation for `GetSecretValue`](https://docs.aws.amazon.com/secretsmanager/latest/apireference/API_GetSecretValue.html)

Here is a simple function you can copy+paste into your project:

```js
import { createAwsSigner } from 'sign-aws-requests'
import { post } from 'httpie'

export const secretsManager = credentials => {
	const sign = createAwsSigner({
		config: {
			service: 'secretsmanager',
			...credentials
		}
	})
	return async (action, body) => {
		const request = {
			url: `https://secretsmanager.${credentials.region}.amazonaws.com`,
			method: 'POST',
			headers: {
				'Accept-Encoding': 'identity',
				'Content-Type': 'application/x-amz-json-1.1',
				'X-Amz-Target': `secretsmanager.${action}`,
				'Host': `secretsmanager.${credentials.region}.amazonaws.com`,
			},
			body: JSON.stringify(body)
		}
		const { authorization } = await sign(request)
		request.headers.Authorization = authorization
		return post(request.url, request)
	}
}
```

Then you would use it like this:

```js
const secrets = secretsManager({
	region: 'us-east-1',
	secretAccessKey: 'wJalrXUtnFEMI/K7MDENG+bPxRfiCYEXAMPLEKEY',
	accessKeyId: 'AKIDEXAMPLE'
})

const value = await secrets('GetSecretValue', { SecretId: 'test/foo/pants' })
```

**Note:** if you are using this within an AWS Lambda and want to use the IAM permissions assigned to the Lambda, you'll need to add one more header:

```
'X-Amz-Security-Token': process.env.AWS_SESSION_TOKEN
```