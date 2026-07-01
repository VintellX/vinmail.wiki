<h2>Getting started</h2>
<p>Run VinMail:</p>
<pre><code class="language-bash">vinmail</code></pre>
<p>Navigate using <code>↑</code> / <code>↓</code> or <code>j</code> / <code>k</code>, confirm with <code>Enter</code>, cancel or go back with <code>q</code>.</p>
<hr>

<h2>Adding an account</h2>
<p>From the main menu select <code>Add account</code>. VinMail will guide you through:</p>
<table>
<tr><td><strong>Alias</strong></td><td>a short name for the account, e.g. <code>work</code> or <code>personal</code></td></tr>
<tr><td><strong>Email address</strong></td><td>your full email address</td></tr>
<tr><td><strong>Display name</strong></td><td>the name recipients will see in the From field</td></tr>
<tr><td><strong>SMTP preset</strong></td><td>pick your provider or enter custom SMTP details</td></tr>
<tr><td><strong>Password</strong></td><td>your app password, stored as plain text or GPG encrypted</td></tr>
</table>
<p>Press <code>Esc</code> at any prompt to abort. VinMail will ask for confirmation before cancelling.</p>
<hr>

<h2>Gmail / Google Workspace setup</h2>
<p>Gmail does not allow your regular account password for SMTP. You must use an <strong>App Password</strong>.</p>
<ol>
<li>Go to your Google Account</li>
<li>Navigate to <code>Security → 2-Step Verification → App Passwords</code></li>
<li>Generate a password for "Mail"</li>
<li>Use that password when VinMail asks for your app password</li>
</ol>
<hr>

<h2>Switching accounts</h2>
<p>Select <code>Switch active account</code> from the main menu. The currently active account is marked with <code>★</code>. Selecting an account copies its config to <code>~/.msmtprc</code> so msmtp uses it for all outgoing mail.</p>
<hr>

<h2>Composing and sending mail</h2>
<p>Select <code>Compose &amp; send mail</code> from the main menu. You will see the compose screen:</p>
<pre><code>  From   : Your Name &lt;you@example.com&gt;
  To     : (required)
  Cc     : (none)
  Bcc    : (none)
  Subject: (empty)
  Attach : (none)
  GPG    : (unsigned)
</code></pre>
<table>
<tr><th>Key</th><th>Action</th></tr>
<tr><td><code>t</code></td><td>Edit To (editable any time, prefilled when editing)</td></tr>
<tr><td><code>c</code></td><td>Edit Cc (editable any time)</td></tr>
<tr><td><code>b</code></td><td>Edit Bcc (editable any time, not written to headers)</td></tr>
<tr><td><code>s</code></td><td>Edit Subject (editable any time)</td></tr>
<tr><td><code>e</code></td><td>Open body in <code>$EDITOR</code></td></tr>
<tr><td><code>a</code></td><td>Manage attachments — add by path (Tab completion supported), remove by index</td></tr>
<tr><td><code>g</code></td><td>Toggle GPG signing</td></tr>
<tr><td><code>d</code></td><td>Save as draft</td></tr>
<tr><td><code>y</code></td><td>Preview full body and send</td></tr>
<tr><td><code>q</code></td><td>Discard or exit — if draft was saved, exits without prompting</td></tr>
</table>
<hr>

<h2>Drafts</h2>
<p>Press <code>d</code> in the compose screen at any point to save your current message as a draft. All fields are saved — To, Cc, Bcc, Subject, body, attachments, and GPG settings.</p>
<p>From the main menu select <code>Drafts</code> (the count in brackets shows how many drafts are saved). Inside the draft list:</p>
<ul>
<li>Press <code>Enter</code> to open a draft — it reopens the compose screen pre-filled</li>
<li>Press <code>d</code> to delete a draft directly from the list without opening it</li>
<li>Press <code>q</code> to go back to the main menu</li>
</ul>
<p>When a draft is sent successfully it is deleted automatically.</p>
<hr>

<h2>Replying to mail</h2>
<p>Select <code>Reply to mail</code> from the main menu. VinMail will ask for the path to the original message as a <code>.eml</code> file. Tab completion is supported for the path.</p>
<p>Most mail clients can export a message as <code>.eml</code>:</p>
<ul>
<li><strong>Thunderbird</strong> — right-click message → Save As</li>
<li><strong>Gmail</strong> — open message → More (⋮) → Download message</li>
<li><strong>Apple Mail</strong> — File → Save As</li>
</ul>
<p>VinMail parses the original message and shows what it found:</p>
<pre><code>  From    : sender@example.com
  Subject : Project update
  Date    : Mon, 22 Jun 2026 10:00:00 +0000
  Msg-ID  : &lt;abc123@gmail.com&gt;
</code></pre>
<p>Then asks:</p>
<pre><code>  [1] Reply to sender only
  [2] Reply all
</code></pre>
<p>For reply-all, VinMail includes all original To and Cc recipients in the reply Cc field, filtering out your own address automatically. The compose screen opens pre-filled with the correct To, Cc, <code>Re:</code> subject, and the original body quoted below your cursor position.</p>
<p>Proper <code>In-Reply-To</code> and <code>References</code> headers are added so recipients' mail clients thread the conversation correctly.</p>
<hr>

<h2>Configuring your editor</h2>
<p>VinMail uses <code>$EDITOR</code> for composing mail bodies and editing account configs. It falls back to <code>vim</code> if nothing is set.</p>
<p>To change it permanently, add to your <code>~/.zshrc</code> or <code>~/.bashrc</code>:</p>
<pre><code class="language-bash">export EDITOR="nano"
export VISUAL="nano"</code></pre>
<p>Then reload:</p>
<pre><code class="language-bash">source ~/.zshrc
# or
source ~/.bashrc</code></pre>
<p>To use VS Code or another GUI editor, add <code>--wait</code> so VinMail waits for you to finish before continuing:</p>
<pre><code class="language-bash">export EDITOR="code --wait"</code></pre>
<p>To set the editor for a single session only:</p>
<pre><code class="language-bash">EDITOR=nano vinmail</code></pre>
<hr>

<h2>Data directory</h2>
<p>All VinMail data is stored in:</p>
<pre><code>~/.local/share/vinmail/
├── accounts/
│   ├── work.conf          ← msmtp config (chmod 600)
│   └── work.pass.gpg      ← GPG encrypted password (if used)
├── accounts.list          ← account registry
├── drafts/
│   ├── draft_1719045901.draft  ← draft metadata
│   └── draft_1719045901.body   ← draft body text
├── msmtp.log              ← send log
└── .active                ← current active account alias
~/.msmtprc                 ← copy of active account config
~/.mailrc                  ← seeded on first run</code></pre>
<p>If something goes wrong sending, check the log:</p>
<pre><code class="language-bash">cat ~/.local/share/vinmail/msmtp.log</code></pre>