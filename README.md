# PDF Reis – Editor e Organizador

Aplicativo Android em Kotlin e Jetpack Compose. O processamento de PDFs é local no aparelho.

## Compilação automática

O workflow `.github/workflows/android.yml` gera um APK de depuração pelo GitHub Actions.

1. Envie para a raiz deste repositório o arquivo `PDF-Reis-projeto-v04.zip` (não extraia).
2. Abra a aba **Actions**.
3. Selecione **Android APK** e toque em **Run workflow**, ou aguarde a execução iniciada pelo envio do arquivo.
4. Quando a execução terminar com sucesso, abra a execução e baixe o artefato **PDF-Reis-debug-apk**.

O ZIP do projeto deve conter a pasta `PDF-Reis/` com `settings.gradle.kts`, `build.gradle.kts` e a pasta `app/`.

## Estado

Projeto em desenvolvimento. O APK de depuração ainda precisa ser instalado e testado em aparelho Android antes de considerar as funções prontas para uso. A versão de depuração não é a versão assinada para publicação na Play Store.
