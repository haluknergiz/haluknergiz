<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A1F44,100:1E5FFB&height=210&section=header&text=Haluk%20Nergiz&fontSize=52&fontColor=FFFFFF&fontAlignY=36&desc=Systems%20Engineer&descSize=20&descAlignY=56" width="100%" alt="Haluk Nergiz" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=1E5FFB&center=true&vCenter=true&width=640&lines=Designing+systems+end+to+end;Cloud+%26+Data+Platforms+%E2%80%A2+Firebase+%E2%80%A2+Supabase;Linux+%E2%80%A2+Proxmox+%E2%80%A2+Docker+%E2%80%A2+Kubernetes;Security-first+Architecture+%26+Pentesting;AI+%26+Generative+Media+Integrations" alt="Typing SVG" />

<br />

<img src="https://img.shields.io/badge/Role-Systems%20Engineer-1E5FFB?style=for-the-badge&labelColor=0A1F44" alt="Role" />
<img src="https://img.shields.io/badge/Focus-Cloud%20%C2%B7%20Data%20%C2%B7%20Security-1E5FFB?style=for-the-badge&labelColor=0A1F44" alt="Focus" />
<img src="https://img.shields.io/badge/Based%20in-Istanbul-1E5FFB?style=for-the-badge&labelColor=0A1F44" alt="Location" />

</div>

<br />

## About

I am a systems engineer. I design, build and operate complete systems end to end: the infrastructure they run on, the data layer that holds them together, the services and APIs on top, the web and mobile interfaces people use, and the security around every layer.

I live in the terminal. I run self-hosted infrastructure on dedicated servers, work across relational, NoSQL and backend-as-a-service platforms such as Firebase and Supabase, automate operations with Bash and Python, and treat security as part of the architecture rather than an afterthought.

**Currently**

- Building SaaS platforms and admin panels with Next.js, TypeScript and PostgreSQL
- Running self-hosted infrastructure on Proxmox VE with zero open ports behind Cloudflare
- Wiring LLM and generative media APIs into production workflows

<br />

## Engineering Scope

| Layer | Scope |
|---|---|
| **Infrastructure** | Bare-metal and virtualised servers, containers and orchestration, networking, VPNs, DNS and edge security |
| **Data** | Relational and NoSQL databases, backend-as-a-service platforms, caching, replication, backups and disaster recovery |
| **Backend** | APIs, authentication and authorisation, realtime services, message queues, serverless and edge functions |
| **Applications** | Web and mobile apps built on a shared, well-defined API layer |
| **Security** | Hardening, access control, monitoring and offensive testing across every layer |
| **AI** | LLM, voice, image and video APIs wired into the systems above |

<br />

## Reference Architecture

How I typically put a production system together:

~~~mermaid
flowchart LR
    U["Users and Clients<br/>Web · Mobile · API"] --> EDGE["Cloudflare Edge<br/>DNS · WAF · Zero Trust Tunnel"]
    EDGE --> RP
    subgraph INFRA["Self-hosted Infrastructure · Proxmox VE · LXC · Docker"]
        RP["Nginx Reverse Proxy<br/>TLS · Load Balancing"] --> API["Application Services<br/>Next.js · Node.js · Python · Go"]
        API --> CACHE[("Redis<br/>Cache · Queues")]
        API --> SQL[("PostgreSQL · MySQL<br/>MongoDB")]
        API --> MQ["Kafka · RabbitMQ"]
        MON["Prometheus · Grafana"] -.-> API
    end
    API --> BAAS[("Firebase · Supabase<br/>Auth · Realtime · Storage")]
    API --> AI["AI Layer<br/>OpenAI · Claude · OpenRouter<br/>ElevenLabs · Magnific · Kling"]
    SEC["Security<br/>Hardening · Least Privilege · Pentesting"] -.-> EDGE
    SEC -.-> RP
~~~

<br />

## Tech Stack

**Languages**

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,py,go,rust,php,java,kotlin,swift,dart,cs,c,cpp,bash,powershell,html,css&perline=9" alt="Languages" />
</p>

**Databases and Backend Platforms**

