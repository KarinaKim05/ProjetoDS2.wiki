# TG1 – Cenário de Negócio, Concepção do Sistema e Modelo de Caso de Uso
📌 Cenário de Negócio / Concepção

**1. O problema ou oportunidade percebida**

Oportunidade de disponibilizar uma plataforma que reúna informações de diversas competições em um único ambiente.

**2. A razão ou justificativa para esta demanda**

Atender à necessidade de simplificação da experiência de organizadores (na gestão e divulgação de eventos) e de participantes (na busca e acompanhamento dos torneios).

**3. Descrição sucinta do produto de software**

Um sistema web que permite a divulgação de torneios, contendo descrição, inscrições, datas, locais e categorias. Além disso, envia notificações sobre atualizações e novos eventos.

**4. Clientes, usuários e demais envolvidos/impactados**

Clientes: Organizadores de torneios.

Usuários finais: Participantes interessados em se inscrever nos torneios.

Envolvidos: Organizadores, participantes e comunidade esportiva.

**5. Principais critérios de qualidade**

Clareza e organização das informações.

Facilidade de uso (interface intuitiva).

Confiabilidade (torneios sempre atualizados).

Acessibilidade (acesso multiplataforma).

## 🎯 Modelo de Caso de Uso
**1. Identificação de casos de uso por ator**

Organizador

Logar no sistema

Criar torneio

Editar torneio

Fechar torneio

Usuário (Participante)

Logar no sistema

Realizar inscrição

Acompanhar torneios


**2. Casos de uso resumidos**

Logar no sistema: Usuário ou organizador informa dados de acesso e entra no sistema.

Criar torneio: Organizador registra um novo torneio com categoria, descrição, local e data.

Editar torneio: Organizador atualiza informações de um torneio existente.

Fechar torneio: Organizador encerra oficialmente um torneio, tornando-o indisponível.

Realizar inscrição: Participante seleciona torneio e insere dados pessoais para confirmar inscrição.

Acompanhar torneios: Participante consulta andamento e resultados dos torneios em que está inscrito.


### **3. Caso de uso crítico (completo)**

📌 Caso de uso: Criar torneio

Identificador: A1
Nome: Criar Torneio
Ator principal: Organizador
Interessados: Organizador, Participantes
Resumo: O sistema deve permitir ao organizador cadastrar um novo torneio com informações necessárias, tornando-o visível aos usuários.
Pré-condições:

O organizador deve estar logado.
Pós-condições:

O torneio é registrado no sistema e aparece como disponível para inscrição.

**Fluxo principal:**

O organizador acessa a função "Criar Torneio".

O sistema solicita a categoria.

O organizador escolhe a categoria.

O sistema solicita informações do torneio (descrição, local, datas, horários etc.).

O organizador preenche os dados solicitados.

O sistema solicita confirmação.

O organizador confirma.

O sistema registra o torneio e exibe-o como disponível.

**Fluxos alternativos:**

A1 – Categoria não selecionada

2a. Se o organizador não escolher categoria, o sistema emite aviso.

2b. O organizador retorna à etapa 2.

A2 – Dados incompletos

5a. Se algum campo obrigatório não for preenchido, o sistema alerta.

5b. O organizador completa os dados e retorna ao fluxo principal.

**Fluxos de exceção:**

E1 – Falha na conexão ou no banco de dados

7a. O sistema não consegue salvar o torneio.

7b. O sistema exibe mensagem de erro e orienta tentar novamente.

#### **4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.**

<img width="900" height="543" alt="Captura de Tela 2025-08-25 às 13 57 11" src="https://github.com/user-attachments/assets/18ba5241-080b-4c6a-a10d-bd1a661efe39" />
