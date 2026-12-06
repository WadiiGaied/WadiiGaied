<img width="1000" height="300" alt="banner" src="https://github.com/user-attachments/assets/0e311ca5-4241-48d9-928b-9fae8783e109" />
<div align="ce<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 300" width="1000" height="300" role="img" aria-label="Wadii Gaied - Embedded Systems and PCB Design" xmlns:c2pa="http://c2pa.org/manifest">
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#0a1a16"/>
      <stop offset="1" stop-color="#0f3027"/>
    </linearGradient>
    <linearGradient id="chip" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#2b2f36"/>
      <stop offset="1" stop-color="#14171c"/>
    </linearGradient>
    <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="3" result="b"/>
      <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>

  <!-- Board -->
  <rect width="1000" height="300" rx="16" fill="url(#bg)"/>
  <rect x="3" y="3" width="994" height="294" rx="14" fill="none" stroke="#2ee59d" stroke-opacity="0.35" stroke-width="2"/>

  <!-- Mounting holes -->
  <g fill="#0a1a16" stroke="#d4a84b" stroke-width="3">
    <circle cx="26" cy="26" r="8"/><circle cx="974" cy="26" r="8"/>
    <circle cx="26" cy="274" r="8"/><circle cx="974" cy="274" r="8"/>
  </g>

  <!-- Traces -->
  <g fill="none" stroke="#2ee59d" stroke-opacity="0.55" stroke-width="3" stroke-linejoin="round" stroke-linecap="round">
    <path id="t1" d="M706 103 H620 L590 73 H540"/>
    <path d="M706 126 H540"/>
    <path d="M706 149 H610 L580 179 H540"/>
    <path d="M706 172 H640 L610 202 H540"/>
    <path d="M706 195 H660 L630 225 H540"/>
    <path id="t2" d="M860 103 H920 L945 78 V40"/>
    <path d="M860 126 H960"/>
    <path d="M860 149 H930 L950 169 H1000"/>
    <path d="M860 172 H900 L925 197 V260"/>
    <path d="M860 195 H980"/>
    <path d="M741 71 V30 H700"/>
    <path d="M833 71 V10"/>
    <path d="M741 221 V270 H680"/>
    <path d="M833 221 V290"/>
  </g>

  <!-- Pads -->
  <g fill="#0a1a16" stroke="#2ee59d" stroke-width="2.5">
    <circle cx="540" cy="73" r="6"/><circle cx="540" cy="126" r="6"/>
    <circle cx="540" cy="179" r="6"/><circle cx="540" cy="202" r="6"/>
    <circle cx="540" cy="225" r="6"/>
    <circle cx="945" cy="40" r="6"/><circle cx="925" cy="260" r="6"/>
    <circle cx="700" cy="30" r="6"/><circle cx="680" cy="270" r="6"/>
  </g>

  <!-- MCU chip -->
  <g>
    <g fill="#c9ced6">
      <rect x="706" y="100" width="14" height="6"/><rect x="706" y="123" width="14" height="6"/>
      <rect x="706" y="146" width="14" height="6"/><rect x="706" y="169" width="14" height="6"/>
      <rect x="706" y="192" width="14" height="6"/>
      <rect x="860" y="100" width="14" height="6"/><rect x="860" y="123" width="14" height="6"/>
      <rect x="860" y="146" width="14" height="6"/><rect x="860" y="169" width="14" height="6"/>
      <rect x="860" y="192" width="14" height="6"/>
      <rect x="738" y="71" width="6" height="14"/><rect x="761" y="71" width="6" height="14"/>
      <rect x="784" y="71" width="6" height="14"/><rect x="807" y="71" width="6" height="14"/>
      <rect x="830" y="71" width="6" height="14"/>
      <rect x="738" y="215" width="6" height="14"/><rect x="761" y="215" width="6" height="14"/>
      <rect x="784" y="215" width="6" height="14"/><rect x="807" y="215" width="6" height="14"/>
      <rect x="830" y="215" width="6" height="14"/>
    </g>
    <rect x="720" y="85" width="140" height="130" rx="8" fill="url(#chip)" stroke="#4a515c" stroke-width="2"/>
    <circle cx="738" cy="103" r="4" fill="#4a515c"/>
    <text x="790" y="145" text-anchor="middle" font-family="Consolas, 'Courier New', monospace" font-size="22" font-weight="700" fill="#e8edf3">MCU</text>
    <text x="790" y="170" text-anchor="middle" font-family="Consolas, 'Courier New', monospace" font-size="12" fill="#8b949e">ARM Cortex-M</text>
  </g>

  <!-- Signals travelling on the traces -->
  <circle r="5" fill="#ffffff" filter="url(#glow)">
    <animateMotion dur="3s" repeatCount="indefinite"><mpath href="#t1"/></animateMotion>
  </circle>
  <circle r="5" fill="#ffffff" filter="url(#glow)">
    <animateMotion dur="2.5s" repeatCount="indefinite"><mpath href="#t2"/></animateMotion>
  </circle>

  <!-- Status LED -->
  <circle cx="900" cy="40" r="7" fill="#ff4d4d" filter="url(#glow)">
    <animate attributeName="opacity" values="1;0.25;1" dur="1.6s" repeatCount="indefinite"/>
  </circle>

  <!-- Text -->
  <text x="50" y="125" font-family="'Segoe UI', Arial, sans-serif" font-size="54" font-weight="800" fill="#ffffff" letter-spacing="1">WADII GAIED</text>
  <text x="52" y="172" font-family="Consolas, 'Courier New', monospace" font-size="21" fill="#2ee59d">Embedded Systems · PCB Design · Robotics</text>
  <text x="52" y="210" font-family="'Segoe UI', Arial, sans-serif" font-size="16" fill="#9fb3ad">Automatic Electronics &amp; Electrical Engineering</text>
  <text x="52" y="236" font-family="Consolas, 'Courier New', monospace" font-size="14" fill="#6f8780">I2C · SPI · UART · CAN</text>
<metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTpiYmY4YzRhNy0zYzJmLTQ0OTgtODU4YS1iYzc0MTFjODdjMjkAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaG9rzQKLRfZkks4RcWh2ZdUAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDpmNDIyYjc0MS0xMTRjLTRhYzQtYmQ1Ni1jMmFlM2M0MmZhODhscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNowXzeL+ursReWiWBqATxn5wAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggic5qnXyKcTniILOv/fzEw8cQjT50JI0fXGGO+diTv7CkZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaHA2rT1slSRaBly/79c1XqwAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIKMiIb5K+mrVUICatNFkM0CzdqXqNMd36F08Jj1470XZZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GRN5Zmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOmJiZjhjNGE3LTNjMmYtNDQ5OC04NThhLWJjNzQxMWM4N2MyOS9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjg3YWIzYTA0LTA4YWItNDQyMS05NDcxLTU3NDc5NGVkM2YxNXJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCCJzmqdfIpxOeIgs6/9/MTDxxCNPnQkjR9cYY752JO/sKJjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFgg+S+oymM7YCehhhWBbBgmO+tPVLLtfbemdc26BXI7pkKiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggYtg9KG1oO8WMCrSAFpPoxq48TVv+vNw0Ai0ClWmMhTd0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQL5hIe7YYZGHlXh8GwBZzz23giGmMVc4W3LEz2DfAeQylkHhcPvoXH54OTJOSiTMgrFOwuEJa/tbhxDX8nOdpkE=</c2pa:manifest></metadata></svg>
nter">
  <img src="banner.png" width="100%" alt="Wadii Gaied - Embedded Systems and PCB Design"/>
</div>

###

<div align="center">
  <a href="https://www.linkedin.com/in/wadii-gaied-678b91278/"><img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="linkedin logo"/></a>
  <a href="mailto:gaiedwadii@gmail.com"><img src="https://img.shields.io/static/v1?message=Email&logo=gmail&label=&color=D14836&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="email logo"/></a>
</div>

###

<div align="center">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=WadiiGaied.WadiiGaied&" alt="profile views"/>
</div>

###

<h1 align="center">Hi 👋, I'm Wadii Gaied</h1>

###

<h3 align="left">👩‍💻 About Me</h3>

<p align="left">
Bachelor's Degree (Licence) in <b>Automatic Electronics and Electrical Engineering</b>, specializing in <b>automated systems</b> and <b>industrial networks</b>.<br><br>
- 🔭 I work on <b>embedded systems</b>, <b>PCB design</b> and <b>robotics</b><br>
- 📚 I work with communication protocols: <b>I2C, SPI, UART, CAN</b><br>
- ⚡ In my free time I [À compléter]
</p>

###

<h3 align="left">🛠 Languages and Tools</h3>

<div align="left">
  <img src="https://cdn.worldvectorlogo.com/logos/arduino-1.svg" height="40" alt="arduino logo"/>
  <img width="12" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/c/c-original.svg" height="40" alt="c logo"/>
  <img width="12" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" height="40" alt="cplusplus logo"/>
  <img width="12" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" height="40" alt="java logo"/>
  <img width="12" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" height="40" alt="linux logo"/>
  <img width="12" />
  <img src="https://upload.wikimedia.org/wikipedia/commons/2/21/Matlab_Logo.png" height="40" alt="matlab logo"/>
  <img width="12" />
  <img src="https://www.vectorlogo.zone/logos/opencv/opencv-icon.svg" height="40" alt="opencv logo"/>
  <img width="12" />
  <img src="https://upload.wikimedia.org/wikipedia/commons/0/0b/Qt_logo_2016.svg" height="40" alt="qt logo"/>
</div>

###

<h3 align="left">🌐 Communication Protocols</h3>

<div align="left">
  <img src="https://img.shields.io/badge/I2C-0A66C2?style=for-the-badge" alt="I2C"/>
  <img src="https://img.shields.io/badge/SPI-6A1B9A?style=for-the-badge" alt="SPI"/>
  <img src="https://img.shields.io/badge/UART-E34F26?style=for-the-badge" alt="UART"/>
  <img src="https://img.shields.io/badge/CAN%20Bus-2EA44F?style=for-the-badge" alt="CAN Bus"/>
</div>

###

<h3 align="left">🔌 Embedded Systems, PCB Design & Robotics</h3>

<div align="left">
  <img src="https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" alt="STM32"/>
  <img src="https://img.shields.io/badge/Embedded%20Systems-03234B?style=for-the-badge" alt="Embedded Systems"/>
  <img src="https://img.shields.io/badge/PCB%20Design-2EA44F?style=for-the-badge" alt="PCB Design"/>
  <img src="https://img.shields.io/badge/Robotics-E34F26?style=for-the-badge" alt="Robotics"/>
</div>

###

<h3 align="left">🔥 My Stats :</h3>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=WadiiGaied&locale=en&mode=daily&theme=dark&hide_border=false&border_radius=5&order=3" height="220" alt="streak graph"/>
</div>
