## Desafio de projeto

Desenvolver ou replicar um jogo utilizando chatgpt.

O jogo pode ser simples como, jogo da velha, xadrez ou cartas.



--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


using System;
using System.Collections.Generic;
using System.Threading;
using System.Linq;

// Classe interna para representar uma única pergunta e resposta
public class QuizItem
{
    public string Question { get; set; }
    public string Answer { get; set; }
}

public class Program
{
    // Dicionário para armazenar todos os grupos de quiz, indexados pela opção de menu.
    private static readonly Dictionary<int, List<QuizItem>> Quizzes = new Dictionary<int, List<QuizItem>>();
    private static readonly int MaxAttempts = 5;
    
    // --- Funções de Estilo de Console (Paleta Sofisticada) ---
    
    private static void SetColor(ConsoleColor foreground, ConsoleColor background = ConsoleColor.Black)
    {
        Console.ForegroundColor = foreground;
        Console.BackgroundColor = background;
    }

    private static void ResetColor()
    {
        Console.ResetColor();
        Console.BackgroundColor = ConsoleColor.Black; // Garante que o fundo seja preto
        Console.ForegroundColor = ConsoleColor.White; // Garante que o texto principal seja branco
    }
    
    private static void DisplayTitle(string title)
    {
        Console.Clear();
        SetColor(ConsoleColor.Cyan);
        Console.WriteLine("==================================================");
        Console.WriteLine($" {title.ToUpper()}");
        Console.WriteLine("==================================================");
        ResetColor();
        Console.WriteLine();
    }
    
    // --- Lógica de Inicialização dos Dados ---
    
