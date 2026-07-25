# skills-and-go

Curso AI Data Strategy, Alura e FIAP

Para criar um ambiente virtual em seu projeto Python no Windows, siga os passos abaixo:

1. **Abra o Prompt de Comando (cmd)**
  Você pode pesquisar por "cmd" no menu Iniciar do Windows.
2. **Navegue até a pasta do seu projeto**
  Use o comando `cd` para entrar na pasta desejada. Exemplo:
3. **Crie o ambiente virtual**
  Execute o comando abaixo para criar um novo ambiente virtual chamado `venv`:
   Isso irá criar uma pasta chamada `venv` dentro do seu projeto.
4. **Ative o ambiente virtual**
  No Windows, ative com o seguinte comando:
   Após ativar, você verá o nome do ambiente no início da linha no terminal.
5. **Instale as dependências necessárias**
  Com o ambiente virtual ativado, você pode instalar pacotes usando o `pip`:
6. **Desative o ambiente virtual quando acabar**
  Para sair do ambiente virtual, basta digitar:

**Resumo dos comandos para Windows:**

```
cd caminho\para\sua\pasta\do\projeto
python -m venv venv
venv\Scripts\activate.bat -> CMD
.\venv\Scripts\Activate.ps1 ou venv\Scripts\activate -> via PowerShell
pip install -r requirements.txt

deactivate
```

Esses passos garantem que todas as bibliotecas fiquem isoladas dentro do seu projeto, evitando conflitos entre dependências de diferentes projetos Python.

Dica: Caso esteja dando erro via Powershell, antes de executar o comando acima, libere seu usuário através desse comando:

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```



## 🧭 Sequência de comandos Git para subir um repositório

1. **Inicializar o repositório**
  ```bash
   git init
  ```
   Cria um novo repositório Git na pasta atual.
2. **Verificar o status dos arquivos**
  ```bash
   git status
  ```
   Mostra quais arquivos foram modificados, adicionados ou ainda não estão sendo rastreados.
3. **Adicionar arquivos ao controle de versão**
  ```bash
   git add .
  ```
   Adiciona todos os arquivos modificados para serem incluídos no próximo commit.
   Adiciona apenas um arquivo específico.
4. **Criar o primeiro commit**
  ```bash
   git commit -m "mensagem do commit"
  ```
   Registra as alterações adicionadas com uma mensagem descritiva.
5. **Adicionar o repositório remoto**
  ```bash
   git remote add origin https://github.com/usuario/repositorio.git
  ```
   Conecta seu repositório local ao repositório remoto no GitHub (ou outro serviço).
6. **Verificar o remoto configurado**
  ```bash
   git remote -v
  ```
   Lista os repositórios remotos configurados.
7. **Enviar os arquivos para o repositório remoto**
  ```bash
   git push -u origin main
  ```
   Envia os commits para a branch `main` no repositório remoto e define o upstream.
   *(Se sua branch for* `master`*):*
8. **Atualizar o repositório local com mudanças do remoto**
  ```bash
   git pull
  ```
   Baixa e mescla alterações do repositório remoto.
9. **Criar uma nova branch**
  ```bash
   git checkout -b nome-da-branch
  ```
   Cria e já muda para a nova branch.
10. **Trocar de branch**
  ```bash
    git checkout main
  ```
    Volta para a branch principal.
11. **Enviar uma branch específica**
  ```bash
    git push origin nome-da-branch
  ```
    Envia a branch criada para o remoto.
12. **Mesclar uma branch na principal**
  ```bash
    git merge nome-da-branch
  ```
    Mescla a branch especificada na branch atual.

