# MicroServicesTP3

1.Calculatrice-Service (port 8084)
2.CalculStatistique-Service (port 8083)
3.Gateway-Service (port 8181)

Tests directs
Calculatrice-Service :
http://localhost:8084/api/calcul/somme?a=10&b=20

CalculStatistique-Service (RestTemplate) :
http://localhost:8083/api/stats/moyenne?a=10&b=20

CalculStatistique-Service (Feign) :
http://localhost:8083/api/stats/moyenne-feign?a=10&b=20


Tests via Gateway :
Via Gateway vers Calculatrice-Service :
http://localhost:8181/api/calcul/somme?a=10&b=20

Via Gateway vers CalculStatistique-Service :
http://localhost:8181/api/stats/moyenne?a=10&b=20


Résumé des étapes clés :
Créer 3 services Spring Boot (Gateway, Calculatrice, Statistique).
Implémenter le service Calculatrice avec un contrôleur REST.
Implémenter le service Statistique avec RestTemplate et Feign.
Configurer le Gateway pour router les requêtes.
Tester chaque service directement et via le Gateway.
