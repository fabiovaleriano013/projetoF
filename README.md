# 📢 Col@bore! — Sistema de Feedback do Câmpus

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.0-092E20?logo=django&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-AJAX-F7DF1E?logo=javascript&logoColor=black)

Aplicação web em Django para que alunos e servidores relatem problemas de infraestrutura no câmpus — elétrica, predial, ensino etc. — e a equipe responsável acompanhe e responda cada relato.

Projeto acadêmico desenvolvido em equipe no IFSULDEMINAS (2024).

## ✨ Funcionalidades

- Formulário de relato com **área**, **local**, descrição e foto do problema
- **Detecção de relatos repetidos**: ao escolher área e local, o sistema mostra problemas já relatados ali e permite apenas somar mais uma ocorrência, evitando duplicatas
- Painel administrativo com todos os relatos, filtro por área e atualização de **status** (Não Respondida, Em Andamento, Resolvido…)
- Comentários com texto e imagem em cada relato
- Interface dinâmica com requisições AJAX (sem recarregar a página)
- Áreas, locais e perguntas do formulário configuráveis pelo Django Admin

## 🚀 Como executar

```bash
git clone https://github.com/fabiovaleriano013/projetoF.git
cd projetoF

python -m venv venv
# Windows: venv\Scripts\activate  |  Linux/macOS: source venv/bin/activate
pip install -r requirements.txt

python manage.py migrate
python manage.py loaddata dados_iniciais   # áreas, locais, status e perguntas de exemplo
python manage.py createsuperuser
python manage.py runserver
```

Acesse `http://127.0.0.1:8000`, faça login e envie um relato.

### Variáveis de ambiente

Em desenvolvimento o projeto funciona sem configuração. Para produção, defina (veja `.env.example`):

| Variável | Descrição |
|---|---|
| `DJANGO_SECRET_KEY` | Chave secreta do Django |
| `DJANGO_DEBUG` | `True` ou `False` |
| `DJANGO_ALLOWED_HOSTS` | Hosts permitidos, separados por vírgula |

## 🗂 Estrutura

```
projetoF/
├── app/                  # Configurações do projeto Django
└── feedback/             # App principal
    ├── models.py         # Questionário, Questão, Área, Local, Status, Feedback, Comentário
    ├── views.py          # Páginas e endpoints AJAX
    ├── fixtures/         # Dados iniciais
    ├── templates/
    └── static/
```

## 👥 Equipe

- **Eliandro Souza Júnior** — [@Eriondoro](https://github.com/Eriondoro)
- **Fábio Valeriano** — [@fabiovaleriano013](https://github.com/fabiovaleriano013)
