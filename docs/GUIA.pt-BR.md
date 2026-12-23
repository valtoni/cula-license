# CULA em português

[Texto integral em português](../translations/CULA.pt-BR.md) · [English](../CULA.md) · [Français](../translations/CULA.fr-CA.md)

**Community User Level Agreement · 1.0-rc.1**  
Minuta para revisão pública. A licença permite uso pessoal e interno gratuito. O titular de cada projeto decide quem pode distribuí-lo ou operá-lo comercialmente para terceiros.

## Os dois arquivos que você precisa distinguir

| Arquivo deste repositório | O que permite |
| --- | --- |
| [LICENSE](../LICENSE) | Compartilhar e reutilizar os documentos da CULA. Este arquivo fica no repositório da licença. |
| [CULA.md](../CULA.md) | Licenciar o software de um projeto que adotar o acordo. Este é o texto a copiar para o projeto, no idioma adequado. |

Qualquer autor pode reutilizar a CULA sem pagar royalties ao criador da licença. A receita da licença comercial pertence a quem tem os direitos sobre o respectivo projeto, conforme os acordos aplicáveis. O criador da CULA não ganha direitos sobre os projetos de outras pessoas.

## Como publicar este repositório

1. Extraia o ZIP em uma pasta vazia. Crie no GitHub um repositório vazio, por exemplo, `cula-license`, sem gerar outra licença.
2. Coloque o conteúdo extraído na raiz. O README, o acordo e o arquivo de permissão para reutilizar os textos devem ficar lado a lado. Preserve as pastas.
3. Confira os links no GitHub. Se quiser identificar esta minuta, use a tag `v1.0-rc.1` e marque a publicação como pré-lançamento.
4. Reserve a versão estável 1.0 para o texto revisado. Não altere retroativamente uma versão publicada.

## Como adotar em um aplicativo

1. Verifique quem tem direitos sobre o código, a documentação e as contribuições. Revise os termos de dependências e as licenças anteriores.
2. Copie o texto integral escolhido para `LICENSE.md` na raiz do aplicativo. Mantenha a versão e o nome. Inclua outras versões linguísticas quando necessário.
3. Copie o [modelo de aviso](../templates/NOTICE.md), preencha todos os campos e delimite o conteúdo coberto. Não coloque dados do aplicativo no texto geral da CULA.
4. Inclua o acordo, o aviso e os termos de terceiros no processo de distribuição. Defina como registrar o aceite antes da implantação e como tratar instalações silenciosas.
5. Para futuras edições fechadas, verifique a autorização de cada contribuição. O [modelo de CLA](../templates/CLA.md) é separado, opcional e requer revisão e aceite próprio.
6. Se permitir um canal de distribuição específico, como um gerenciador de pacotes que armazena os binários, dê autorização escrita ao operador. Um link para o download oficial é diferente de hospedar outra cópia.

## Exemplo fictício de aviso

> A Oficina Exemplo oferece a versão 2.4 do aplicativo Exemplo, incluindo o código próprio, os binários correspondentes e as receitas originais, sob a Community User Level Agreement 1.0-rc.1 fornecida em LICENSE.md. Os componentes indicados em THIRD-PARTY-NOTICES.md seguem os termos ali identificados. Para distribuição, operação remunerada para terceiros ou outros usos previstos na seção 4, solicite autorização por escrito a licencas@example.org. Canal oficial de contribuições disponível em https://example.org/contribuir.

## O que muda na prática

- Uma equipe interna pode usar, automatizar e modificar o aplicativo em 50 mil máquinas. O porte e o faturamento da empresa são irrelevantes.
- Uma prestadora que usa o aplicativo para manter 5 mil máquinas de clientes precisa de autorização, mesmo que cobre apenas uma mensalidade de suporte. Uma instalação avulsa remunerada também exige autorização.
- Empresas do mesmo grupo podem aceitar separadamente para uso próprio. Um serviço compartilhado entre pessoas jurídicas distintas exige outra autorização.
- Um usuário pode vender uma receita criada de forma independente, sem copiar partes protegidas. O uso do motor para prestar o serviço ao cliente continua sujeito à CULA.
- Um fork para propor uma mudança é permitido nas condições da seção 5. Publicar versões independentes ou espelhos gratuitos exige permissão separada.
- É possível oferecer uma edição proprietária se houver direitos suficientes. Os direitos já concedidos continuam conforme os termos aplicáveis.

A CULA não exige DRM, telemetria, ativação ou publicação das modificações privadas. A classificação adequada é *source available* quando o código está disponível. As restrições impedem classificá-la como licença open source segundo a OSI.

Consulte os [casos de uso](CASES.md) e as [questões para revisão jurídica](REVIEW.md). Para distribuição no Québec, valide o texto em francês e o processo de contratação, inclusive os documentos anexos. A existência de uma tradução no GitHub, por si só, não comprova conformidade.
