# Creating a workload federation policy for a GitHub App

Let trusted sources authenticate as your GitHub App without storing a private key as a secret.

> [!NOTE]
> Workload federation for GitHub Apps is in public preview and subject to change. Currently, GitHub Actions is the only supported issuer for workload federation. **The app must be owned by an organization and "private"** (can be installed "Only on this account").

## About workload federation policies

A workload federation policy tells your GitHub App which OpenID Connect (OIDC) tokens it can trust. When an OIDC token is trusted, a workload can use the token as a federated credential to authenticate as the app, instead of using a JSON web token (JWT) signed with the app's private key.

Policies establish trust based on **claims** in the OIDC token. Each condition in a policy sets the value that a claim must have. When a workload uses an OIDC token to authenticate as the app, GitHub compares the token's claims with the app's policies. A token must match at least one policy, and a token matches only if it meets every condition in that policy.

For GitHub Actions, workload federation policies control which workflow runs can authenticate as the app. The OIDC token issued by GitHub Actions includes details about the run, such as the repository, the workflow file, the branch, and the event that triggered it.

## Planning your policies

A workflow developer may have asked you to configure a policy for their workflow, or you may be choosing multiple trusted workflows that need to be able to authenticate as the app. Before you create a policy, decide which workflow runs should be able to authenticate as the app.

Any workflow run that matches at least one policy can authenticate as the app and request an installation access token with some or all of the permissions available to the app installation. This is in addition to any permissions granted to the workflow's `GITHUB_TOKEN`. A workflow can request an installation access token with limited permissions, but a policy can't require it to do so.

### Policy restrictions

To plan your policies in advance, consider the restrictions of policies:

* An app can have up to 10 policies. Each policy trusts just one workflow file in one repository, running on one branch. To trust more workflows or branches, you'll need to create a policy for each one.
* The **workflow file** is matched against the `workflow_ref` claim. This is always the top-level workflow that started the run, so you can't enter a reusable workflow to cover all workflows that call it. Each caller workflow must have its own policy.
* When an app has workload federation policies in place, you won't be able to make it public or transfer its ownership. You'll need to delete the app's policies first. You also can't add a policy to an app with a pending ownership transfer.

### Security best practices

A trusted workflow can use any of the app's permissions. Restrict who can change the workflow, what can trigger it, and what code it runs.

