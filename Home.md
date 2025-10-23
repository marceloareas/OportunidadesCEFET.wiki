# OportunidadesCEFET
Uma plataforma web para conectar alunos e professores do CEFET a projetos de pesquisa, extensão, monitoria e iniciação científica.
O sistema facilita a divulgação de oportunidades acadêmicas, além de permitir maior interação entre alunos e docentes.

# Tecnologias
- Backend: Java
- Frontend: Angular
- Infraestrutura: Docker

# Como subir
## Docker
    
Construindo e subindo a imagem:

    sudo docker compose up --build

Subindo a imagem:

    sudo docker compose up

Parando a imagem:

    sudo docker compose down

Apagar os dados do banco de dados local:

    sudo docker compose down -v

## Backend
    cd backend/
    mvnw spring-boot:run

## Frontend
    cd frontend/
    npm install
    ng serve