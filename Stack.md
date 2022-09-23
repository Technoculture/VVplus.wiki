```mermaid
graph LR

subgraph P[Planetscale]
SQ[MySQL DB]
end

subgraph B[Node Backend]
ORM[Prisma ORM]
T[Trpc Typesafe API]
ORM --> SQ
T --> ORM
end

subgraph AWS
Dom[Route 53] 
CDN[Cloudfront CDN]
S3[S3 File Storage]

S3 --> CDN
CDN --> Dom
end

subgraph NF[Nextjs Frontend App]
BF[Babylon Fetch]
RQ[React Query]
TF[Trpc]
Z[Zustand Global State]
L[LocalStore]
C[3D Canvas]

RQ --> TF
Z --> L

RQ --> C
Z --> C
end

Dom --> BF
TF --> T

```

