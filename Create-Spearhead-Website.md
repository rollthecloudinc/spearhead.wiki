This document outlines the current manual step process to begin a new spearhead website.

> The ultimate goal will be to have the Climate Warrior app carry out all this supporting both rollthecloudinc and any other accounts with repo write access. Owners will maintain their own orgs repositories. One click to a modern hosted website free from scope 1,2,3 emissions is the long term goal.

# Repository 

## Initialization

1. Create source code repository from spearhead template repository.
1. Create new branch dev
1. Create dev objects repository from spearhead-objects template repository.
1. Create new dev branch
1. Create prod objects repository from spearhead-objects-prod template repository
1. Create build repository
1. Create new dev branch

> Spearhead is a starter kit for Quell (formerly druid). However, the automation process should be capable of supporting other modern, mvvm framework starter kits as well.

# Site Customization

## Quell

### Environment Files

The below environment files need to have "spearhead" replaces with the site name. Also "rollthecloudinc" needs to be replaced with the owners repository name.

* environment.dev.ts
* environment.prod.ts
* environment.ts

It would be better to exclude these files and write them using the Github rest api instead.

The clientSettings redirect_uri and silent_redirect_uri also need to be changed to the proper prod domain.

### App Component

The title needs to be changed or better yet add it to the environment pull from there.

### Theming

### Favicon

User can provide favicon.

## Security

### Access Token and Repository Secret

Create owner/org access token and add as secret that will be used for Github actions.

Anything under rollthecloudinc doesn't require this since one has already been created RTC_GITHUB_REGISTRY under the org. However, executing a rtc workflow from outside the rtc org will require one.

* Github app needs permission to create new access token for owner
* Github App needs permission to create owner secret using access token.

> Creating a Personal Access Token (PAT) programmatically is not supported by GitHub due to security reasons. Tokens grant extensive access to your account, making it a high-risk operation if not handled securely.

The recommended way to create a PAT is manually through the GitHub web interface:

Go to your GitHub settings (click on your profile picture in the upper right corner and select "Settings").
On the settings page, select "Developer settings" in the bottom left.
Select "Personal access tokens".
Click on "Generate new token".
Give your token a descriptive name, select the scopes it should have, and click "Generate token".
Make sure to copy your new personal access token now. You won’t be able to see it again!
Then, you can use this token in your application. If you need to use a token in a CI/CD pipeline or a cloud service, make sure to use a secure way to store it, like secrets in GitHub Actions, environment variables on your CI/CD server, or a secure vault service.

If you are developing an application that needs to access a user's account, consider implementing OAuth instead. This way, users can grant your app the necessary permissions without sharing their personal access tokens with you. The go-github library provides some support for the OAuth flow. Check out the GitHub API documentation and the go-github documentation for more details.

### Bidirectional Write Access

The SITE repository needs to be able to write to the BUILD repository to deploy the site. The BUILD repository is what contains the static assets that are hosted on the cloud vendor of choice.

Create ssh deploy key.

```bash
ssh-keygen -t ed25519 -C "emailaddress"
```

preferred name: id_github_SITE_build

Copy PUBLIC key to clipboard.

```bash
pbcopy < id_github_SITE_build.pub
```

Add copied SSH key to setting inside BUILD repo.

Copy private key.

```bash
pbcopy < id_github_SITE_build
```

Use private key as environment secret for SSH_DEPLOY_KEY variable below.

> Once secrets and environment variable below os created keys don't need to be retained since new ones can always be generated.

### Resource Permissions

Rows need to be created inside resources2 key spaces table to allow write access to dev and prod objects repositories. The key spaces governance model is an additional safety measure in place to prevent bad actors.

## Variables

### Site Environment

environments:
* dev
* prod

| Name  | Value |
| ------------- | ------------- |
| ENVIRONMENT_NAME  | dev or prod  |
| OBJECTS_REPO  | owner/repo |
| TARGET_BRANCH | master or dev |

### Site Repository

Global repository environment variables.

