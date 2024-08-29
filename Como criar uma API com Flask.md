# Primeiros passos
## Criando um ambiente virtual (venv)
Um ambiente virtual permite que você tenha um espaço separado para as bibliotecas e pacotes do seu projeto, evitando conflitos entre diferentes projetos que possam exigir versões diferentes das mesmas bibliotecas.

Para criar um venv, navegue até o diretório do seu projeto e execute o seguinte comando no terminal:
```bash
python -m venv .venv
```

Para ativar o   ambiente virtual será necessário executar os seguintes comandos no terminal

No windows: 
```bash
.venv\Scripts\activate
```

No linux:
```bash
source nome_do_ambiente/bin/activate
```

Para desativar o venv, quando terminar de trabalhar, use o seguinte comando:
```bash
deactivate
```

## Arquivo requirements.txt
Ao usar um venv, você pode criar um arquivo requirements.txt que lista todas as dependências do seu projeto. Isso facilita a instalação dessas dependências em outra máquina ou ambiente.

Se você precisar instalar todas as dependências listadas no requirements.txt, faça isso com:

```bash
pip install -r requirements.txt
```


# Referências
[Build your first REST API with Flask and PostgreSQL](https:/www.youtube.com/watch?v=DlNIXC9SaF4)