# 🚀 Postman Workflow Template

Template para sincronização automática de collections Postman com GitHub Actions.

## 📋 Como usar este template

### 1. Criar novo repositório
- Clique em **"Use this template"**
- Dê um nome ao seu projeto
- Clone o repositório criado

### 2. Adicionar sua collection
- Crie um arquivo seguindo o padrão: `projeto-postman.json`
- Exemplo: `auth-service-postman.json`, `api-gateway-postman.json`

### 3. Configurar secrets
Adicione estes secrets no seu repositório:

**POSTMAN_API_KEY**
- Acesse: https://web.postman.co/settings/me/api-keys
- Gere uma nova chave
- Adicione como secret

**GH_TOKEN**
- Acesse: https://github.com/settings/tokens
- Gere token com permissões: `repo`, `workflow`
- Adicione como secret

### 4. Pronto! 🎉
- Faça push na branch `main`
- O workflow sincronizará automaticamente
- Collection aparecerá no Postman

## 🔧 Funcionalidades

✅ **Detecção automática** - Encontra arquivos `*-postman.json`
✅ **Criação inteligente** - Cria collection se não existir
✅ **Atualização automática** - Atualiza collection existente
✅ **Logs detalhados** - Acompanhe o processo
✅ **Zero configuração** - Funciona out-of-the-box

## 📁 Estrutura esperada

```
seu-projeto/
├── .github/
│   └── workflows/
│       └── sync-postman.yml
├── projeto-postman.json  ← Sua collection aqui
└── README.md
```

## 🔄 Como funciona

1. **Push na main** → Workflow executa
2. **Busca collection** → Arquivo `*-postman.json`
3. **Verifica UID** → Se existe, atualiza; senão, cria
4. **Sincroniza** → Collection no Postman sempre atualizada

## 🛠️ Troubleshooting

**Erro: "Nenhum arquivo *-postman.json encontrado"**
- Certifique-se que o arquivo segue o padrão: `nome-postman.json`

**Erro: "POSTMAN_API_KEY não configurado"**
- Adicione o secret com sua chave da API do Postman

**Erro: "GH_TOKEN não configurado"**
- Adicione o secret com token do GitHub (permissões: repo, workflow)

## 📝 Exemplo de collection

```json
{
  "info": {
    "name": "Minha API",
    "description": "Collection da minha API"
  },
  "item": [
    {
      "name": "Login",
      "request": {
        "method": "POST",
        "url": "{{base_url}}/auth/login"
      }
    }
  ]
}
```

## 🔗 Links úteis

- [Postman API Documentation](https://documenter.getpostman.com/view/631643/JsLs/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Creating Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)