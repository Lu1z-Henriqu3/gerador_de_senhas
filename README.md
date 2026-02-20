# 🔐 Password Generator

A simple and lightweight password generator built with Python. The program generates a random, secure password based on the length specified by the user.

## 💻 How It Works

The program prompts the user to enter the desired password length, then randomly combines characters from a pool that includes:

- Lowercase letters (`a-z`)
- Uppercase letters (`A-Z`)
- Numbers (`0-9`)
- Special characters (`!@#$%^&*()`)

## 🚀 How to Run

Make sure you have **Python 3** installed on your machine.

1. Clone the repository:
```bash
git clone https://github.com/Lu1z-Henriqu3/gerador_de_senhas.git
```

2. Navigate to the project folder:
```bash
cd gerador_de_senhas
```

3. Run the script:
```bash
python main.py
```

4. Enter the desired password length when prompted:
```
Enter the desired password length: 12
Generated Password: aB3#kL9!mZ2@
```

## 🛠️ Technologies Used

- Python 3
- `random` module (standard library — no external dependencies)

## 📁 Project Structure

```
gerador_de_senhas/
│
└── main.py   # Main script
```

## 📌 Notes

- No external libraries required — runs with pure Python
- The longer the password, the more secure it will be
- Recommended minimum length: **12 characters**