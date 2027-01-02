# Agenzia delle Entrate — apertura partita IVA (libero professionista, online)

Last verified: 2027-01-02
Library: italia/agenzia-entrate/apertura-partita-iva-persona-fisica (it has no steps for the online service)
Applies to: a freelancer (arti o professioni) who doesn't have to register in the Registro
delle Imprese. Not for a ditta individuale (ComUnica), nor for selling a product as a business.
Read the library entry first; this file keeps only what it lacks.

## Sources

- Online service (since 2026-12-02): https://servanagtel.agenziaentrate.gov.it/AA9Web (links the
  guide and the list of ATECO codes it takes)
- VIES: https://www.agenziaentrate.gov.it/portale/schede/istanze/inclusione-archivio-vies/come-avviene-inclusione-archivio
- 5% rate: circolari 10/E/2016 and 17/E/2012 (2.2.1-2.2.2), risposta 197/2022 (earlier activity
  abroad counts)
- Impatriati and forfettario exclude each other: risposte 460/2022 and 228/2026 (the choice is
  still open until the first operation)

## Deadline

Within 30 days of the start date.

## Channels

Online with SPID/CIE, by the person themself (no delegation). The paper AA9/12 is the alternative.

## Documents and form

No attachments.

## Vault fields

| Form field | Field ID |
|---|---|
| Name, codice fiscale, domicilio fiscale | pre-filled; compare with `identity.*`, `residenza.*` |
| Workplace address, when it is the home | `residenza.indirizzo`, `civico`, `interno`, `cap`, `comune`, `provincia` |
| Titolarità | `abitazione.titolo` (renting = Detenzione) |
| Sezione, foglio, particella, subalterno | `abitazione.catasto_*` |
| Lease date, numero, serie, ufficio | `locazione.data_registrazione`, `locazione.registrazione_*` |
| Sottonumero | the three digits after the number in `locazione.registrazione_codice_identificativo` |

Ask, in one message: the activity (for the ATECO codes), start date, regime, VIES and its yearly
EU estimate, where the records are kept, work and companies of the last three years (5% or 15%),
a recent move to Italy (impatriati), suppliers in other EU countries (VIES).

## Steps

1. Login and privacy notice (the user), then the pre-check.
2. Dati generali, Attività prevalente, Attività secondarie, Altri luoghi, Scritture contabili.
3. Riepilogo: compare every value, then stop.

## Needs the user

SPID/CIE login, the privacy notice, "Invia richiesta" and the declaration about the Registro
delle Imprese.

## After submission

- The protocol number shows at once. The receipt is under Ricevute: In elaborazione, then
  Elaborata (with the partita IVA) or Scartata (with the reasons).
- No email is sent: App IO tells the user, and the receipt is on the portal.
- The receipt shows neither the forfettario nor VIES: check VIES on its own page later.
- Save `business.partita_iva`, `data_apertura`, `data_inizio_attivita`, `codice_ateco`,
  `regime_fiscale`, and the receipt (`business` documents).
- Next: INPS Gestione Separata (`inps-iscrizione-gestione-separata.md`), then e-invoicing
  before the first invoice.

## Gotchas

- The ATECO search takes the code without dots.
- Sottonumero has no asterisk but is required once the other lease fields are filled.
- VIES needs at least one of the two EU volumes.
- Saving a section resets the later ones (their values stay): go through with "Salva e procedi".
- A direct link to a step lands on the home page: reopen from Richieste > Modifica.

## Run log

- 2027-01-01: first online run, submitted by the user, protocol number received.
- 2027-01-02: receipt "Elaborata", number assigned overnight.
