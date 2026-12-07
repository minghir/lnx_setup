# SUPABASE
Pentru a instala docker vezi pasii de la readme.md, altfel, daca se instalza pe aceeasi masin cu gitlab: 
1. se descarca kit-ul supabase de pe github.com:
```bash
cd ~
git clone https://github.com/supabase/supabase.git
cd supabase/docker
```
2. se creeaza / editeaza fisierul de configurare .env:
```bash
cp .env.example .env
```
3. se pornesc serviicile:
```bash
docker compose up -d
```
4. se verifica cu
```bash
docker ps
```
Interfata web supabase se acceseaza la: http://localhost:8000

user: supabase
pass: this_password_is_insecure_and_should_be_updated