<p>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,sqlite,firebase,supabase,appwrite,planetscale,dynamodb,elasticsearch,cassandra,prisma&perline=9" alt="Databases and backend platforms" />
</p>

<p>
  <img src="https://img.shields.io/badge/Cloud%20Firestore-0A1F44?style=flat&logo=firebase&logoColor=white" alt="Cloud Firestore" />
  <img src="https://img.shields.io/badge/Firebase%20Realtime%20DB-0A1F44?style=flat&logo=firebase&logoColor=white" alt="Firebase Realtime Database" />
  <img src="https://img.shields.io/badge/Firebase%20Auth-0A1F44?style=flat&logo=firebase&logoColor=white" alt="Firebase Auth" />
  <img src="https://img.shields.io/badge/Cloud%20Functions-0A1F44?style=flat&logo=firebase&logoColor=white" alt="Cloud Functions" />
  <img src="https://img.shields.io/badge/Supabase%20Auth%20%26%20RLS-0A1F44?style=flat&logo=supabase&logoColor=white" alt="Supabase Auth and RLS" />
  <img src="https://img.shields.io/badge/Supabase%20Edge%20Functions-0A1F44?style=flat&logo=supabase&logoColor=white" alt="Supabase Edge Functions" />
  <img src="https://img.shields.io/badge/MariaDB-0A1F44?style=flat&logo=mariadb&logoColor=white" alt="MariaDB" />
  <img src="https://img.shields.io/badge/PocketBase-0A1F44?style=flat&logo=pocketbase&logoColor=white" alt="PocketBase" />
  <img src="https://img.shields.io/badge/Neon-0A1F44?style=flat" alt="Neon" />
  <img src="https://img.shields.io/badge/Drizzle%20ORM-0A1F44?style=flat&logo=drizzle&logoColor=white" alt="Drizzle ORM" />
  <img src="https://img.shields.io/badge/Mongoose-0A1F44?style=flat&logo=mongoose&logoColor=white" alt="Mongoose" />
</p>

**Cloud, DevOps and Infrastructure**

<p>
  <img src="https://skillicons.dev/icons?i=linux,ubuntu,debian,kali,docker,kubernetes,terraform,ansible,nginx,cloudflare,aws,gcp,vercel,git,github,githubactions&perline=8" alt="Cloud, DevOps and infrastructure" />
</p>

<p>
  <img src="https://img.shields.io/badge/Proxmox%20VE-0A1F44?style=flat&logo=proxmox&logoColor=white" alt="Proxmox VE" />
  <img src="https://img.shields.io/badge/LXC-0A1F44?style=flat&logo=linuxcontainers&logoColor=white" alt="LXC" />
  <img src="https://img.shields.io/badge/KVM-0A1F44?style=flat" alt="KVM" />
  <img src="https://img.shields.io/badge/Docker%20Compose-0A1F44?style=flat&logo=docker&logoColor=white" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/Cloudflare%20Tunnel-0A1F44?style=flat&logo=cloudflare&logoColor=white" alt="Cloudflare Tunnel" />
  <img src="https://img.shields.io/badge/WireGuard-0A1F44?style=flat&logo=wireguard&logoColor=white" alt="WireGuard" />
  <img src="https://img.shields.io/badge/OpenVPN-0A1F44?style=flat&logo=openvpn&logoColor=white" alt="OpenVPN" />
  <img src="https://img.shields.io/badge/Apache-0A1F44?style=flat&logo=apache&logoColor=white" alt="Apache" />
  <img src="https://img.shields.io/badge/Let's%20Encrypt-0A1F44?style=flat&logo=letsencrypt&logoColor=white" alt="Let's Encrypt" />
  <img src="https://img.shields.io/badge/systemd-0A1F44?style=flat" alt="systemd" />
</p>

**Messaging and Observability**

<p>
  <img src="https://skillicons.dev/icons?i=kafka,rabbitmq,prometheus,grafana&perline=8" alt="Messaging and observability" />
</p>

**Backend and APIs**

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express,nestjs,fastapi,django,laravel,graphql,postman&perline=8" alt="Backend and APIs" />
</p>

**Frontend and Mobile**

<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vite,flutter,androidstudio&perline=8" alt="Frontend and mobile" />
</p>

