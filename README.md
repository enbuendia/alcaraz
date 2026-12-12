# Trufamania

Web divulgativa sobre trufas y hongos hipogeos, con contenidos en español e inglés.

## Buscador interno

La lupa busca fichas en español e inglés con el índice local
`Scripts/indice-busqueda.json`. No usa un formulario de Google.

Para regenerar el índice desde la raíz del repositorio:

```sh
python3 herramientas/generar_indice_busqueda.py
```

En esta copia de pruebas, `noindex` pide a Google y a otros buscadores externos
que no indexen las páginas. No afecta a la lupa. El generador excluye
expresamente `404.html` y `edisclaimer.htm`, no las fichas y artículos por
llevar `noindex`.
