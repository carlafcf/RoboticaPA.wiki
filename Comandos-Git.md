### Criação de projeto

`git clone ssh_repositorio`

### Atualização dos arquivos no repositório local

`git pull origin nome_branch` _em **nome_branch** pode ser **master**, ou o nome de uma branch_

### Branches

`git branch` _lista as branches atuais, e indica a que você está_

`git checkout nova_branch` _muda para nova branch_

**Salvar alterações em uma branch**

`git add .`

`git commit -m "Mensagem"`

`git push origin nome_branch`

**Unir branches**

Ao fim do desenvolvimento, é possível fazer o merge da branch com a MASTER. Isso só deve ser feito se o código que estava sendo manipulado nas branches for testado e aprovado, já que a MASTER contém a versão atual do sistema.

Para isso, siga os seguintes passos:

1. Garanta que você está na branch MASTER. Se não estiver, faça `git checkout master`
2. Garanta que a ramificação receptora e a que será mesclada estão em sua versão mais atual: `git fetch` e em seguida `git pull`
3. `git merge nome_branch_que_sera_unida`
4. Corrigir possíveis conflitos durante o merge
5. `git add .`
6. `git commit -m "Mensagem"`
7. `git push origin master`

### Fechando uma issue através do commit

Coloque em parte da mensagem do commit o seguinte texto: `close #id`, sendo ID o número da issue que está sendo fechada.