**AI, Generative Media and Automation**

<p>
  <img src="https://img.shields.io/badge/OpenAI%20API-0A1F44?style=flat&logo=openai&logoColor=white" alt="OpenAI API" />
  <img src="https://img.shields.io/badge/Claude%20API-0A1F44?style=flat&logo=anthropic&logoColor=white" alt="Claude API" />
  <img src="https://img.shields.io/badge/OpenRouter%20API-0A1F44?style=flat&logo=openrouter&logoColor=white" alt="OpenRouter API" />
  <img src="https://img.shields.io/badge/AWS%20Cloud%20API-0A1F44?style=flat&logo=amazonwebservices&logoColor=white" alt="AWS Cloud API" />
  <img src="https://img.shields.io/badge/ElevenLabs%20API-0A1F44?style=flat&logo=elevenlabs&logoColor=white" alt="ElevenLabs API" />
  <img src="https://img.shields.io/badge/Magnific%20API-0A1F44?style=flat" alt="Magnific API" />
  <img src="https://img.shields.io/badge/Higgsfield%20API-0A1F44?style=flat" alt="Higgsfield API" />
  <img src="https://img.shields.io/badge/Kling%20AI%20API-0A1F44?style=flat" alt="Kling AI API" />
  <img src="https://img.shields.io/badge/n8n-0A1F44?style=flat&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/Webhooks-0A1F44?style=flat" alt="Webhooks" />
  <img src="https://img.shields.io/badge/REST%20APIs-0A1F44?style=flat" alt="REST APIs" />
</p>

<br />

## Skills

| Area | Expertise |
|---|---|
| **Systems Architecture** | End-to-end system design, API-first and event-driven architecture, service decomposition, high availability, scalability and capacity planning, technical documentation |
| **Databases** | PostgreSQL, MySQL and MariaDB, MongoDB, Redis, SQLite, Cassandra, Elasticsearch, DynamoDB; schema design, indexing and query optimisation, replication, migrations with Prisma and Drizzle, backup and recovery strategies |
| **Backend-as-a-Service** | Firebase (Cloud Firestore, Realtime Database, Authentication, Cloud Functions, Storage, Hosting, Cloud Messaging) and Supabase (Postgres, Auth, Row Level Security, Realtime, Storage, Edge Functions); Appwrite and PocketBase; security rules and access policies |
| **Cloud** | AWS, Google Cloud and Firebase, Vercel, Cloudflare (DNS, WAF, Zero Trust tunnels); dedicated servers and hybrid setups |
| **Linux and Systems** | Daily Linux use (Ubuntu, Debian, Kali); Bash scripting; systemd services, cron, logging and process management; users, permissions and package management; performance troubleshooting |
| **Virtualisation and Containers** | Proxmox VE, KVM virtual machines, LXC containers, Docker and Docker Compose, Kubernetes, snapshots and backups |
| **Networking** | TCP/IP, DNS, DHCP, routing and NAT, VLANs, reverse proxies and load balancing, firewalls with iptables, nftables and UFW, site-to-site and remote-access VPNs |
| **DevOps** | Infrastructure as code with Terraform and Ansible, Git workflows, CI/CD with GitHub Actions, Nginx and Apache, SSL/TLS, automated deployments, monitoring with Prometheus and Grafana, log analysis |
| **Software Development** | Full-stack web development with TypeScript, Next.js and Node.js; backend services in Python, Go and PHP; mobile apps with Flutter and native Android/iOS; REST and GraphQL API design; message queues with Kafka and RabbitMQ |
| **Cyber Security** | Network and web application penetration testing, OWASP Top 10, vulnerability assessment, OSINT, privilege escalation, SSH and server hardening, fail2ban, secure configuration review |
| **AI and Automation** | LLM API integrations (OpenAI, Claude, OpenRouter, AWS Cloud APIs), multi-model routing, generative media APIs (ElevenLabs voice and text-to-speech, Magnific image upscaling, Higgsfield and Kling video generation), RAG pipelines, voice agents and chatbots, workflow automation with n8n and webhooks |
| **VoIP** | SIP, Asterisk-based PBX, IVR design, call routing and queues |

<br />

## Offensive Security

