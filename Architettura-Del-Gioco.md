### Architettura Alto livello
Il programma è stato creato grazie all' utilizzo di questi Programmi:
* [Unity 5.4.1f](https://it.wikipedia.org/wiki/Unity_(motore_grafico)): Utilizzato come motore grafico, per la crazione di script, gestione di scene del gioco, suoni e textures;
* [FLStudio10](https://it.wikipedia.org/wiki/FL_Studio): Utilittazo per la creazione di suoni del gioco.

Il totale degli script C# usati nello sviluppo del gioco sono 5 per il momento per la gestione della maggior parte delle cose, sprite di personaggi che interverranno per comporre le scene su Unity. I personaggi presenti nel gioco saranno:
*la navicella che impersonerà il giocatore;
*i nemici che interverranno per fermare la la nevicella del giocatore.

### Architettura dettagliata
Le animazioni dei personaggi sono creati grazie il tool di animazione di Unity e le singole immagini dei personaggi che si muovono.

Alcuni script utilizzati sono:
* Camera: che controlla la telecamera, che seguirà il personaggio;
* EnemyController: che gestisce il movimento dei nemici in base alla difficoltà;
* PlayerController gestisce il movimento del giocatore.

La navicella per affrontare i nemici utilizzerà delle armi in sui possesso (cannoni laser) che avrà un animazione solo durante il livello, quando la vita del giocatore finisce il livello verrà ricaricato, mentre i nemici se vengono sconfitti verranno distrutti come oggetto e aggiunto un punto "score". Alcuni oggetti come la telecamera, il personaggio e i nemici verranno salvati nella cartella prefab per non ricrearli ogni volta che si vuole ricominciare o si perde.
