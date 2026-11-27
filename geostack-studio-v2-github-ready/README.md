# 🌐 GeoStack Studio — Curso Interativo de QGIS, PyQGIS, GeoPandas & GitHub

> Plataforma web (PWA) e caderno de estudos do zero ao nível intermediário, aplicada a **Mobilidade Urbana**, **Análise Ambiental/Territorial** e **Dados Socioeconômicos (IBGE)** em Fortaleza/CE.

👉 **Acessar o Aplicativo Online (GitHub Pages):** [https://seu-usuario.github.io/geostack-studio/](https://seu-usuario.github.io/geostack-studio/)

---

## 📌 O que o aplicativo inclui
1. **Glossário Visual Descomplicado:** Explicações com desenhos SVG e analogias para `EPSG:4326` vs. `EPSG:31984`, `Polygon` vs. `MultiPolygon`, `Vetor` vs. `Raster`, `GeoPackage (.gpkg)` e operações espaciais.
2. **Trilhas Práticas:** Roteiros de mobilidade urbana, faixas de preservação ambiental (rios/áreas verdes) e cruzamentos socioeconômicos com malhas do IBGE.
3. **Comparador Triplo:** A mesma operação executada passo a passo no **QGIS (GUI)**, **GeoPandas (Python)** e **PyQGIS (Console)**.
4. **Simulador Espacial Interativo:** Visualização dinâmica de `buffer`, `clip` e `sjoin`.
5. **Guia GitHub & Portfólio:** Fluxo completo pelo navegador/Google Colab e pelo Terminal Git, boas práticas com `.gitignore` para mapas e checklist de portfólio.
6. **Gerador de Prompts IA, Flashcards & Quiz:** Ferramentas para estudo ativo e depuração de código.

## 📂 Estrutura do Repositório
```text
├── index.html          # Aplicativo web completo (GeoStack Studio v2)
├── manifest.json       # Configuração PWA (permite instalar como app no celular/PC)
├── sw.js               # Service Worker para funcionamento offline
├── .gitignore          # Regras para ignorar caches e arquivos raster/zip pesados
├── notebooks/          # Cadernos práticos (.ipynb) e projetos QGIS (.qgz)
└── README.md           # Documentação do curso
```

---
*Desenvolvido por **Caio Alexandre** como ambiente de estudos em Ciência da Computação e Geoprocessamento.*
