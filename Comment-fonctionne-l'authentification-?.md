Cette documentation vous explique comment l’authentification a été implémentée sur l’application. Elle va vous montrer quels fichiers il faut modifier et pourquoi.
L’authentification se base sur le composant Security de Symfony, pour plus d’informations rendez-vous sur la [documentation de Symfony](https://symfony.com/doc/current/security.html).

## L'entité User
La première étape est de définir une entité qui représente l’utilisateur. Pour cela il faut créer une classe qui implémente l'interface `UserInterface` et les différentes méthodes définies dans celle-ci.
Dans notre cas, cette classe a déjà été implémentée et se situe dans le fichier `src/Entity/User.php`

## Configurer le composant Security de Symfony
Le fichier `security.yaml` est le fichier de configuration du composant Security de Symfony. Nous allons ici détailler les différentes parties de sa configuration.
Ce fichier se trouve dans `config/packages/security.yaml`.

#### Le provider
Le provider nous permet de définir où se situent les informations utiles à l’authentification de nos utilisateurs. Dans notre cas nous avons indiqué qu’il fallait utiliser la classe `User.php` dont nous avons parlé juste avant et d’utiliser sa propriété `username` comme identifiant.

```yaml
# config/packages/security.yaml
security:
    ...
    providers:
        app_user_provider:
            entity:
                class: App\Entity\User
                property: username
```

#### Encoder les mots de passe
Notre application nécessite un mot de passe pour authentifier l'utilisateur. Pour stocker ces mots de passe en base de données, il faut les encoder et vérifier leur validité lorsque les utilisateurs essaieront de se connecter.
La première étape consiste à implémenter l'interface `PasswordAuthenticatedUserInterface` de Symfony sur la classe qui implémente l'interface `UserInterface`. Dans notre cas c’est l’entité User.
Ensuite, il faut définir dans le `security.yaml` quel algorithme doit être utilisé pour encoder nos mots de passe. dans notre cas nous sommes parti sur ‘auto’.
```yaml
# config/packages/security.yaml
security:
    ...
    password_hashers:
        Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface: 'auto'
```


#### Le firewall
Un firewall va définir comment nos utilisateurs vont être authentifiés sur certaines parties du site. Le firewall `dev` n'est utile que pour le développement et le profiler et ne devra à priori pas être modifié. Le firewall `main` est celui qui est utilisé sur notre site. On y indique que c'est le provider `app_user_provider` qui doit être utilisé.
Le formulaire de connexion 
Afin de s'authentifier, on définit un formulaire de connexion avec `form_login` et on indique les différentes routes à utiliser (login, logout, check). En parallèle il faut définir ces routes, dans notre cas elles sont implémentées dans `src/Controller/SecurityController.php`
```yaml
# config/packages/security.yaml
security:
    ...
    firewalls:
        dev:
            pattern: ^/(_(profiler|wdt)|css|images|js)/
            security: false
        main:
            lazy: true
            provider: app_user_provider

            form_login:
                login_path: login  #l'url du formulaire
                check_path: login_check  #l'url de verification des identifiants
                username_parameter: _username
                password_parameter: _password

            logout:
                path: logout  #l'url de déconnexion
```

#### Access control
Cette partie permet de définir globalement quelle partie du site est accessible en fonction du rôle de l’utilisateur.
```yaml
# config/packages/security.yaml
security:
    ...
    access_control:
        - { path: ^/login, roles: PUBLIC_ACCESS }
        - { path: ^/users, roles: ROLE_ADMIN }
        - { path: ^/, roles: ROLE_USER }
```
Dans notre cas, on indique que : 
- L'url /login est accessible sans authentification.
- L'url /users n'est accessible qu'en étant authentifié avec un utilisateur ayant le rôle "ROLE_ADMIN".
- Tout le reste du site n'est accessible qu'aux utiliseurs authentifiés c-à-d ayant le rôle "ROLE_USER".


#### Les Voters
Si nous voulons une gestion plus poussée des autorisations, il est conseillé par Symfony d'utiliser les [Voters](https://symfony.com/doc/current/security/voters.html).  
Un voter permet d'autoriser un utilisateur à effectuer une action particulière de manière beaucoup plus précise qu'avec `access_control`.  
Dans notre cas, nous avons mis en place un voter pour que les tâches ne puissent être supprimées que par les utilisateurs ayant créé les tâches en question et que les tâches anonymes ne puissent être supprimées par les administrateurs.
Le voter en question se trouve dans `src/Voter/TaskVoter.php`
