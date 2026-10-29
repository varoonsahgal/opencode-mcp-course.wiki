<html><head></head><body><div><div></div><div><div><h1><span>🟢 </span><span>Student </span><span>Guide: </span><span>Installing </span><span>Node.js </span><span>on </span><span>Windows </span><span>and </span><span>macOS</span></h1><h2><span>Objective</span></h2><p><span>Install </span><span><span>Node.js </span><span>version </span><span>22 </span><span>or </span><span>higher</span></span> <span>and </span><span>verify </span><span>that </span><span>Node.js </span><span>and </span><span>npm </span><span>are </span><span>working </span><span>correctly.</span></p><p><span>Node.js </span><span>allows </span><span>you </span><span>to </span><span>run </span><span>JavaScript </span><span>applications </span><span>and </span><span>developer </span><span>tools, </span><span>including </span><span>MCP </span><span>servers. </span><span>npm </span><span>(Node </span><span>Package </span><span>Manager) </span><span>is </span><span>included </span><span>with </span><span>Node.js </span><span>and </span><span>is </span><span>used </span><span>to </span><span>install </span><span>JavaScript </span><span>packages.</span></p><p><span><span>Recommended:</span></span> <span>Node.js </span><span>24 </span><span>LTS </span><span>or </span><span>newer.</span></p><h2><span>🪟 </span><span>Option </span><span>1: </span><span>Install </span><span>Node.js </span><span>on </span><span>Windows</span></h2><h3><span>Step </span><span>1: </span><span>Download </span><span>Node.js</span></h3><ol><li><div><div><p><span>Open </span><span>your </span><span>web </span><span>browser.</span></p></div></div></li><li><div><div><p><span>Navigate </span><span>to </span><span><a href="https://nodejs.org/en/download?utm_source=chatgpt.com"><span><span>https://nodejs.org/en/download</span></span><span></span></a></span><span>.</span></p></div></div></li><li><div><div><p><span>Select </span><span>the </span><span><span>LTS </span><span>(Long-Term </span><span>Support)</span></span> <span>release.</span></p></div></div></li><li><div><div><p><span>Download </span><span>the </span><span>Windows </span><span>Installer </span><span>(</span><code><span>.msi</span></code><span>) </span><span>for </span><span>your </span><span>system, </span><span>typically </span><span>x64.</span></p></div></div></li></ol><h3><span>Step </span><span>2: </span><span>Run </span><span>the </span><span>installer</span></h3><ol><li><div><div><p><span>Double-click </span><span>the </span><span>downloaded </span><code><span>.msi</span></code> <span>file.</span></p></div></div></li><li><div><div><p><span>Click </span><span><span>Next</span></span><span>.</span></p></div></div></li><li><div><div><p><span>Accept </span><span>the </span><span>license </span><span>agreement.</span></p></div></div></li><li><div><div><p><span>Keep </span><span>the </span><span>default </span><span>installation </span><span>location.</span></p></div></div></li><li><div><div><p><span>Make </span><span>sure </span><span>npm </span><span>is </span><span>included </span><span>in </span><span>the </span><span>installation.</span></p></div></div></li><li><div><div><p><span>Click </span><span><span>Install</span></span><span>, </span><span>then </span><span><span>Finish</span></span><span>.</span></p></div></div></li></ol><h3><span>Step </span><span>3: </span><span>Verify </span><span>the </span><span>installation</span></h3><p><span>Open </span><span>a </span><span>new </span><span><span>PowerShell</span></span> <span>or </span><span><span>Command </span><span>Prompt</span></span> <span>window.</span></p><p><span>Check </span><span>Node.js:</span></p><div><div><pre dir="ltr"><code>node --version</code></pre></div></div><p><span>Expected </span><span>output </span><span>(example):</span></p><div><div><pre dir="ltr"><code>v24.x.x</code></pre></div></div><p><span>Check </span><span>npm:</span></p><div><div><pre dir="ltr"><code>npm --version</code></pre></div></div><p><span>Expected </span><span>output </span><span>(example):</span></p><div><div><pre dir="ltr"><code>11.x.x</code></pre></div></div><h3><span>Step </span><span>4: </span><span>Test </span><span>Node.js</span></h3><div><div><pre dir="ltr"><code>node -e "console.log('Node.js is working!')"</code></pre></div></div><p><span>Expected </span><span>output:</span></p><div><div><pre dir="ltr"><code>Node.js is working!</code></pre></div></div><h2><span>🍎 </span><span>Option </span><span>2: </span><span>Install </span><span>Node.js </span><span>on </span><span>macOS</span></h2><h3><span>Step </span><span>1: </span><span>Download </span><span>Node.js</span></h3><ol><li><div><div><p><span>Open </span><span>your </span><span>browser.</span></p></div></div></li><li><div><div><p><span>Navigate </span><span>to </span><span><a href="https://nodejs.org/en/download?utm_source=chatgpt.com"><span><span>https://nodejs.org/en/download</span></span><span></span></a></span><span>.</span></p></div></div></li><li><div><div><p><span>Select </span><span>the </span><span><span>LTS</span></span> <span>release </span><span>(version </span><span>22 </span><span>or </span><span>higher).</span></p></div></div></li><li><div><div><p><span>Download </span><span>the </span><span>macOS </span><span>Installer </span><span>(</span><code><span>.pkg</span></code><span>) </span><span>appropriate </span><span>for </span><span>your </span><span>Mac.</span></p></div></div></li></ol><h3><span>Step </span><span>2: </span><span>Run </span><span>the </span><span>installer</span></h3><ol><li><div><div><p><span>Double-click </span><span>the </span><span>downloaded </span><code><span>.pkg</span></code> <span>file.</span></p></div></div></li><li><div><div><p><span>Click </span><span><span>Continue</span></span><span>.</span></p></div></div></li><li><div><div><p><span>Accept </span><span>the </span><span>license </span><span>agreement.</span></p></div></div></li><li><div><div><p><span>Choose </span><span>the </span><span>default </span><span>installation </span><span>location.</span></p></div></div></li><li><div><div><p><span>Click </span><span><span>Install</span></span><span>.</span></p></div></div></li><li><div><div><p><span>Enter </span><span>your </span><span>Mac </span><span>password </span><span>if </span><span>prompted.</span></p></div></div></li><li><div><div><p><span>Click </span><span><span>Close</span></span> <span>when </span><span>installation </span><span>finishes.</span></p></div></div></li></ol><h3><span>Step </span><span>3: </span><span>Verify </span><span>the </span><span>installation</span></h3><p><span>Open </span><span><span>Terminal</span></span> <span>using </span><span>Spotlight </span><span>Search </span><span>(</span><code><span>Command </span><span>+ </span><span>Space</span></code><span>, </span><span>then </span><span>type </span><code><span>Terminal</span></code><span>).</span></p><p><span>Check </span><span>Node.js:</span></p><div><div><pre dir="ltr"><code>node --version</code></pre></div></div><p><span>Expected </span><span>output </span><span>(example):</span></p><div><div><pre dir="ltr"><code>v24.x.x</code></pre></div></div><p><span>Check </span><span>npm:</span></p><div><div><pre dir="ltr"><code>npm --version</code></pre></div></div><p><span>Expected </span><span>output </span><span>(example):</span></p><div><div><pre dir="ltr"><code>11.x.x</code></pre></div></div><h3><span>Step </span><span>4: </span><span>Test </span><span>Node.js</span></h3><div><div><pre dir="ltr"><code>node -e "console.log('Node.js is working!')"</code></pre></div></div><p><span>Expected </span><span>output:</span></p><div><div><pre dir="ltr"><code>Node.js is working!</code></pre></div></div><h2><span>Troubleshooting</span></h2><div><div>
Issue | Solution
-- | --
node is not recognized | Close and reopen Terminal or PowerShell.
Node.js version is below 22 | Download and install a newer LTS release.
npm is not recognized | Reinstall Node.js and ensure npm is included.
PowerShell blocks npm | Try npm.cmd --version or use Command Prompt.
macOS says command not found | Reopen Terminal and check that Node.js installed successfully.

