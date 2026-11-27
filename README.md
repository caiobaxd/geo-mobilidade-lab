# 🌐 GeoStack Studio — Curso Interativo de QGIS, PyQGIS, GeoPandas & GitHub

> Plataforma web (PWA) e caderno de estudos do zero ao nível intermediário, aplicada a **Mobilidade Urbana**, **Análise Ambiental/Territorial** e **Dados Socioeconômicos (IBGE)** em Fortaleza/CE.

👉 **Acessar o Aplicativo Online (GitHub Pages):** [https://caiobaxd.github.io/geo-mobilidade-lab/](https://caiobaxd.github.io/geo-mobilidade-lab/)

---

## 📌 O que o aplicativo inclui
1. **Glossário Visual Descomplicado:** Explicações com desenhos SVG e analogias para `EPSG:4326` vs. `EPSG:31984`, `Polygon` vs. `MultiPolygon`, `Vetor` vs. `Raster`, `GeoPackage (.gpkg)` e operações espaciais.
2. **Trilhas Práticas:** Roteiros passo a passo de mobilidade urbana, faixas de preservação ambiental (rios/áreas verdes) e cruzamentos socioeconômicos com malhas do IBGE e fontes oficiais.
3. **Comparador Triplo (Dia 1 ao Intermediário):** Operações lado a lado no **QGIS (GUI)**, **GeoPandas (Python)** e **PyQGIS (Console)** — desde abrir camadas e reprojetar CRS até `buffer`, `clip`, `sjoin` e exportação.
4. **Simulador Espacial Interativo:** Visualização dinâmica com controle de distância para `buffer`, destaque de recorte em `clip` e contagem visual em `sjoin`.
5. **Guia GitHub & Portfólio:** Fluxo completo pelo navegador/Google Colab e pelo Terminal Git, boas práticas com `.gitignore` para mapas e checklist salvo no navegador.
6. **Gerador de Prompts IA & Solução de Erros Comuns:** Prompts estruturados e guia rápido para resolver os erros mais comuns de iniciantes em GeoPandas e QGIS.
7. **Flashcards & Quiz com Explicação:** Ferramentas para estudo ativo com pontuação e feedback imediato.

## 📂 Estrutura do Repositório
```text
├── index.html          # Aplicativo web completo (GeoStack Studio)
├── manifest.json       # Configuração PWA (permite instalar como app no celular/PC)
├── sw.js               # Service Worker (network-first com suporte offline)
├── notebooks/          # Cadernos práticos (.ipynb) e projetos QGIS (.qgz)
└── README.md           # Documentação do curso
```

---
*Desenvolvido por **Caio Alexandre** como ambiente de estudos em Ciência da Computação e Geoprocessamento.*
