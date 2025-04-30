UNIVERSIDADE FEDERAL DE UBERLÂNDIA 

FACULDADE DE COMPUTAÇÃO 

CURSO DE SISTEMAS DE INFORMAÇÃO 

 

RELATÓRIO TÉCNICO: ANÁLISE DE PADRÕES DE PROJETO IMPLEMENTADOS  

Equipe: João Pedro, Matheus Rocha 

Data: [30/04/2025]  

 

RESUMO 

Este relatório técnico apresenta uma análise detalhada da implementação de cinco padrões de projeto (Factory, Strategy, Decorator, Singleton e Adapter) no sistema Planner (Runner Ball 2D), avaliando sua conformidade com princípios SOLID, eficácia arquitetural e recomendações de melhoria. O documento destaca a importância dos padrões na manutenibilidade e escalabilidade do software.  

Palavras-chave: Padrões de Projeto, SOLID, Análise de Código, Boas Práticas.  

 

1. INTRODUÇÃO 

Padrões de projeto são soluções reutilizáveis para problemas comuns no desenvolvimento de software. Este relatório analisa a implementação de cinco padrões no sistema Planner, focando em:  

Estrutura e conformidade com as definições originais dos padrões.  

Princípios SOLID atendidos.  

Recomendações para otimização. 

O objetivo é garantir que os padrões cumprem seu papel na redução de acoplamento, aumento da coesão e facilidade de extensão.  

 

2. METODOLOGIA 

A análise foi realizada através de:  

Revisão do código-fonte das classes implementadas.  

Verificação de conformidade com as definições clássicas dos padrões (Gamma et al., 1994).  

Avaliação de princípios SOLID (Martin, 2000).  

Identificação de pontos de melhoria baseados em boas práticas. 

 

3. ANÁLISE DOS PADRÕES IMPLEMENTADOS 

3.1 Factory (Simple Factory) 

Classe: JogadorFactory 

Objetivo: Encapsular a criação de objetos Jogador.  

Implementação:  

public static Jogador criarJogador(String nome) { 
    Jogador jogador = new Jogador(); 
    jogador.setNome(nome); 
    return jogador; 
} 
  

Princípios Atendidos:  

SRP (Single Responsibility Principle): Centraliza a criação de Jogador.  

OCP (Open/Closed Principle): Permite extensão para novos tipos de Jogador. 

Recomendações: (Futuras) 

Evoluir para Factory Method se houver múltiplas variações de Jogador.  

Validar parâmetro nome para evitar valores nulos/vazios. 

 

3.2 Strategy 

Interface: PontuacaoStrategy 

Implementação: MultiplicadorStrategy  

Objetivo: Variar algoritmos de cálculo de pontuação.  

Princípios Atendidos:  

OCP: Novas estratégias (ex: AdicaoStrategy) são adicionadas sem modificar código existente.  

DIP (Dependency Inversion): Clientes dependem da interface, não de implementações. 

 

3.3 Decorator 

Interface: CalculadoraPontuacao 

Componentes: PontuacaoBase, BonusTempoSobrevivido  

Objetivo: Adicionar comportamentos dinâmicos a objetos.  

Princípios Atendidos:  

OCP: Novos decorators não requerem alterações na classe base.  

Composição sobre Herança: Evita explosão de subclasses. 

 

3.4 Singleton 

Classe: PontuacaoManager  

Atende os requisitos do padrão, devolvendo uma única instância de pontuação para cada jogador. 
  

3.5 Adapter 

Classe: OpenMeteoAdapter  

 

Adapta os dados da API Open Meteo, de clima, para o formato esperado pelo cliente. 

Com base nos dados o background do jogo muda de cor. 

Ex: Nublado = o background fica acinzentado. 

4. EXTRAS

O Frontend do projeto foi feito em Typescript, com Vite + React. Para estilização optamos por usar o Tailwind.
Além disso o programa comtempla os extras solicitados na documentação do trabalho, sendo eles:
-Conexão com banco de dados (alocado em container via Docker).
-Interface Gráfica
-Injeção de Dependências
-Frameworks sendo utilizados (Tanto no backend, quanto no frontend).


5. CONCLUSÃO 

Os padrões implementados atendem aos requisitos básicos de estrutura e princípios SOLID, de forma a deixar aberto a evoluir futuramente para algo mais robusto:  

Thread-safety no Singleton.  

Validações em métodos críticos.  

Configuração externa para parâmetros hardcoded. 

A aplicação dos padrões demonstra um design limpo e preparado para extensão, seguindo boas práticas de engenharia de software.  

 

REFERÊNCIAS 

GAMMA, E. et al. Padrões de Projeto: Soluções Reutilizáveis de Software Orientado a Objetos. Bookman, 1994. 

MARTIN, R. C. Design Principles and Design Patterns. 2000.  

 