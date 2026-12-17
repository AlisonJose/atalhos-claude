# Atalhos Claude

Arquivos que o app Android **Atalhos Claude** busca sozinho ao abrir.

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | A tela do app. Quando muda aqui, o app se atualiza na próxima vez que abrir. |
| `perfis.json` | Perfis de conectores (nome, apelido no Composio, GitHub, Cloudflare). Aumente o `rev` para o app aplicar. Sem e-mails: eles ficam só no celular. |
| `version.json` | Versão do APK. Se `versionCode` for maior que o instalado, o app mostra o aviso para baixar o APK de `apk`. |

Para mudar algo, peça ao Claude: “atualize o repositório atalhos-claude”.