| Name  | Value |
| ------------- | ------------- |
| DESTINATION_REPO  | repository (no owner) – implicit to rtc at the moment. Will need to make more flexible.  |
| SSH_DEPLOY_KEY | Private ssh key for write access from main repo to build repo. |

## Build Environment

| Name  | Value |
| ------------- | ------------- |
| AZURE_STATIC_WEB_APPS_API_TOKEN  | Deploy to Azure static web apps |

> Github support with pages default. Azure is a bit more complex to automate.

# Hosting

Carbonfreed websites run with high availability, low latency, minimal environmental impact across hybrid cloud CDNs and internet computer although hesitant to offer an unsustainable, blockchain option.

## Azure

POST /website/azure

The Azure go SDK can be used to set-up a dev and prod Azure Static Website. The exception is updating the host name. The host name of a Axure Static Web App can only currently be updated via the cli. See blockers section for more details about possible work arounds.

For azure the BUILD also needs two environments set-up: dev and prod. Probably easier to create the build as well from a template repository with the environments already setup and anything else that needs to be configured.

The auto generated workflow file by azure also needs to be removed unless there is a way to create the static app without that file being auto added to the repo.

## Github

POST /website/github

We could probably either use Github actions or the rest api. For consistency the rest api might be best.

## AWS

POST /website/aws

Cloudfront distribution + s3

## Cloudflare

POST /website/cloudflare

?

## Internet Computer

POST /website/fleek

?

# Blockers

## Azure

### Static Website Hostname

Azure go SDK nor REST API provides means of easily updating host name.

<img width="1440" alt="Screen Shot 2022-10-31 at 6 14 52 PM" src="https://user-images.githubusercontent.com/73197190/199120468-b5ea73fb-b5cc-43cf-a299-6d30b470114f.png">

--------

## Create Repo

Sure, you can also make the owner configurable by adding it to the RepoCreationArgs struct.

Here is how you can modify the function:

```go
package main

import (
	"context"
	"github.com/google/go-github/v33/github"
)

type RepoCreationArgs struct {
	Ctx        context.Context
	Client     *github.Client
	RepoName   string
	IsPrivate  bool
	Owner      string
}

// CreateRepoFromTemplate creates a new repository using rollthecloudinc/spearhead as a template
func CreateRepoFromTemplate(args *RepoCreationArgs) (*github.Repository, error) {
	templateRepo := "spearhead"
	templateOwner := "rollthecloudinc" // replace with template owner username

	newRepo := &github.TemplateRepoRequest{
		Name:    &args.RepoName,
		Private: &args.IsPrivate,
	}

	repo, _, err := args.Client.Repositories.CreateFromTemplate(args.Ctx, templateOwner, templateRepo, newRepo)
	if err != nil {
		return nil, err
	}

	return repo, nil
}
```

Now, you can specify the owner when calling the function:

```go
args := &RepoCreationArgs{
	Ctx:       context.Background(),
	Client:    client, // your configured github client
	RepoName:  "my-new-repo",
	IsPrivate: true,
	Owner:     "new-owner",
}

repo, err := CreateRepoFromTemplate(args)
if err != nil {
	// handle error
}
```

// use repo
Please note that the owner must have the necessary permissions to create a repository from the template.

## Create branch

Sure, creating a new branch involves two steps: first getting the commit hash of the branch you want to base your new branch from, and then creating the reference for the new branch.

Here is an example of how you can do that:

```go
package main

import (
	"context"
	"github.com/google/go-github/v33/github"
)

type BranchCreationArgs struct {
	Ctx         context.Context
	Client      *github.Client
	RepoName    string
	NewBranch   string
	BaseBranch  string
	RepoOwner   string
}

// CreateBranch creates a new branch from an existing branch
func CreateBranch(args *BranchCreationArgs) (*github.Reference, error) {
	// Get the commit hash of the base branch
	baseRef, _, err := args.Client.Git.GetRef(args.Ctx, args.RepoOwner, args.RepoName, "refs/heads/"+args.BaseBranch)
	if err != nil {
		return nil, err
	}

	newRef := &github.Reference{
		Ref:    github.String("refs/heads/" + args.NewBranch),
		Object: &github.GitObject{SHA: baseRef.Object.SHA},
	}

	branch, _, err := args.Client.Git.CreateRef(args.Ctx, args.RepoOwner, args.RepoName, newRef)
	if err != nil {
		return nil, err
	}

	return branch, nil
}
And you can call it like this:

args := &BranchCreationArgs{
	Ctx:        context.Background(),
	Client:     client, // your configured github client
	RepoName:   "my-repo",
	NewBranch:  "dev",
	BaseBranch: "main",
	RepoOwner:  "repo-owner",
}

branch, err := CreateBranch(args)
if err != nil {
	// handle error
}
// use branch
```

## Generate ssh deploy key and upload

Sure, here is how you can separate the functions:

```go
package main

import (
	"context"
	"crypto/rand"
	"crypto/rsa"
	"crypto/x509"
	"encoding/pem"
	"github.com/google/go-github/v33/github"
	"golang.org/x/crypto/ssh"
)

// GenerateSSHKeyPair generates a new SSH key pair
func GenerateSSHKeyPair() (privateKey *rsa.PrivateKey, publicKey string, err error) {
	privateKey, err = rsa.GenerateKey(rand.Reader, 2048)
	if err != nil {
		return nil, "", err
	}

	publicRsaKey, err := ssh.NewPublicKey(&privateKey.PublicKey)
	if err != nil {
		return nil, "", err
	}

	publicKeyBytes := ssh.MarshalAuthorizedKey(publicRsaKey)

	return privateKey, string(publicKeyBytes), nil
}

type DeployKeyArgs struct {
	Ctx      context.Context
	Client   *github.Client
	RepoName string
	RepoOwner string
	KeyTitle string
	PublicKey string
}

// AddDeployKey adds a public key as a deploy key to a repository
func AddDeployKey(args *DeployKeyArgs) (*github.Key, error) {
	deployKey := &github.Key{
		Title:     github.String(args.KeyTitle),
		Key:       github.String(args.PublicKey),
		ReadOnly:  github.Bool(false),
	}

	key, _, err := args.Client.Repositories.CreateKey(args.Ctx, args.RepoOwner, args.RepoName, deployKey)
	if err != nil {
		return nil, err
	}

	return key, nil
}
```

You can now call these functions like this:

```go
privateKey, publicKey, err := GenerateSSHKeyPair()
if err != nil {
	// handle error
}

// Remember to securely store the private key if you need it later

args := &DeployKeyArgs{
	Ctx:       context.Background(),
	Client:    client, // your configured github client
	RepoName:  "my-repo",
	RepoOwner: "repo-owner",
	KeyTitle:  "my-deploy-key",
	PublicKey: publicKey,
}

key, err := AddDeployKey(args)
if err != nil {
	// handle error
}

// use key
```

## Create Github Repo Environment

Creating an environment on a GitHub repository requires the use of the GitHub REST API. Unfortunately, the go-github library does not currently support this endpoint.

However, you can create a function that uses the net/http package to make the necessary API call. Here is an example:

```go
package main

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"net/http"
)

type EnvironmentArgs struct {
	Ctx            context.Context
	AccessToken    string
	RepoName       string
	RepoOwner      string
	EnvironmentName string
	BranchName      string
}

func CreateEnvironment(args *EnvironmentArgs) error {
	url := fmt.Sprintf("https://api.github.com/repos/%s/%s/environments/%s", args.RepoOwner, args.RepoName, args.EnvironmentName)

	requestBody, err := json.Marshal(map[string]string{
		"deployment_branch": args.BranchName,
	})

	if err != nil {
		return err
	}

	req, err := http.NewRequest("PUT", url, bytes.NewBuffer(requestBody))
	if err != nil {
		return err
	}

	req.Header.Set("Authorization", "Bearer "+args.AccessToken)
	req.Header.Set("Accept", "application/vnd.github.v3+json")

	client := &http.Client{}
	resp, err := client.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()

	if resp.StatusCode != 201 {
		return fmt.Errorf("failed to create environment: %s", resp.Status)
	}

	return nil
}
```

You can call the function like this:

```go
args := &EnvironmentArgs{
	Ctx:            context.Background(),
	AccessToken:    "your-github-access-token", // your GitHub access token
	RepoName:       "my-repo",
	RepoOwner:      "repo-owner",
	EnvironmentName: "dev",
	BranchName:      "dev",
}

err := CreateEnvironment(args)
if err != nil {
	// handle error
}
```

Please note that you need a GitHub access token with the repo scope to create an environment. You can generate a personal access token in the settings of your GitHub account. Also, please note that the GitHub API is rate-limited, so be aware of these limits and ensure your application respects them.

## Add a Repo Secret

To get the public key of the repository and encrypt a secret value, you can use the ActionsService.GetRepoPublicKey method from the go-github library to get the public key, and then use the sodium library to encrypt the value.

Here is a sample function:

```go
package main

import (
	"context"
	"encoding/base64"
	"github.com/google/go-github/v33/github"
	"golang.org/x/crypto/nacl/box"
	"crypto/rand"
)

type RepoSecretArgs struct {
	Ctx          context.Context
	Client       *github.Client
	RepoName     string
	RepoOwner    string
	SecretName   string
	SecretValue  string
}

// AddRepoSecret creates or updates a repository secret
func AddRepoSecret(args *RepoSecretArgs) error {
	// Get the public key
	key, _, err := args.Client.Actions.GetRepoPublicKey(args.Ctx, args.RepoOwner, args.RepoName)
	if err != nil {
		return err
	}

	// Decode the public key
	publicKeyBytes, err := base64.StdEncoding.DecodeString(*key.Key)
	if err != nil {
		return err
	}

	var publicKey [32]byte
	copy(publicKey[:], publicKeyBytes)

	// Encrypt the secret
	nonce := make([]byte, 24)
	if _, err := rand.Read(nonce); err != nil {
		return err
	}

	encryptedSecret := box.Seal(nonce, []byte(args.SecretValue), (*[24]byte)(nonce), &publicKey, nil)

	// Base64 encode the encrypted secret
	encryptedValue := base64.StdEncoding.EncodeToString(encryptedSecret)

	// Create the secret
	secret := &github.EncryptedSecret{
		Name:           args.SecretName,
		KeyID:          *key.KeyID,
		EncryptedValue: encryptedValue,
	}

	_, err = args.Client.Actions.CreateOrUpdateRepoSecret(args.Ctx, args.RepoOwner, args.RepoName, secret)
	if err != nil {
		return err
	}

	return nil
}
```

You can call the function like this:

```go
args := &RepoSecretArgs{
	Ctx:         context.Background(),
	Client:      client, // your configured github client
	RepoName:    "my-repo",
	RepoOwner:   "repo-owner",
	SecretName:  "my-secret",
	SecretValue: "hello",
}

err := AddRepoSecret(args)
if err != nil {
	// handle error
}
```

Please note: The secret value is encrypted using the NaCl box construction, which is a public-key authenticated encryption scheme. Also, the GitHub API has rate limits, and authenticated requests get a higher limit than unauthenticated requests. Please be aware of these limits and ensure your application respects them.

## Add Environment Secret

Adding a secret to a specific environment can be done in a similar way to adding a repo secret, but instead of using the ActionsService.CreateOrUpdateRepoSecret method, you would use the ActionsService.CreateOrUpdateEnvironmentSecret method.

Here is a sample function:

