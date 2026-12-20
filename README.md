<picture>
  <source media="(prefers-color-scheme: dark)" srcset="ink/night.svg">
  <img src="ink/day.svg" width="100%" alt="Aadarsh Mishra — Backend systems and applied AI">
</picture>

<p align="center">
  <a href="https://aadarshm.me/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/aadarsh-mishra-883549418/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://x.com/aadarshmX">X</a> &nbsp;·&nbsp;
  <a href="mailto:aadarshakmishra16@gmail.com">Email</a>
</p>

<p>I'm Aadarsh, a final-year engineering student in Delhi. I build software in Python and TypeScript. My favorite part is finding out what happens when a connection drops, a worker dies, or the same webhook arrives twice.</p>

<h2><a href="https://github.com/Aadarsh6/Harness100">Harness100</a> · AI agent runtime</h2>

<p>If a worker crashes after saving a tool result, can another worker finish the job without running the tool twice?</p>

<p>I built Harness100 to find out. In a local test with <strong>100 agent sessions</strong>, I killed a worker. The interrupted session resumed in <strong>6.56 seconds</strong> and reused the saved result. All 100 sessions finished.</p>

<details>
<summary><strong>How the session recovered</strong></summary>

<p>Harness100 saves each completed step in PostgreSQL. When the worker stopped renewing its lease, another worker picked up the job through Redis Streams and loaded the last checkpoint. The tool result was already there, so the agent moved on to the next step.</p>

<p>The timing matters. If a tool changes something outside the runtime and the worker dies <em>before</em> saving the result, a retry can repeat that action. For a payment, I'd give the operation a unique key so the payment service could recognize a retry.</p>

<p><a href="https://github.com/Aadarsh6/Harness100#architecture">Explore the architecture</a></p>
</details>

<p><a href="https://github.com/Aadarsh6/Harness100#benchmarks">See the benchmarks</a> &nbsp;·&nbsp; <a href="https://github.com/Aadarsh6/Harness100/blob/main/BUILD_LOG.md">Read the build log</a></p>

<h2>More projects</h2>

<p><img align="right" width="76" src="ink/cranes.png" alt="">
<strong><a href="https://github.com/Aadarsh6/GLYPHA">Glypha</a></strong> &nbsp;·&nbsp; Encrypted chat</p>

<p>I built a peer-to-peer messenger on raw TCP sockets. When two peers can't connect directly, a relay forwards their encrypted messages.</p>

<hr>

<p><img align="right" width="76" src="ink/lantern.png" alt="">
<strong><a href="https://github.com/Aadarsh6/IncidentLense">IncidentLens</a></strong> &nbsp;·&nbsp; Deploy logs</p>

<p>Paste a failed deployment log. Each claim in the diagnosis points to the exact lines that support it, so you can check the explanation yourself.</p>

<hr>

<p><img align="right" width="76" src="ink/blossom.png" alt="">
<strong><a href="https://github.com/Aadarsh6/Revenue-Recover-Razorpay-AI">Revive AI</a></strong> &nbsp;·&nbsp; Payments</p>

<p>What if a customer has already paid by the time a retry starts? An AI model suggests a recovery action, but a rules engine checks it against the latest payment status from Razorpay before acting.</p>

<hr>

<p>I'm graduating in 2027 and looking for <strong>software engineering internships</strong> in backend systems and applied AI. <a href="mailto:aadarshakmishra16@gmail.com">Get in touch</a></p>
