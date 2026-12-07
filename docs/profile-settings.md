# Configurações propostas para o perfil

Propostas de apresentação revisadas em 4 de novembro de 2026. Este arquivo não aplica configurações de conta ou dos repositórios; essas configurações não são alteradas pelo merge do README.

## Bio

```text
Back-end C#/.NET e Python | APIs, SQL e mensageria | Evoluindo em engenharia de dados | Analista de Testes na Deskcorp | Belém, PA
```

Use o LinkedIn já presente no README como link social. Remova a descrição pessoal antiga e o status que não agrega contexto profissional. Um status de disponibilidade só deve ser adicionado quando refletir sua situação real.

## Repositórios fixados

Ordem sugerida para as seis posições (revisada em 7 de dezembro de 2026):

1. `glb-qa-studio` — automação de QA com CI e testes de integração.
2. `polytoon` — biblioteca com demonstração no navegador e contrato de testes.
3. `AWS-CloudFormation` — integração e processamento assíncrono.
4. `Analise_de_dados` — exploração de dados com aplicação navegável localmente.
5. `iot-cloud-dashboard` — comunicação entre serviços e leituras em tempo real.
6. `PortugolDemo` — fundamentos de linguagens e C#.

Selecione-os em **Customize your pins**. Antes de destacar o projeto de dados em uma divulgação ampla, confirme a origem e a licença do CSV. `Analise_Relatorio_DataSet` contém apenas um notebook vazio na revisão e não é um destaque útil. `Proc_Img` usa branches de aula; a branch padrão apresenta apenas a organização do material.

## About e tópicos

| Repositório | Descrição proposta | Tópicos propostos |
| --- | --- | --- |
| `glb-qa-studio` | Command-line QA for 3D models: audit GLB geometry in headless Blender, render Cycles studio shots, catch broken renders, and get a contact sheet plus a Markdown report, locally or in CI. | `gltf`, `glb`, `blender`, `qa`, `visual-testing`, `mesh-validation`, `cli`, `github-actions`, `automation` (aplicados) |
| `polytoon` | Procedural low-poly toon models for three.js: people, spaceships, islands and retro-futuristic props, with inverted-hull outlines that survive GLB export to Blender, Godot and Unity. | `threejs`, `low-poly`, `procedural-generation`, `toon-shading`, `gltf`, `webgl`, `javascript` (aplicados) |
| `Pedro-Benitah` | Portfólio de Pedro Benitah: back-end, integrações e evolução em engenharia de dados. | `profile-readme`, `portfolio`, `backend`, `python`, `csharp` |
| `AWS-CloudFormation` | Projeto acadêmico de processamento assíncrono de imagens com Python, gRPC, RabbitMQ e S3; infraestrutura descrita em CloudFormation. | `python`, `grpc`, `rabbitmq`, `aws`, `cloudformation`, `distributed-systems`, `image-processing` |
| `iot-cloud-dashboard` | Protótipo acadêmico de monitoramento IoT com UDP, gRPC, RabbitMQ, Flask e SSE. | `python`, `iot`, `flask`, `grpc`, `rabbitmq`, `server-sent-events` |
| `Analise_de_dados` | Dashboard acadêmico de análise exploratória de churn com Pandas, Streamlit e Plotly. | `python`, `pandas`, `streamlit`, `plotly`, `exploratory-data-analysis`, `data-visualization` |
| `PortugolDemo` | Analisador léxico e parser preditivo LL(1) de Portugol em C#/.NET 8, com CLI e exportação de tokens. | `csharp`, `dotnet`, `compiler`, `parser`, `ll1`, `portugol` |
| `Criptografia-Python` | Exercício educacional de criptografia RSA em Python. | `python`, `rsa`, `cryptography`, `learning` |

Não marque o dashboard como ETL, machine learning ou engenharia de dados implementada. Não adicione um endereço de demonstração até existir um ambiente real, revisado e acessível; a demo do `polytoon` no GitHub Pages atende a esse critério e é testada no CI.

## Próxima evidência de engenharia de dados

Evolua um projeto existente com entregas verificáveis: fonte pública com licença e dicionário de dados; ingestão repetível; modelo SQL; verificações de esquema, nulos e duplicidades; consultas documentadas; API ou visualização de consumo. Publique a arquitetura e um exemplo reproduzível somente após implementar e validar o fluxo.

Mantenha estudos corporativos fora do portfólio. Um futuro estudo de caso profissional depende de autorização e revisão de confidencialidade; não reutilize nomes internos, dados de clientes ou diagramas proprietários.

## Manutenção visual

- O README usa Markdown nativo e seções verticais, evitando tabelas largas nos destaques do perfil.
- O banner fica em `assets/`, com duas versões SVG selecionadas por `<picture>` e `prefers-color-scheme`. O fallback é a versão clara.
- Não depende de contadores de visitas, cartões externos de estatísticas, tokens ou workflows agendados.
- Ao alterar o banner, confira texto alternativo, contraste e leitura em tela estreita nos dois temas.
- Atualize cargo atual, conclusão do curso e links quando houver mudanças verificáveis.

## Referências

- [GitHub: perfil para processos seletivos](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume) — bio concisa, 3–5 projetos relevantes e documentação útil.
- [GitHub: imagem por tema e seções recolhíveis](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github) — base técnica da apresentação.
- [Awesome GitHub Profile README](https://github.com/abhisheknaiidu/awesome-github-profile-readme#minimalistic-) — repertório de estilos minimalistas, consultado como referência visual; nenhum layout foi copiado.
