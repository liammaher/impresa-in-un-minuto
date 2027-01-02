# INPS — iscrizione alla Gestione Separata (libero professionista, online)

Last verified: 2027-01-02
Library: none
Applies to: a freelancer with a partita IVA and no professional fund (cassa) of their own, after
the partita IVA is assigned. Not for artigiani and commercianti (they have a library entry).

## Sources

- Online service: https://servizi2.inps.it/servizi/MoTOnline/AccessoIscrizione.aspx?S=S
- INPS's message to a PEC given as a contact (the verification, and what changes after it)

## Deadline

INPS's page and manual give none. Guides say 30 days from the start of the activity: unverified.

## Channels

Online with SPID/CIE (its own login, separate from the Agenzia delle Entrate's).

## Documents and form

No attachments.

## Vault fields

| Form field | Field ID |
|---|---|
| Contacts | `identity.email`, `identity.phone`, `identity.pec` |
| Partita IVA | `business.partita_iva` |
| Start date | `business.data_inizio_attivita` |
| ATECO code | `business.codice_ateco`, with dots |

Ask whether to give the PEC: once INPS has verified it, all its letters go there and none on paper.

## Steps

1. First login: the user ticks the notices, then saves the contacts and the privacy confirmation.
2. Form: for oneself ("se stessi"), professionista, ATECO code first, then start date and partita IVA.
3. CONFERMA, then INVIA (both the user's). The protocol number shows at the bottom of the same page.

## Needs the user

SPID/CIE login, notices and consents ("servizi proattivi" is optional), CONFERMA, INVIA, and the
PEC's verification code.

## After submission

- Save the protocol number and the receipt.
- A PEC stays "in attesa di verifica" until the user enters the code INPS sends to it (it can take
  a while to arrive): MyINPS > I tuoi dati > Contatti e consensi > Modifica > Avanti. The four
  digits before the dash must match the page; they type the six after it. INPS gives up to 48 hours
  for "validato".

## Gotchas

- Choosing the ATECO code reloads the page, so do it first.
- Telefono is required even when Cellulare is filled; it takes a mobile number.
- The INPS office shown can be provisional: INPS corrects it overnight.
- MyINPS's home page lists email and mobile but not the PEC: look in Gestione contatti personali.

## Run log

- 2027-01-02: first run, submitted by the user, protocol number received. PEC code received and
  entered; "validato" not seen yet.