    private static void InitializeQuizzes()
    {
        // 1. Dias da semana e meses do ano (TODOS)
        var quiz1 = new List<QuizItem>();
        quiz1.Add(new QuizItem { Question = "Segunda-feira. - Monday. - Lunes. - Montag. - Lunedi. - Lundi.", Answer = "Segunda-feira. - Monday. - Lunes. - Montag. - Lunedi. - Lundi." });
        quiz1.Add(new QuizItem { Question = "Terca-feira. - Tuesday. - Martes. - Dienstag. - Martedi. - Mardi.", Answer = "Terca-feira. - Tuesday. - Martes. - Dienstag. - Martedi. - Mardi." });
        quiz1.Add(new QuizItem { Question = "Quarta-feira. - Wednesday. - Miercoles. - Mittwoch. - Mercoledi. - Mercredi.", Answer = "Quarta-feira. - Wednesday. - Miercoles. - Mittwoch. - Mercoledi. - Mercredi." });
        quiz1.Add(new QuizItem { Question = "Quinta-feira. - Thursday. - Jueves. - Donnerstag. - Gioved. - Jeudi.", Answer = "Quinta-feira. - Thursday. - Jueves. - Donnerstag. - Gioved. - Jeudi." });
        quiz1.Add(new QuizItem { Question = "Sexta-feira. - Friday. - Viernes. - Freitag. - Venerdi. - Vendredi.", Answer = "Sexta-feira. - Friday. - Viernes. - Freitag. - Venerdi. - Vendredi." });
        quiz1.Add(new QuizItem { Question = "Sabado. - Saturday. - Sabado. - Samstag. - Sabato. - Samedi.", Answer = "Sabado. - Saturday. - Sabado. - Samstag. - Sabato. - Samedi." });
        quiz1.Add(new QuizItem { Question = "Domingo. - Sunday. - Domingo. - Sonntag. - Domenica. - Dimanche.", Answer = "Domingo. - Sunday. - Domingo. - Sonntag. - Domenica. - Dimanche." });
        quiz1.Add(new QuizItem { Question = "Janeiro. - January. - Enero. - Januar. - Gennaio. - Janvier.", Answer = "Janeiro. - January. - Enero. - Januar. - Gennaio. - Janvier." });
        quiz1.Add(new QuizItem { Question = "Fevereiro. - February. - Febrero. - Februar. - Febbraio. - Fevrier.", Answer = "Fevereiro. - February. - Febrero. - Februar. - Febbraio. - Fevrier." });
        quiz1.Add(new QuizItem { Question = "Marco. - March. - Marzo. - Marz. - Marzo. - Mars.", Answer = "Marco. - March. - Marzo. - Marz. - Marzo. - Mars." });
        quiz1.Add(new QuizItem { Question = "Abril. - April. - Abril. - April. - Aprile. - Avril.", Answer = "Abril. - April. - Abril. - April. - Aprile. - Avril." });
        quiz1.Add(new QuizItem { Question = "Maio. - May. - Mayo. - Mai. - Maggio. - Mai.", Answer = "Maio. - May. - Mayo. - Mai. - Maggio. - Mai." });
        quiz1.Add(new QuizItem { Question = "Junho. - June. - Junio. - Juni. - Giugno. - Juin.", Answer = "Junho. - June. - Junio. - Juni. - Giugno. - Juin." });
        quiz1.Add(new QuizItem { Question = "Julho. - July. - Julio. - Juli. - Luglio. - Juillet.", Answer = "Julho. - July. - Julio. - Juli. - Luglio. - Juillet." });
        quiz1.Add(new QuizItem { Question = "Agosto. - August. - Agosto. - August. - Agosto. - Aout.", Answer = "Agosto. - August. - Agosto. - August. - Agosto. - Aout." });
        quiz1.Add(new QuizItem { Question = "Setembro. - September. - Septiembre. - September. - Settembre. - Septembre.", Answer = "Setembro. - September. - Septiembre. - September. - Settembre. - Septembre." });
        quiz1.Add(new QuizItem { Question = "Outubro. - October. - Octubre. - Oktober. - Ottobre. - Octobre.", Answer = "Outubro. - October. - Octubre. - Oktober. - Ottobre. - Octobre." });
        quiz1.Add(new QuizItem { Question = "Novembro. - November. - Noviembre. - November. - Novembre. - Novembre.", Answer = "Novembro. - November. - Noviembre. - November. - Novembre. - Novembre." });
        quiz1.Add(new QuizItem { Question = "Dezembro. - December. - Diciembre. - Dezember. - Dicembre. - Decembre.", Answer = "Dezembro. - December. - Diciembre. - Dezember. - Dicembre. - Decembre." });
        Quizzes.Add(1, quiz1);
        
        // As estruturas de dados são simplificadas usando a classe QuizItem e métodos de extensão LINQ, 
        // substituindo os arrays de ponteiros de string do código C.
        
        // 2. Dias da semana e meses do ano (Inglês)
        var quiz2 = quiz1.Select(q => new QuizItem {
            Question = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[1],
            Answer = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[1]
        }).ToList();
        Quizzes.Add(2, quiz2);

        // 3. Dias da semana e meses do ano (Espanhol)
        var quiz3 = quiz1.Select(q => new QuizItem {
            Question = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[2],
            Answer = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[2]
        }).ToList();
        Quizzes.Add(3, quiz3);

        // 4. Dias da semana e meses do ano (Alemão)
        var quiz4 = quiz1.Select(q => new QuizItem {
            Question = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[3],
            Answer = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[3]
        }).ToList();
        Quizzes.Add(4, quiz4);

        // 5. Dias da semana e meses do ano (Italiano)
        var quiz5 = quiz1.Select(q => new QuizItem {
            Question = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[4],
            Answer = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[4]
        }).ToList();
        Quizzes.Add(5, quiz5);

        // 6. Dias da semana e meses do ano (Francês)
        var quiz6 = quiz1.Select(q => new QuizItem {
            Question = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[5],
            Answer = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + " - " + q.Question.Split(new[] { " - " }, StringSplitOptions.None)[5]
        }).ToList();
        Quizzes.Add(6, quiz6);

        // 7. Dias da semana e meses do ano (Indonésio) - Replicando a lógica do C original
        var quiz7 = new List<QuizItem>
        {
            new QuizItem { Question = "Segunda-feira. - Senin.", Answer = "Segunda-feira. - Senin." },
            new QuizItem { Question = "Terca-feira. - Selasa.", Answer = "Terca-feira. - Selasa." },
            new QuizItem { Question = "Quarta-feira. - Rabu.", Answer = "Quarta-feira. - Rabu." },
            new QuizItem { Question = "Quinta-feira. - Kamis.", Answer = "Quinta-feira. - Kamis." },
            new QuizItem { Question = "Sexta-feira. - Jumat.", Answer = "Sexta-feira. - Jumat." },
            new QuizItem { Question = "Sabado. - Sabtu.", Answer = "Sabado. - Sabtu." },
            new QuizItem { Question = "Domingo. - Minggu.", Answer = "Domingo. - Minggu." },
            new QuizItem { Question = "Janeiro. - Januari.", Answer = "Janeiro. - Januari." },
            new QuizItem { Question = "Fevereiro. - Februari.", Answer = "Fevereiro. - Februari." },
            new QuizItem { Question = "Marco. - Maret.", Answer = "Marco. - Maret." },
            new QuizItem { Question = "Abril. - April.", Answer = "Abril. - April." },
            new QuizItem { Question = "Maio. - Mei.", Answer = "Maio. - Mei." },
            new QuizItem { Question = "Junho. - Juni.", Answer = "Junho. - Juni." },
            new QuizItem { Question = "Julho. - Juli.", Answer = "Julho. - Juli." },
            new QuizItem { Question = "Agosto. - Agustus.", Answer = "Agosto. - Agustus." },
            new QuizItem { Question = "Setembro. - September.", Answer = "Setembro. - September." },
            new QuizItem { Question = "Outubro. - Oktober.", Answer = "Outubro. - Oktober." },
            new QuizItem { Question = "Novembro. - November.", Answer = "Novembro. - November." },
            new QuizItem { Question = "Dezembro. - Desember.", Answer = "Dezembro. - Desember." }
        };
        Quizzes.Add(7, quiz7);

        // 8. Dias da semana (Todos os idiomas)
        var quiz8 = quiz1.Take(7).Select(q => new QuizItem {
            // A lógica aqui é mais complexa, pois a pergunta original é diferente:
            // "Segunda-feira. - Ingles. - Espanhol. - Alemao. - Italiano. - Frances."
            // E a resposta é:
            // "Segunda-feira. - Monday. - Lunes. - Montag. - Lunedi. - Lundi."
            Question = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + ". - Ingles. - Espanhol. - Alemao. - Italiano. - Frances.",
            Answer = q.Answer
        }).ToList();
        Quizzes.Add(8, quiz8);

        // 9. Meses do ano (Todos os idiomas)
        var quiz9 = quiz1.Skip(7).Select(q => new QuizItem {
            Question = q.Question.Split(new[] { " - " }, StringSplitOptions.None)[0] + ". - Ingles. - Espanhol. - Alemao. - Italiano. - Frances.",
            Answer = q.Answer
        }).ToList();
        Quizzes.Add(9, quiz9);
    }
    
