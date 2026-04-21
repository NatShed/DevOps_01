Создала ВМ, проверила связь с внешним миром
<img width="974" height="353" alt="image" src="https://github.com/user-attachments/assets/bf9e20a6-4a49-42e5-9684-caa514f62f70" />
Проброс порта через NAT
<img width="974" height="668" alt="image" src="https://github.com/user-attachments/assets/677d7fab-6c1c-4f27-b03f-c997879a2967" />
Подняли ssh
<img width="974" height="160" alt="image" src="https://github.com/user-attachments/assets/e94ec6da-edd7-4012-8bef-c8d0ed849e58" />
<img width="974" height="831" alt="image" src="https://github.com/user-attachments/assets/0f5570c3-6c8d-48e0-8798-c45dcb140de0" />
Сгенерировали ключ
Потом у меня были проблемы с тем, что я не могла подключиться по ssh по ключу (он игнорировался и я входила просто как раньше), пришлось изменить в конфигурации ssh:
PasswordAuthentication no
PubkeyAuthentication yes
И перезагрузить.


<img width="974" height="608" alt="image" src="https://github.com/user-attachments/assets/e351b4f9-f7e2-466f-9f96-a64d6abf0ece" />


Также настроила подключение к sudo без пароля

<img width="603" height="144" alt="image" src="https://github.com/user-attachments/assets/6c9b2827-945c-4789-8ba1-009d18cb9bbb" />
<img width="603" height="144" alt="image" src="https://github.com/user-attachments/assets/3abdf9ef-1f22-47c5-a215-0eac85cc388d" />


и установила remote-ssh VS code
<img width="974" height="141" alt="image" src="https://github.com/user-attachments/assets/07a1cbac-32b1-45fd-9f6e-b58f59c4a713" />



