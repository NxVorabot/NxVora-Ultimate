<div align="center">🚀 NxVora Ultimate

A powerful Telegram platform for automated VPN sales, subscription management and configuration creation.

<p>
  <img src="https://img.shields.io/badge/Product-NxVora%20Ultimate-7C3AED?style=for-the-badge" alt="NxVora Ultimate"/>
  <img src="https://img.shields.io/badge/PHP-8.4%2B-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP"/>
  <img src="https://img.shields.io/badge/License-AGPL--3.0-blue?style=for-the-badge" alt="License"/>
</p></div>---

📚 Contents

- "Overview" (#-overview)
- "Documentation" (#-documentation)
- "Supported Panels" (#-supported-panels)
- "Payment Gateways" (#-payment-gateways)
- "Features" (#️-features)
- "Installation" (#-installation)
- "Command Line" (#-command-line)
- "Free vs. Pro" (#-free-vs-pro)
- "Languages" (#-languages)
- "License" (#-license)

---

✨ Overview

NxVora Ultimate is a Telegram-based platform for selling VPN subscriptions and automating service management.

It connects to multiple VPN panels, automatically creates configurations, manages customer subscriptions, processes payments and provides tools for running your VPN business.

The platform includes a Telegram bot, a customer-facing Telegram Mini App and a web-based administration panel.

---

📖 Documentation

Documentation for NxVora Ultimate is being prepared.

The documentation will cover installation, configuration, supported panels, payment gateways, administration and troubleshooting.

---

🧩 Supported Panels

| 
Marzban| Pasarguard
Marzneshin| 3x-ui (Sanaei)
Hiddify| Rebecca
Nexora| WGDashboard (WireGuard)
WG-Mate| MikroTik
IBSng| Mirza Agent
Manual sale| 

---

💳 Payment Gateways

Gateway| Type
Card-to-card| Manual (receipt + admin approval)
Variza| Automated card-to-card
AbanGateway| Automated card-to-card
Zarinpal| Online gateway
Aqayepardakht| Online gateway
IranPay| Online gateway
NOWPayments| Crypto
Plisio| Crypto
CubePay| Crypto
Offline crypto| Manual (admin approval)
Telegram Stars| Telegram

---

⚙️ Features

Sales and Subscriptions

- Automated configuration creation for purchases
- QR code generation
- Trial accounts
- Bulk purchases
- On-Hold services
- Subscription renewal
- Extra volume and extra time
- Location changes

Customer Management

- Telegram Mini App
- Customer wallet
- Purchase history
- Service management
- Support, FAQ and tutorials
- Phone verification
- Forced channel membership

Growth and Marketing

- Referral system
- Cashback
- Discount and gift codes
- Lottery and wheel of fortune
- Agent and reseller system
- Dedicated reseller bots

Administration

- Multilingual web administration panel
- Multiple administrators with different roles
- Editable bot messages
- Customizable usernames and formats
- Automatic backups
- Subscription expiration reminders
- Reports and management tools

---

🚀 Installation

Requirements

Requirement| Details
Server| Ubuntu 22.04 / 24.04 / 26.04 or Debian 12 / 13
Domain| A domain pointed to your server IP
PHP| PHP 8.4.27+
Web Server| Apache
Database| MySQL / MariaDB
Security| SSL certificate

«💡 For the cleanest installation, use a fresh server without an existing web server, database or control panel.»

Install

Run the following command as root:

curl -o install.sh -L https://raw.githubusercontent.com/NxVorabot/NxVora-Ultimate/nxvora-branding/install.sh && bash install.sh

After installation, the management menu can be opened using:

mirza

Available options:

1) Install
2) Update
3) Remove
4) Update PHP
5) Renew SSL
6) Backup database
7) Migrate Free → Pro
8) Help
9) Import database
0) Exit

---

💻 Command Line

The platform installer currently uses the following command structure:

Command| Description
"mirza install"| Install the platform
"mirza update"| Update the platform
"mirza remove"| Remove the platform and its services
"mirza update-php"| Update PHP
"mirza renew"| Renew the SSL certificate
"mirza backup"| Back up the database
"mirza import"| Import a database
"mirza migrate"| Migrate Free → Pro

Available Options

Option| Description
"--token"| Telegram bot token
"--admin"| Admin chat ID
"--domain"| Domain name
"--db-user"| Database username
"--db-pass"| Database password
"--version"| Select a specific version
"--channel"| Release channel
"-h", "--help"| Display help

Example:

mirza install --token 123:ABC --admin 111 --domain bot.example.com

«Note: The existing installer still uses the legacy "mirza" command. The command name will be changed to "nxvora" after the installer itself is updated.»

---

💎 Free vs. Pro

Feature| Free| Pro
Automated sales| ✅| ✅
Automatic configuration creation| ✅| ✅
Trial accounts| ✅| ✅
Wallet and service management| ✅| ✅
Supported panels and payment gateways| ✅| ✅
Advanced customization| —| ✅
Advanced analytics| —| ✅
Additional management modules| —| ✅

---

🌍 Languages

The platform and administration panel support:

- 🇮🇷 Persian
- 🇬🇧 English
- 🇷🇺 Russian
- 🇨🇳 Chinese

---

📄 License

NxVora Ultimate is distributed under the GNU Affero General Public License v3.0 (AGPL-3.0).

See the "LICENSE" (LICENSE) file for details.

---

<div align="center">NxVora Ultimate

Built for automated VPN business management.

"GitHub Repository" (https://github.com/NxVorabot/NxVora-Ultimate)

</div>
