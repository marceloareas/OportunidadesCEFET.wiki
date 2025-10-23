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

## Git e Github

A main é a branch com o código mais estável e em produção. Certifique-se de criar novas branches a partir da main se a sua feature não requer as implementações existentes em desenvolvimento.

Crie uma nova branch quando for implementar uma nova feature:

    git checkout nome-da-branch -b

Lembre de testar e homologar a build da branch de desenvolvimento antes de atualizar a main.

## Diagrama de Implantação

<div align="center">
<pre>
               ┌──────────────────────────────────────────────────────────────────────────┐
               │                                D O C K E R                               │
┌───────┐      │             ┌─────────────┐      ┌───────────────┐      ┌────────────┐   │
│Usuario│ -----+-----------> │Front Angular│ ---> │Back SpringBoot│ ---> │  MongoDB   │   │
└───────┘      │             └─────────────┘      └───────────────┘      └────────────┘   │
               └──────────────────────────────────────────────────────────────────────────┘

</pre>
</div>

<img width="398" height="616" alt="ZT31QiCm30RWkvz2vBGT0baOjEmmsgoCNGQ3ibilggs6a4Gojd8OO-y-Roaf6JJiP93q-xErYOf1XxupiMtOOy0UhFHUc5Zt-j4H1BAAN7Ta35gL0EznmD28CIoE8Dk9RId0YqJDuDC0ZENd8Ap43fxIYGrJEF2DU4aQDmuTHKidqlnqdhiTmt3X8TjoFNGOe8IjzmT-Is5yWFkoAB8q" src="https://github.com/user-attachments/assets/cb104a81-3501-4507-83f5-a658a3db9380" />

## Modelo Lógico do Banco de Dados (22/10/2025)
<img width="682" height="636" alt="ZL9TJ-im37tlhuZwUAystKbNFA1f6Z0cJJnG2S6xQRmkKfEKV201uh_ZT2LaMbRsLFVu-FZ4zj8wCCxBja3bX7jZvQFrO8GksKV1s5ycEBja3yu8rR3vlBfRB0XMMcA4wHybY3O5BAeTfC3Mgneq8Ui-ME7GXbAr4S13QWKEYyyYEgcqTQCsYEPRdRQfjUbIO10tcuFoDPKVDMRCjqv8" src="https://github.com/user-attachments/assets/f6dda80c-60d2-4b8b-a173-78763f3e814c" />
