# `houseqr` lambda

A simple node.js serverless service intended for the AWS lambda platform. The service accepts a 16-bit UUID, which in practical usage signifies the unique identifier for a particular house. The service accepts a house UUID, and in turn responds with a fixed size image containing an QR code.

The QR code encodes the `url` to the s3-hosted QR code image file.

```mermaid
graph LR

U([User]) --> | getqr/uuid | A[API Gateway]
A --> | uuid | L
L --> | image file | U

subgraph L[AWS Lambda]
C --> D
end
```