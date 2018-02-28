### Server Decorator
You can access these params through @ServerDecorator
```typescript
application: Readonly<Function>,
/** @default 80 */
port?: Readonly<number>,
/** @default 443 */
securePort?: Readonly<number>
/** @default false */
forceToSSL?: Readonly<boolean>,
domainCsrUrl?: Readonly<string>
domainKeyUrl?: Readonly<string>,
domainCrtUrl?: Readonly<string>,
rejectUnauthorized?: Readonly<boolean>
```

One param is required (application), everthing else is optionial //TODO: MORE DETAILS