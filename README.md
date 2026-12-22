# SideFlow per Windows

Usa il tablet Android come secondo schermo del PC, con penna e tocco, attraverso il cavo USB.
Questo è il programma per il PC: funziona insieme all'app SideFlow sul tablet.

**[Scarica SideFlow.exe](https://github.com/marchesaniriccardo/sideflow-windows/releases/latest/download/SideFlow.exe)** · [Tutte le versioni](https://github.com/marchesaniriccardo/sideflow-windows/releases)

## Cosa serve

- Windows 11 e una scheda grafica con encoder video H.264 o H.265 (NVIDIA, AMD o Intel)
- Un tablet con Android 10 o successivo
- Un cavo USB che trasmetta anche i dati

## Come si usa

1. Sul tablet attiva il debug USB: in Info sul tablet tocca 7 volte "Numero build", poi accendi "Debug USB" nelle Opzioni sviluppatore. L'app SideFlow ti guida nei passaggi.
2. Avvia `SideFlow.exe`. Non si installa: resta vicino all'orologio di Windows.
3. Collega il cavo e, sul tablet, consenti il debug USB da questo computer.
4. Al primo collegamento Windows chiede i permessi di amministratore per aggiungere il monitor virtuale.

Se l'app non è già sul tablet, SideFlow la installa da solo. Se l'hai presa da Google Play, la aggiorna Google Play.

**Windows mostra "PC protetto da Windows"?** Il programma non ha una firma digitale. Controlla di averlo scaricato da questa
pagina, poi scegli "Ulteriori informazioni" ed "Esegui comunque". L'impronta SHA-256 di ogni versione è nelle note di rilascio.

## Disinstallare

Nelle impostazioni di SideFlow rimuovi il monitor virtuale e spegni "Avvia con Windows". Poi cancella `SideFlow.exe` e le
cartelle `%LOCALAPPDATA%\SideFlow` e `%APPDATA%\SideFlow`. Quando non usi SideFlow, puoi spegnere il debug USB sul tablet.

## Privacy e licenze

SideFlow non raccoglie dati: vedi l'[informativa sulla privacy](https://marchesaniriccardo.github.io/sideflow-windows/privacy.html).
I componenti di altri autori inclusi nel programma sono in [`licenze`](https://github.com/marchesaniriccardo/sideflow-windows/tree/main/licenze).
