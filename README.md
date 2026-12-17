# AraWeb CRM per Claude

Plugin ufficiale di [AraWeb CRM](https://crm.araweb.cloud), il gestionale dei clienti per ristoranti, negozi e altre attività. Collega Claude al tuo gestionale e gli insegna a fare bene i lavori di tutti i giorni, con i tuoi stessi permessi.

## Cosa contiene

- **Connettore AraWeb CRM**: gli strumenti per leggere e aggiornare contatti, agenda, cose da fare, eventi, calendario editoriale e, per chi ha il modulo Autocontrollo, i registri HACCP; per gli studi con il modulo Consulenza anche la lettura delle scadenze della sicurezza sul lavoro. È lo stesso connettore della directory di Claude: se lo hai già collegato, non lo vedi doppio.
- **Skill `giornata`**: il giro del mattino. Appuntamenti di oggi, prenotazioni online da confermare, cose da fare in scadenza (con chi le condivide, ogni quanto si ripetono e l'intervento fissato), contenuti in uscita e clienti abituali da richiamare, in un riassunto breve. Per consulenti e studi: le scadenze delle aziende clienti passano dai loro referenti, si ripetono come servono (ogni 6 mesi, ogni 15 giorni, il primo lunedì del mese), si creano dalle voci del tuo catalogo, e fissare l'intervento in agenda chiude la scadenza quando lo segni arrivato, con la prossima già creata; le note di un cliente (con i tag) si scrivono nel suo diario.
- **Skill `promozioni`**: dal «prepara gli auguri per chi compie gli anni a novembre» al testo pronto, scegliendo i destinatari solo tra chi ha dato il consenso per quel canale, con mittente e modo di disiscriversi nel testo e un tag per ricordare chi l'ha ricevuto.
- **Skill `piano-evento`**: dalla scheda di un evento (Cenone di Capodanno, serata degustazione, saldi) al piano di comunicazione salvato nel gestionale: tempi di preparazione, controlli sulle prenotazioni con il rimedio se vanno piano, il grazie dopo l'evento, le cose da fare, i contenuti in bozza nel calendario editoriale e la pagina pubblica dell'evento scritta in bozza (la pubblichi tu), con i numeri delle campagne Facebook e Instagram per capire se rendono.
- **Skill `recupero-clienti`**: due o tre messaggi distanziati per far tornare i clienti abituali che non si vedono da un po', solo a chi ha il consenso, con un tag e una lista per vedere chi è tornato.
- **Skill `autocontrollo`**: per chi ha il modulo Autocontrollo, registra le temperature di frigo e congelatori, le pulizie, i giorni di chiusura, le non conformità (annotate e segnate risolte), la merce ricevuta (bolla o fattura del fornitore, anche in foto, con lotti e temperatura all'arrivo) e gli imballaggi MOCA che l'utente detta o fotografa, sempre in due passi (anteprima, poi il tuo sì), e dice cosa manca nei registri, anche per ciascun cliente che un'agenzia o un consulente segue con l'AI accesa (non per chi gli ha dato solo l'Autocontrollo: lì si lavora dal gestionale). Fornitori e prodotti nuovi li propone, non li crea in silenzio. Non inventa mai un valore, un lotto o un motivo e non dice mai se un alimento è sicuro.
- **Skill `formati-canali`**: come si scrivono post Instagram, storie, reel, newsletter, WhatsApp, post su Google e volantini per un'attività locale, e come metterli nel calendario editoriale.

## Come si usa

1. Aggiungi il plugin da **Personalizza → Plugin** in Claude.
2. Nella scheda **Connettori** del plugin collega AraWeb CRM: entra con la tua email e password del gestionale e premi **Consenti**.
3. Il titolare dell'attività deve aver acceso l'assistente AI una volta, da **Impostazioni → Assistente AI** nel gestionale.
4. Chiedi per esempio: «com'è la giornata?», «prepara un WhatsApp per i clienti che non vengono da tre mesi», «organizziamo il Cenone di Capodanno, 80 posti a 90 euro», «scrivimi il post per la serata di venerdì», «segna le temperature di stamattina: frigo 3 gradi, congelatore -19», «ho ricevuto 10 kg di lonza da Carni Rossi, bolla 123, lotto L77», «fissa la disinfestazione di Mensa Rossi martedì alle 9», «crea il controllo delle esche per Bar Centrale, il primo lunedì di ogni mese», «scrivi una nota sull'azienda Mensa Rossi: sopralluogo fatto, manca la planimetria».

Istruzioni complete: [crm.araweb.cloud/collega-ai.html](https://crm.araweb.cloud/collega-ai.html).

## Dati

Il plugin è fatto solo di istruzioni in testo: non esegue programmi e non salva nulla. I dati passano soltanto tra Claude e il tuo account AraWeb CRM, tramite il connettore `crm.araweb.cloud/mcp`, con accesso OAuth. Claude non manda messaggi ai clienti: prepara i testi e li invii tu; dal gestionale partono solo i messaggi di servizio che hai acceso (conferme e promemoria degli appuntamenti, avvisi di scadenza). Allergie, dati sulla salute e consensi non sono mai letti né modificati tramite AI, e non ci sono strumenti per i documenti delle aziende clienti, per i collaboratori senza account né per spuntare i passi di una scadenza (modulo Consulenza): si gestiscono solo dal gestionale. I registri dell'Autocontrollo contengono solo i valori (anche i lotti) che dici tu o che si leggono in una tua foto, con l'indicazione di chi li ha inseriti. Ogni operazione resta nel registro del gestionale con l'indicazione «via AI». [Privacy policy](https://crm.araweb.cloud/privacy.html).

## Assistenza

[simone@araweb.cloud](mailto:simone@araweb.cloud)
