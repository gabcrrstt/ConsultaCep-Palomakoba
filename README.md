<h1 align="center">📮 Consulta CEP</h1>

<p align="center">App Android que consulta um CEP na API ViaCEP e permite salvar o endereço em um banco SQLite local.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Projeto%20PALOMAKOBA-2e8b57?style=flat-square" alt="PALOMAKOBA"/>
</p>

<details>
<summary>🇺🇸 English summary</summary>

Android app in Java built as an activity of the PALOMAKOBA training project (UNIR, Motorola, Instituto Eldorado). The user types a Brazilian ZIP code (CEP), the app calls the public ViaCEP web service in a background `AsyncTask`, parses the JSON and shows the address in a dialog that asks whether to save it. Saved addresses are stored in SQLite through a DAO. The repo also has a zip of the project and a video file.

</details>

## 📌 Sobre

Atividade do treinamento PALOMAKOBA (UNIR, Motorola e Instituto Eldorado, Android/Java). O app lê um CEP digitado, consulta o web service [ViaCEP](https://viacep.com.br/) e mostra logradouro, complemento, bairro, localidade e UF.

## ✨ O que tem aqui

| Arquivo | O que faz |
|---|---|
| `MainActivity.java` | Tela com campo de CEP e botão que monta a URL `https://viacep.com.br/ws/<cep>/json/` |
| `MyTask.java` | `AsyncTask` que faz a requisição HTTPS e lê o JSON da resposta |
| `DialogResp.java` | Diálogos que mostram o endereço e perguntam se deve ser salvo |
| `DBCep.java`, `IDBCEPDAO.java`, `CEPDAO.java` | Modelo e DAO com `salvar`, `atualizar`, `deletar` e `listar` |
| `DbHelper.java` | Banco SQLite `DB_CEP`, tabela `CEP` |

## 🛠 Tecnologias

- Java e Android (Gradle)
- `AsyncTask` + `HttpsURLConnection` + `org.json`
- SQLite (`SQLiteOpenHelper`)
- API ViaCEP (permissão `INTERNET`)

## ▶ Como rodar

1. Abra esta pasta no Android Studio.
2. Aguarde a sincronização do Gradle.
3. Execute em um emulador ou aparelho com internet.

## 📂 Estrutura

```
app/src/main/java/com/example/webservice/   código-fonte
app/src/main/res/                           layout e recursos
WebService.zip                              cópia compactada do projeto (69 arquivos)
WhatsApp Video 2022-11-11 at 13.34.55.mp4   vídeo (~2 MB)
```

## 👩‍💻 Autora

Feito por **Gabrielly Cristine** · [portfólio](https://gabcrrstt.github.io/) · [GitHub](https://github.com/gabcrrstt)
