# Tests de sécurité 

### Définitions SAST

L’audit du code source (SAST) des applications est important si l'on souhaite détecter et corriger leurs vulnérabilités pendant la phase de développement : plus tôt une vulnérabilité est découverte et moins elle sera couteuse à corriger.
Un audit SAST est non intrusif par nature. On peut donc scanner en toute sécurité nos applications les plus critiques sans risque d’impacter leur performance.

Un tel audit permet de détecter un grand nombre de vulnérabilités présentes dans le code source des applications

### Définitions DAST

Un audit dynamique (DAST) consiste à se servir d’un scanner pour interagir avec l’application comme un hacker le ferait sur internet : en envoyant un grand nombre de requêtes malicieuses vers l’application auditée afin d’y trouver des failles.
Un scanner de vulnérabilité DAST permet de détecter un certain nombre de vulnérabilités pouvant être découvertes lors d’un audit de code source (SAST) sans pour autant atteindre la même efficacité.

Là ou un scanner de vulnérabilité DAST se démarque c’est dans sa capacité à découvrir des problèmes de configuration relatifs au serveur web sur lequel est installée l’application.

Un audit DAST est intrusif par nature. Il peut détériorer l'application. Il est donc préférable de scanner dynamiquement une application dans un environnement de pré production.
Si l'on ne dispose pas d’un environnement de pré production, nous conseillons de réaliser un scan DAST léger couplé à un audit de code source (SAST).

De cette manière on découvrira un maximum de vulnérabilités sans pour autant impacter notre application.