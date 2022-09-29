# houseqr: serverless QR generator for house URLs
> [API Endpoint](https://api.vvplus.cc/houseqr): `https://api.vvplus.cc/houseqr`

A simple `node.js` serverless service intended for the AWS lambda platform. 

- The service accepts a UUID, which in practical usage signifies the unique identifier for a particular house

- The service accepts a house UUID.
- responds with a fixed-size image containing a QR code.

The QR code encodes the `URL` to the s3-hosted QR code image file.

```mermaid
graph LR

U([User]) ---> | getqr/UUID | A[API Gateway]
A --> | UUID | C{Is QR already in S3?}

subgraph L[AWS Lambda]
C --> |yes| I[Respond with Image URL]
C --> |no| G[Generate QR Image]
G --> S[Store in S3]
S --> I
end

I ---> | image file | U
```

## Important
- [Key Reference: Very similar project](https://github.com/Odai-Atef/QR-Nodejs-AWS-Lambda-Function/blob/master/index.js)
- [Building Lambdas with Turborepo using Serverless Framework](https://github.com/AnomalyInnovations/serverless-typescript-starter) (we'll see how this goes)
- Probably use this library: [qrcode](https://www.npmjs.com/package/qrcode)
- Error correction level must be High