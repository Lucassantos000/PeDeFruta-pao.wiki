
### Combinar páginas em um arquivo
Para selecionar quais páginas de um arquivo você deseja usar:
```bash
pdftk teste.pdf cat 1-3 5 7-10 output extracted.pdf
```
*As páginas 1,2,3,5,7,8,9,10 do arquivo teste.pdf serão combinadas (nesta ordem) no novo arquivo chamado extracted.pdf*

---

### Contar número de páginas de um pdf


```bash
pdftk documento.pdf dump_data | grep NumberOfPages
```
*saída -> NumberOfPages: 16*
```bash
pdftk documento.pdf dump_data output | grep NumberOfPages | awk '{print $2}'
```
*saída -> 16*

---

#### Criar imagens a partir de um pdf
Para criar imagens de todas as  páginas de um pdf e salvar com resolução de 300dpi
```bash
gs -sDEVICE=png16m -r300 -dBATCH -dNOPAUSE -dDownScaleFactor=2 -sOutputFile=output%d.png input.pdf
````

---

