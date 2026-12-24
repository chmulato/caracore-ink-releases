# Cara Core Ink Agenda v2.3.0

> Windows 10/11 (ZIP portátil e instalador com wizard) e Linux Ubuntu/Debian (`.deb`), ambos com runtime Java 25 embutido. macOS não tem instalador nesta linha; a 3.0 atenderá pelo navegador, não antes de 2028.

Canal **stable**, publicado em **24/12/2026 às 13:18Z** (10:18 -0300), manifesto assinado com a chave `ink-2026-11`, `mandatory: false` e `min_supported: 2.0.2`. O executável **não tem assinatura digital**: o SmartScreen ou o antivírus pode avisar ou bloquear a abertura.

## O que há de novo

- **Equipe de verdade:** cada agendamento pode ficar vinculado a um profissional, com agenda por pessoa e a recepção registrando o atendimento sem precisar de valores.
- **Escopo do estúdio:** o que é seu fica separado do que é da equipe — catálogo e políticas por usuário.
- **Dossiê de backup com senha:** pacote `.inkbak` protegido por senha, com restauro inclusive em computador novo.
- **Telas de usuários por perfil:** papéis de recepção, secretária, administração e financeiro visíveis e editáveis no app.
- **Jornada de backup simplificada:** fazer e recuperar a cópia do dia em menos passos, com aviso claro quando o restauro é protegido.
- **Relatório financeiro leve com LGPD:** valores e documentos de clientes anonimizados na exportação.
- **Atualizador corrigido:** o instalador baixado abre de fato e o caminho completo do arquivo aparece na tela.

Um executável, três perfis — Tatuagem & Arte Corporal, Odontologia & Saúde e Beleza & Estética — escolhidos no primeiro acesso.

## Compatibilidade e migração

- Bases das versões **2.0.1 a 2.2.x** abrem na 2.3.0 com migração automática do esquema (**V26 → V30**) e cópia de segurança tirada antes de mexer.
- **Limitação declarada:** ao restaurar um dossiê `.inkbak`, a migração roda dentro do próprio restauro e não gera cópia extra anterior à operação — o arquivo de origem já é essa cópia. Mantenha o `.inkbak` guardado até conferir o resultado.
- Mesmo banco local: `%LOCALAPPDATA%\CaraCore\AgendaInk\agenda.db` (Windows) e `~/.caracore-ink/` (Linux).
- Mesma chave de assinatura do canal (`ink-2026-11`).

## Integridade dos artefatos

| Arquivo | Bytes | SHA-256 |
|---|---|---|
| `AgendaInk-2.3.0-windows-setup.exe` | 63.025.664 | `7eb02c6c51693abf8bf2f90ca09ebf978e1b92e2330c1766c7c820ee1d44fb57` |
| `AgendaInk-2.3.0-windows.zip` | 61.548.312 | `bc3ceaaaa05cbb7a2426d397f8b2def4ae0d1c0b638ce0e4cd7d5269315a23e8` |
| `agenda-ink-2.3.0-linux.deb` | 51.519.324 | `0a478e46d35fe5303c709a38ea8a2d993a7f008e47b77f1a7033ee5bdfbef9f0` |

Os mesmos valores ficam em `checksum.sha256`, `SHA256SUMS`/`SHA256SUMS.txt` e `checksum.md5` na release. Registro local espelhado em [`docs/artifacts/checksum-v2.3.0.sha256`](docs/artifacts/checksum-v2.3.0.sha256); os arquivos `checksum.sha256` e `checksum.md5` desta raiz são fotografia da tag **v2.2.1** e não foram regravados neste lote.

## Verificação realizada neste lote

- Os três pacotes foram baixados da tag `v2.3.0` (HTTP **200**) e o SHA-256 do byte baixado bate com `SHA256SUMS.txt`, item por item: 63.025.664 B, 61.548.312 B e 51.519.324 B.
- Canal público conferido: `https://api.caracore.com.br/releases/ink/latest.json` responde **200** e anuncia a 2.3.0 com os três assets e o SHA-256 acima.
- A vitrine (`ink.caracore.com.br`) foi escrita contra esses números e não contra o canal: o texto estático é o plano B quando o `latest.json` não responde em 5 s.

## Estado do checklist de release (vindo da oficina `caracore-ink`)

- **Registrado pelo dono em 24/12/2026:** instalação elevada em `C:\Program Files\AgendaInk`, `ProductCode {7988C930-BFEB-32B6-8950-21FCB6833090}` e desinstalação limpa por `msiexec /x` — etiqueta de **Conforme** dada como R-C01. A oficina define R-C01 como «abrir cópia de base 2.2.1 no binário 2.3.0», cuja perna de sandbox foi medida em 24/12/2026; a descrição do dono corresponde ao bloco **D** (pacote). A divergência de rótulo está declarada, não resolvida.
- **Fila residual pós-corte:** homologação visual das telas novas (bloco **G**: R-G01 a R-G03), R-C03 (autoria e profissional legados) e R-C04 (ensaio do snapshot pré-migração com print), perna Linux do CI (R-D02 no runner), R-D03/R-D05 (máquina limpa e preservação da base em update/desinstalação) e revisão futura das notas publicadas (R-F01).
- **Nada aqui é anunciado como homologado.** Os três lotes de dezembro seguem com evidência parcial no checklist da oficina; esta nota registra o que foi medido e o que falta.

## Resíduos nomeados

- `checksum-linux-2.3.0.txt` **não existe** na release (404 medido), enquanto o `release-channel.js` sintetiza essa URL para o rótulo `checksums-linux`. As páginas que apontavam para esse nome passaram a apontar para `SHA256SUMS.txt` (200), que cobre Windows e Linux.
- `RELEASE_NOTES_v2.2.1.md` e as tags anteriores permanecem como histórico; a 2.2.1 é a **versão anterior**, não a atual.
