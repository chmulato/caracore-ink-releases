# Cara Core Ink Agenda - Loja e Releases

[![Loja oficial](https://img.shields.io/badge/Loja-ink.caracore.com.br-gold?style=for-the-badge)](https://ink.caracore.com.br/)
[![Download v2.3.0](https://img.shields.io/badge/Download-v2.3.0%20Windows%20e%20Linux-brightgreen?style=for-the-badge)](https://github.com/chmulato/caracore-ink-releases/releases/tag/v2.3.0)
[![Lançamento oficial](https://img.shields.io/badge/Lançamento%20oficial-26%2F06%2F2026-green?style=for-the-badge)](https://ink.caracore.com.br/download.html)

Canal público de distribuição, vitrine e download do **Cara Core Ink Agenda**, sistema de gestão para estúdios de tatuagem, consultórios odontológicos e espaços de beleza (agenda, financeiro e painel de resultados). Dados locais no computador do usuário; funciona offline por padrão.

**Lançamento oficial:** 26 de junho de 2026.

> **Versão atual/Latest:** [`v2.3.0`](https://github.com/chmulato/caracore-ink-releases/releases/tag/v2.3.0), publicada em 24/12/2026 para Windows e Linux, sem assinatura digital. Um executável, três perfis e a linha Equipe no mesmo instalador. As versões 2.2.1, 2.1.0 e 2.0.x permanecem no histórico das tags.

## Novidade

**Equipe dentro do aplicativo.** A 2.3.0 vincula cada agendamento a um profissional, com agenda por pessoa e a recepção registrando o atendimento sem valores; o escopo do estúdio separa o que é seu do que é da equipe, as telas de usuários mostram os papéis de recepção, secretária, administração e financeiro, e o dossiê `.inkbak` passa a ser protegido por senha, com restauro inclusive em computador novo. A jornada de backup encurta e o relatório financeiro anonimiza valores e documentos na exportação. Herda da 2.2.1 a correção do botão «Baixar e abrir instalador»: o download segue o redirecionamento do GitHub, aceita como destino apenas `github.com/chmulato`, `*.githubusercontent.com` e `*.caracore.com.br` por HTTPS e continua exigindo o SHA-256 assinado.

**Um executável, três perfis.** No primeiro acesso o operador escolhe Tatuagem &amp; Arte Corporal, Odontologia &amp; Saúde ou Beleza &amp; Estética; o aplicativo muda paleta, vocabulário e catálogo financeiro sugerido sem reinstalar, e a troca fica disponível em Config. Bases das versões 2.0.1 a 2.2.x abrem na 2.3.0 com migração automática do esquema (V26 → V30).

**PWA em roadmap (não antes de 2028)** — o mesmo Ink da v2, instalável no browser (Windows, Mac, Linux, Android e tablet). macOS fica sem instalador nativo; no Linux, a v2.3.0 publica `.deb`. Página: [pwa.html](https://ink.caracore.com.br/pwa.html).

---

## Produto

O Ink Agenda é para estúdios de tatuagem, consultórios odontológicos e espaços de beleza que precisam:

- organizar agendamentos em calendário visual (cliente, data, horário, duração, valor e check de pago);
- consultar a lista do dia;
- controlar entradas, saídas e saldo por período;
- acompanhar indicadores de desempenho e faturamento;
- cadastrar clientes e orçamentos;
- manter dados locais com backup `.inkbak` com senha e backup automático.

### Proteção de dados e domínio local

- Dados de clientes em SQLite no computador do estúdio, sem conta na nuvem.
- O aplicativo não envia dados de clientes para servidores. A verificação manual de atualizações transmite apenas a versão instalada e o sistema operacional.
- Backup manual `.inkbak` criptografado com AES-256-GCM e senha; backup automático local, compactado e sem senha.
- Registro técnico mascara senhas, telefones e e-mails.
- Esses recursos apoiam o dever do estúdio perante a LGPD. A conformidade depende também dos processos e do uso do sistema; o Ink não substitui essa responsabilidade.

Na loja: [Proteção de dados e domínio local](https://ink.caracore.com.br/index.html#dados).

O código-fonte fica no repositório **caracore-ink** (oficina). Este repositório, **caracore-ink-releases**, é a loja (GitHub Pages = [ink.caracore.com.br](https://ink.caracore.com.br/)) e o canal de artefatos.

---

## Versão atual

| Campo | Valor |
| ----- | ----- |
| Versão atual | `2.3.0`, publicada em 24/12/2026 |
| Status | Desktop Windows e Linux; sem assinatura digital |
| Perfis | Tatuagem &amp; Arte Corporal · Odontologia &amp; Saúde · Beleza &amp; Estética |
| Plataformas | Windows 10/11 64 bits (setup + ZIP) · Linux `.deb` (Ubuntu/Debian) |
| macOS | Sem instalador nativo; PWA em roadmap, não antes de 2028 |
| Release | [v2.3.0 no GitHub](https://github.com/chmulato/caracore-ink-releases/releases/tag/v2.3.0) |
| Loja | [ink.caracore.com.br](https://ink.caracore.com.br/) |

### Artefatos v2.3.0

Hashes conferidos no `checksum.sha256` e no `SHA256SUMS.txt` da release e revalidados no byte servido pelos três pacotes (HTTP 200).

| Plataforma | Artefato | Tamanho | SHA256 |
| ---------- | -------- | -------:| ------ |
| Windows (setup) | `AgendaInk-2.3.0-windows-setup.exe` | 63.025.664 B | `7eb02c6c51693abf8bf2f90ca09ebf978e1b92e2330c1766c7c820ee1d44fb57` |
| Windows (portable) | `AgendaInk-2.3.0-windows.zip` | 61.548.312 B | `bc3ceaaaa05cbb7a2426d397f8b2def4ae0d1c0b638ce0e4cd7d5269315a23e8` |
| Linux (Ubuntu/Debian) | `agenda-ink-2.3.0-linux.deb` | 51.519.324 B | `0a478e46d35fe5303c709a38ea8a2d993a7f008e47b77f1a7033ee5bdfbef9f0` |
| Checksums | [`checksum.sha256`](https://github.com/chmulato/caracore-ink-releases/releases/download/v2.3.0/checksum.sha256) · [`SHA256SUMS.txt`](https://github.com/chmulato/caracore-ink-releases/releases/download/v2.3.0/SHA256SUMS.txt) · [`checksum.md5`](https://github.com/chmulato/caracore-ink-releases/releases/download/v2.3.0/checksum.md5) | | os três listam Windows e Linux |

Runtime Java 25 e JavaFX embutidos. O usuário final não precisa instalar JDK. No Windows os dados ficam em `%LOCALAPPDATA%\CaraCore\AgendaInk\`; no Linux, em `~/.caracore-ink/`.

Os executáveis não têm assinatura digital; o SmartScreen ou o antivírus pode avisar ou bloquear. Faça backup dos dados antes de atualizar: as bases 2.0.1 a 2.2.x abrem na 2.3.0 com migração automática e cópia de segurança tirada antes.

---

## Instalação (Windows e Linux)

1. Baixe `AgendaInk-2.3.0-windows-setup.exe` **ou** `AgendaInk-2.3.0-windows.zip`; no Linux, baixe `agenda-ink-2.3.0-linux.deb`.
2. Valide o hash com o `checksum.sha256` ou o `SHA256SUMS.txt` da tag `v2.3.0`.
3. Windows: execute o setup, ou extraia o ZIP e abra `AgendaInk\AgendaInk.exe`. Linux: `sudo apt install ./agenda-ink-2.3.0-linux.deb`.
4. No primeiro acesso, escolha o perfil do negócio, informe o celular do responsável e crie a senha local.

---

## Verificação de integridade

PowerShell, na pasta dos arquivos:

```powershell
(Get-FileHash .\AgendaInk-2.3.0-windows-setup.exe -Algorithm SHA256).Hash
(Get-FileHash .\AgendaInk-2.3.0-windows.zip -Algorithm SHA256).Hash
```

Linux:

```bash
sha256sum agenda-ink-2.3.0-linux.deb
```

Compare com `checksum.sha256` ou `SHA256SUMS.txt` da tag [v2.3.0](https://github.com/chmulato/caracore-ink-releases/releases/tag/v2.3.0); os dois listam os três pacotes. A versão anterior `v2.2.1` e as 2.0.x continuam disponíveis nas respectivas tags.

---

## Documentação

- [Loja](https://ink.caracore.com.br/)
- [Download Windows e Linux](https://ink.caracore.com.br/download.html)
- [PWA](https://ink.caracore.com.br/pwa.html)
- [Wiki do produto](https://wiki.caracore.com.br/projeto-ink.html)
- [Oficina (código)](https://github.com/chmulato/caracore-ink)

---

**Cara Core Informática** · CNPJ 23.969.028/0001-37
