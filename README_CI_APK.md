# Como gerar seu APK sem Android Studio

Você disse que está com dificuldade de instalar o Android Studio. Aqui vão **duas opções 100% online** para gerar o APK e baixar no seu celular depois. Você não precisa compilar nada na sua máquina.

## Opção A — GitHub Actions (recomendada e grátis)

1. Crie uma conta no GitHub (se ainda não tiver).
2. Crie um repositório novo e **envie o conteúdo do projeto `ReefNutrientsAndroid_with_charts.zip`** que te passei (descompacte e suba os arquivos).
3. No mesmo repositório, crie a pasta `.github/workflows/` e coloque dentro o arquivo `android.yml` deste pacote (ou faça upload direto da pasta `.github`).
4. Vá em **Actions** no seu repositório → habilite **I understand** → o workflow **Build Android APK** deve aparecer.
5. Clique em **Run workflow** (workflow_dispatch) ou faça um commit (push) na branch `main`.
6. Quando terminar, entre na página do job e baixe o artefato chamado **ReefNutrients-debug-apk** → dentro está o `app-debug.apk` pronto para instalar.

> Dica: Para atualizar o app no futuro, é só fazer novo commit que o APK novo sai automático.

## Opção B — Codemagic (alternativa)

1. Crie uma conta no **Codemagic**.
2. Importe seu repositório (o mesmo do GitHub).
3. Na raiz do repo, adicione este `codemagic.yaml` (desse pacote).
4. Rode o workflow **Android Debug APK**. Ao final, baixe o `app-debug.apk` da aba **Artifacts**.

---

## Onde colocar estes arquivos

- Coloque **`android.yml`** em `.github/workflows/android.yml`
- Coloque **`codemagic.yaml`** na raiz do repositório (opcional, só se for usar Codemagic).

## Dúvidas comuns
- **Assinatura**: o APK gerado é **debug**. Se quiser publicar, gere **release** assinado. Posso te mandar um workflow para gerar release também.
- **Permissões**: o app não pede nenhuma permissão especial; todos os dados ficam locais (DataStore).
- **Offline**: tudo funciona sem internet.

Se quiser, eu já te mando um repositório-base empacotado com a pasta `.github/workflows` pronta — é só subir para o GitHub e clicar em “Run workflow”.