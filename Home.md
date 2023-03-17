Welcome to the drone_swarm_model wiki!


### Установка/настройка Docker
- https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-ru
- Рекомендуется настроить запуск без sudo 

### Документация ROS
- Общая - https://wiki.ros.org/
- ROSPy - https://wiki.ros.org/rospy (noetic)


## autotest
### Pipeline
![image](https://user-images.githubusercontent.com/21632402/220171714-c3ccb6c5-3719-42df-bfcd-1f9abf590b9e.png)

### XQueue-client
- https://github.com/openedx/xqueue-watcher
- Формат данных от XQueue (тело ответа на GET-запрос `/xqueue/get_submission`)
```
{
    'return_code': integer,        // 0 - ok, 1 - not ok (empty queue, for example)
    'content': {
        'xqueue_header': {               // xqueue_header - JSON-строка, для обработки решения не требуется, нужен XQueue (при отправке результата проверки - просто дублируется)
            "lms_callback_url": string,
            "lms_key": string,
            "queue_name": string,
        },
        'xqueue_body': {                 // xqueue_body - JSON-строка
            'student_response': string,  //   - student_response - в используемом XQueue пустое
            'grader_payload': {          //   - grader_payload - JSON-строка, содержит конфигурацию задачи
                'task_id': string        //     - task_id - пока единственный необходимый параметр из grader_payload
            }
        },
        'xqueue_files': {                // xqueue_files - словарь с файлами решения 'filename': 'file_content'
            'solution': string           // количество файлов, которое будет использоваться в решении - 1, название файла фиксированное - 'solution'
        }
    }
}
```
- Что нужно отправить в качестве ответа - формат для ответа XQueue (POST запрос на `/xqueue/put_result`)
```
xqueue_body = {
    'score': integer,        // оценка, результат проверки [0,1]
    'msg': string            // фидбек проверки (сообщения об ошибках / логи)
}
```

## measurement
### State of art
![image](https://user-images.githubusercontent.com/21632402/220174028-9978ca34-0617-470b-b08d-352a41307dd2.png)

### Pipeline
![image](https://user-images.githubusercontent.com/21632402/220173055-1886cfb8-9755-4247-a788-b7388ecaa6d7.png)
