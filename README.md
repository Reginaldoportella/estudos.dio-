# Aula DevOps Fundamentals

Projeto da aula DevOps Fundamentals - 2023

**Estudante:** Reginaldo Portella  
**Data:** 19 de Janeiro de 2026

---

## 📚 Sobre o Projeto

Este repositório faz parte dos meus estudos de DevOps Fundamentals na DIO (Digital Innovation One). O objetivo é aprender os conceitos básicos de versionamento de código, Git, GitLab e GitHub.

---

## 🔧 Configuração SSH para GitLab/GitHub

### Passo 1: Gerar uma chave SSH

```bash
ssh-keygen -t ed25519 -C "sua-descricao" -f "$HOME\.ssh\id_ed25519" -N '""'
```

### Passo 2: Visualizar a chave pública

```bash
cat ~/.ssh/id_ed25519.pub
# ou no Windows PowerShell:
Get-Content "$HOME\.ssh\id_ed25519.pub"
```

### Passo 3: Adicionar a chave no GitLab/GitHub

- **GitLab:** https://gitlab.com/-/user_settings/ssh_keys
- **GitHub:** https://github.com/settings/ssh/new

Cole a chave pública e salve.

### Passo 4: Testar a conexão

```bash
# Para GitLab:
ssh -T git@gitlab.com

# Para GitHub:
ssh -T git@github.com
```

### Passo 5: Alterar repositório de HTTPS para SSH

```bash
# GitLab:
git remote set-url origin git@gitlab.com:usuario/repositorio.git

# GitHub:
git remote set-url origin git@github.com:usuario/repositorio.git

# Verificar:
git remote -v
```

---

## 📋 Comandos Git Básicos

| Comando | Descrição |
|---------|-----------|
| `git clone <url>` | Clonar um repositório |
| `git status` | Ver alterações pendentes |
| `git add .` | Adicionar todas as alterações |
| `git commit -m "mensagem"` | Fazer commit |
| `git push origin main` | Enviar para o repositório remoto |
| `git pull origin main` | Baixar atualizações do repositório |

---

## 🚀 Como Executar

1. Clone o repositório:
   ```bash
   git clone git@github.com:Reginaldoportella/aula-devops-fundamentals.git
   ```

2. Acesse a pasta:
   ```bash
   cd aula-devops-fundamentals
   ```

3. Abra o arquivo `index.html` no navegador

---

## 📝 Entrega do Projeto Original

1. Criar uma conta no GitLab
2. Criar o repositório
3. Baixar o projeto Aula DevOps Fundamentals
4. Copiar ao seu repositório ou fazer Fork do projeto original
5. Fazer alterações no projeto conforme mencionado na aula
6. Fazer commit em seu repositório
7. Enviar a URL do projeto para validação 



---

## 🔗 Links Úteis

- [Documentação Git](https://git-scm.com/doc)
- [GitLab Docs](https://docs.gitlab.com/)
- [GitHub Docs](https://docs.github.com/)
- [DIO - Digital Innovation One](https://www.dio.me/)

---

## 👤 Autor

**Reginaldo Portella**

- GitLab: [@Reginaldoportella](https://gitlab.com/Reginaldoportella)
- GitHub: [@Reginaldoportella](https://github.com/Reginaldoportella)

---

## 📄 Licença

Este projeto é para fins educacionais.