    // --- Lógica do Menu ---
    
    private static int DisplayMenu()
    {
        int option = -1;
        bool isValid = false;

        while (!isValid)
        {
            DisplayTitle("Quiz de Vocabulário Multilíngue");

            // Opções do menu com destaque em Ciano
            SetColor(ConsoleColor.Cyan);
            Console.WriteLine("Escolha um grupo de frases para testar seu conhecimento:");
            ResetColor();
            
            Console.WriteLine(" 1. Todos os idiomas (Dias da semana e meses)");
            Console.WriteLine(" 2. Português - Inglês (Dias e meses)");
            Console.WriteLine(" 3. Português - Espanhol (Dias e meses)");
            Console.WriteLine(" 4. Português - Alemão (Dias e meses)");
            Console.WriteLine(" 5. Português - Italiano (Dias e meses)");
            Console.WriteLine(" 6. Português - Francês (Dias e meses)");
            Console.WriteLine(" 7. Português - Indonésio (Dias e meses)");
            SetColor(ConsoleColor.DarkGray);
            Console.WriteLine(" --------------------------------------------------");
            ResetColor();
            Console.WriteLine(" 8. Dias da semana (Todos os idiomas)");
            Console.WriteLine(" 9. Meses do ano (Todos os idiomas)");
            
            Console.WriteLine();
            SetColor(ConsoleColor.Yellow);
            Console.Write(" >> Digite sua opção (1-9): ");
            ResetColor();

            // Tenta obter e validar a entrada
            string input = Console.ReadLine() ?? string.Empty;
            if (int.TryParse(input, out option) && Quizzes.ContainsKey(option))
            {
                isValid = true;
            }
            else
            {
                SetColor(ConsoleColor.Red);
                Console.WriteLine("\nOpção inválida. Por favor, digite um número entre 1 e 9.");
                ResetColor();
                Thread.Sleep(2000);
                Console.Clear();
            }
        }
        
        // Limpa a tela antes de iniciar o quiz
        Console.Clear();
        return option;
    }
    
