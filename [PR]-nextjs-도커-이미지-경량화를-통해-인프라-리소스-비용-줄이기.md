o2o 팀은 MVP 단계 전까지 AWS EC2 t3 large(2 core, 8 GiB) 한 대에 점주 WEB, 사용자 WEB, 사용자 어플리케이션, 점주 어플리케이션, mongoDB, postgresSQL, Redis, Flyway, Grafana, Prometheus 를 띄우도록 결정했습니다.

![image (1)](https://github.com/user-attachments/assets/0905816f-90a8-4cda-8147-1606443e0b73)

그러다보니, 최대한 인프라 리소스 비용을 줄이는 것이 중요하다고 생각했는데요.

그러던 와중 사용자 WEB 의 도커 이미지 사이즈가 1.2GB 를 소비하고 있는 것을 발견했습니다.

![image (2)](https://github.com/user-attachments/assets/d9bd60ec-f960-4820-9fed-52d110eb81a9)
<img width="536" alt="큰 이미지 PNG" src="https://github.com/user-attachments/assets/f96a9fc7-0da7-41ec-b114-6f1c0f639d6e" />

- **yong7317/o2o-fe 도커 이미지 크기:** 약 **1123.55 MB** (약 1.1 GB)
- **가장 큰 레이어 :**
    - **레이어 번호 :** 14
    - **크기 :** 723.73 MB

위의 도커 이미지의 `yarn install` 레이어에서 비용을 크게 소모하고 있었습니다.

## **Multi-stage build**
그래서 도커 멀티 스테이지 빌드로 도커 이미지를 작성하여 nextjs 빌드에 사용한 파일 및 디렉토리와 같은 의존 파일들이 모두 삭제된 상태로, Next.js 를 실행시킬 수 있는 파일로 도커 이미지를 생성하도록 구성했습니다.
```dockerfile
FROM node:20-alpine AS base
-------------------------------------------------------------------------
FROM base AS deps

RUN apk add --no-cache libc6-compat

WORKDIR /app

COPY package.json yarn.lock .yarnrc.yml ./
COPY .yarn/releases/yarn-4.5.3.cjs .yarn/releases/yarn-4.5.3.cjs

RUN yarn install --immutable
-------------------------------------------------------------------------
FROM base AS builder

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

RUN yarn build
-------------------------------------------------------------------------
FROM base AS runner

WORKDIR /app

ENV NODE_ENV=production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

CMD ["node", "server.js"]
```
<img width="530" alt="이미지 PNG" src="https://github.com/user-attachments/assets/2f85455a-36ae-48fd-824a-5996e3e5122b" />

- yong7317/o2o-fe 도커 이미지 크기: 약 210.82 MB

## Next.js standalone

Standalone 은 ‘독립형’  이라는 의미를 가지고 있습니다. Next.js 에서는 웹 어플리케이션을 실행하는데 필요한 최소한의 코드만 추출하겠다는 의미로 사용되고 있습니다.  이 방식으로 빌드 할 경우, node_module 폴더 하위 의존성을 모두 가져오는 것이 아닌, Next.js 가 실행될 때 필요한 패키지만 선택적으로 가져오게 됩니다.

사용자 WEB 실행 방식은 도커 컨테이너로 배포할 때 Next.js 에서 제공하는 옵션인 `standalone` 을 사용했습니다.
```typescript
# next.config.ts

import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  webpack(config) {
    // SVGR 설정을 더 구체적으로 지정
    config.module.rules.push({
      test: /\.svg$/,
      use: [
        {
          loader: '@svgr/webpack',
          options: {
            typescript: true,
            dimensions: false,
          },
        },
      ],
    })

    return config
  },
  output: 'standalone',
  ...
```
위 옵션을 설정하고 next build 명령어를 사용하여 빌드를 하면, .next 폴더 하위에 standalone 폴더가 생성되고 이 폴더 내에 server.js 파일을 node 로 실행시켜 SSR 방식으로 프론트를 실행시키는 방법으로 진행했습니다.

![image](https://github.com/user-attachments/assets/fcdbfa82-3d14-4c45-891a-d6b3fb8d2202)   
https://nextjs.org/docs/app/api-reference/config/next-config-js/output

## 마치며
결과적으로 빌드된 도커 이미지 크기가 약 1.1GB → 약 200MB 로 80% 정도 감소한 것을 확인할 수 있었습니다. 또한, 프론트엔드와 백엔드에서 말하는 SSR 방식의 의미가 다소 차이가 있다는 점을 알 수 있었던 계기가 되었습니다.