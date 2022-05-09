# Comment fonctionne l'authentification ?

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