Security is part of the design from day one, not something added afterwards. My penetration testing follows a structured methodology:

| Phase | Scope |
|---|---|
| **Reconnaissance** | OSINT, DNS and WHOIS analysis, subdomain discovery, attack surface mapping |
| **Scanning and Enumeration** | Port and service discovery, directory and content brute-forcing, vulnerability scanning |
| **Exploitation** | Controlled verification of findings, web application testing against the OWASP Top 10 |
| **Post-Exploitation** | Privilege escalation and lateral movement analysis |
| **Reporting** | Findings ranked by risk, with clear remediation steps and a retest |

**Toolkit**

<p>
  <img src="https://img.shields.io/badge/Kali%20Linux-0A1F44?style=flat&logo=kalilinux&logoColor=white" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/Nmap-0A1F44?style=flat" alt="Nmap" />
  <img src="https://img.shields.io/badge/Metasploit-0A1F44?style=flat&logo=metasploit&logoColor=white" alt="Metasploit" />
  <img src="https://img.shields.io/badge/Burp%20Suite-0A1F44?style=flat&logo=burpsuite&logoColor=white" alt="Burp Suite" />
  <img src="https://img.shields.io/badge/OWASP%20ZAP-0A1F44?style=flat&logo=owasp&logoColor=white" alt="OWASP ZAP" />
  <img src="https://img.shields.io/badge/Wireshark-0A1F44?style=flat&logo=wireshark&logoColor=white" alt="Wireshark" />
  <img src="https://img.shields.io/badge/sqlmap-0A1F44?style=flat" alt="sqlmap" />
  <img src="https://img.shields.io/badge/ffuf-0A1F44?style=flat" alt="ffuf" />
  <img src="https://img.shields.io/badge/Gobuster-0A1F44?style=flat" alt="Gobuster" />
  <img src="https://img.shields.io/badge/Nikto-0A1F44?style=flat" alt="Nikto" />
  <img src="https://img.shields.io/badge/Hydra-0A1F44?style=flat" alt="Hydra" />
  <img src="https://img.shields.io/badge/Hashcat-0A1F44?style=flat" alt="Hashcat" />
  <img src="https://img.shields.io/badge/John%20the%20Ripper-0A1F44?style=flat" alt="John the Ripper" />
  <img src="https://img.shields.io/badge/Aircrack--ng-0A1F44?style=flat" alt="Aircrack-ng" />
</p>

<sub>All security testing is carried out only on systems covered by written authorisation.</sub>

<br />

## Engineering Principles

- **Design the whole system.** Infrastructure, data, services and security are planned together, not bolted on.
- **Security by default.** Zero open ports where possible, encrypted connections and least-privilege access.
- **Automate the repeatable.** If I do it twice, it becomes a script.
- **Everything in Git.** Version control and clear documentation, so nothing depends on memory.
- **Measure, then optimise.** Monitoring first, then caching, indexing and lean builds where the numbers say so.

<br />

<details>
<summary><b>Türkçe</b></summary>

<br />

Sistem mühendisiyim. Sistemleri uçtan uca tasarlıyor, kuruyor ve işletiyorum: üzerinde çalıştıkları altyapı, veri katmanı, backend servisler ve API'ler, web ve mobil arayüzler ve tüm katmanları koruyan güvenlik.

**Uzmanlık alanlarım:** Sistem mimarisi; PostgreSQL, MySQL, MongoDB, Redis gibi veritabanları; Google Firebase ve Supabase gibi backend-as-a-service platformları; AWS, Google Cloud ve Cloudflare; Linux ve Bash; Proxmox VE, LXC, Docker ve Kubernetes ile altyapı yönetimi; Terraform ve Ansible; ağ ve güvenlik duvarı yapılandırması; VPN (WireGuard, OpenVPN); TypeScript, Next.js ve Python ile full-stack geliştirme; Kali Linux ile sızma testi ve OWASP Top 10; yapay zeka ve üretken medya entegrasyonları (OpenAI, Claude, OpenRouter, AWS Cloud, ElevenLabs, Magnific, Higgsfield ve Kling API).

</details>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E5FFB,100:0A1F44&height=110&section=footer" width="100%" alt="" />
