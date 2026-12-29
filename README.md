# Gestão de equipamentos de TI

A rotina `ZADMEQUITI`, em desenvolvimento para o **TOTVS Protheus**, tem como objetivo centralizar o controle de notebooks e celulares da empresa. A proposta é substituir planilhas paralelas por um processo padronizado, com validações e histórico por equipamento.

Ao consultar um patrimônio, a equipe de TI poderá identificar quem está com o equipamento, em qual filial ele se encontra, se está disponível para entrega e quais movimentações e alterações técnicas já ocorreram.

## Fluxo proposto

O equipamento entra no controle de TI pela inclusão manual na rotina ou pela classificação do bem no Ativo Fixo. A partir daí, o cadastro mostra a situação atual e o histórico preserva as movimentações anteriores.

```mermaid
flowchart TD
    A[Inclusão manual na rotina] --> C[ZT1 • Cadastro do equipamento]
    B[Classificação do bem no Ativo Fixo] --> C
    C --> D[Entrega, retorno, manutenção ou baixa]
    D -->|Atualiza a situação atual| C
    D -->|Registra a movimentação| E[ZT2 • Histórico de movimentações]
    C --> F[ZT3 • Especificações atuais]
    F -->|Ao alterar uma especificação| G[ZT4 • Histórico de alterações técnicas]
```

Os status previstos são **Disponível**, **Em uso** e **Em manutenção**. O diagrama prevê quatro operações sobre o equipamento.

| Operação | Registro esperado |
| --- | --- |
| Entrega | Identificar o colaborador que recebe o equipamento, a filial e o chamado de entrega. |
| Retorno por desligamento | Registrar a devolução, o colaborador que estava com o equipamento e o chamado de retorno. |
| Manutenção | Indicar que o equipamento está em manutenção e vincular o chamado de atendimento. |
| Baixa | Registrar a retirada do equipamento de circulação e preservar o histórico. |

Por exemplo, quando um notebook é devolvido e depois entregue a outro colaborador, a `ZT1` passa a mostrar o novo responsável. A `ZT2` permite consultar a devolução e a nova entrega separadamente. Se a equipe trocar o SSD nesse intervalo, a nova configuração ficará na `ZT3` e a troca será registrada na `ZT4`.

## Dados previstos

### ZT1 — Cadastro do equipamento

| Grupo | Informações |
| --- | --- |
| Identificação | Código do equipamento, tipo (notebook ou celular) e status atual. |
| Patrimônio | Código do ativo, número de patrimônio e data de aquisição, provenientes do cadastro de bens (`SN1`). |
| Responsável e localização | Matrícula e nome do colaborador, provenientes do cadastro de funcionários (`SRA`), e filial onde o equipamento está. |
| Controle de TI | Data de inclusão na rotina, ID do equipamento no Milvus e número do chamado de entrega, retorno por desligamento ou manutenção. |

### ZT2 — Movimentações do equipamento

Cada movimentação deve registrar a situação do equipamento naquele momento, com status, matrícula e nome do colaborador (`SRA`), filial, usuário que realizou a alteração e número do chamado. A sequência permite distinguir os movimentos do mesmo equipamento.

### ZT3 e ZT4 — Especificações e histórico técnico

A `ZT3` reúne as especificações atuais. A `ZT4` guarda o histórico das alterações técnicas. A tabela resume os campos indicados no diagrama para cada uma.

| Informação | ZT3 | ZT4 |
| --- | --- | --- |
| Memória RAM, memória ROM e matrícula do colaborador | Sim | Sim |
| Processador e armazenamento (SSD ou HD), para notebooks | Sim | Sim |
| Conta do Gmail, para celulares | Sim | Sim |
| Sistema operacional e chave do Windows | Sim | Não previsto |
| Senha de configuração do ESET | Por plataforma (celular ou Windows) | Alteração da senha |

**Ponto de atenção** — O tratamento das senhas do ESET e da chave do Windows ainda precisa ser definido. Recomenda-se restringir o acesso a esses dados e registrar no histórico apenas o evento de troca de senha, sem expor seu valor.

## Estado atual da implementação

- [`ZADMEQUITI.prw`](ZADMEQUITI.prw) define a rotina MVC com consulta, inclusão e alteração. O cabeçalho usa a `ZT1` e a grade de movimentações usa a `ZT2`. O vínculo é feito por filial e código do equipamento. A sequência da movimentação é automática e não pode ser editada na grade.
- [`AF240CLA.tlpp`](pontos-de-entrada/AF240CLA.tlpp) é o ponto de entrada ao final da classificação de bens. Hoje, a inclusão automática exige **grupo `0002` e produto `CDE0123`**. O código cria o equipamento na `ZT1` e o movimento inicial de sequência `0001` na `ZT2`, na mesma transação.
- O menu já referencia as ações de entrega, retorno, manutenção e baixa. A tela também oferece o botão de especificações. As funções acionadas por esses comandos e a implementação de `ZT3` e `ZT4` ainda não constam neste repositório.

Ainda é preciso definir a correspondência entre os códigos de status e os nomes do fluxo, além de como representar a baixa. O ponto de entrada grava inicialmente `ZT1_STATUS = "1"` e `ZT2_STATUS = "0"`, mas os fontes disponíveis não indicam o significado desses valores.

## Segunda fase — Assinatura eletrônica

Na entrega de um notebook a um novo colaborador, a proposta é encaminhar o documento de entrega para assinatura pelo **TOTVS Assinatura Eletrônica**. O modelo do documento e as regras de envio ainda precisam ser definidos.

_Referência da proposta — Diagrama do Visio “Gestão de equipamentos de TI - ZADMTIMV 2.vsdx”._
