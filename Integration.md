You will need to know your **Firebase project ID**, **Space ID** and host domain name.

Hosting domain names:
- `<firebase-project-id>.web.app`
- `<firebase-project-id>.firebaseapp.com`
- `custom domain name`

To integrate with any framework you will need only to know the locale url.
Every framework will allow you to configure url where your dictionary is located.

``
https://<host-domain-name>/api/v1/spaces/<space-id>/translations/<locale>.json
``

### Angular

Checkout [@lessify/angular-tools](https://www.npmjs.com/package/@lessify/angular-tools) to synchronize or export local and **Localess** translations.


### Angular Transloco
Detailed guid you can find on official [Transloco site](https://ngneat.github.io/transloco/docs/getting-started/installation)
```typescript
@Injectable({ providedIn: 'root' })
export class TranslocoHttpLoader implements TranslocoLoader {
  constructor(private readonly http: HttpClient) {}

  getTranslation(lang: string): Observable<Translation> {
    return this.http.get<Translation>(`https://<host-domain-name>/api/v1/spaces/<space-id>/translations/${lang}.json`);
  }
}
```

### React-intl
[Official WebSite](https://formatjs.io/docs/react-intl)

### React-i18next
[Official WebSite](https://react.i18next.com/latest/using-with-hooks)

### Vue-intl
[Official WebSite](https://formatjs.io/docs/vue-intl)

### Vue-i18n
[Official WebSite](https://vue-i18n.intlify.dev/guide/advanced/lazy.html)