</div></div><h2><span>✅ </span><span>Final </span><span>Verification </span><span>Checklist</span></h2><p><span>Before </span><span>proceeding, </span><span>confirm </span><span>that:</span></p><ul><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Node.js </span><span>version </span><span>22 </span><span>or </span><span>higher </span><span>is </span><span>installed.</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><code><span>node </span><span>--version</span></code> <span>works.</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><code><span>npm </span><span>--version</span></code> <span>works.</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>The </span><span>JavaScript </span><span>test </span><span>prints </span><code><span>Node.js </span><span>is </span><span>working!</span></code><span>.</span></span></label></div></div></div></li></ul><p><span><span>Installation </span><span>complete!</span></span> <span>Your </span><span>computer </span><span>is </span><span>now </span><span>ready </span><span>to </span><span>run </span><span>Node.js </span><span>applications </span><span>and </span><span>Node-based </span><span>developer </span><span>tools </span><span>such </span><span>as </span><span>OpenCode </span><span>and </span><span>MCP </span><span>servers.</span></p></div></div></div></body></html># 🟢 Student Guide: Installing Node.js on Windows and macOS

## Objective

Install Node.js version 22 or higher and verify that Node.js and npm are working correctly.

Node.js allows you to run JavaScript applications and developer tools, including MCP servers. npm (Node Package Manager) is included with Node.js and is used to install JavaScript packages.

