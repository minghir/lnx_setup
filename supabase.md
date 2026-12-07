# SUPABASE

Pentru instalarea Docker, vezi pașii din `README.md`. Dacă Supabase se instalează pe aceeași mașină cu GitLab:

1. Se descarcă kit-ul Supabase de pe GitHub:

```bash
cd ~
git clone https://github.com/supabase/supabase.git
cd supabase/docker
```

2. Se creează sau se editează fișierul de configurare `.env`:

```bash
cp .env.example .env
```

3. Se pornesc serviciile:

```bash
docker compose up -d
```

4. Se verifică containerele:

```bash
docker ps
```

Interfața web Supabase poate fi accesată la:

http://localhost:8000

Autentificare implicită:

```text
User: supabase
Password: this_password_is_insecure_and_should_be_updated
```

> Recomandare: modificați parola implicită înainte de utilizarea în producție.
