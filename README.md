**Overview**
- **Projeto:** Conversor de Texto para Áudio em Python.
- **Descrição:** Script simples que usa a biblioteca `gTTS` (Google Text-to-Speech) para converter texto digitado em um arquivo MP3.

**Requisitos**
- **Python:** 3.8+ (no seu sistema foi testado com Python 3.14).
- **Dependências:** `gtts`, `requests` (o `gtts` instala `requests` automaticamente).

**Instalação**
- Recomenda-se instalar com o Python que você usa para rodar o script. Para garantir, use:

```powershell
python -m pip install --upgrade gtts
```

- Se você tiver mais de um Python instalado, especifique o executável:

```powershell
"C:\Users\Aluno Manha\AppData\Local\Programs\Python\Python314\python.exe" -m pip install --upgrade gtts
```

**Como Usar**
- Executar o script de forma interativa (padrão):

```powershell
python "c:\Users\Aluno Manha\Downloads\DeivisonSM\conversor-de-texto-para-audio\conversor.py"
```

- Para executar sem ficar aguardando `input()` (envia texto pelo stdin):

```powershell
echo "Olá, isso é um teste" | python "c:\Users\Aluno Manha\Downloads\DeivisonSM\conversor-de-texto-para-audio\conversor.py"
```

- O arquivo de saída padrão é `saida_audio_digitado.mp3` e é salvo no diretório de trabalho atual (a pasta onde você executa o script). No seu caso, rodando do diretório do projeto, o caminho será:

```
C:\Users\Aluno Manha\Downloads\DeivisonSM\conversor-de-texto-para-audio\saida_audio_digitado.mp3
```

- Para abrir o arquivo com o reprodutor padrão do Windows:

```powershell
start .\saida_audio_digitado.mp3
```

**Alterar local/nome do arquivo**
- Editar o valor da variável `NOME_ARQUIVO_MP3` em `conversor.py` para um caminho absoluto. Exemplo:

```python
NOME_ARQUIVO_MP3 = r"C:\Users\Aluno Manha\Desktop\meu_audio.mp3"
```

- Para evitar sobrescrita, você pode adicionar timestamp no nome do arquivo (exemplo já comentado no README do projeto):

```python
from datetime import datetime
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
NOME_ARQUIVO_MP3 = f"saida_audio_{timestamp}.mp3"
```

**Solução de Problemas (FAQ)**
- Erro `ModuleNotFoundError: No module named 'gtts'`:
  - Significa que o Python que executou o script não tem o pacote instalado. Verifique qual executável `python` você está usando:

```powershell
python --version
python -c "import sys; print(sys.executable)"
```
  - Instale o `gtts` com o mesmo executável que você usará para rodar o script:

```powershell
"C:\caminho\para\python.exe" -m pip install --upgrade --force-reinstall gtts
```

- Problema de conexão/timeout:
  - O `gTTS` usa a internet (API do Google Translate). Verifique sua conexão:

```powershell
python -c "import requests; print(requests.get('https://www.google.com').status_code)"
```

- Ver o traceback completo (o script já foi modificado para imprimir o traceback em caso de erro):
  - Rode normalmente e, se houver erro, redirecione stderr para um arquivo e abra-o:

```powershell
python "c:\Users\Aluno Manha\Downloads\DeivisonSM\conversor-de-texto-para-audio\conversor.py" 2> erro.txt
notepad erro.txt
```

**Dicas**
- Para garantir que `pip` instale no Python correto, prefira sempre `python -m pip install ...` usando o mesmo `python` com que você roda o script.
- Se você usa ambientes virtuais (`venv`), ative o `venv` antes de instalar e rodar.

**Arquivo Principal**
- `conversor.py` — script que realiza a conversão.

**Contato / Autor**
- Projeto simples para aprendizado. Se precisar, peça para eu ajustar o `README` (ex.: traduzir se desejar outro idioma, incluir exemplos extras, ou salvar em outro local por padrão).