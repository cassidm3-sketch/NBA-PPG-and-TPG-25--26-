# Matt Cassidy Statistics Final 
# NBA-PPG-and-TPG-25--26-
In this project, I recorded the average points per game turnovers per game from all 30 NBA teams from the 2025 to 2026 NBA season.
library(readr)
data <- read_csv("nba_data - Sheet1.csv")

# Operationalization Process:
My operationalization process was taking two variables, points per game and turnovers per game, and turning them into numbers that I could actually measure and understand. I used points per game to measure scoring and turnovers per game to measure how often teams lose possession of the ball. I collected this information for all 30 NBA teams during the 2025–2026 season. This allowed me to compare the two variables and see if there was a relationship between them.


# descriptive statistics
mean(data$points_per_game)
sd(data$points_per_game)
min(data$points_per_game)
max(data$points_per_game) 
mean(data$turnovers_per_game)
sd(data$turnovers_per_game)
min(data$turnovers_per_game)
max(data$turnovers_per_game)

# linear regression test
lm <- lm(points_per_game ~ turnovers_per_game, data = data)
summary(lm)

# scatter plot
plot(data$turnovers_per_game, data$points_per_game,
     xlab = "Turnovers per Game", ylab = "Points per Game")

# add x line and y line for means
meanx <- mean(data$turnovers_per_game)
meany <- mean(data$points_per_game)

abline(v = meanx, col = "black")
abline(h = meany, col = "black")
