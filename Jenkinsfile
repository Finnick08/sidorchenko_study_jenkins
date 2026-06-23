pipeline {
    agent any

    stages {
        stage('Disk Usage State') {
            steps {
                echo '=== ТЕКУЩЕЕ СОСТОЯНИЕ ЖЕСТКИХ ДИСКОВ ==='
                // Выводит размеры разделов, использованное и доступное место в читаемом виде (-h)
                sh 'df -h'
            }
        }
        stage('Top Memory Process') {
            steps {
                echo '=== ПРОЦЕСС, ЗАНИМАЮЩИЙ НАИБОЛЬШИЙ ОБЪЕМ ПАМЯТИ ==='
                // Сортирует процессы по использованию памяти и выводит топ-1 (вместе с шапкой — head -n 2)
                sh 'ps -eo comm,%mem --sort=-%mem | head -n 2'
            }
        }
    }
}
