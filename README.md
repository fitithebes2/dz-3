# dz-3
from datetime import datetime

class Task:
    def __init__(self, title, description, deadline):
        self.title = title
        self.description = description
        self.deadline = deadline  # у форматі "YYYY-MM-DD"
        self.completed = False

    def mark_completed(self):
        self.completed = True

    def __str__(self):
        status = "✓ виконано" if self.completed else "✗ не виконано"
        return f"Назва: {self.title}\nОпис: {self.description}\nДедлайн: {self.deadline}\nСтатус: {status}\n"


class TaskManager:
    def __init__(self):
        self.tasks = []

    def add_task(self, task):
        self.tasks.append(task)

    def remove_task(self, title):
        self.tasks = [task for task in self.tasks if task.title != title]

    def mark_task_completed(self, title):
        for task in self.tasks:
            if task.title == title:
                task.mark_completed()

    def show_tasks(self):
        if not self.tasks:
            print("Список завдань порожній.")
        else:
            for task in self.tasks:
                print(task)


# Приклад використання
if __name__ == "__main__":
    manager = TaskManager()

    task1 = Task("Написати звіт", "Звіт по лабораторній роботі", "2025-12-01")
    task2 = Task("Підготувати презентацію", "Для виступу на конференції", "2025-12-05")

    manager.add_task(task1)
    manager.add_task(task2)

    manager.mark_task_completed("Написати звіт")
    manager.remove_task("Підготувати презентацію")

    manager.show_tasks()
