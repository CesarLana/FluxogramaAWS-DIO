# AI Document Processing Platform on AWS

Uma plataforma em nuvem para processamento inteligente de documentos utilizando serviços AWS. O sistema permite o upload de documentos, extração de texto, classificação automática, geração de resumos e visualização dos resultados em um dashboard.

## 🏗️ Arquitetura do Sistema

A arquitetura do sistema é composta pelos seguintes componentes:

*   **Front-End**: Interface de usuário para interação com o sistema e visualização dos resultados.
*   **Servidor de Aplicação (Amazon EC2 + EBS)**: Hospeda o Front-End e gerencia as solicitações iniciais, utilizando armazenamento EBS para persistência local temporária.
*   **Bucket de Ingestão (Amazon S3)**: Armazena os documentos enviados pelos usuários.
*   **Orquestrador (AWS Lambda)**: Função serverless disparada pelo upload de novos documentos no S3, responsável por coordenar o pipeline de processamento.
*   **Processamento de IA**:
    *   **Extração de Texto**: OCR para extrair texto bruto do documento.
    *   **Classificação de Documento**: Classificação automática da categoria do documento.
    *   **Geração de Resumo**: IA para resumir o conteúdo extraído.
*   **Bucket de Resultados (Amazon S3)**: Armazena as informações extraídas e processadas (texto, classe e resumo).
*   **Dashboard**: Painel de visualização que consome os dados consolidados no S3 de resultados para apresentar as métricas e relatórios.

## ⚙️ Fluxo de Processamento

1. O **Usuário** envia um documento pela interface web (Front-End).
2. O servidor **EC2** recebe o arquivo e realiza o upload para o bucket **Amazon S3** de ingestão.
3. O upload dispara uma função **AWS Lambda**.
4. A função **Lambda** executa as três etapas de processamento:
    * Extrai o texto do documento.
    * Classifica o documento em uma categoria.
    * Gera um resumo do conteúdo.
5. Os dados processados são salvos no bucket de **S3 Resultados**.
6. O **Dashboard** exibe os resultados salvos para o usuário.