Recommended: Node.js 24 LTS or newer.

## 🪟 Option 1: Install Node.js on Windows

### Step 1: Download Node.js

1. Open your web browser.
2. Navigate to [[https://nodejs.org/en/download](https://nodejs.org/en/download?utm_source=chatgpt.com)](https://nodejs.org/en/download?utm_source=chatgpt.com).
3. Select the LTS (Long-Term Support) release.
4. Download the Windows Installer (`.msi`) for your system, typically x64.

### Step 2: Run the installer

1. Double-click the downloaded `.msi` file.
2. Click Next.
3. Accept the license agreement.
4. Keep the default installation location.
5. Make sure npm is included in the installation.
6. Click Install, then Finish.

### Step 3: Verify the installation

Open a new PowerShell or Command Prompt window.

Check Node.js:

```
node --version
```

Expected output (example):

```
v24.x.x
```

Check npm:

```
npm --version
```

Expected output (example):

```
11.x.x
```

### Step 4: Test Node.js

```
node -e "console.log('Node.js is working!')"
```

Expected output:

```
Node.js is working!
```

## 🍎 Option 2: Install Node.js on macOS

### Step 1: Download Node.js

1. Open your browser.
2. Navigate to [[https://nodejs.org/en/download](https://nodejs.org/en/download?utm_source=chatgpt.com)](https://nodejs.org/en/download?utm_source=chatgpt.com).
3. Select the LTS release (version 22 or higher).
4. Download the macOS Installer (`.pkg`) appropriate for your Mac.

### Step 2: Run the installer

1. Double-click the downloaded `.pkg` file.
2. Click Continue.
3. Accept the license agreement.
4. Choose the default installation location.
5. Click Install.
6. Enter your Mac password if prompted.
7. Click Close when installation finishes.

### Step 3: Verify the installation

Open Terminal using Spotlight Search (`Command + Space`, then type `Terminal`).

Check Node.js:

```
node --version
```

Expected output (example):

```
v24.x.x
```

Check npm:

```
npm --version
```

Expected output (example):

```
11.x.x
```

### Step 4: Test Node.js

```
node -e "console.log('Node.js is working!')"
```

Expected output:

```
Node.js is working!
```

## Troubleshooting

| Issue                          | Solution                                                       |
| ------------------------------ | -------------------------------------------------------------- |
| `node` is not recognized       | Close and reopen Terminal or PowerShell.                       |
| Node.js version is below 22    | Download and install a newer LTS release.                      |
| `npm` is not recognized        | Reinstall Node.js and ensure npm is included.                  |
| PowerShell blocks `npm`        | Try `npm.cmd --version` or use Command Prompt.                 |
| macOS says `command not found` | Reopen Terminal and check that Node.js installed successfully. |

## ✅ Final Verification Checklist

Before proceeding, confirm that:

- Node.js version 22 or higher is installed.
- `node --version` works.
- `npm --version` works.
- The JavaScript test prints `Node.js is working!`.

Installation complete! Your computer is now ready to run Node.js applications and Node-based developer tools such as OpenCode and MCP servers.