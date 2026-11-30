# Constituição do projeto

## Stack

-- A aplicação não contêm banco,deve funcionar em memória
-- Os dados podem ser perdidos quando a aplicação reiniciar,sem problema

## Arquitetura

-- o sistema deverá ser construido com as camadas : api,application,domain,data,infra usando clean architecture
-- cada service deve ter um DTO de saida e um de entrada
-- a camada api enxerga apenas a camada application,
-- a camada application enxerga a camada data e dominio
-- repositórios devem ter interface e implementação
-- Services devem ter interface e implementação
-- todas as entidades do sistema devem ter um método de validação dos dados dentro delas
-- o sistema deverá ter injeção e inversão de dependência

## Qualidade

-- o projeto deve ter pelomenos 1 teste unitário por regra de negócio
-- a tarefa só é concluida quando passar por todos os testes criados para ela e o projeto compila normalmente

## Convenções

-- O nome das branchs devem seguir o padrão branches do tipo feature/nome.
-- A mensagem dos commits devem seguir o padrão Conventional Commits (feat:, fix:)
-- Tudo o código deve ser feito em português, a única exceção são o nome das branchs/mensagens de commit e comentários dos commits

## Governança

--se uma espec contradizer a constituição,a constituição prevalecerá, e esse conflito será salvo em uma pasta de log
