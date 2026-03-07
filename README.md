O objetivo principal desta aplicação é fornecer uma interface administrativa para a Gestão de Catálogo de Cursos. O sistema funciona como um módulo de gerenciamento de treinamentos, permitindo que a equipe de operações ou instrutores controlem o ciclo de vida dos conteúdos educacionais oferecidos aos colaboradores.

As principais funcionalidades abrangem:

1. Controle de Modalidade: Diferenciação dinâmica entre cursos Presenciais (focados em endereço físico) e Online (focados em links de transmissão).

2. Gestão de Capacidade: Controle rigoroso do número de vagas para evitar superlotação em turmas presenciais ou excesso de inscritos.

3. Cronograma Educacional: Organização temporal através de datas de início e término para garantir o fluxo de aprendizagem.

🔄 Fluxos Principais da Aplicação
Gestão de Cadastro de Cursos (Fluxo E2E): O fluxo principal que permite ao administrador inserir novos treinamentos no catálogo, passando pela definição de nome, instrutor e descrição.

Diferenciação por Modalidade (Fluxo Condicional): * Fluxo Online: Quando o usuário seleciona a modalidade online, o sistema deve habilitar e exigir o link de inscrição ou transmissão.

Fluxo Presencial: Quando a modalidade presencial é escolhida, o sistema deve exigir o preenchimento do endereço físico do curso.

Gerenciamento de Disponibilidade: Fluxo responsável por definir o limite de vagas e o período de vigência (data de início e fim) do curso.

Visualização e Monitoramento (Listagem): Fluxo de leitura onde o usuário consulta todos os cursos cadastrados, validando se as informações inseridas aparecem corretamente para o aluno final.

Ciclo de Vida e Limpeza (Exclusão): Fluxo destinado à remoção de cursos do catálogo, incluindo o subfluxo de segurança (modal de confirmação) para evitar deleções acidentais.

🚨 Pontos Críticos de Qualidade (Critical Findings)
Integridade e Validação de Dados (Formulários): O ponto mais crítico identificado é a ausência de travas em campos obrigatórios. A permissão para salvar registros 100% em branco ou sem nomes e descrições compromete a base de dados e a usabilidade da listagem.

Consistência de Regras de Negócio (Modalidades): A falha em validar campos condicionais (como exigir link para cursos Online ou endereço para Presenciais) é um risco alto. Sem essa validação, o sistema permite a criação de "cursos mortos", onde o aluno não consegue acessar o conteúdo ou saber onde ele ocorrerá.

Conformidade de Datas e Prazos: A falta de validação lógica entre as datas de início e fim (permitindo datas retroativas) gera falhas no cronograma educacional e na organização de turmas.

Operações Destrutivas (Exclusão): O fluxo de exclusão e o comportamento do modal de cancelamento são críticos. Qualquer inconsistência nesse ponto pode levar à perda acidental de dados ou à impossibilidade de limpar o catálogo de cursos obsoletos.

Gestão de Capacidade (Vagas): O controle de vagas é vital para a operação. A ausência de limite ou a permissão de valores inválidos impacta diretamente o planejamento de turmas e a satisfação do usuário.

📑Cenários e Casos de Testes
Os Cenário e Casos de Testes foram gerado através do entendimento à regra de negócio, ou seja de como deve funcionar

https://docs.google.com/spreadsheets/d/11n_wiFN0ZW6-GS_8FcYPb0ovZRg5Y9Pfh03ELzqxPhM/edit?usp=sharing

🚀Execução dos Testes
O fluxo de execução dos testes foi seguido baseado nos cenários e casos de testes criados

https://docs.google.com/document/d/1KHAUw1LwvlJiPMdZ7VED3SmUGMwmNFA3H86rZQg78bs/edit?usp=sharing

🐞Registro de BUGS
O registro de BUGS foi feito a partir da execução dos testes no qual foram descobertos durante a atividade

https://docs.google.com/document/d/1XeNF8dkMqoF_G6RT0p3ujVC-aRtgnu_za3DpQvNaePQ/edit?usp=sharing




