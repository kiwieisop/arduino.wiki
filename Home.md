Welcome to the arduino wiki!


setup() qui s'exécute qu'une fois ;
loop() qui s'exécute à l'infini ;
void (qui se met toujours devant loop et setup et dont vous comprendrez le sens plus loin dans ce cours) ;
pinMode() qui permet de définir une sortie en mode envoi d'électricité ou non ; (HIGH OU LOW)
digitalWrite() qui envoie de l'électricité par une sortie ;
delay() qui met le programme en pause pendant un nombre défini de millisecondes.
Serial.println("fuck"); demande d'écrire Fuck



Serial.begin(9600);// initialisation de la communication
Le 9600 dans les parenthèse de l'initialisation correspond à un nombre de caractères par seconde qu'on appelle des bauds. L'Arduino peut donc envoyer un maximum de 9600 caractères par seconde à l'ordinateur dans cette configuration. Ne pas confondre avec l'unité bps, qui veut dire bits par seconde. Un caractère pour l'Arduino c'est 8 bits.

**Déclarer une variable**
const int NOMDELACONSTANTE=valeur;

**Déclarer une condition**
`int compteur;`
`void setup()`
`{`
    `Serial.begin(9600);`
    `compteur=1;`
`}`
`void loop()`
`{`
    `if (compteur<=20)`
    `{`
        `Serial.println(compteur);`
        `compteur=compteur+1;`
    `}`
`}`

