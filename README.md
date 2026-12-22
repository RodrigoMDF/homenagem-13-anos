# 14 Anos de Nós — Surpresa para Katiany

## Como montar no VS Code

1. Extraia este arquivo ZIP em uma pasta no seu computador.
2. Copie o seu arquivo de áudio da música **Christina Perri - A Thousand Years** para dentro dessa mesma pasta (ao lado do `index.html`).
3. Renomeie o arquivo de áudio para **`musica.mp3`**.
4. Abra a pasta no **VS Code**.
5. Para testar localmente, clique com o botão direito no `index.html` e escolha **Open with Live Server**.

## Como subir no GitHub e publicar no GitHub Pages

```bash
git init
git add index.html musica.mp3 README.md
git commit -m "Homenagem 14 anos de casamento"
git branch -M main
git remote add origin SEU_LINK_DO_REPOSITORIO.git
git push -u origin main
```

Depois, no repositório do GitHub, vá em **Settings > Pages**, selecione a branch **main** e salve para gerar o link que você vai enviar para a Katiany!
