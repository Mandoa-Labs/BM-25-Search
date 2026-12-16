# Inspecting and testing Copilot's work in a cloud sandbox

Access the cloud sandbox where Copilot works, so you can debug and test its changes like you would locally.

When Copilot works in a cloud sandbox, you can access the sandbox too, so you can debug and test its changes like you would on your own machine. Browse, download, and upload files, run commands in a terminal, and open the apps it builds in your browser, without checking out the branch or deploying anything.

File access, the terminal, and port forwarding are only available for sessions that run in a cloud sandbox, not for sessions that run on GitHub Actions. For more information, see [About cloud sandboxes for GitHub Copilot](/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes).

## Browsing, uploading, and downloading files

Use the file browser to check the current state of the sandbox, give Copilot files to work with, or download files that it creates. The file browser is available on GitHub.com, in the GitHub Copilot app, and in Visual Studio Code.

To use the file browser on GitHub.com:

1. In the session, click <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-sidebar-expand" aria-label="Open workbench" role="img"><path d="m4.177 7.823 2.396-2.396A.25.25 0 0 1 7 5.604v4.792a.25.25 0 0 1-.427.177L4.177 8.177a.25.25 0 0 1 0-.354Z"></path><path d="M0 1.75C0 .784.784 0 1.75 0h12.5C15.216 0 16 .784 16 1.75v12.5A1.75 1.75 0 0 1 14.25 16H1.75A1.75 1.75 0 0 1 0 14.25Zm1.75-.25a.25.25 0 0 0-.25.25v12.5c0 .138.112.25.25.25H9.5v-13Zm12.5 13a.25.25 0 0 0 .25-.25V1.75a.25.25 0 0 0-.25-.25H11v13Z"></path></svg> to open the workbench.
2. Click <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-plus" aria-label="New workbench tab" role="img"><path d="M7.75 2a.75.75 0 0 1 .75.75V7h4.25a.75.75 0 0 1 0 1.5H8.5v4.25a.75.75 0 0 1-1.5 0V8.5H2.75a.75.75 0 0 1 0-1.5H7V2.75A.75.75 0 0 1 7.75 2Z"></path></svg>, then click **Files**.
3. Choose what to do:

   * **Preview a file**: Click the file. You can preview text files up to 1 MB.
   * **Download a file**: Click the file, then click <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-download" aria-label="Download file" role="img"><path d="M2.75 14A1.75 1.75 0 0 1 1 12.25v-2.5a.75.75 0 0 1 1.5 0v2.5c0 .138.112.25.25.25h10.5a.25.25 0 0 0 .25-.25v-2.5a.75.75 0 0 1 1.5 0v2.5A1.75 1.75 0 0 1 13.25 14Z"></path><path d="M7.25 7.689V2a.75.75 0 0 1 1.5 0v5.689l1.97-1.969a.749.749 0 1 1 1.06 1.06l-3.25 3.25a.749.749 0 0 1-1.06 0L4.22 6.78a.749.749 0 1 1 1.06-1.06l1.97 1.969Z"></path></svg>.
   * **Upload files**: Drag the files onto a folder, or click **Upload files**.

## Opening a terminal

Open a terminal to debug like you would locally. For example, run the test suite, check the output, then tell Copilot what to fix.

* **GitHub.com**: In the session, click <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-sidebar-expand" aria-label="Open workbench" role="img"><path d="m4.177 7.823 2.396-2.396A.25.25 0 0 1 7 5.604v4.792a.25.25 0 0 1-.427.177L4.177 8.177a.25.25 0 0 1 0-.354Z"></path><path d="M0 1.75C0 .784.784 0 1.75 0h12.5C15.216 0 16 .784 16 1.75v12.5A1.75 1.75 0 0 1 14.25 16H1.75A1.75 1.75 0 0 1 0 14.25Zm1.75-.25a.25.25 0 0 0-.25.25v12.5c0 .138.112.25.25.25H9.5v-13Zm12.5 13a.25.25 0 0 0 .25-.25V1.75a.25.25 0 0 0-.25-.25H11v13Z"></path></svg> to open the workbench. Then click <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-plus" aria-label="New workbench tab" role="img"><path d="M7.75 2a.75.75 0 0 1 .75.75V7h4.25a.75.75 0 0 1 0 1.5H8.5v4.25a.75.75 0 0 1-1.5 0V8.5H2.75a.75.75 0 0 1 0-1.5H7V2.75A.75.75 0 0 1 7.75 2Z"></path></svg> and choose **Open terminal**.
* **GitHub Copilot app**: In a cloud session, click **Toggle panel**, then click **Terminal**.
* **GitHub Mobile**: Open the session, tap <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-kebab-horizontal" aria-label="More options" role="img"><path d="M8 9a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3ZM1.5 9a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Zm13 0a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"></path></svg>, then tap **Terminal**.

You can also open a terminal for a cloud session in Visual Studio Code.

## Testing a web app running in a sandbox with port forwarding

You can set up port forwarding so you can test a web app or API running in Copilot's cloud sandbox from your local machine, like you would a local development server, without deploying to a staging environment.

Forwarded ports are private. Only you can open the URL, after you sign in with your GitHub account. To forward a port, you need write access to the repository.

### Asking Copilot to forward a port

You can ask Copilot to forward a port in any client that supports cloud sessions.

1. Ask Copilot to start the app and forward its port. For example:

   ```text copy
   Start the development server and forward its port so I can try the app.
   ```

2. Open the URL that Copilot returns.

If the page doesn't load, check that the app is running. A port can be forwarded before anything is listening on it, but its URL only works once the app starts.

### Forwarding a port yourself

To forward a port on GitHub.com:

1. Open the session, then click <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-plug" aria-label="Forwarded ports" role="img"><path d="M4 8H2.5a1 1 0 0 0-1 1v5.25a.75.75 0 0 1-1.5 0V9a2.5 2.5 0 0 1 2.5-2.5H4V5.133a1.75 1.75 0 0 1 1.533-1.737l2.831-.353.76-.913c.332-.4.825-.63 1.344-.63h.782c.966 0 1.75.784 1.75 1.75V4h2.25a.75.75 0 0 1 0 1.5H13v4h2.25a.75.75 0 0 1 0 1.5H13v.75a1.75 1.75 0 0 1-1.75 1.75h-.782c-.519 0-1.012-.23-1.344-.63l-.761-.912-2.83-.354A1.75 1.75 0 0 1 4 9.867Zm6.276-4.91-.95 1.14a.753.753 0 0 1-.483.265l-3.124.39a.25.25 0 0 0-.219.248v4.734c0 .126.094.233.219.249l3.124.39a.752.752 0 0 1 .483.264l.95 1.14a.25.25 0 0 0 .192.09h.782a.25.25 0 0 0 .25-.25v-8.5a.25.25 0 0 0-.25-.25h-.782a.25.25 0 0 0-.192.09Z"></path></svg> in the header.
2. Under "App port", type the port that your app listens on, then click **Forward port**.
3. Click **Open preview**.

To stop forwarding a port, click <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-x" aria-label="Stop forwarding port" role="img"><path d="M3.72 3.72a.75.75 0 0 1 1.06 0L8 6.94l3.22-3.22a.749.749 0 0 1 1.275.326.749.749 0 0 1-.215.734L9.06 8l3.22 3.22a.749.749 0 0 1-.326 1.275.749.749 0 0 1-.734-.215L8 9.06l-3.22 3.22a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042L6.94 8 3.72 4.78a.75.75 0 0 1 0-1.06Z"></path></svg> next to it. The app keeps running in the sandbox.

The GitHub Copilot app also has controls to forward ports and view your forwarded ports.