```go
package main

import (
	"context"
	"encoding/base64"
	"github.com/google/go-github/v33/github"
	"golang.org/x/crypto/nacl/box"
	"crypto/rand"
)

type EnvironmentSecretArgs struct {
	Ctx               context.Context
	Client            *github.Client
	RepoName          string
	RepoOwner         string
	EnvironmentName   string
	SecretName        string
	SecretValue       string
}

// AddEnvironmentSecret creates or updates an environment secret
func AddEnvironmentSecret(args *EnvironmentSecretArgs) error {
	// Get the public key
	key, _, err := args.Client.Actions.GetRepoPublicKey(args.Ctx, args.RepoOwner, args.RepoName)
	if err != nil {
		return err
	}

	// Decode the public key
	publicKeyBytes, err := base64.StdEncoding.DecodeString(*key.Key)
	if err != nil {
		return err
	}

	var publicKey [32]byte
	copy(publicKey[:], publicKeyBytes)

	// Encrypt the secret
	nonce := make([]byte, 24)
	if _, err := rand.Read(nonce); err != nil {
		return err
	}

	encryptedSecret := box.Seal(nonce, []byte(args.SecretValue), (*[24]byte)(nonce), &publicKey, nil)

	// Base64 encode the encrypted secret
	encryptedValue := base64.StdEncoding.EncodeToString(encryptedSecret)

	// Create the secret
	secret := &github.EncryptedSecret{
		Name:           args.SecretName,
		KeyID:          *key.KeyID,
		EncryptedValue: encryptedValue,
	}

	_, err = args.Client.Actions.CreateOrUpdateEnvironmentSecret(args.Ctx, args.RepoOwner, args.RepoName, args.EnvironmentName, secret)
	if err != nil {
		return err
	}

	return nil
}
```

You can call the function like this:

```go
args := &EnvironmentSecretArgs{
	Ctx:              context.Background(),
	Client:           client, // your configured github client
	RepoName:         "my-repo",
	RepoOwner:        "repo-owner",
	EnvironmentName:  "my-env",
	SecretName:       "my-secret",
	SecretValue:      "hello",
}

err := AddEnvironmentSecret(args)
if err != nil {
	// handle error
}
```

Please note: The secret value is encrypted using the NaCl box construction, which is a public-key authenticated encryption scheme. Also, the GitHub API has rate limits, and authenticated requests get a higher limit than unauthenticated requests. Please be aware of these limits and ensure your application respects them.

# Deploy Github pages site

It's important to note that automating the 2-factor authentication (2FA) process is generally not recommended for security reasons. 2FA is designed to protect your account by requiring an additional layer of verification, and automating this process can potentially expose your account to risks.

However, if you still want to proceed, Playwright supports waiting for and filling in prompts, which could be used for the 2FA step. You'll also need to use the Authy API to retrieve the 2FA token.

Here's an example of how you might do this:

```javascript
const playwright = require('playwright');
const axios = require('axios'); // Used to make HTTP requests to the Authy API

async function enableGithubPages(username, password, repo, authyApiKey, authyId) {
  const browser = await playwright.chromium.launch();
  const context = await browser.newContext();
  const page = await context.newPage();

  // Navigate to GitHub and log in
  await page.goto('https://github.com/login');
  await page.fill('input[name="login"]', username);
  await page.fill('input[name="password"]', password);
  await page.click('input[name="commit"]');

  // Wait for the 2FA prompt
  await page.waitForSelector('input[name="otp"]');

  // Get the 2FA token from the Authy API
  const authyResponse = await axios.get(`https://api.authy.com/protected/json/onetouch/${authyId}/status?api_key=${authyApiKey}`);
  const token = authyResponse.data.approval_request.transaction.token;

  // Fill in the 2FA token
  await page.fill('input[name="otp"]', token);
  await page.click('button[type="submit"]');

  // Navigate to the repository settings
  await page.goto(`https://github.com/${username}/${repo}/settings/pages`);

  // Enable GitHub Pages (assuming the source branch is 'main')
  await page.selectOption('text=Source None /', 'main');

  await browser.close();
}

enableGithubPages('your_username', 'your_password', 'your_repo', 'your_authy_api_key', 'your_authy_id').catch(console.error);
```

Please note:

This script assumes that you're using Authy for 2FA and that you have the Authy OneTouch API enabled. If you're using a different 2FA method, this script will not work.
The Authy API key and ID are sensitive information. Be careful with how you handle and store these values.
Automating a login process, especially a 2FA-protected login process, can be risky and is generally not recommended. Misuse of automation tools can lead to your account being limited or blocked.
The selectors used in the script (such as 'input[name="login"]') are based on the current structure of GitHub's login page and settings page. If GitHub changes these pages, the script may stop working.
