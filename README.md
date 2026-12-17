# Deputômetro — piloto estático

1. Crie um repositório público no GitHub (ex.: deputometro-pages).
2. Envie os arquivos desta pasta para a raiz do repositório.
3. Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save.
4. Abra o endereço mostrado em Settings > Pages.

O index.html também pode ser aberto localmente. Plotly.js e Papa Parse são carregados por CDN e precisam de internet. Os dados demonstrativos são os mesmos gerados pelo piloto Python v0.2. Nenhum CSV importado é enviado a um servidor pelo código. Não há conexão automática ao Drive nesta versão. A importação espera as mesmas colunas do piloto Streamlit:

- deputados: deputado_id,deputado,partido,uf,legislatura
- cotas: deputado_id,ano,rubrica,fornecedor,valor
- emendas: deputado_id,ano,modalidade,beneficiario,valor
- projetos: deputado_id,ano,tipo,tema,situacao,proposicao_id
- votacoes: deputado_id,ano,votacao_id,voto,ementa

Os arquivos de demonstração são públicos. Não publique bases sensíveis. Teste de carga e validação com bases reais ainda pendentes.
