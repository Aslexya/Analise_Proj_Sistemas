# 🍽️ ReservaFácil — Sistema de Reserva de Mesas Online para Restaurantes

![Curso](https://img.shields.io/badge/Curso-Engenharia%20de%20Software-1E4D3B?style=flat-square)
![Disciplina](https://img.shields.io/badge/Disciplina-An%C3%A1lise%20e%20Projeto%20de%20Sistemas-B45309?style=flat-square)
![Instituição](https://img.shields.io/badge/Institui%C3%A7%C3%A3o-UDF-1C1917?style=flat-square)
![Status](https://img.shields.io/badge/Status-Documenta%C3%A7%C3%A3o%20%26%20Modelagem%20Conclu%C3%ADdas-2E7D32?style=flat-square)

> **Página do Projeto (GitHub Pages):** [https://aslexya.github.io/Analise_Proj_Sistemas/](https://aslexya.github.io/Analise_Proj_Sistemas/)

---

## 📌 Sobre o Projeto

O **ReservaFácil** é um sistema web e mobile projetado para digitalizar e otimizar o gerenciamento de reservas de mesas em restaurantes. A solução substitui controles manuais e ligações telefônicas descentralizadas por uma plataforma integrada que permite aos clientes consultar disponibilidade em tempo real, realizar agendamentos, solicitar reservas especiais e ingressar em uma fila de espera automatizada, enquanto oferece à equipe do salão controle presencial de **check-in** e **check-out**.

### 🎯 Principais Problemas Resolvidos
- Eliminação de **overbooking** e duplicidade de mesas por meio de bloqueio automático de horários (`RN08`).
- Redução de filas desorganizadas na recepção com **fila de espera digital** e notificações automáticas (`RF05`).
- Autonomia 24/7 para clientes consultarem horários livres em menos de 2 segundos (`RQ01`) e cancelarem reservas com antecedência (`RN04`).
- Previsibilidade operacional para o restaurante gerenciar a ocupação do salão e pedidos especiais (`RF06`, `RF07`).

---

## 🗂️ Estrutura do Repositório

```text
Analise_Proj_Sistemas/
├── index.html                                           # Landing Page publicada no GitHub Pages
├── README.md                                            # Documentação principal do repositório
├── LICENSE                                              # Licença do projeto
├── MVP/                                                 # Apresentação do projeto
     ├── Pitch ReservaFácil — Sistema de Reserva de Mesas Online.pdf   # Pitch do projeto
├── ProjetoAPS/
│   ├── README.md                                        # Visão geral do projeto APS
│   └── Documentacao/
│       ├── Modelo_Projeto_APS_ProfaKadidja_Preenchido.docx  # Documento final consolidado (Requisitos + 5 Diagramas UML)
│       ├── Elicitacao.md                                # Ficha completa de elicitação de requisitos
│       ├── MoSCoW.md                                    # Priorização de requisitos e definição do MVP
│       └── Ficha_Requisitos_Aula_02.docx                # Levantamento inicial de RF e RNF
├── Unidade 1/
│   └── AulaInaugural.md                                 # Anotações e fundamentos iniciais da disciplina
├── Unidade 2/
│   └── ProjetoAPSUnidade 2Ficha_Requisitos_Preenchido_Aula_02.pdf
└── Unidade 4/
    ├── README.md                                        # Documentação e rastreabilidade dos diagramas UML
    ├── Lean_CanvaSistemaRestaurante.pdf                 # Modelo de negócio Lean Canvas do ReservaFácil
    ├── ModelagemSistemas/
    │   ├── Diagrama Casos de Uso ReservaFácil.png       # Diagrama de Casos de Uso (UC01 a UC08)
    │   ├── Diagrama Casos de Uso Reservafácil.puml      # Código-fonte editável (PlantUML)
    │   └── Especificação Casos de Uso.md                # Fluxos principais, alternativos, pré e pós-condições
    ├── atividades/
    │   ├── Diagrama Atividades Reserva.png              # Fluxo de solicitação de reserva com raias
    │   └── Diagrama Atividades Reserva.puml             # Código-fonte editável (PlantUML)
    └── objetos/
        ├── Diagrama Objetos Reserva.png                 # Instâncias concretas de uma reserva confirmada
        └── Diagrama Objetos Reserva.puml                # Código-fonte editável (PlantUML)
```

---

## ⚙️ Escopo Funcional & Requisitos

### Requisitos Funcionais Principais
| ID | Requisito | Descrição Resumida |
|---|---|---|
| **RF01** | Cadastrar Usuário | Registro de clientes com nome, e-mail, telefone e preferências. |
| **RF02** | Cadastrar Mesas | Gestão administrativa de mesas (número único, capacidade e setor). |
| **RF03** | Agendar e Confirmar Reserva | Escolha de data, horário e pessoas com confirmação imediata. |
| **RF04** | Cancelar Reserva | Cancelamento online com antecedência mínima de 1 hora (`RN04`). |
| **RF05** | Gerenciar Fila de Espera | Inclusão automática quando o salão atinge 100% de ocupação (`RN05`). |
| **RF06** | Registrar Check-in e Check-out | Controle presencial de entrada e liberação de mesa no salão (`RN06`). |
| **RF07** | Solicitar Reserva Especial | Personalização para aniversários, eventos e necessidades específicas. |
| **RF08** | Consultar Disponibilidade | Listagem em tempo real de mesas livres por horário e capacidade. |

### Requisitos Não Funcionais
- **RNF01 — Segurança:** Controle de acesso baseado em perfis (*Cliente* vs. *Administrador/Funcionário*).
- **RNF02 — Usabilidade:** Interface responsiva, intuitiva e com mensagens orientativas claras.
- **RNF03 — Escalabilidade:** Suporte a múltiplas requisições simultâneas sem perda de desempenho.
- **RNF04 — Disponibilidade:** Operação contínua 24/7 para consultas e reservas online.
- **RNF05 — Confiabilidade:** Bloqueio transacional contra conflito de reservas (*overbooking*).
- **RNF06 — Compatibilidade:** Execução multiplataforma em navegadores modernos e dispositivos móveis.

---

## 📐 Modelagem UML

O sistema foi modelado utilizando **PlantUML** com rastreabilidade direta entre requisitos, regras de negócio e casos de uso:

1. **Diagrama de Casos de Uso (`UC01`–`UC08`):** Mapeia as interações dos atores *Cliente* e *Administrador/Funcionário*, incluindo relações de `<<include>>` (consulta de disponibilidade obrigatória antes da reserva) e `<<extend>>` (reserva especial e fila de espera).
2. **Diagrama de Classes:** Estrutura a hierarquia de `Usuario` (`Cliente` e `FuncionarioAdmin`) e suas associações com `Reserva`, `Mesa` e `FilaEspera`.
3. **Diagrama de Atividades:** Representa o fluxo dinâmico de reserva dividido entre as raias *Cliente* e *Sistema ReservaFácil*, contemplando o desvio para fila de espera.
4. **Diagrama de Sequência:** Detalha a troca temporal de mensagens entre `:Cliente`, `:InterfaceWeb`, `:ReservaController` e `:Mesa`.
5. **Diagrama de Objetos:** Ilustra um cenário real de reserva de aniversário confirmada (`cliente1`, `reserva205`, `mesa08` e `admin1`).

---

## 👥 Integrantes do Grupo

- **Renan Akira Rodrigues de Souza**
- **Fernando Rebouças**
- **Paulo Henrique Santos Azevedo**

**Orientação:** Profª Kadidja Valéria Reginaldo de Oliveira  
**Instituição:** UDF — Centro Universitário do Distrito Federal • Engenharia de Software (2026)
