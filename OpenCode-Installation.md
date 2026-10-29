<html><head></head><body><div><div></div><div><div><h1><span>🛠️ </span><span>Student </span><span>Handout: </span><span>Installing </span><span>OpenCode </span><span>on </span><span>Linux, </span><span>Windows, </span><span>and </span><span>macOS</span></h1><p><span>Hands-on </span><span>Setup </span><span>Guide </span><span>| </span><span>October </span><span>2026 </span><span>| </span><span>Estimated </span><span>time: </span><span>10–20 </span><span>minutes</span></p><h2><span>🎯 </span><span>Objective</span></h2><p><span>Install </span><span>and </span><span>launch </span><span><span><span>OpenCode</span></span></span> <span>on </span><span>your </span><span>computer </span><span>or </span><span>provided </span><span>lab </span><span>environment.</span></p><p><span>OpenCode </span><span>is </span><span>an </span><span>open-source </span><span>AI </span><span>coding </span><span>agent </span><span>that </span><span>runs </span><span>in </span><span>your </span><span>terminal. </span><span>It </span><span>can </span><span>help </span><span>write </span><span>code, </span><span>inspect </span><span>files, </span><span>execute </span><span>commands, </span><span>and </span><span>connect </span><span>to </span><span>external </span><span>tools </span><span>through </span><span>the </span><span>Model </span><span>Context </span><span>Protocol </span><span>(MCP).</span></p><p><span>By </span><span>the </span><span>end </span><span>of </span><span>this </span><span>setup, </span><span>you </span><span>should </span><span>be </span><span>able </span><span>to </span><span>run:</span></p><div><div><pre dir="ltr"><code>opencode</code></pre></div></div><p><span>and </span><span>see </span><span>the </span><span>OpenCode </span><span>interactive </span><span>interface.</span></p><p><span><span>Important:</span></span> <span>OpenCode </span><span>has </span><span>two </span><span>major </span><span>versions, </span><span>V1 </span><span>and </span><span>V2. </span><span>This </span><span>handout </span><span>uses </span><span><span>OpenCode </span><span>V1</span></span><span>, </span><span>which </span><span>is </span><span>appropriate </span><span>for </span><span>labs </span><span>written </span><span>against </span><span>the </span><span>original </span><code><span>opencode-ai</span></code> <span>package. </span><span>Do </span><span>not </span><span>mix </span><span>V1 </span><span>and </span><span>V2 </span><span>installation </span><span>commands. </span><span><span><span></span></span></span></p><div><span><div></div></span><span><span><span>OpenCode </span><span>Docs</span></span></span><span><span><span>+1</span></span></span></div><p></p><h2><span>1. </span><span>Choose </span><span>your </span><span>operating </span><span>system</span></h2><div><div><div><label><div></div>🐧 Linux — DataCouch browser-based Ubuntu VM</label></div><div><label><div></div>🪟 Windows 10/11</label></div><div><label><div></div>🍎 macOS</label></div></div><div></div><p><span>Recommended </span><span>installation</span></p><div><div><pre dir="ltr"><code>curl -fsSL https://opencode.ai/install | bash</code></pre></div></div><p><span>No </span><span>Snap </span><span>installation </span><span>required.</span></p></div><h2><span>2. </span><span>Linux </span><span>installation </span><span>— </span><span>DataCouch </span><span>lab </span><span>VM</span></h2><p><span>These </span><span>instructions </span><span>apply </span><span>to </span><span>the </span><span>browser-based </span><span>Ubuntu </span><span>desktop </span><span>shown </span><span>in </span><span>the </span><span>lab </span><span>environment.</span></p><div><div><a href="https://images.openai.com/static-rsc-4/aXaKDVekSN5nP2wCkqxQc9Y3dUZ1uahtEjq9hJL7Yg7zuv7i_gIelmVn-4T5CzcqqatWRhjT9JIf2HCIGRn34RyD57-pTmpokRdv0Aq9HeRHFuCmRsLWIwk7LFmo1Ob-56M5w--xjJqL_gCCLvlz35zAQ1bEQcHM1EU53R0TB-w?purpose=inline">MATE Terminal | MATEwiki</a><div><div></div></div><div></div><div><div><div><div></div></div><span></span></div></div><div><a href="https://wiki.mate-desktop.org/mate-desktop/applications/mate-terminal/?utm_source=chatgpt.com"><span>wiki.mate-desktop.org</span></a></div></div></div><h3><span>Step </span><span>1 </span><span>— </span><span>Open </span><span>the </span><span>terminal</span></h3><p><span>On </span><span>the </span><span>Linux </span><span>desktop, </span><span>double-click </span><span><span>MATE </span><span>Terminal</span></span><span>.</span></p><p><span>You </span><span>should </span><span>see </span><span>a </span><span>prompt </span><span>similar </span><span>to:</span></p><div><div><pre dir="ltr"><code>training@ip-172-31-43-80:~$</code></pre></div></div><h3><span>Step </span><span>2 </span><span>— </span><span>Install </span><span>OpenCode</span></h3><p><span>Copy </span><span>and </span><span>paste </span><span>the </span><span>following </span><span>command:</span></p><div><div><pre dir="ltr"><code>curl -fsSL https://opencode.ai/install | bash</code></pre></div></div><p><span>Wait </span><span>for </span><span>the </span><span>installation </span><span>to </span><span>finish.</span></p><p><span>This </span><span>downloads </span><span>and </span><span>runs </span><span>OpenCode's </span><span>official </span><span>installation </span><span>script. </span><span>Use </span><span>it </span><span>only </span><span>in </span><span>the </span><span>authorized </span><span>lab </span><span>environment.</span></p><h3><span>Step </span><span>3 </span><span>— </span><span>Refresh </span><span>the </span><span>terminal</span></h3><p><span>Run:</span></p><div><div><pre dir="ltr"><code>source ~/.bashrc</code></pre></div></div><p><span>If </span><span>the </span><span>command </span><span>is </span><span>still </span><span>not </span><span>recognized, </span><span>close </span><span>the </span><span>terminal </span><span>and </span><span>open </span><span>a </span><span>new </span><span>one.</span></p><h3><span>Step </span><span>4 </span><span>— </span><span>Verify </span><span>the </span><span>installation</span></h3><div><div><pre dir="ltr"><code>opencode --version</code></pre></div></div><p><span>Expected </span><span>result: </span><span>A </span><span>version </span><span>number </span><span>appears.</span></p><h3><span>Step </span><span>5 </span><span>— </span><span>Launch </span><span>OpenCode</span></h3><div><div><pre dir="ltr"><code>opencode</code></pre></div></div><p><span>You </span><span>should </span><span>now </span><span>see </span><span>the </span><span>OpenCode </span><span>terminal </span><span>interface.</span></p><h3><span>⚠️ </span><span>Troubleshooting: </span><span>Snap </span><span>installation </span><span>failure</span></h3><p><span>On </span><span>some </span><span>DataCouch </span><span>Ubuntu </span><span>machines, </span><span>running:</span></p><div><div><pre dir="ltr"><code>sudo snap install opencode</code></pre></div></div><p><span>may </span><span>produce </span><span>an </span><span>error </span><span>about </span><span>unsupported </span><span>Snap </span><span>features </span><span>or </span><span>an </span><span>outdated </span><code><span>snapd</span></code> <span>version.</span></p><p><span><span>Solution:</span></span> <span>Avoid </span><span>Snap </span><span>and </span><span>use </span><span>the </span><span>installation </span><span>script </span><span>from </span><span>Step </span><span>2 </span><span>instead.</span></p><p><span>If </span><code><span>curl</span></code> <span>is </span><span>missing, </span><span>install </span><span>it </span><span>first:</span></p><div><div><pre dir="ltr"><code>sudo apt update
sudo apt install -y curl</code></pre></div></div><p><span>If </span><span>the </span><span>installation </span><span>succeeds </span><span>but </span><code><span>opencode</span></code> <span>is </span><span>not </span><span>found, </span><span>try:</span></p><div><div><pre dir="ltr"><code>export PATH="$HOME/.opencode/bin:$PATH"
opencode --version</code></pre></div></div><p><span>This </span><span>assumes </span><span>the </span><span>installer </span><span>used </span><span>the </span><span>default </span><code><span>~/.opencode/bin</span></code> <span>location.</span></p><div></div><h2><span>3. </span><span>Windows </span><span>installation</span></h2><h3><span>Step </span><span>1 </span><span>— </span><span>Install </span><span>Node.js</span></h3><p><span>Visit </span><span><a href="https://nodejs.org/en/download?utm_source=chatgpt.com"><span><span>Node.js </span><span>official </span><span>download</span></span><span></span></a></span><span>.</span></p><p><span>Download </span><span>and </span><span>install </span><span>the </span><span>current </span><span>LTS </span><span>release </span><span>of </span><span>Node.js, </span><span>which </span><span>includes </span><span>npm </span><span>(Node </span><span>Package </span><span>Manager).</span></p><h3><span>Step </span><span>2 </span><span>— </span><span>Open </span><span>PowerShell</span></h3><p><span>Click </span><span>Start, </span><span>type </span><code><span>PowerShell</span></code><span>, </span><span>and </span><span>open </span><span>it.</span></p><p><span>Check </span><span>that </span><span>Node.js </span><span>and </span><span>npm </span><span>are </span><span>available:</span></p><div><div><pre dir="ltr"><code>node --version
npm --version</code></pre></div></div><p><span>Both </span><span>commands </span><span>should </span><span>display </span><span>version </span><span>numbers.</span></p><h3><span>Step </span><span>3 </span><span>— </span><span>Install </span><span>OpenCode</span></h3><div><div><pre dir="ltr"><code>npm install -g opencode-ai</code></pre></div></div><p><span>The </span><code><span>-g</span></code> <span>flag </span><span>installs </span><span>the </span><span>command </span><span>globally </span><span>for </span><span>your </span><span>user </span><span>environment.</span></p><h3><span>Step </span><span>4 </span><span>— </span><span>Verify </span><span>and </span><span>launch</span></h3><div><div><pre dir="ltr"><code>opencode --version
opencode</code></pre></div></div><p><span>If </span><code><span>opencode</span></code> <span>is </span><span>not </span><span>recognized, </span><span>close </span><span>and </span><span>reopen </span><span>PowerShell.</span></p><h3><span>Alternative: </span><span>Windows </span><span>Subsystem </span><span>for </span><span>Linux </span><span>(WSL)</span></h3><p><span>OpenCode </span><span>officially </span><span>recommends </span><span>WSL </span><span>for </span><span>its </span><span>Linux </span><span>tooling </span><span>compatibility. </span><span><span><span></span></span></span></p><div><span><div></div></span><span><span><span>OpenCode </span><span>Docs</span></span></span><span><span><span>+1</span></span></span></div><p></p><p><span>To </span><span>set </span><span>up </span><span>WSL, </span><span>open </span><span>PowerShell </span><span>as </span><span>Administrator:</span></p><div><div><pre dir="ltr"><code>wsl --install</code></pre></div></div><p><span>Restart </span><span>Windows </span><span>if </span><span>prompted. </span><span>Open </span><span>Ubuntu </span><span>from </span><span>the </span><span>Start </span><span>menu </span><span>and </span><span>complete </span><span>its </span><span>first-run </span><span>setup.</span></p><p><span>Inside </span><span>the </span><span>Ubuntu </span><span>terminal, </span><span>run:</span></p><div><div><pre dir="ltr"><code>curl -fsSL https://opencode.ai/install | bash</code></pre></div></div><p><span>Then:</span></p><div><div><pre dir="ltr"><code>source ~/.bashrc
opencode --version
opencode</code></pre></div></div><p><span><span>Note:</span></span> <span>Install </span><span>OpenCode </span><span>inside </span><span>WSL </span><span>if </span><span>you </span><span>intend </span><span>to </span><span>run </span><span>it </span><span>there. </span><span>A </span><span>Windows </span><span>installation </span><span>and </span><span>a </span><span>WSL </span><span>installation </span><span>are </span><span>separate.</span></p><div></div><h2><span>4. </span><span>macOS </span><span>installation</span></h2><h3><span>Step </span><span>1 </span><span>— </span><span>Open </span><span>Terminal</span></h3><p><span>Press </span><code><span>Command </span><span>+ </span><span>Space</span></code><span>, </span><span>type </span><code><span>Terminal</span></code><span>, </span><span>and </span><span>press </span><span>Enter.</span></p><h3><span>Step </span><span>2 </span><span>— </span><span>Check </span><span>for </span><span>Homebrew</span></h3><div><div><pre dir="ltr"><code>brew --version</code></pre></div></div><p><span>If </span><span>Homebrew </span><span>is </span><span>installed, </span><span>proceed </span><span>to </span><span>Step </span><span>3.</span></p><p><span>If </span><span>not, </span><span>visit </span><span><a href="https://brew.sh/?utm_source=chatgpt.com"><span><span>Homebrew</span></span><span></span></a></span> <span>and </span><span>follow </span><span>the </span><span>installation </span><span>instructions.</span></p><h3><span>Step </span><span>3 </span><span>— </span><span>Install </span><span>OpenCode</span></h3><div><div><pre dir="ltr"><code>brew install anomalyco/tap/opencode</code></pre></div></div><p><span>This </span><span>installs </span><span>OpenCode </span><span>V1 </span><span>using </span><span>the </span><span>official </span><span>Homebrew </span><span>tap.</span></p><h3><span>Step </span><span>4 </span><span>— </span><span>Verify</span></h3><div><div><pre dir="ltr"><code>opencode --version</code></pre></div></div><h3><span>Step </span><span>5 </span><span>— </span><span>Launch</span></h3><div><div><pre dir="ltr"><code>opencode</code></pre></div></div><p><span><span>Alternative </span><span>without </span><span>Homebrew:</span></span> <span>Run </span><span>the </span><span>same </span><span>official </span><span>installation </span><span>script </span><span>used </span><span>on </span><span>Linux:</span></p><div><div><pre dir="ltr"><code>curl -fsSL https://opencode.ai/install | bash</code></pre></div></div><p><span>If </span><span>necessary, </span><span>restart </span><span>Terminal </span><span>to </span><span>load </span><span>the </span><span>updated </span><span>PATH.</span></p><div></div><h2><span>5. </span><span>First-time </span><span>setup </span><span>— </span><span>All </span><span>operating </span><span>systems</span></h2><p><span>After </span><span>installing </span><span>OpenCode, </span><span>complete </span><span>these </span><span>steps.</span></p><h3><span>Step </span><span>1 </span><span>— </span><span>Open </span><span>a </span><span>project </span><span>directory</span></h3><p><span>OpenCode </span><span>operates </span><span>within </span><span>the </span><span>directory </span><span>from </span><span>which </span><span>you </span><span>launch </span><span>it.</span></p><p><span>For </span><span>example, </span><span>on </span><span>Linux </span><span>or </span><span>macOS:</span></p><div><div><pre dir="ltr"><code>mkdir -p ~/opencode-lab
cd ~/opencode-lab
opencode</code></pre></div></div><p><span>On </span><span>Windows </span><span>PowerShell:</span></p><div><div><pre dir="ltr"><code>mkdir "$HOME\opencode-lab"
cd "$HOME\opencode-lab"
opencode</code></pre></div></div><h3><span>Step </span><span>2 </span><span>— </span><span>Connect </span><span>an </span><span>AI </span><span>model</span></h3><p><span>OpenCode </span><span>is </span><span>the </span><span>AI </span><span>coding </span><span>application, </span><span>but </span><span>it </span><span>needs </span><span>access </span><span>to </span><span>a </span><span>language </span><span>model </span><span>to </span><span>generate </span><span>responses.</span></p><p><span>Depending </span><span>on </span><span>your </span><span>lab </span><span>configuration, </span><span>you </span><span>may </span><span>use </span><span>a </span><span>preconfigured </span><span>model </span><span>or </span><span>connect </span><span>a </span><span>model </span><span>provider.</span></p><p><span>Inside </span><span>OpenCode, </span><span>type:</span></p><div><div><pre dir="ltr"><code>/connect</code></pre></div></div><p><span>Follow </span><span>the </span><span>prompts </span><span>to </span><span>connect </span><span>a </span><span>supported </span><span>provider, </span><span>if </span><span>needed. </span><span>Some </span><span>providers </span><span>require </span><span>an </span><span>API </span><span>key </span><span>or </span><span>paid </span><span>subscription.</span></p><h3><span>Step </span><span>3 </span><span>— </span><span>Test </span><span>OpenCode</span></h3><p><span>Type </span><span>this </span><span>prompt </span><span>into </span><span>OpenCode:</span></p><blockquote><p><span>Explain </span><span>what </span><span>the </span><span>Model </span><span>Context </span><span>Protocol </span><span>(MCP) </span><span>is </span><span>in </span><span>three </span><span>simple </span><span>sentences. </span><span>Do </span><span>not </span><span>create </span><span>or </span><span>modify </span><span>any </span><span>files.</span></p></blockquote><p><span>You </span><span>should </span><span>receive </span><span>a </span><span>response </span><span>from </span><span>the </span><span>configured </span><span>language </span><span>model.</span></p><h2><span>6. </span><span>Troubleshooting </span><span>reference</span></h2><div><div>
Problem | Suggested fix
-- | --
opencode: command not found | Restart the terminal and check your PATH.
curl: command not found | Install curl on Linux using sudo apt install curl.
Snap unsupported features error | Use the official installation script instead of Snap.
npm: command not found | Install Node.js LTS, then reopen the terminal.
brew: command not found | Install Homebrew or use the installation script.
Permission denied during npm installation | Check npm permissions or use a Node version manager; avoid blindly using sudo npm.
OpenCode launches but cannot generate responses | Check that a supported AI provider/model is configured and accessible.