    // --- Lógica do Quiz ---
    
    private static void RunQuiz(List<QuizItem> quizData)
    {
        int totalQuestions = quizData.Count;
        int correctCount = 0;

        for (int i = 0; i < totalQuestions; i++)
        {
            QuizItem currentItem = quizData[i];
            int attemptsLeft = MaxAttempts;
            bool isCorrect = false;

            while (!isCorrect)
            {
                Console.Clear();
                DisplayTitle($"Questão {i + 1} de {totalQuestions}");

                SetColor(ConsoleColor.Cyan);
                Console.WriteLine("==================================================");
                Console.WriteLine($" TEMA: {currentItem.Question.Split(new[] { " - " }, StringSplitOptions.None)[0].TrimEnd('.')}");
                Console.WriteLine("==================================================");
                ResetColor();

                Console.WriteLine("\nPor favor, digite a frase completa na ordem exata para acertar:");
                
                // Exemplo de como a resposta deve ser formatada (apenas o Português e o 1º idioma extra)
                SetColor(ConsoleColor.DarkGray);
                Console.WriteLine($" Exemplo de sintaxe: [Português] - [Idioma 1] - [Idioma 2]...");
                ResetColor();

                // Exibe a pergunta (a chave para a memorização/resposta)
                Console.WriteLine($"\n  >> {currentItem.Question}");
                
                SetColor(ConsoleColor.Yellow);
                Console.Write("\n Sua Resposta: ");
                ResetColor();
                
                string userInput = Console.ReadLine()?.Trim() ?? string.Empty;

                if (string.Equals(userInput, currentItem.Answer, StringComparison.OrdinalIgnoreCase))
                {
                    isCorrect = true;
                    correctCount++;
                    SetColor(ConsoleColor.Green);
                    Console.WriteLine("\n✅ Parabéns! Você acertou!");
                    ResetColor();
                    Thread.Sleep(2000);
                }
                else
                {
                    attemptsLeft--;
                    if (attemptsLeft > 0)
                    {
                        SetColor(ConsoleColor.Red);
                        Console.WriteLine("\n❌ Você errou, tente novamente!");
                        SetColor(ConsoleColor.Yellow);
                        Console.WriteLine($"Tentativas restantes: {attemptsLeft}");
                        ResetColor();
                        Thread.Sleep(2500);
                    }
                    else
                    {
                        SetColor(ConsoleColor.Red);
                        Console.WriteLine("\n❌ Você errou e esgotou todas as tentativas!");
                        Console.WriteLine($"A resposta correta era: {currentItem.Answer}");
                        Console.WriteLine("\nPrograma encerrado.");
                        ResetColor();
                        Thread.Sleep(5000);
                        Environment.Exit(0);
                    }
                }
            }
        }

        // Fim do quiz
        Console.Clear();
        DisplayTitle("Resultado Final");
        SetColor(ConsoleColor.Green);
        Console.WriteLine($"🎉 Parabéns, você acertou {correctCount} de {totalQuestions} perguntas corretamente!");
        ResetColor();
        Console.WriteLine("\nPressione qualquer tecla para sair...");
        Console.ReadKey();
    }

    // --- Ponto de Entrada Principal ---
    
    public static void Main()
    {
        // Define o fundo padrão como preto no início
        Console.BackgroundColor = ConsoleColor.Black;
        Console.Clear();
        ResetColor(); // Inicializa cores para o menu

        // 1. Carrega todos os dados do quiz
        InitializeQuizzes();

        // 2. Exibe o menu e obtém a escolha do usuário
        int selectedOption = DisplayMenu();

        // 3. Executa o quiz selecionado
        if (Quizzes.TryGetValue(selectedOption, out var selectedQuiz))
        {
            RunQuiz(selectedQuiz);
        }
        else
        {
            // Este bloco só deve ser atingido se houver um erro lógico no menu
            SetColor(ConsoleColor.Red);
            Console.WriteLine("Erro interno: Grupo de quiz não encontrado.");
            ResetColor();
        }
    }
}
