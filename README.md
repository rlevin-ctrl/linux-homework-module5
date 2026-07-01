# 🧩 Homework Module 5 — Мережева діагностика, SSH та передача файлів

**Автор:** Robert  
**Дата виконання:** 2026‑07‑02  

---

## 🔹 Завдання 1. Мережева діагностика (2 бали)

### 📘 Виконані команди

```bash
ip a
ping 8.8.8.8
ss -tulpn
```

### 💬 Коментар

- IP‑адреса локального інтерфейсу: `192.168.1.14`
- Доступ до інтернету: є, пакети успішно доходять до `8.8.8.8` (DNS Google) [web:23][web:26]
- Сервіс, що слухає порт: `sshd` (порт 22) [web:22]

### 📸 Скріншоти

1. Вивід команди `ip a`  
   <img width="802" height="532" alt="Screenshot 2026-07-01 232712" src="https://github.com/user-attachments/assets/6cfae0f2-d511-42cc-bf63-d01d5c1ae944" />
2. Вивід команди `ping 8.8.8.8`  
   <img width="560" height="136" alt="Screenshot 2026-07-01 232736" src="https://github.com/user-attachments/assets/f660b304-703c-49c9-a9be-c36472bba7c9" />
3. Вивід команди `ss -tulpn`  
   <img width="808" height="414" alt="Screenshot 2026-07-01 233341" src="https://github.com/user-attachments/assets/7728ae95-fecd-4354-8a36-67e16b7cf587" />

---

## 🔹 Завдання 2. SSH‑доступ з ключами та config

### 📘 Виконані команди

```bash
ssh-keygen -t ed25519
ssh-copy-id robert@192.168.1.14
nano ~/.ssh/config
```

### Вміст `~/.ssh/config`

```sshconfig
Host myserver
    HostName 192.168.1.14
    User robert
    IdentityFile ~/.ssh/id_ed25519
```

### Підключення

```bash
ssh myserver
```

### 💬 Коментар

- Ім’я `Host` у config: `myserver`
- Підключення без пароля: працює, ключ успішно використовується для автентифікації 

### 📸 Скріншоти

1. Генерація ключа `ssh-keygen`  
   <img width="808" height="487" alt="Screenshot 2026-07-01 233430" src="https://github.com/user-attachments/assets/671bbfbc-ceba-4472-ac25-fd2c06656e1c" />
2. Копіювання ключа `ssh-copy-id robert@192.168.1.14`  
   <img width="821" height="431" alt="Screenshot 2026-07-01 234805" src="https://github.com/user-attachments/assets/4c4624ff-1cf8-4c51-a8c0-820cbf37ec76" />
3. Підключення через SSH без пароля  
   <img width="812" height="406" alt="Screenshot 2026-07-01 234842" src="https://github.com/user-attachments/assets/0c46a578-fcef-4936-8909-4458423328b5" />

---

## 🔹 Завдання 3. Копіювання файлів між машинами

### 📘 Виконані команди

```bash
echo "test" > test.txt
scp test.txt robert@192.168.1.14:/home/robert/

ssh robert@192.168.1.14 "mkdir -p ~/sync_folder"

mkdir ~/local_folder
echo "example file" > ~/local_folder/example.txt

rsync -av ~/local_folder/ robert@192.168.1.14:~/sync_folder/

sftp robert@192.168.1.14
ls sync_folder
```

### 💬 Коментар

- Файл `example.txt` успішно передано на сервер. [web:31]
- Шлях до файлів на сервері: `/home/robert/sync_folder/`
- Команда для перевірки: `ls sync_folder` у SFTP показала наявність файлу.
- Завдання виконано успішно ✅

### 📸 Скріншоти

1. Створення файлу `test.txt`  
   <img width="801" height="111" alt="Screenshot 2026-07-01 235234" src="https://github.com/user-attachments/assets/a3a8a778-b3ba-417d-b46d-67ddd98d1bac" />
2. Копіювання файлу через `scp`  
   <img width="818" height="67" alt="image" src="https://github.com/user-attachments/assets/e20bd0c8-a6ab-43e6-a432-8a3771662dac" />
3. Створення папки `sync_folder`  
   <img width="820" height="111" alt="image" src="https://github.com/user-attachments/assets/3df894a0-b70c-4ba2-8a76-e223473d6be2" />
4. Синхронізація через `rsync`  
   <img width="807" height="177" alt="image" src="https://github.com/user-attachments/assets/6f7803d7-9377-46f5-bd57-5d7d7566e6dc" />
5. Перевірка через `sftp` — файл `example.txt` видно  
   <img width="556" height="118" alt="image" src="https://github.com/user-attachments/assets/99c5f03b-9dfa-47d2-9655-fd0107771d02" />
