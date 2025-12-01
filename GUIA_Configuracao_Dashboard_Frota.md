# 📘 Guia de Configuração - Dashboard de Frota

## Visão Geral

Este guia vai te ajudar a configurar o dashboard de controle de frota para que:
- ✅ Qualquer pessoa possa acessar pelo link
- ✅ Você atualize os dados apenas editando uma planilha
- ✅ Funcione 100% gratuito

---

## PASSO 1: Criar a Google Sheets

### 1.1 Acesse o Google Sheets
- Vá em [sheets.google.com](https://sheets.google.com)
- Clique em **"+ Em branco"** para criar nova planilha

### 1.2 Importe os dados
- Vá em **Arquivo > Importar**
- Clique em **"Fazer upload"** e selecione o arquivo `TEMPLATE_Google_Sheets_Frota.xlsx`
- Escolha **"Substituir planilha"**
- Clique em **"Importar dados"**

### 1.3 Verifique a estrutura
Sua planilha deve ter **2 abas**:

**Aba "Frota"** (colunas):
| Placa | Modelo | Situacao | Filial |
|-------|--------|----------|--------|

**Aba "Rastreadores"** (colunas):
| Placa | Rastreador |
|-------|------------|

### 1.4 Renomeie a planilha
- Clique no título "Planilha sem título"
- Renomeie para: **"Frota Gritsch - Rastreadores"**

---

## PASSO 2: Publicar a Planilha na Web

⚠️ **IMPORTANTE**: Este passo é essencial para o dashboard funcionar!

### 2.1 Publicar
- Vá em **Arquivo > Compartilhar > Publicar na Web**
- Em "Link", selecione **"Documento inteiro"**
- Em formato, deixe **"Página da Web"**
- Clique em **"Publicar"**
- Confirme clicando em **"OK"**

### 2.2 Copie o ID da planilha
O ID está na URL da planilha. Exemplo:

```
https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms/edit
                                      ↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑
                                      ESTE É O ID (copie tudo entre /d/ e /edit)
```

**Guarde este ID, você vai precisar dele!**

---

## PASSO 3: Configurar o GitHub Pages (hospedagem gratuita)

### 3.1 Crie uma conta no GitHub
- Acesse [github.com](https://github.com)
- Clique em **"Sign up"** e crie sua conta (se não tiver)

### 3.2 Crie um novo repositório
- Clique no **"+"** no canto superior direito
- Selecione **"New repository"**
- Configure:
  - **Repository name**: `frota-rastreadores`
  - **Descrição**: Dashboard de Controle de Frota
  - Marque **"Public"**
  - Marque **"Add a README file"**
- Clique em **"Create repository"**

### 3.3 Faça upload do dashboard
- No repositório criado, clique em **"Add file" > "Upload files"**
- Arraste o arquivo `dashboard_frota_google_sheets.html`
- **IMPORTANTE**: Renomeie o arquivo para `index.html`
- Clique em **"Commit changes"**

### 3.4 Ative o GitHub Pages
- Vá em **Settings** (configurações do repositório)
- No menu lateral, clique em **"Pages"**
- Em **"Source"**, selecione **"Deploy from a branch"**
- Em **"Branch"**, selecione **"main"** e **"/ (root)"**
- Clique em **"Save"**

### 3.5 Aguarde e acesse
- Aguarde 1-2 minutos
- Seu dashboard estará disponível em:
  ```
  https://SEU-USUARIO.github.io/frota-rastreadores/
  ```

---

## PASSO 4: Configurar o Dashboard

### 4.1 Acesse o link do dashboard
- Abra o link do GitHub Pages

### 4.2 Configure o ID da planilha
- Na primeira vez, vai aparecer um campo pedindo o ID
- Cole o ID que você copiou no Passo 2.2
- Clique em **"Salvar e Carregar"**

### 4.3 Pronto!
O dashboard vai carregar os dados da sua planilha automaticamente!

---

## 📝 Como Atualizar os Dados

Para atualizar os dados da frota:

1. **Abra a Google Sheets**
2. **Edite os dados** nas abas "Frota" ou "Rastreadores"
3. **No dashboard**, clique no botão **"🔄 Atualizar"**

Pronto! Os dados são atualizados instantaneamente.

### Dicas para atualização:
- **Novo veículo**: Adicione uma linha na aba "Frota"
- **Novo rastreador**: Adicione uma linha na aba "Rastreadores"
- **Remover veículo**: Delete a linha correspondente
- **Trocar rastreador**: Atualize a aba "Rastreadores"

---

## 🔗 Compartilhando o Link

Depois de configurado, compartilhe este link com a equipe:

```
https://SEU-USUARIO.github.io/frota-rastreadores/
```

Qualquer pessoa com o link pode:
- ✅ Pesquisar veículos por placa
- ✅ Ver veículos sem rastreador
- ✅ Ver veículos com múltiplos rastreadores
- ✅ Ver estatísticas por filial

---

## ❓ Solução de Problemas

### "Erro ao carregar dados"
- Verifique se a planilha está **publicada na web** (Passo 2)
- Confira se o ID está correto
- Verifique se os nomes das abas são exatamente "Frota" e "Rastreadores"

### "Dados não atualizam"
- Clique no botão **"🔄 Atualizar"** no dashboard
- Pode levar alguns segundos para o Google Sheets propagar as alterações

### "Planilha não aparece"
- Verifique se você selecionou "Documento inteiro" ao publicar
- Tente republicar a planilha

---

## 📁 Arquivos Necessários

1. `TEMPLATE_Google_Sheets_Frota.xlsx` - Template para importar no Google Sheets
2. `dashboard_frota_google_sheets.html` - Dashboard (renomear para index.html)

---

## 🆘 Suporte

Se tiver dúvidas, entre em contato com o suporte de TI da empresa.

---

*Guia criado em Dezembro/2025*