</div></div><p><span>Do </span><span>not </span><span>switch </span><span>versions </span><span>during </span><span>a </span><span>lab </span><span>unless </span><span>instructed, </span><span>because </span><span>configurations </span><span>and </span><span>behavior </span><span>may </span><span>differ. </span><span><span><span></span></span></span></p><div><span><div></div></span><span><span><span>OpenCode </span><span>Docs</span></span></span><span><span><span>+1</span></span></span></div><p></p><p><span><span>Official </span><span>references:</span></span> <span><a href="https://opencode.ai/docs?utm_source=chatgpt.com"><span><span>OpenCode </span><span>V1 </span><span>documentation</span></span><span></span></a></span> <span>· </span><span><a href="https://opencode.ai/v2/docs?utm_source=chatgpt.com"><span><span>OpenCode </span><span>V2 </span><span>documentation</span></span><span></span></a></span> <span>· </span><span><a href="https://opencode.ai/download?utm_source=chatgpt.com"><span><span>OpenCode </span><span>downloads</span></span><span></span></a></span></p></div></div></div></body></html># 🛠️ Student Handout: Installing OpenCode on Linux, Windows, and macOS

Hands-on Setup Guide | October 2026 | Estimated time: 10–20 minutes

## 🎯 Objective

Install and launch OpenCode on your computer or provided lab environment.

