TP6 : gRPC et Protocol Buffers (suite du TP5)

Matière : Architecture MicroServices, filière MPSRCC1, Faculté des Sciences de Sfax. Auteur : Abbes Kais

calcul-service expose ses calculs en gRPC (en plus de son API REST) et historique-service l'appelle en gRPC à la place d'OpenFeign.

Architecture
Module	Port REST	Port gRPC	Rôle
eureka-service	8761	:	Annuaire (reçoit la métadonnée grpc.port)
config-service	9999	:	Serveur de configuration (dépôt Git)
calcul-service (instance 1)	8081	9091	REST + serveur gRPC (CalculGrpcService)
calcul-service (instance 2)	8083	9093	Lancée avec --server.port=8083 --spring.grpc.server.port=9093
historique-service	8082	:	Client gRPC (CalculGrpcClient)
gateway-service	8888	:	Passerelle REST (inchangée)

Ordre de lancement : eureka-service → config-service → calcul-service (8081 puis 8083) → historique-service → gateway-service.

Ce qui a changé par rapport au TP5
calcul-service/src/main/proto/calcul.proto (copié à l'identique dans historique-service)
calcul-service : CalculGrpcService, CalculGrpcConfig, spring.grpc.server.port dans application.properties, dépendances et plugin protobuf-maven-plugin dans le pom.xml
historique-service : CalculGrpcClient, OperationController adapté, pom.xml
calculatrice-config-repo/calcul-service.properties : eureka.instance.metadata-map.grpc.port=${spring.grpc.server.port}

Le dépôt calculatrice-config-repo doit être commité après chaque modification : git add . puis git commit -m "...".

Captures
1. Eureka : http://localhost:8761/eureka/apps/CALCUL-SERVICE (grpc.port 9091 et 9093)

<img width="1917" height="963" alt="Capture d&#39;écran 2026-12-06 172427" src="https://github.com/user-attachments/assets/68a99d49-b4b1-4452-be8f-2f27c577914c" />

2. Consoles de calcul-service : Tomcat et gRPC Server started (8081/9091 et 8083/9093)

<img width="1855" height="493" alt="Capture d&#39;écran 2026-12-06 181915" src="https://github.com/user-attachments/assets/2dcae9a7-9741-4884-926b-88aaee0ba345" />

3. POST /operations sur historique-service : {"operateur":"somme","a":8,"b":2} (201)

<img width="1917" height="967" alt="Capture d&#39;écran 2026-12-06 184739" src="https://github.com/user-attachments/assets/4ec1066c-01e6-4d3f-b742-be0ba2c3275e" />

4. Erreur gRPC traduite : {"operateur":"division","a":7,"b":0} (400)

<img width="1917" height="967" alt="Capture d&#39;écran 2026-12-06 181426" src="https://github.com/user-attachments/assets/60b67a5f-7960-4bb2-97da-447935724e3a" />

5. Répartition de charge : traces gRPC alternées entre 8081 et 8083

<img width="1917" height="588" alt="Capture d&#39;écran 2026-12-06 183311" src="https://github.com/user-attachments/assets/3f9b6737-2632-468f-89ae-8ec7c50ca4e8" />
<img width="1912" height="585" alt="Capture d&#39;écran 2026-12-06 185209" src="https://github.com/user-attachments/assets/a47547e4-4be8-49a3-8705-000656a887bd" />
<img width="1857" height="601" alt="Capture d&#39;écran 2026-12-06 181558" src="https://github.com/user-attachments/assets/9d1ae0eb-efb6-47f5-b908-1800b0ac63e0" />

