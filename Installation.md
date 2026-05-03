<p>VinMail can be installed on Arch-based systems via AUR on Arch or manually on any system with Bash and msmtp.</p>
<hr>
<h2 data-heading="Arch Linux (AUR)">Arch Linux (AUR)</h2>
<p>Using an AUR helper:</p>
<pre><code class="language-bash">yay -S vinmail
</code></pre>
<p>Or manually with makepkg:</p>
<pre><code class="language-bash">git clone https://aur.archlinux.org/vinmail.git
cd vinmail
makepkg -si
</code></pre>
<hr>
<h2 data-heading="Any Linux (manual install)">Any Linux (manual install)</h2>
<p>Clone the repository:</p>
<pre><code class="language-bash">git clone https://github.com/VintellX/vinmail.git
cd vinmail
</code></pre>
<p>Run the setup script:</p>
<pre><code class="language-bash">sudo ./setup.sh
</code></pre>
<hr>
<h2 data-heading="Dependencies">Dependencies</h2>
<p>Required:</p>

Package | Purpose
-- | --
bash | Runtime
msmtp | SMTP transport for sending mail


<hr>
<h2 data-heading="Verify installation">Verify installation</h2>
<pre><code class="language-bash">vinmail
</code></pre>
<p>For the man page:</p>
<pre><code class="language-bash">man vinmail
</code></pre>
<hr>
<h2 data-heading="Uninstall">Uninstall</h2>
<p>On Arch:</p>
<pre><code class="language-bash">sudo pacman -R vinmail
</code></pre>
<p>Manual:</p>
<pre><code class="language-bash">sudo ./uninstall.sh
</code></pre>
<p>To also remove your data and configs:</p>
<pre><code class="language-bash">rm -r ~/.local/share/vinmail
rm ~/.msmtprc
rm ~/.mailrc
</code></pre>