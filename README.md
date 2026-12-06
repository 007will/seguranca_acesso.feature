# language: pt
Funcionalidade: Controle de acesso a dados pessoais em ambiente crítico
  Como especialista em segurança da informação da FinCourt
  Quero garantir que apenas usuários autorizados acessem dados pessoais
  Para reduzir riscos de vazamento e atender à LGPD

  Cenário: Acesso a dado pessoal com autenticação multifator
    Dado que um colaborador precisa consultar dados pessoais de um repasse
    Quando ele realiza login no sistema
    Então deve ser exigida autenticação multifator (MFA)
    E o acesso deve ser registrado com data, hora e IP
    E o colaborador deve visualizar apenas os dados do seu escopo de atuação

  Cenário: Alerta de acesso atípico
    Dado que um colaborador acessa 50 repasses em 10 minutos
    Quando o sistema detecta o padrão atípico
    Então deve disparar alerta para a equipe de segurança
    E deve suspender temporariamente o acesso do colaborador
    E deve registrar o incidente no painel de conformidade

  Cenário: Revisão periódica de permissões
    Dado que a FinCourt possui revisão trimestral de acessos
    Quando a revisão é executada
    Então todos os acessos a dados pessoais devem ser revalidados
    E acessos não justificados devem ser revogados
    E o relatório deve ser anexado ao projeto de adequação à LGPD
