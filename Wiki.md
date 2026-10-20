# Clínica Caramelo — Wiki

**Aluno:** Gustavo Greik Festa  
**Professor:** Nilson Alcides  
**Disciplina:** QTS — Qualidade e Teste de Software  
**Instituição:** ETEC Professor Basilides de Godoy  
**Data:** 20/10/2026

## Visão geral
Sistema acadêmico para gestão de uma clínica veterinária, desenvolvido em ASP.NET Core MVC com .NET 8, Entity Framework Core e MySQL.

## Funcionalidades
- Login e controle de acesso às telas de gestão.
- Cadastro e manutenção de tutores, animais e veterinários.
- Validação de CPF/e-mail duplicados para tutores e CRMV duplicado para veterinários.
- Agendamento e manutenção de consultas.
- Relatório de consulta com dados do animal, tutor/cliente e veterinário, com impressão/PDF.

## Documentação
- [Instalação e configuração](Instalacao-e-Configuracao.md)
- [Plano de testes](Plano-de-Testes.md)
- [Testes funcionais](Testes-Funcionais.md)
- [Testes não funcionais](Testes-Nao-Funcionais.md)
- [Relatório de qualidade](Relatorio-de-Qualidade.md)
- [Defeitos, limitações e pontos de atenção](Defeitos-e-Limitacoes.md)

> Esta Wiki descreve o escopo identificado no código e os testes planejados. Só marcar um teste como aprovado após executá-lo e observar o resultado.


---

# Instalação e configuração

## Requisitos
- .NET 8 SDK
- MySQL 8 ou compatível
- Visual Studio 2022 ou VS Code
- Conexão à internet para recursos externos carregados por CDN, quando utilizados

## Passos gerais
1. Extrair/clonar o repositório.
2. Criar ou selecionar a base `clinica_caramelo` no MySQL.
3. Executar `database/clinica_caramelo.sql` no MySQL Workbench ou phpMyAdmin.
4. Ajustar a connection string em `appsettings.json` para as credenciais locais. Não publicar senha real no repositório.
5. Abrir um terminal na pasta que contém `ClinicaCaramelo.csproj`.
6. Executar `dotnet restore`.
7. Executar `dotnet run`.
8. Abrir no navegador o endereço local informado no terminal.

## Conta demonstrativa
O projeto contém uma conta demonstrativa criada na primeira execução. Confirmar as credenciais no README e usar somente em ambiente acadêmico local. Trocar/remover a senha padrão antes de qualquer uso fora da demonstração.

## Atenção ao banco
A aplicação chama `EnsureCreated()` na inicialização. Antes de combinar isso com migrações ou com um banco já existente, conferir a estratégia de criação de esquema e seguir as instruções compatíveis com a versão do projeto.


---

# Plano de testes

## Objetivo
Verificar os fluxos essenciais da Clínica Caramelo, as validações de dados, os relacionamentos entre registros e a geração do relatório de consulta.

## Ambiente
- Aplicação ASP.NET Core MVC / .NET 8
- MySQL local
- Navegador atualizado
- Dados fictícios de teste

## Critérios
- **Aprovado:** o resultado observado corresponde ao esperado.
- **Reprovado:** o comportamento observado contradiz o esperado.
- **Não verificado:** o cenário ainda não foi executado ou não aparece na evidência.

## Casos de teste
| ID | Cenário | Resultado esperado |
|---|---|---|
| CT01 | Login válido | Acesso permitido |
| CT02 | Login inválido | Acesso negado |
| CT03 | CPF duplicado | Cadastro rejeitado |
| CT04 | E-mail duplicado | Cadastro rejeitado |
| CT05 | Cadastro de veterinário | Registro criado |
| CT06 | CRMV duplicado | Cadastro rejeitado |
| CT07 | Animal com tutor | Associação correta exibida |
| CT08 | Agendamento de consulta | Consulta gravada e listada |
| CT09 | Campos/relacionamentos obrigatórios | Dados inválidos rejeitados |
| CT10 | Relatório de consulta | Animal, tutor/cliente e veterinário aparecem |
| CT11 | Imprimir/Salvar PDF | Documento legível e completo |
| CT12 | Exclusão com dependências | Exclusão bloqueada quando há vínculos |

## Registro de execução
Para cada cenário, preencher: data, executado (sim/não), resultado observado, status (aprovado/reprovado/não verificado), observação e, se houver vídeo, marcação de tempo.


---

# Testes funcionais

