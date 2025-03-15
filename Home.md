# 📌 API de Armazenamento de Arquivos

## 📖 Introdução
Esta API permite realizar operações de upload, download, remoção e obtenção de informações de arquivos armazenados no sistema.

---

## 📝 **Endpoints**

### 🔍 **1. Obter Arquivo**

- **Método:** `GET`
- **URI:** `/pull`
- **Parâmetros:**
  - `filename` (obrigatório) - Nome do arquivo a ser recuperado.
  - `size` (opcional) - Tamanho da versão do arquivo a ser retornada.
- **Respostas:**
  - ✅ **Sucesso**: Retorna a imagem solicitada com o header `Content-Type: image/jpeg`.
  - ❌ **Erro**: Se o arquivo não for encontrado, retorna:

```json
{
    "error": {
        "message": "File not found",
        "code": "NOT_FOUND"
    }
}
```

---

### 📤 **2. Enviar Arquivo**

- **Método:** `POST`
- **URI:** `/push`
- **Corpo da Requisição:** `multipart/form-data`
  - `file` - Arquivo a ser enviado.
  - `visibility` - Define a visibilidade do arquivo (`public` ou `private`).
  - `sizes[]` (opcional) - Lista de tamanhos desejados, exemplo: `400x400`.
- **Respostas:**
  - ✅ **Sucesso**: Retorna status `201 Created` e os detalhes do arquivo armazenado.

```json
{
    "data": {
        "file_url": "http://localhost:8727/pull?filename=arquivo.jpg",
        "filename": "arquivo.jpg",
        "datetime": 1742073258
    }
}
```

---

### 🗑️ **3. Remover Arquivo**

- **Método:** `DELETE`
- **URI:** `/delete`
- **Parâmetros:**
  - `filename` (obrigatório) - Nome do arquivo a ser removido.
  - `size` (opcional) - Tamanho da versão do arquivo a ser removida.
- **Respostas:**
  - ✅ **Sucesso**: Retorna status `201 Created` e os detalhes do arquivo removido.

```json
{
    "removed": {
        "filename": "arquivo.jpg",
        "datetime": 1742073034
    }
}
```

---

### ℹ️ **4. Obter Informações do Arquivo**

- **Método:** `GET`
- **URI:** `/info`
- **Parâmetros:**
  - `filename` (obrigatório) - Nome do arquivo.
  - `size` (opcional) - Tamanho da versão do arquivo desejada.
- **Respostas:**
  - ✅ **Sucesso**: Retorna status `201 Created` e informações detalhadas sobre o arquivo.

```json
{
    "mime_type": "image/jpeg",
    "meta": {
        "Device": 66306,
        "Inode": 22196781,
        "Permissions": "0664",
        "Links": 1,
        "Owner (UID)": 1000,
        "Group (GID)": 1000,
        "Device Type": 0,
        "Size (bytes)": 23744,
        "Last Access": "2025-03-15 23:16:30",
        "Last Modification": "2025-03-15 23:15:39",
        "Last Status Change": "2025-03-15 23:15:39"
    },
    "size": "23744 bytes",
    "extra": {
        "dirname": "/home/user/storage/public/",
        "basename": "arquivo.jpeg",
        "extension": "jpeg",
        "filename": "arquivo"
    }
}
```

---

## 🚀 **Considerações Finais**
- Todos os endpoints utilizam **JSON** como formato de resposta.
- O sistema armazena arquivos de forma segura e permite versões dimensionadas conforme necessário.
- Certifique-se de tratar corretamente as respostas de erro para evitar falhas inesperadas.

Se precisar de mais informações, entre em contato com a equipe de desenvolvimento! 📩

