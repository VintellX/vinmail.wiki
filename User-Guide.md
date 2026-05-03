<h2 data-heading="Getting started">Getting started</h2>
<p>Run VinMail:</p>
<pre><code class="language-bash">vinmail
</code></pre>
<p>Navigate using <code>↑</code> / <code>↓</code> or <code>j</code> / <code>k</code>, confirm with <code>Enter</code>, cancel or go back with <code>q</code>.</p>
<hr>
<h2 data-heading="Adding an account">Adding an account</h2>
<p>From the main menu select <code>Add account</code>. VinMail will guide you through:</p>
<table>
<tr><td><strong>Alias</strong></td><td>→ a short name for the account, e.g. <code>work</code> or <code>personal</code></td></tr>
<tr><td><strong>Email address</strong></td><td>→ your full email address</td></tr>
<tr><td><strong>Display name</strong></td><td>→ the name recipients will see in the From field</td></tr>
<tr><td><strong>SMTP preset</strong></td><td>→ pick your provider or enter custom SMTP details</td></tr>
<tr><td><strong>Password</strong></td><td>→ your app password, stored as plain text or GPG encrypted</td></tr>
</table>
<p>Leave any prompt empty and press <code>Enter</code> to abort the wizard at any point.</p>
<hr>
<h2 data-heading="Gmail / Google Workspace setup">Gmail / Google Workspace setup</h2>
<p>Gmail does not allow your regular account password for SMTP. You must use an <strong>App Password</strong>.</p>
<ol>
<li>Go to your Google Account</li>
<li>Navigate to <code>Security → 2-Step Verification → App Passwords</code></li>
<li>Generate a password for "Mail"</li>
<li>Use that password when VinMail asks for your app password</li>
</ol>
<hr>
<h2 data-heading="Switching accounts">Switching accounts</h2>
<p>Select <code>Switch active account</code> from the main menu. The currently active account is marked with <code>★</code>. Selecting an account copies its config to <code>~/.msmtprc</code> so msmtp uses it for all outgoing mail.</p>
<hr>
<h2 data-heading="Composing and sending mail">Composing and sending mail</h2>
<p>Select <code>Compose &#x26; send mail</code> from the main menu. You will see the compose screen:</p>
<pre><code>  From   : Your Name &#x3C;you@example.com>
  To     : (required)
  Cc     : (none)
  Bcc    : (none)
  Subject: (empty)
  Attach : (none)
  GPG    : (unsigned)
</code></pre>

Key | Action
-- | --
t | Edit To
c | Edit Cc
b | Edit Bcc
s | Edit Subject
e | Open body in $EDITOR
a | Manage attachments
g | Toggle GPG signing
y | Preview and send
q | Discard draft


<hr>
<h2 data-heading="Configuring your editor">Configuring your editor</h2>
<p>VinMail uses <code>$EDITOR</code> for composing mail bodies and editing account configs. It falls back to <code>vim</code> if nothing is set.</p>
<p>To change it permanently, add to your <code>~/.zshrc</code> or <code>~/.bashrc</code>:</p>
<pre><code class="language-bash">export EDITOR="nano"
export VISUAL="nano"
</code></pre>
<p>Then reload:</p>
<pre><code class="language-bash">source ~/.zshrc
</code></pre>
<p>or</p>
<pre><code class="language-bash">source ~/.bashrc
</code></pre>
<p>To use VS Code or another GUI editor, add <code>--wait</code> so VinMail waits for you to finish before continuing:</p>
<pre><code class="language-bash">export EDITOR="code --wait"
</code></pre>
<p>To set the editor for a single session only:</p>
<pre><code class="language-bash">EDITOR=nano vinmail
</code></pre>
<hr>
<h2 data-heading="Data directory">Data directory</h2>
<p>All VinMail data is stored in:</p>
<pre><code>~/.local/share/vinmail/
├── accounts/
│   ├── work.conf          ← msmtp config (chmod 600)
│   └── work.pass.gpg      ← GPG encrypted password (if used)
├── accounts.list          ← account registry
├── msmtp.log              ← send log
└── .active                ← current active account alias
~/.msmtprc                 ← copy of active account config
~/.mailrc                  ← seeded on first run
</code></pre>
<p>If something goes wrong sending, check the log:</p>
<pre><code class="language-bash">cat ~/.local/share/vinmail/msmtp.log
</code></pre>