pipeline {
    agent any
    
    stages {
        stage('Шаг 1 - Триггер') {
            steps {
                echo "Сработал триггер на commit"
            }
        }
        
        stage('Шаг 2 - Тесты') {
            steps {
                echo "Запускаем тесты..."
                echo "Все тесты пройдены!"
            }
        }
        
        stage('Шаг 3 - Сборка') {
            steps {
                echo "Собираем Docker образ..."
                echo "Образ успешно собран!"
            }
        }
        
        stage('Шаг 4 - Деплой') {
            steps {
                echo "Деплоим на стенд..."
                echo "Деплой завершен успешно!"
            }
        }
    }
}
