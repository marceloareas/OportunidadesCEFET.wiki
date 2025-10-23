## Docker
    
Construindo e subindo a imagem:

    sudo docker compose up --build

Subindo a imagem:

    sudo docker compose up

Parando a imagem:

    sudo docker compose down

Apagar os dados do banco de dados local:

    sudo docker compose down -v


- Backend em localhost:8080
- Frontend em localhost:4200

## Backend
    cd backend/
    mvnw spring-boot:run

Servidor disponível em localhost:8080

## Frontend
    cd frontend/
    npm install
    ng serve

Servidor disponível em localhost:4200

# Como contribuinte

A main é a branch com o código mais estável e em produção. Certifique-se de criar novas branches a partir da main se a sua feature não requer as implementações existentes em desenvolvimento.

Crie uma nova branch quando for implementar uma nova feature:

    git checkout nome-da-branch -b

Lembre de testar e homologar a build da branch de desenvolvimento antes de atualizar a main.