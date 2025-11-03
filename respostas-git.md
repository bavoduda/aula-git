# 📘 Prática – Git e GitHub

### 1. Por que o Git é considerado um sistema de controle de versão distribuído?
💡 **Resposta:** Porque cada desenvolvedor possui uma cópia completa do repositório com todo o histórico, podendo trabalhar offline.

### 2. Qual a diferença entre working directory, staging area e repository?
💡 **Resposta:**  
- **Working directory:** onde ficam os arquivos que você edita.  
- **Staging area:** área intermediária que prepara os arquivos para o commit.  
- **Repository:** onde o Git armazena o histórico de versões (dentro da pasta .git).

### 3. Para que serve o comando `git clone`?
💡 **Resposta:** Copia um repositório remoto (ex: do GitHub) para o computador.

### 4. Onde estão implementados fisicamente working directory, staging area e repository?
💡 **Resposta:**  
- Working directory: no sistema de arquivos.  
- Staging area: no arquivo `.git/index`.  
- Repository: na pasta oculta `.git`.

### 5. Quais os estados de um arquivo no repositório do Git?
💡 **Resposta:** Untracked, Tracked, Modified e Staged.

### 6. Explique as possíveis transições de estado de um arquivo no repositório do Git.
💡 **Resposta:**  
Novo arquivo → `git add` → Staged → `git commit` → Tracked/Clean → modificado → Modified → `git add` novamente → Staged.

---

## 💻 2. Prática com Git Local (conceitual)

### Etapa 1 – Criar o repositório
💡 **Resposta:** Após `git init`, aparece a mensagem:  
`Initialized empty Git repository in .../.git/`  
Significa que o Git criou um repositório local vazio.

### Etapa 2 – Adicionar arquivo e fazer commit
1. **Antes do git add:** untracked.  
2. **Depois do git add:** staged.  
3. **O que é untracked e tracked:**  
   - Untracked: o Git ainda não monitora o arquivo.  
   - Tracked: o arquivo já está sendo versionado.  
4. **Objetivo do git commit:** salvar mudanças no histórico.  
5. **Estado após commit:** tracked/clean.

### Etapa 3 – Histórico e alterações
1. **O que faz o git diff:** mostra diferenças entre o código atual e o último commit.  
2. **Commit apontado por HEAD:** o mais recente da branch atual.

### Etapa 4 – Trabalhando com branches
1. **Ver branch atual:** `git branch` (a atual tem *).  
2. **git merge nova-feature:** mescla as mudanças dessa branch na branch principal.

---

## ☁️ 3. Conectando ao GitHub

1. **O que significa `-u` no git push -u origin main?**  
   Define a branch remota padrão (upstream), facilitando futuros pushes/pulls.  

2. **Como ver remotes configurados:** `git remote -v`.

---

## 🔄 4. Encerramento e Discussão

**Qual etapa foi mais difícil?**  
Conectar o repositório local ao remoto.  

**Como o Git ajuda na colaboração?**  
Permite que várias pessoas trabalhem juntas sem sobrescrever o trabalho umas das outras.  

**Diferença de ter um repositório remoto:**  
Permite backup e colaboração online, além de acesso de qualquer lugar.
