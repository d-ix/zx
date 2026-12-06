import secrets
import string

def generate_password(length=16, use_symbols=True):
    """Генерирует криптографически стойкий пароль."""
    alphabet = string.ascii_letters + string.digits
    if use_symbols:
        alphabet += "!@#$%^&*()-_=+[]{};:,.<>?"

    # Гарантируем, что в пароле будет хотя бы по одному символу каждого типа
    while True:
        password = ''.join(secrets.choice(alphabet) for _ in range(length))
        if (any(c.islower() for c in password)
                and any(c.isupper() for c in password)
                and any(c.isdigit() for c in password)
                and (not use_symbols or any(c in "!@#$%^&*()-_=+[]{};:,.<>?" for c in password))):
            return password

if __name__ == "__main__":
    print("Ваш пароль:", generate_password())
