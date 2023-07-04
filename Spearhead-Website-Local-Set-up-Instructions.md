Spearhead uses HEDGE the official data store for saving content. First follow the installation instructions for the RTC Climate Warrior App to gain access to the HEDGE API supercharging your repos with a powerful REST API for easy writes directly in the browser that are climate aware and track SCI.

https://github.com/rollthecloudinc/spearhead/wiki/Climate-Warrior-Github-App-Installation-Instructions

Once installation of the Climate Warrior App is complete create a new repository using rollthecloudinc/spearhead as a template.

<img width="1440" alt="Screen Shot 2023-07-04 at 1 22 34 PM" src="https://github.com/rollthecloudinc/spearhead/assets/73197190/2026d822-1154-44f1-a750-41069355e108">

<img width="1440" alt="Screen Shot 2023-07-04 at 1 24 19 PM" src="https://github.com/rollthecloudinc/spearhead/assets/73197190/63f330f4-efcf-420a-94bf-8389e9a7d5ed">

<img width="1440" alt="Screen Shot 2023-07-04 at 1 32 10 PM" src="https://github.com/rollthecloudinc/spearhead/assets/73197190/b90aadd7-08a8-4e8e-885e-f2f3dd05551d">

Grab the clone url and clone the repo to your local machine.

<img width="1440" alt="Screen Shot 2023-07-04 at 1 34 01 PM" src="https://github.com/rollthecloudinc/spearhead/assets/73197190/fb999a59-bbf6-47cb-bc9f-caee35cc8492">

Open terminal on your machine navigate to the directory that you want to place the project and clone the repo using the http url of your repo that copied spearhead from the template.

```bash
git clone https://github.com/thenetzero/spearhead.git
```

Once cloned navigate to the folder containing the project and install the the npm packages. If you don't have node.JS already installed install Node.JS first or nvm. We recommend to install nvm to easily manage and switch between multiple node versions. The recommended node version is v18.16.0.

* Node.JS: https://nodejs.org/en
* NVM: https://github.com/nvm-sh/nvm

Once node or nvm is installed with the latest node version install the npm packages using the below command.

```bash
npm install
```

Once the packages are installed replace the file _/projects/spear/src/environments/environment.ts_ with the below contents instead.

The following tokens need to be replaced.

* {TOKEN_GITHUB_USER} ie. The Github user account that the Climate Warrior App was installed.
* {TOKEN_GTHUB_REPO} - ie. The repo created in this set of instructions using rollthecloudinc/spearhead as a template.
* {TOKEN_GTHUB_OBJECTS_REPO} ie. The repo created in the instructions to install the Climate Warrior App.
* {TOKEN_GITHUB_PAGES_URL} ie. The pages website URL in the instructions to install the climate Warrior App.

NOTE: There are also AWS Opensearch URLs that would need to be replaced. However, search isn't yet available for none rollthecloudinc accounts. However, we do plan to allow AWS Opensearch to be used for outside accounts using AWS Opensearch serverless. Search is an optional feature. Spearhead can run without search being enabled.

