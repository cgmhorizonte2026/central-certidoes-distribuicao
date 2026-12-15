# Central de Certidões Horizonte 2.9.5.16

Programa local para Windows, com Node.js/npm e Google Chrome.

## Instalação inicial
Execute PREPARAR-CENTRAL.cmd e use o atalho criado na Área de Trabalho.

## Já utiliza a Central?
Encerre o servidor antigo antes de copiar os arquivos. Se necessário, reinicie o computador uma vez e não abra a Central ainda. Copie o conteúdo desta pasta SOBRE a pasta atual, sem apagar data, .runtime ou documentos. Execute PREPARAR-CENTRAL.cmd uma vez. Preserve o mesmo navegador e perfil para manter o histórico.

## Uso diário
O atalho abre a Central sem CMD e verifica atualizações públicas a cada seis horas. Não precisa de login no GitHub, servidor próprio ou rede compartilhada. Cada computador mantém seus próprios dados. Atualizações aguardam consultas e gravações terminarem. Se estiver sem internet, continua usando a versão instalada.

Atualizar-Central.cmd verifica imediatamente. Reparar-Central.cmd é a opção de suporte quando o servidor não responde. Ela pede confirmação antes de reiniciar a instância identificada.

Logs: .runtime/desktop/update.log e server.log. Não compartilhe server.json, que contém um segredo local. PDFs permanecem no armazenamento já configurado; o pacote não contém documentos de empresas, perfis, senhas ou histórico de desenvolvimento.

Downloads: https://github.com/cgmhorizonte2026/central-certidoes-distribuicao/releases/latest

## Histórico de versões

### 2.9.5.16 — 15/12/2026

Ao terminar a fila ou clicar em **Parar**, a Central fecha também a aba em branco que abriu ao iniciar o Chrome assistido. A janela fecha se não houver outras abas. Durante a sequência de certidões, a janela permanece aberta.

### 2.9.5.15 — 15/12/2026

**Abrir todas as certidões válidas** inclui ao final o comprovante do Simples Nacional/SIMEI consultado no mês atual, inclusive para empresas não optantes. A data de anexação não renova a validade. A emissão do Simples continua individual.

### 2.9.5.14 — 15/12/2026

- **Consultas** substitui o nome da aba Nova consulta. **Emitir todas as certidões** mantém a fila Federal, FGTS, Trabalhista, Estadual e Municipal. A Central reaproveita os documentos conferidos com mais de cinco dias de validade. Na consulta individual, pede confirmação antes de renovar esses documentos.
- **Abrir todas as certidões válidas**, na barra do visualizador, prepara um PDF para impressão, incluindo as que vencem hoje. O critério é o prazo, independentemente da situação fiscal. O Simples permanece separado. Guarde os PDFs originais para autenticação.
- A impressão confere a integridade dos arquivos. Para registros antigos sem hash, verifica o CNPJ, o tipo e a validade no próprio PDF. Se houver arquivos com problemas, a prévia avisa e aguarda a confirmação. O lote não muda a origem registrada.
- No **Histórico**, use o campo superior para pesquisar por CNPJ com ou sem pontuação, razão social ou nome fantasia, inclusive sem acentos.
- O relatório destaca a validade com data, texto e cor. A consulta e o relatório usam o termo **Situação**.
- As abas assistidas permanecem abertas durante a fila e fecham ao término da consulta completa ou individual. As abas pessoais são preservadas.
- Goiás ganha leitura de certidões de débito inscrito em dívida ativa, inclusive prazo expresso em dias. A releitura dos documentos arquivados recupera campos ausentes. Aparecida de Goiânia tem acesso próprio e leitura de CNPJ junto ao rótulo e de datas por extenso com dia da semana.

### 2.9.5.13

- O comprovante do Simples vale para conferência apenas no mês e ano da consulta. Anexar o documento novamente não renova o prazo.
- A Federal aguarda etapas lentas e diferencia demora, erro do portal e cancelamento. Na Paraíba, a Central captura a resposta PDF original e lê os campos mesmo quando o download posterior devolve um formulário.
- Cadastro de João Pessoa, revisão dos serviços de MG, MS, MT, PA, PR, PI, RJ, RN e SE e descoberta de formulários incorporados e portais municipais com JavaScript.

### 2.9.5.12

- Identificação de matriz e filial. A Federal usa a matriz confirmada e verifica a abrangência para filiais. Os demais cartões mantêm o estabelecimento consultado.
- Emissão estadual assistida fora do Ceará, revisão de portais como Espírito Santo, Goiânia e Cariacica e captura da certidão exibida na página de Goiânia.
- Melhorias na leitura e origem dos documentos de São Paulo, na recuperação de downloads de SP e PE e na espera pelo resultado completo do Simples e SIMEI.

### 2.9.5.6 a 2.9.5.11

| Versão | Alteração |
| --- | --- |
| 2.9.5.11 | Reconstrução do histórico a partir dos documentos arquivados. |
| 2.9.5.10 | Recuperação da leitura dos arquivos e da origem no relatório. |
| 2.9.5.9 | Leitura da situação e validade da municipal de Porto Alegre. |
| 2.9.5.8 | Reconhecimento da certidão estadual do RS pela raiz do CNPJ quando a abrangência é explícita. |
| 2.9.5.7 | Versão do servidor em execução visível na barra lateral. |
| 2.9.5.6 | Captura estadual do RS e localização do portal de Porto Alegre. |

### 2.9.5.0 a 2.9.5.5

| Versão | Alteração |
| --- | --- |
| 2.9.5.5 | Portal de São Luís e descoberta de links publicados em texto pela prefeitura. |
| 2.9.5.4 | Leitura de PDFs do Maranhão baixados com extensão .jsf. |
| 2.9.5.3 | Captura assistida estadual, leitura de Caucaia e de tabelas municipais. |
| 2.9.5.2 | Descoberta de Várzea Alegre e Paramoti, com remoção de sessões expiradas dos links. |
| 2.9.5.1 | Distribuição de pacotes verificados por SHA-256. |
| 2.9.5.0 | Inicialização em segundo plano, atalho e atualização com recuperação de falhas. |

### Versões anteriores

A série 2.9.3 introduziu o arquivamento local, a captura municipal assistida, a impressão e o direcionamento por UF e município. Na série 2.9.4 foram aprimorados o cancelamento, a leitura de validade e de certidões positivas com efeito de negativa, além da retomada da segunda via federal e da identificação da versão em execução.
