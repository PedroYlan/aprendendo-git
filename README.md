# Aprendendo Git
## Git é um software de versionamento.

### Comandos Git

#### git init
- Comando para iniciar um repositório Git localmente.

~~~~ bash
git init
~~~~

#### git add
- Comando para adicionar o arquivo á area de preparação.

~~~ bash
git add nome-do-arquivo
~~~

#### git commit
- Comando para criar  ponto de versão no arquivo.

~~~ bash
git commit -m "primeiro commit"
~~~

#### git config
- Comando para configurar responsavel pelas alterações.

~~~ bash
git config user.name "Seu nome"
git config user.email "usuario@email.com"
~~~

#### git branch
- Comando para realizar alterações na ramificação. 

~~~  bash
git branch -M  main
~~~

#### git remote 
- Comando para associar o repositorio local com o remoto.

~~~ bash
git remote add origin https://github.com/nomedeusuario/nomedorepositorio.git
~~~

#### git push 
- Comando para empurrar alterações no repositorio local para o remoto.

~~~ bash
git push -u origin main
~~~