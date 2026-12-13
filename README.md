# Quarto Book Template

Шинэ цахим ном (Quarto HTML Book) үүсгэж, GitHub Pages дээр автоматаар нийтлэх загвар.

## Шинэ ном үүсгэх дараалал (5 алхам)

1. Copy this folder
2. Rename the folder
3. Update `_quarto.yml`
4. Edit `index.qmd`
5. Add chapters
6. Render with
```bash
quarto render
```

эсвэл зөвхөн хүссэн файл, жишээлбэл index.qmd бол

```bash
quarto render index.qmd
quarto publish gh-pages --no-render
```

эсвэл бүх файлыг нэг дор нийтлэх бол

```bash
quarto publish gh-pages  /бүтнээрээ/
```
