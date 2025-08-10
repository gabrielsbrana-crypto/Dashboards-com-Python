
# Dashboard Interativo – UNIFOR (Prof. Alex)

Projeto de referência para a disciplina **Dashboards com Python/R** (MBA em Ciência de Dados – UNIFOR).

## Pré-requisitos
- Python 3.9+

## Instalação
```bash
pip install -r requirements.txt
```

## Executar localmente
```bash
streamlit run app.py
```

## Publicar (Deploy)
1. Faça o push deste repositório no GitHub.
2. Acesse https://share.streamlit.io/ e conecte ao seu repositório.
3. Aponte o arquivo principal para `app.py` e escolha a versão do Python (3.9+).
4. Confirme a instalação das dependências do `requirements.txt`.
5. Ao finalizar, copie o **link público** gerado e envie como entrega.

## Observações
- O app utiliza o dataset `tips` do Plotly (offline), funcionando sem internet.
- Também é possível enviar um CSV próprio pela barra lateral.
