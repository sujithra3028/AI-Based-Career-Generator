
#include <stdio.h>
#include <string.h>

#define CAREERS 5
#define QUESTIONS 8
#define TOP 3

// Structure for career details
struct Career
{
    char name[50];
    char roadmap[300];
    int score;
    float percentage;
};

// Career questionnaire
char questions[QUESTIONS][150] =
{
    "Which subject interests you most?",
    "What do you enjoy doing?",
    "Which activity do you prefer?",
    "What is your strength?",
    "Which project interests you?",
    "Which technology interests you?",
    "What would you like to learn?",
    "What is your career goal?"
};

// Options for each question
char options[QUESTIONS][5][100] =
{
    {"Artificial Intelligence", "Working with Data",
     "Data Analysis", "Programming", "Cyber Security"},

    {"Building intelligent systems", "Finding patterns",
     "Preparing reports", "Developing apps", "Protecting systems"},

    {"Machine Learning", "Statistics", "Data Visualization",
     "Programming", "Network Monitoring"},

    {"Logical Thinking", "Problem Solving",
     "Data Interpretation", "Coding", "Security Awareness"},

    {"AI Chatbot", "Data Prediction", "Dashboard",
     "Mobile Application", "Security Tool"},

    {"AI Tools", "Python Data Libraries", "Excel",
     "C and C++", "Networking"},

    {"Deep Learning", "Statistics", "SQL",
     "Software Development", "Ethical Security"},

    {"Build AI Systems", "Predict Trends",
     "Analyse Business Data", "Create Applications",
     "Protect Digital Information"}
};

// Each answer maps to a career index
int careerMap[QUESTIONS][5] =
{
    {0, 1, 2, 3, 4},
    {0, 1, 2, 3, 4},
    {0, 1, 2, 3, 4},
    {0, 1, 2, 3, 4},
    {0, 1, 2, 3, 4},
    {0, 1, 2, 3, 4},
    {0, 1, 2, 3, 4},
    {0, 1, 2, 3, 4}
};

// Display questionnaire
void questionnaire(struct Career c[])
{
    int choice;

    printf("\n===== CAREER QUESTIONNAIRE =====\n");

    for(int i = 0; i < QUESTIONS; i++)
    {
        printf("\nQ%d. %s\n", i + 1, questions[i]);

        for(int j = 0; j < 5; j++)
        {
            printf("%d. %s\n", j + 1, options[i][j]);
        }

        do
        {
            printf("Enter your choice (1-5): ");
            if(scanf("%d", &choice) != 1)
            {
                printf("Invalid input! Enter a number.\n");

                int ch;
                while((ch = getchar()) != '\n' && ch != EOF);

                choice = 0;
                continue;
            }

            if(choice < 1 || choice > 5)
            {
                printf("Please enter a number from 1 to 5.\n");
            }

        } while(choice < 1 || choice > 5);

        // Add score to selected career
        c[careerMap[i][choice - 1]].score++;
    }
}

// Calculate suitability percentage
void calculatePercentage(struct Career c[])
{
    for(int i = 0; i < CAREERS; i++)
    {
        c[i].percentage =
        (c[i].score * 100.0) / QUESTIONS;
    }
}

// Sort careers by score
void sortCareers(struct Career c[])
{
    struct Career temp;

    for(int i = 0; i < CAREERS - 1; i++)
    {
        for(int j = 0; j < CAREERS - i - 1; j++)
        {
            if(c[j].score < c[j + 1].score)
            {
                temp = c[j];
                c[j] = c[j + 1];
                c[j + 1] = temp;
            }
        }
    }
}

// Display recommendations and roadmap
void displayResults(struct Career c[])
{
    printf("\n====================================\n");
    printf("       CAREER RECOMMENDATIONS\n");
    printf("====================================\n");

    for(int i = 0; i < TOP; i++)
    {
        printf("\n%d. %s\n", i + 1, c[i].name);

        printf("Suitability: %.2f%%\n",
               c[i].percentage);

        printf("Skill Development Roadmap:\n");
        printf("%s\n", c[i].roadmap);
    }
}

int main()
{
    char student[50];

    struct Career careers[CAREERS] =
    {
        {
            "AI Engineer",
            "C Basics -> Python -> Mathematics -> "
            "Machine Learning -> Deep Learning -> AI Projects",
            0, 0
        },

        {
            "Data Scientist",
            "Python -> Statistics -> Mathematics -> "
            "Data Analysis -> Machine Learning -> Projects",
            0, 0
        },

        {
            "Data Analyst",
            "Excel -> SQL -> Statistics -> "
            "Power BI -> Data Visualization -> Projects",
            0, 0
        },

        {
            "Software Developer",
            "C Programming -> C++ -> Data Structures -> "
            "Algorithms -> Software Development -> Projects",
            0, 0
        },

        {
            "Cybersecurity Analyst",
            "Computer Basics -> Networking -> Linux -> "
            "Cybersecurity Fundamentals -> Ethical Security",
            0, 0
        }
    };

    printf("====================================\n");
    printf(" AI-BASED CAREER RECOMMENDATION SYSTEM\n");
    printf("====================================\n");

    printf("\nEnter your name: ");
    fgets(student, sizeof(student), stdin);

    student[strcspn(student, "\n")] = '\0';

    printf("\nWelcome, %s!\n", student);

    printf("\nAnswer the following questions "
           "to find suitable careers.\n");

    questionnaire(careers);

    calculatePercentage(careers);

    sortCareers(careers);

    printf("\nStudent Name: %s\n", student);

    displayResults(careers);

    printf("\nThank you for using our system!\n");

    return 0;
}
