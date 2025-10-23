# Funcionalidades
## Todos os Atores
- Cadastrar-se
- Logar-se
- Manter perfil
- Criar novo post
- Manter post
- Favoritar oportunidades ou posts
- Curtir oportunidades ou posts
- Buscar oportunidades ou posts
    - Filtrar por Área de Interesse
    - Filtrar por Tipo de Oportunidade
    - Filtrar por Data
- Descurtir post
- Excluir post
- Comentar em posts
- Excluir comentário

## Professor
- Criar nova oportunidade
- Manter oportunidade
- Excluir oportunidade
- Remover comentários em oportunidade/post

## Aluno
- Candidatar-se à vaga

# Diagrama de Casos de Uso
<img width="926" height="1134" alt="ZPHVZjCm4CRVSufHUEuLgcMpMma91EBF0OPu6gnrFD7Oha3BFd0JE4ilHXDIuSuwcwfFzVSRvtFoVRu94IMctbMEzX4YWzZkMmHZXTfesLVXmVe11NiOi7t0ZZx57uvWbD5tZZ8W1Men43nM0BSdk1DEtZJiME3L_MxyZGgB8Vct-jMTiEgfgh2DB51_2UduHopNvuNNBld__pu8xoa4" src="https://github.com/user-attachments/assets/83cb745d-540b-493d-a8b6-2e85642813f3" />

# Regras de Negócio
## Acesso e Perfis

- Todo **usuário** pode se cadastrar, logar e manter seu perfil.
- Todo **aluno** é um usuário.
- Todo **professor** é um aluno.
- Apenas **professores** podem criar, editar e excluir oportunidades.
- Apenas **professores** podem remover comentários de outros usuário, mas apenas de posts ou oportunidades que tenham sido criadas pelo professor.

## Publicação e Interação

- Usuários podem criar e manter seus próprios posts.
- Posts podem ser comentados por qualquer usuário.
- Comentários podem ser excluídos apenas pelo autor ou por um professor. -- Revisar? Perfil de administrador?
- Posts podem ser curtidos, descurtidos e favoritados por qualquer usuário.
- Oportunidades também podem ser curtidas e favoritadas.

## Busca e Filtro

- A busca por posts e oportunidades deve permitir filtros por:
  - Área de interesse
  - Tipo de oportunidade
  - Data de publicação