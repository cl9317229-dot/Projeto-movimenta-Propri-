# Movimenta Própria

Aplicação web Flask para atividades esportivas comunitárias, inscrições e reservas.

## Estrutura

- `app.py`: aplicação Flask e rotas.
- `requirements.txt`: dependências.
- `templates/`: páginas HTML.
- `static/`: CSS e JavaScript.
- `movimenta.db`: banco SQLite criado automaticamente na primeira execução.

## Executar no Windows / VS Code

1. Extraia a pasta `Movimenta_Propria`.
2. Abra essa pasta no VS Code (`Arquivo > Abrir Pasta`).
3. Abra o terminal integrado e execute:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   python app.py
   ```

4. Acesse http://127.0.0.1:5000

Se o PowerShell bloquear a ativação do ambiente virtual, feche essa etapa e execute diretamente:

```powershell
python -m pip install -r requirements.txt
python app.py
```

## Primeiro acesso administrativo

Se o banco ainda não tiver a conta administrativa, o sistema cria:

- E-mail: `admin@movimenta.local`
- Senha inicial: `Admin@123`

Altere a senha após o primeiro acesso. Se já existir um banco de dados anterior, a senha e os usuários existentes são preservados.

## Publicar no Render

Crie um serviço **Web Service** conectado ao repositório GitHub que contenha o conteúdo desta pasta na raiz.

- Runtime / Language: Python 3
- Build Command: `pip install -r requirements.txt`
- Start Command: `gunicorn app:app`
- Root Directory: deixe vazio se `app.py` estiver na raiz do repositório.

Configure no painel do Render uma variável `SECRET_KEY` com um valor longo e aleatório. Para recuperação de senha por e-mail, configure também `MAIL_USERNAME`, `MAIL_APP_PASSWORD`, `MAIL_DEFAULT_SENDER` e `APP_BASE_URL` com os valores reais. Use uma senha de app do Google, nunca a senha normal da conta.

**Atenção ao banco de dados:** o SQLite local não é automaticamente transferido para o Render. Em serviços sem disco persistente, os dados locais podem ser perdidos em reinicializações ou novos deploys. Para manter dados de produção, configure um disco persistente ou migre para um banco PostgreSQL antes de usar com usuários reais.

## Observações

- O arquivo `movimenta.db` não está incluído: ele é criado automaticamente ao iniciar o aplicativo.
- O servidor de desenvolvimento do Flask é adequado para testes locais; no Render, use o comando Gunicorn acima.
- Não publique senhas, tokens ou credenciais no GitHub.