## Login
1. Abrir a tela de login.
2. Entrar com credenciais válidas.
3. Confirmar acesso à página inicial.
4. Tentar senha incorreta e verificar que o sistema rejeita o acesso.

## Tutores
1. Criar um tutor usando dados fictícios.
2. Tentar reutilizar o CPF cadastrado.
3. Tentar reutilizar o e-mail cadastrado.
4. Confirmar que os dois cadastros duplicados são impedidos.

## Veterinários
1. Criar um veterinário com nome, CRMV e especialidade.
2. Se viável, tentar reutilizar o CRMV e observar a validação.

## Animais e consultas
1. Criar animal selecionando tutor existente.
2. Confirmar o vínculo na listagem.
3. Criar consulta futura selecionando animal e veterinário.
4. Confirmar que a consulta aparece na listagem ou na página inicial.

## Relatório
1. Abrir o relatório da consulta criada.
2. Conferir animal, tutor/cliente, veterinário/CRMV, data, motivo, status e observações.
3. Acionar imprimir/salvar PDF e conferir legibilidade.

> Não registrar um cenário como aprovado se ele não tiver sido executado.


---

# Testes não funcionais

## Usabilidade
Observar se os rótulos, mensagens, botões e navegação permitem concluir os fluxos sem confusão.

## Responsividade
Conferir páginas principais em largura de desktop e em uma janela estreita/dispositivo móvel. Registrar telas com problemas, se houver.

## Integridade dos dados
Conferir se os registros persistem após navegar para outra tela e voltar, e se as relações entre tutor, animal, veterinário e consulta permanecem corretas.

## Segurança básica observável
Verificar se telas de gestão exigem login e se credenciais incorretas são rejeitadas. Isso não equivale a uma auditoria de segurança completa.

## Desempenho
Registrar apenas observações qualitativas feitas durante o uso. Não declarar teste de carga ou benchmark sem ferramenta, métricas e execução documentadas.


---

# Relatório de qualidade de software

**Projeto:** Clínica Caramelo  
**Aluno:** Gustavo Greik Festa  
**Professor:** Nilson Alcides  
**Disciplina:** QTS — Qualidade e Teste de Software  
**Instituição:** ETEC Professor Basilides de Godoy  
**Data:** 20/10/2026

## Objetivo
Documentar o escopo do sistema e definir uma base de verificação funcional e não funcional para a atividade de QTS.

## Revisão estática
O projeto utiliza ASP.NET Core MVC com .NET 8, C#, Entity Framework Core e MySQL. Foram identificados módulos de tutores, animais, veterinários, consultas, login e relatório de consulta. O código contém verificações para CPF/e-mail de tutor duplicados, CRMV duplicado, relacionamentos válidos e restrições para algumas exclusões.

## Evidência
O vídeo de demonstração deve ser usado como evidência apenas dos cenários que aparecem nele. Como o arquivo de vídeo não acompanha este pacote de documentação, o conteúdo efetivamente demonstrado deve ser confirmado pelo aluno antes da entrega.

## Limitações
- Não foi confirmado aqui que a aplicação foi compilada ou executada.
- Não foram executados testes automatizados, testes de carga ou auditoria aprofundada de segurança nesta revisão.
- O sistema usa um tutor principal por animal.
- A configuração local do MySQL deve ser ajustada para o ambiente de execução.

## Conclusão
O código apresenta uma estrutura compatível com um projeto acadêmico introdutório de gestão veterinária. A avaliação final dos resultados depende da execução dos casos de teste, do registro dos resultados observados e da conferência do vídeo.


---

# Defeitos, limitações e pontos de atenção

## Limitações identificadas no escopo
- Cada animal tem um único tutor principal; não há relacionamento muitos-para-muitos.
- O funcionamento depende de uma instância MySQL acessível e de connection string válida.
- O relatório é voltado à impressão pelo navegador; conferir manualmente paginação e cortes no PDF.

## Segurança de configuração
Antes de enviar o repositório ao GitHub, conferir `appsettings.json` e garantir que não contém senha real. Caso uma credencial real tenha sido publicada, alterá-la e removê-la do histórico quando necessário.

## Como registrar defeitos
Para cada problema encontrado, registrar:
- ID e título;
- passos para reproduzir;
- resultado esperado;
- resultado observado;
- gravidade/prioridade;
- evidência (captura ou marcação de tempo do vídeo);
- status após correção.

Não inventar defeitos nem marcar limitações como corrigidas sem testar.