* **Trust as few workflows as possible.** Anyone who can edit a trusted workflow, or code that it runs, can act as the app. Only create policies for workflows that need the app.
* **Protect the branches you trust.** Use rulesets to require pull request reviews and block force pushes on trusted branches, so changes to trusted workflows are reviewed. See [About rulesets](/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets).
* **Restrict trigger events.** Only allow the events your workflow actually uses, such as `push` or `workflow_dispatch`. A branch alone doesn't exclude events such as `pull_request_target`, `issue_comment`, or `workflow_run`. Users without write access can trigger these events, and the resulting runs can still match a trusted branch. See [Securely using pull\_request\_target](/en/actions/reference/security/securely-using-pull_request_target).
* **Limit the app's permissions.** Every trusted workflow shares the app's permissions. Grant only what those workflows need, and create separate apps for workflows that need different permissions or repositories. See [Choosing permissions for a GitHub App](/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app).
* **Secure your trusted workflows.** If a vulnerability lets someone run unintended code in a trusted workflow, that code can act as the app. Common examples are script injection and checking out and running untrusted pull request code. See [Secure use reference](/en/actions/reference/security/secure-use).
* **Lock your workflow dependencies.** Use a lockfile to pin actions to specific commits so workflows run the code you trust, even if an action's tag or branch moves. See [Locking action dependencies in a repository's workflows](/en/actions/how-tos/secure-your-work/lock-workflow-dependencies).
* **Require a deployment environment for sensitive apps.** Add the `environment` claim to the policy so only jobs that reference a specific deployment environment can authenticate as the app. Then configure deployment protection rules on that environment, such as required reviewers. Someone must approve each job before it can act as the app. See [Deployments and environments](/en/actions/reference/workflows-and-actions/deployments-and-environments#deployment-protection-rules).
* **Start with a pilot.** Confirm the policy and protections work for one low-risk workflow before adding more.

## Creating a policy

1. On GitHub, navigate to the main page of the organization.
2. Under your organization name, click **<svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-gear" aria-label="gear" role="img"><path d="M8 0a8.2 8.2 0 0 1 .701.031C9.444.095 9.99.645 10.16 1.29l.288 1.107c.018.066.079.158.212.224.231.114.454.243.668.386.123.082.233.09.299.071l1.103-.303c.644-.176 1.392.021 1.82.63.27.385.506.792.704 1.218.315.675.111 1.422-.364 1.891l-.814.806c-.049.048-.098.147-.088.294.016.257.016.515 0 .772-.01.147.038.246.088.294l.814.806c.475.469.679 1.216.364 1.891a7.977 7.977 0 0 1-.704 1.217c-.428.61-1.176.807-1.82.63l-1.102-.302c-.067-.019-.177-.011-.3.071a5.909 5.909 0 0 1-.668.386c-.133.066-.194.158-.211.224l-.29 1.106c-.168.646-.715 1.196-1.458 1.26a8.006 8.006 0 0 1-1.402 0c-.743-.064-1.289-.614-1.458-1.26l-.289-1.106c-.018-.066-.079-.158-.212-.224a5.738 5.738 0 0 1-.668-.386c-.123-.082-.233-.09-.299-.071l-1.103.303c-.644.176-1.392-.021-1.82-.63a8.12 8.12 0 0 1-.704-1.218c-.315-.675-.111-1.422.363-1.891l.815-.806c.05-.048.098-.147.088-.294a6.214 6.214 0 0 1 0-.772c.01-.147-.038-.246-.088-.294l-.815-.806C.635 6.045.431 5.298.746 4.623a7.92 7.92 0 0 1 .704-1.217c.428-.61 1.176-.807 1.82-.63l1.102.302c.067.019.177.011.3-.071.214-.143.437-.272.668-.386.133-.066.194-.158.211-.224l.29-1.106C6.009.645 6.556.095 7.299.03 7.53.01 7.764 0 8 0Zm-.571 1.525c-.036.003-.108.036-.137.146l-.289 1.105c-.147.561-.549.967-.998 1.189-.173.086-.34.183-.5.29-.417.278-.97.423-1.529.27l-1.103-.303c-.109-.03-.175.016-.195.045-.22.312-.412.644-.573.99-.014.031-.021.11.059.19l.815.806c.411.406.562.957.53 1.456a4.709 4.709 0 0 0 0 .582c.032.499-.119 1.05-.53 1.456l-.815.806c-.081.08-.073.159-.059.19.162.346.353.677.573.989.02.03.085.076.195.046l1.102-.303c.56-.153 1.113-.008 1.53.27.161.107.328.204.501.29.447.222.85.629.997 1.189l.289 1.105c.029.109.101.143.137.146a6.6 6.6 0 0 0 1.142 0c.036-.003.108-.036.137-.146l.289-1.105c.147-.561.549-.967.998-1.189.173-.086.34-.183.5-.29.417-.278.97-.423 1.529-.27l1.103.303c.109.029.175-.016.195-.045.22-.313.411-.644.573-.99.014-.031.021-.11-.059-.19l-.815-.806c-.411-.406-.562-.957-.53-1.456a4.709 4.709 0 0 0 0-.582c-.032-.499.119-1.05.53-1.456l.815-.806c.081-.08.073-.159.059-.19a6.464 6.464 0 0 0-.573-.989c-.02-.03-.085-.076-.195-.046l-1.102.303c-.56.153-1.113.008-1.53-.27a4.44 4.44 0 0 0-.501-.29c-.447-.222-.85-.629-.997-1.189l-.289-1.105c-.029-.11-.101-.143-.137-.146a6.6 6.6 0 0 0-1.142 0ZM11 8a3 3 0 1 1-6 0 3 3 0 0 1 6 0ZM9.5 8a1.5 1.5 0 1 0-3.001.001A1.5 1.5 0 0 0 9.5 8Z"></path></svg> Settings**. If you cannot see the "Settings" tab, select the **<svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-kebab-horizontal" aria-label="More" role="img"><path d="M8 9a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3ZM1.5 9a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Zm13 0a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"></path></svg>** dropdown menu, then click **Settings**.

   ![Screenshot of the tabs in an organization's profile. The "Settings" tab is outlined in dark orange.](/assets/images/help/discussions/org-settings-global-nav-update.png)
3. In the left sidebar, click **<svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-code" aria-label="code" role="img"><path d="m11.28 3.22 4.25 4.25a.75.75 0 0 1 0 1.06l-4.25 4.25a.749.749 0 0 1-1.275-.326.749.749 0 0 1 .215-.734L13.94 8l-3.72-3.72a.749.749 0 0 1 .326-1.275.749.749 0 0 1 .734.215Zm-6.56 0a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042L2.06 8l3.72 3.72a.749.749 0 0 1-.326 1.275.749.749 0 0 1-.734-.215L.47 8.53a.75.75 0 0 1 0-1.06Z"></path></svg> Developer settings**, then click **Registered GitHub Apps**.
4. Next to the GitHub App you want to configure, click **Edit**.
5. In the left sidebar, click **<svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-key" aria-label="key" role="img"><path d="M10.5 0a5.499 5.499 0 1 1-1.288 10.848l-.932.932a.749.749 0 0 1-.53.22H7v.75a.749.749 0 0 1-.22.53l-.5.5a.749.749 0 0 1-.53.22H5v.75a.749.749 0 0 1-.22.53l-.5.5a.749.749 0 0 1-.53.22h-2A1.75 1.75 0 0 1 0 14.25v-2c0-.199.079-.389.22-.53l4.932-4.932A5.5 5.5 0 0 1 10.5 0Zm-4 5.5c-.001.431.069.86.205 1.269a.75.75 0 0 1-.181.768L1.5 12.56v1.69c0 .138.112.25.25.25h1.69l.06-.06v-1.19a.75.75 0 0 1 .75-.75h1.19l.06-.06v-1.19a.75.75 0 0 1 .75-.75h1.19l1.023-1.025a.75.75 0 0 1 .768-.18A4 4 0 1 0 6.5 5.5ZM11 6a1 1 0 1 1 0-2 1 1 0 0 1 0 2Z"></path></svg> Credentials**.
6. Click the **Workload federation** tab.
7. Click **New policy**.

### Choosing a name and issuer

First, we'll choose a name for the policy and edit the default issuer value if needed. Currently, the only available issuer type is GitHub Actions.

By default, the issuer (`iss`) value in OIDC tokens from GitHub Actions is `https://token.actions.githubusercontent.com` or, on GHE.com, `https://token.actions.SUBDOMAIN.ghe.com`.

Keep this value as the default unless your enterprise has customized its `iss` value. If it has, the issuer should look like `https://token.actions.githubusercontent.com/ENTERPRISE-SLUG`. See [OpenID Connect reference](/en/enterprise-cloud@latest/actions/reference/security/oidc#customizing-the-issuer-value-for-an-enterprise).

When you're ready, click **Continue**.

### Configuring the policy

A policy must match a single workflow in a single repository, running on a single branch.

1. Select the repository first, then enter the filepath of the workflow file and select the branch that workflow runs must come from. The workflow run will need to exactly match all of these parameters.

   * The repository and branch are matched against the `repository` and `ref` token claims, respectively.
   * The **workflow file** is matched against the `workflow_ref` claim.
   * To enforce a specific reusable workflow within the caller workflow, you can add `job_workflow_ref` as an optional claim below. This is the workflow file that defines the job requesting the token.

2. Under trigger events (`event_name` claim), choose **All events** or **Selected events**. We recommend **Selected events** and choosing only the events your workflow uses, such as `push`. A workflow run must match one of the selected events.

3. For more granular policies, add additional claims or custom claims.

   * Claims are keys that are present in the OIDC token by default, such as `environment` or `actor`. We recommend using individual claims rather than the `sub` claim, which combines several claims into one value.
   * Custom claims are specially configured keys, such as custom property values if your enterprise has added those to the OIDC token.

   For a full list of claims and example values, see [OpenID Connect reference](/en/actions/reference/security/oidc).

The form also shows the audience (`aud`), which you can't edit. Workflows must request their OIDC token with this audience.

When you're ready, click **Create policy**.

## Next steps

Share the app's client ID with workflow developers, and ask them to update their workflows to use OIDC. You can find the client ID on the app's settings page.

For instructions for developers, see [Configuring workload federation for GitHub Apps](/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps).