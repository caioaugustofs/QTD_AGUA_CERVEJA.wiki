
## Requisitos
Antes de instalar, certifique-se de ter o Python 3.x instalado no seu ambiente. Você pode verificar a versão do Python com o seguinte comando:

```sn
python --version
```
## Passos para Instalação

1. Clone o repositório:

Se ainda não tiver o repositório em seu computador, clone-o com o comando abaixo:

```sn
git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
cd NOME_DO_REPOSITORIO
```

2. Instale as dependências:
 Crie um ambiente virtual e instale-as:

```sn
python -m venv venv
source venv/bin/activate  # No Windows, use venv\Scripts\activate
pip install -r requirements.txt

```

3. Rodar o programa: Para rodar o programa, basta executar o arquivo main.py:
```sn
python main.py
```

4. Exemplo de Execução: O programa solicitará informações sobre a produção de cerveja (como quantidade de cerveja final, razão água/malte, etc.), e então exibirá os cálculos realizados.

