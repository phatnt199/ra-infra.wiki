```ts
import { Urls } from '@/common';
import {
  BaseRaApplication,
  CoreBindings,
  DefaultAuthService,
  DefaultAuthProvider
  DefaultI18nProvider,
  DefaultRestDataProvider,
  IAuthProviderOptions,
  IRestDataProviderOptions,
  ValueOrPromise,
} from '@minimaltech/ra-infra';
import en from 'ra-language-english';

// -----------------------------------------------------------------
export class AuthProvider extends DefaultAuthProvider {
  override login(params: any): Promise<unknown> {
    return super.login({
      identifier: { scheme: 'username', value: params.username },
      credential: { scheme: 'basic', value: params.password },
    });
  }
}

// -----------------------------------------------------------------
class App extends BaseRaApplication {
  override bindContext(): ValueOrPromise<void> {
    // Data Provider
    this.bind<IRestDataProviderOptions>(CoreBindings.REST_DATA_PROVIDER_OPTIONS).to({
      url: Urls.GOV_VHDM_API_ENDPOINT,
      noAuthPaths: ['/auth/sign-in', '/auth/login'],
      headers: {},
    });
    this.bind(CoreBindings.DEFAULT_REST_DATA_PROVIDER).toProvider(
      DefaultRestDataProvider,
    );

    // Auth Provider
    this.bind<IAuthProviderOptions>(CoreBindings.AUTH_PROVIDER_OPTIONS).to({
      paths: {
        signIn: '/auth/sign-in',
        signUp: '/auth/sign-up',
        checkAuth: '/auth/who-am-i',
      },
    });
    this.bind(CoreBindings.DEFAULT_AUTH_SERVICE).toClass(DefaultAuthService);
    this.bind(CoreBindings.DEFAULT_AUTH_PROVIDER).toProvider(AuthProvider);

    // I18n Provider
    this.bind(CoreBindings.I18N_SOURCES).to({ en });
    this.bind(CoreBindings.DEFAULT_I18N_PROVIDER).toProvider(DefaultI18nProvider);
  }
}

export const run = () => {
  const app = new GOVVHDMApplication();
  app
    .start()
    .then(() => {
      console.info('[run] SUCCESS | Start GOVVHDMApplication');
    })
    .catch(error => {
      console.error('[run] FAILED | Start GOVVHDMApplication | Error: %s', error);
    });

  return app;
};

```

Create React App

```tsx

const applicationContext = run();

// -----------------------------------------------------------------
export const Main: React.FC<object> = () => {
  const [applicationTheme] = React.useState(DEFAULT_APPLICATION_THEME);

  React.useEffect(() => {
    console.info('[Main] Application_ENVS: ', import.meta.env);
    console.info('[Main] Application_CTX: ', applicationContext);
  }, []);

  return (
    <RaApplication
      title="Application"
      debug={import.meta.env.VITE_ENV_DEBUG}
      context={applicationContext}
      reduxStore={applicationStore}
      suspense={<LazySuspension />}
      layout={ApplicationLayout}
      theme={applicationTheme}
      resources={OfficialResources}
      customRoutes={[]}
      requireAuth
    />
  );
};

```