OpenCode is an open-source AI coding agent that runs in your terminal. It can help write code, inspect files, execute commands, and connect to external tools through the Model Context Protocol (MCP).

By the end of this setup, you should be able to run:

```
opencode
```

and see the OpenCode interactive interface.

Important: OpenCode has two major versions, V1 and V2. This handout uses OpenCode V1, which is appropriate for labs written against the original `opencode-ai` package. Do not mix V1 and V2 installation commands.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.opencode.ai\&sz=32)

OpenCode Docs+1



## 1. Choose your operating system

🐧 Linux — DataCouch browser-based Ubuntu VM

🪟 Windows 10/11

🍎 macOS

Recommended installation

```
curl -fsSL https://opencode.ai/install | bash
```

No Snap installation required.

## 2. Linux installation — DataCouch lab VM

These instructions apply to the browser-based Ubuntu desktop shown in the lab environment.

[[MATE Terminal | MATEwiki](https://images.openai.com/static-rsc-4/aXaKDVekSN5nP2wCkqxQc9Y3dUZ1uahtEjq9hJL7Yg7zuv7i_gIelmVn-4T5CzcqqatWRhjT9JIf2HCIGRn34RyD57-pTmpokRdv0Aq9HeRHFuCmRsLWIwk7LFmo1Ob-56M5w--xjJqL_gCCLvlz35zAQ1bEQcHM1EU53R0TB-w?purpose=inline)](https://images.openai.com/static-rsc-4/aXaKDVekSN5nP2wCkqxQc9Y3dUZ1uahtEjq9hJL7Yg7zuv7i_gIelmVn-4T5CzcqqatWRhjT9JIf2HCIGRn34RyD57-pTmpokRdv0Aq9HeRHFuCmRsLWIwk7LFmo1Ob-56M5w--xjJqL_gCCLvlz35zAQ1bEQcHM1EU53R0TB-w?purpose=inline)

[[wiki.mate-desktop.org](https://wiki.mate-desktop.org/mate-desktop/applications/mate-terminal/?utm_source=chatgpt.com)](https://wiki.mate-desktop.org/mate-desktop/applications/mate-terminal/?utm_source=chatgpt.com)

### Step 1 — Open the terminal

On the Linux desktop, double-click MATE Terminal.

You should see a prompt similar to:

```
training@ip-172-31-43-80:~$
```

### Step 2 — Install OpenCode

Copy and paste the following command:

```
curl -fsSL https://opencode.ai/install | bash
```

Wait for the installation to finish.

This downloads and runs OpenCode's official installation script. Use it only in the authorized lab environment.

### Step 3 — Refresh the terminal

Run:

```
source ~/.bashrc
```

If the command is still not recognized, close the terminal and open a new one.

### Step 4 — Verify the installation

```
opencode --version
```

Expected result: A version number appears.

### Step 5 — Launch OpenCode

```
opencode
```

You should now see the OpenCode terminal interface.

### ⚠️ Troubleshooting: Snap installation failure

On some DataCouch Ubuntu machines, running:

```
sudo snap install opencode
```

may produce an error about unsupported Snap features or an outdated `snapd` version.

Solution: Avoid Snap and use the installation script from Step 2 instead.

If `curl` is missing, install it first:

```
sudo apt update
sudo apt install -y curl
```

If the installation succeeds but `opencode` is not found, try:

```
export PATH="$HOME/.opencode/bin:$PATH"
opencode --version
```

This assumes the installer used the default `~/.opencode/bin` location.

## 3. Windows installation

### Step 1 — Install Node.js

Visit [[Node.js official download](https://nodejs.org/en/download?utm_source=chatgpt.com)](https://nodejs.org/en/download?utm_source=chatgpt.com).

Download and install the current LTS release of Node.js, which includes npm (Node Package Manager).

### Step 2 — Open PowerShell

Click Start, type `PowerShell`, and open it.

Check that Node.js and npm are available:

```
node --version
npm --version
```

Both commands should display version numbers.

### Step 3 — Install OpenCode

```
npm install -g opencode-ai
```

The `-g` flag installs the command globally for your user environment.

### Step 4 — Verify and launch

```
opencode --version
opencode
```

If `opencode` is not recognized, close and reopen PowerShell.

### Alternative: Windows Subsystem for Linux (WSL)

OpenCode officially recommends WSL for its Linux tooling compatibility.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.opencode.ai\&sz=32)

OpenCode Docs+1



To set up WSL, open PowerShell as Administrator:

```
wsl --install
```

Restart Windows if prompted. Open Ubuntu from the Start menu and complete its first-run setup.

Inside the Ubuntu terminal, run:

```
curl -fsSL https://opencode.ai/install | bash
```

Then:

```
source ~/.bashrc
opencode --version
opencode
```

Note: Install OpenCode inside WSL if you intend to run it there. A Windows installation and a WSL installation are separate.

## 4. macOS installation

### Step 1 — Open Terminal

Press `Command + Space`, type `Terminal`, and press Enter.

### Step 2 — Check for [Homebrew](https://brew.sh/?utm_source=chatgpt.com)

```
brew --version
```

If Homebrew is installed, proceed to Step 3.

If not, visit [Homebrew](https://brew.sh?utm_source=chatgpt.com) and follow the installation instructions.

### Step 3 — Install OpenCode

```
brew install anomalyco/tap/opencode
```

This installs OpenCode V1 using the official Homebrew tap.

### Step 4 — Verify

```
opencode --version
```

### Step 5 — Launch

```
opencode
```

Alternative without Homebrew: Run the same official installation script used on Linux:

```
curl -fsSL https://opencode.ai/install | bash
```

If necessary, restart Terminal to load the updated PATH.

## 5. First-time setup — All operating systems

After installing OpenCode, complete these steps.

### Step 1 — Open a project directory

OpenCode operates within the directory from which you launch it.

For example, on Linux or macOS:

```
mkdir -p ~/opencode-lab
cd ~/opencode-lab
opencode
```

On Windows PowerShell:

```
mkdir "$HOME\opencode-lab"
cd "$HOME\opencode-lab"
opencode
```

### Step 2 — Connect an AI model

OpenCode is the AI coding application, but it needs access to a language model to generate responses.

Depending on your lab configuration, you may use a preconfigured model or connect a model provider.

Inside OpenCode, type:

```
/connect
```

Follow the prompts to connect a supported provider, if needed. Some providers require an API key or paid subscription.

### Step 3 — Test OpenCode

Type this prompt into OpenCode:

> Explain what the Model Context Protocol (MCP) is in three simple sentences. Do not create or modify any files.

You should receive a response from the configured language model.

## 6. Troubleshooting reference

| Problem                                         | Suggested fix                                                                        |
| ----------------------------------------------- | ------------------------------------------------------------------------------------ |
| `opencode: command not found`                   | Restart the terminal and check your PATH.                                            |
| `curl: command not found`                       | Install curl on Linux using `sudo apt install curl`.                                 |
| Snap unsupported features error                 | Use the official installation script instead of Snap.                                |
| `npm: command not found`                        | Install Node.js LTS, then reopen the terminal.                                       |
| `brew: command not found`                       | Install Homebrew or use the installation script.                                     |
| Permission denied during npm installation       | Check npm permissions or use a Node version manager; avoid blindly using `sudo npm`. |
| OpenCode launches but cannot generate responses | Check that a supported AI provider/model is configured and accessible.               |

## 7. Installation checklist

Setup progress

0 of 5

I installed OpenCode on my operating system.

I verified the installation with opencode --version.

I successfully launched OpenCode.

I configured or selected an AI model.

I submitted a test prompt and received a response.

## 8. Important note about OpenCode versions

OpenCode V1 and V2 are different major versions, and their installation packages differ. This handout deliberately uses V1.

If a future lab explicitly requires OpenCode V2, use the corresponding official commands instead:

| Platform            | OpenCode V2 installation                             |
| ------------------- | ---------------------------------------------------- |
| Linux/macOS         | `curl -fsSL https://opencode.ai/v2/install \\| bash` |
| Windows with npm    | `npm install -g @opencode/cli`                       |
| macOS with Homebrew | `brew install anomalyco/tap/opencode-v2`             |

Do not switch versions during a lab unless instructed, because configurations and behavior may differ.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.opencode.ai\&sz=32)

OpenCode Docs+1



Official references: [[OpenCode V1 documentation](https://opencode.ai/docs?utm_source=chatgpt.com)](https://opencode.ai/docs?utm_source=chatgpt.com) · [[OpenCode V2 documentation](https://opencode.ai/v2/docs?utm_source=chatgpt.com)](https://opencode.ai/v2/docs?utm_source=chatgpt.com) · [[OpenCode downloads](https://opencode.ai/download?utm_source=chatgpt.com)](https://opencode.ai/download?utm_source=chatgpt.com)