```javascript
// This file can be replaced during build by using the `fileReplacements` array.
// `ng build --prod` replaces `environment.ts` with `environment.prod.ts`.
// The list of file replacements can be found in `angular.json`.
// https://cognito-idp.{region}.amazonaws.com/{userPoolId}/.well-known/jwks.json.

const signingKeys = {
  "keys": [ 
    {
      "alg":"RS256",
      "e":"AQAB",
      "kid":"zObBQ6QfR5HnKAJd9HhoObmJqojropaz54zqf2+1zqk=",
      "kty":"RSA",
      "n":"o_K4yCMajjivLFuH48oM9u2m5OXg-hAJ7wRv97lpm0o_ZZAM2rY6oFwwL7lVGVCKcH048mifadzadH1Jooa6VGPq6I4zFOey0cbMAwMCyNR-rzHN0jMlHyBEExFSgtAWF1Q0u7j28F3F8LX2zEhyaPFC7ir42e1q2zyQ6Oh8kutRQm4pkrWjajrpmOI-KnkYjpmyFOFdgDYNgdFIduGhT0kZNVPPxyoOsZ6nuIJOZP4o7yTa9vJSRIdtD9k17tzFMympQoW9ZVccVMomey1iQKinHmRkcPwVFjiU8H1gSWkfdv3WsnJPNzGo2e3gAEF8d-JlRQ_XhZpAOi1_NSaGfQ",
      "use":"sig"
    },
    {
      "alg":"RS256",
      "e":"AQAB",
      "kid":"ZxSNiLaZMDgs5ev5t0foAVvoY3qvghD8MltmUceD/0I=",
      "kty":"RSA",
      "n":"lzC78mzfHoxtE5KVfAvkbVUw-X6tUrBAIcVujFpdGF8He0FlWxctGnisByT1s00mdAZ44YUFSDbx4gArHRRAYlYgMlI3njFKuoRGcHIkL1w4fQcisij3OM8nWdZJXdNSueb1SzhoR5xsDhPZnRGMMs3f0QohA_gCQ0Z51cSUN0EadUBW66dCT3lVdeSwnc8jwwbTas-mKY5958u9kT9fdj69F_9HwTfaFKyYu3nnO04E2InoPD_K4xZ4_oDfCVyKyjB2HLVtwhxfx6ly4Wh_p-McXOg75WcfPgSQg6IopJ5m9AteTiLDld9kHrey0KvH4K3Sztc90SvZOiV4AWHrKQ",
      "use":"sig"
    }
  ]
};

export const environment = {
  production: true,
  site: '{TOKEN_GITHUB_USER}-{TOKEN_GTHUB_REPO}',
  apiGatewaySettings: {
    endpointUrl: 'https://edge.hedge.earth/octostore/{TOKEN_GITHUB_USER}/{TOKEN_GTHUB_OBJECTS_REPO}/shapeshifter',
  },
  mediaSettings: {
    endpointUrl: 'https://edge.hedge.earth/octostore/{TOKEN_GITHUB_USER}/{TOKEN_GTHUB_OBJECTS_REPO}/media',
    cloudinaryUrl: 'https://api.cloudinary.com/v1_1/dj4vvkgzw',
    uploadPreset: 'i0hm4opm',
    imageUrl: 'https://edge.hedge.earth/octostore/{TOKEN_GITHUB_USER}/{TOKEN_GTHUB_REPO}',
    bucket: 'classifieds-ui-prod',
    prefix: 'media/'
  },
  adSettings: {
    adUrl: 'https://d2o66qxp1qwfb9.cloudfront.net/ads'
  },
  taxonomySettings: {
    vocabularyUrl: 'https://d2o66qxp1qwfb9.cloudfront.net/vocabularies'
  },
  profileSettings: {
    profileUrl: 'https://d2o66qxp1qwfb9.cloudfront.net/profiles'
  },
  loggingSettings: {
    endpointUrl: "https://classifieds-dev.azurewebsites.net/logging"
  },
  chatSettings: {
    endpointUrl: "https://classifieds-dev.azurewebsites.net/chat"
  },
  oktaSettings: {
    redirectUri: 'https://classifieds-ui.com/implicit/callback',
    clientId: '0oa4qw6inqps2eUgC4x6',
  },
  cognitoSettings: {
    identityPoolId: 'us-east-1:51af715f-31cf-4200-b43b-6c1ea1b62f5e',
    region: 'us-east-1',
    userPoolId: 'us-east-1_ObsPF5JdM'
  },
  panelsSettings: {
    openSearchDomain: 'search-classifieds-ui-prod-o5unofrr3c4qb3ykfrxebh2e4a',
    s3Bucket: 'classifieds-ui-prod',
    objectsRootUrl: '{TOKEN_GITHUB_PAGES_URL}'
  },
  alienaliasSettings: {
    openSearchDomain: 'search-classifieds-ui-prod-o5unofrr3c4qb3ykfrxebh2e4a'
  },
  rumSettings: {
    appId: '',
    guestRoleArn: '',
    identityPoolId: '',
    region: ''
  },
  clientSettings: {
    authority: 'https://sso.druidcloud.io',
    client_id: '37lke0kuqac07fs1mk9mp2h471',
    redirect_uri: 'http://localhost:4000/auth-callback',
    silent_redirect_uri: 'http://localhost:4000/silent-refresh.html',
    response_type: "code",
    scope:"openid profile aws.cognito.signin.user.admin ads_api/ads_api taxonomy_api/taxonomy_api chat/chat media_api/media_api profiles_api/profiles_api", /*'ads_api media_api chat IdentityServerApi taxonomy_api api_gateway",*/
    filterProtocolClaims: true,
    loadUserInfo: true,
    automaticSilentRenew: true,
    stateStore: undefined,
    userStore: undefined,
    metadata: {
      issuer: "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_ObsPF5JdM",
      authorization_endpoint: "https://sso.druidcloud.io/oauth2/authorize",
      userinfo_endpoint: "https://sso.druidcloud.io/oauth2/userInfo",
      end_session_endpoint: "https://sso.druidcloud.io/logout",
      token_endpoint: "https://sso.druidcloud.io/oauth2/token",
      jwks_uri: "https://sso.druidcloud.io/us-east-1_z8PhK3D8V"
    },
    signingKeys: signingKeys.keys
  }
};

/*
 * For easier debugging in development mode, you can import the following file
 * to ignore zone related error stack frames such as `zone.run`, `zoneDelegate.invokeTask`.
 *
 * This import should be commented out in production mode because it will have a negative impact
 * on performance if an error is thrown.
 */
// import 'zone.js/plugins/zone-error';  // Included with Angular CLI.
```
Once replacing the above file contents and tokens start the app on port 4000 by running the below command in the root of the project directory where the package.json file is located.

```bash
npm run start
```

You will see several warnings Ignore that.

<img width="1440" alt="Screen Shot 2023-07-04 at 4 26 45 PM" src="https://github.com/rollthecloudinc/spearhead/assets/73197190/62d11461-8109-45af-84c8-fc5e4e2556e6">

Now you can begin creating website pages using Quell editor by visiting the following url.

* http://localhost:4000/pages/create-panel-page

<img width="1440" alt="Screen Shot 2023-07-04 at 4 28 47 PM" src="https://github.com/rollthecloudinc/spearhead/assets/73197190/2850e706-1190-4f2a-a4f8-bb583c456c86">

Login using the username and password from the instructions for installing the Climate Warrior App.

<img width="1440" alt="Screen Shot 2023-07-04 at 4 32 35 PM" src="https://github.com/rollthecloudinc/spearhead/assets/73197190/542e21df-e017-490e-b874-bfd44e13da42">

After login visit the "Create Your First Page" wiki to begin creating Spearhead pages using the Quell editor.

https://github.com/rollthecloudinc/spearhead/wiki/Creating-Your-First-Page


