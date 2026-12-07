# Central de Certidões Horizonte

Distribuição pública do programa para Windows. Cada computador executa sua própria instalação e mantém seus dados localmente. Não precisa de rede compartilhada nem login no GitHub.

[Baixar o pacote mais recente](https://github.com/cgmhorizonte2026/central-certidoes-distribuicao/releases/latest)

Baixe o arquivo **central-certidoes-VERSAO.zip** anexado à versão; os arquivos automáticos “Source code” deste repositório não contêm o programa.

Na primeira instalação, extraia o pacote e execute PREPARAR-CENTRAL.cmd. É necessário ter Node.js/npm e Google Chrome instalados.

Se já utiliza a Central, encerre o servidor antigo, copie os arquivos SOBRE a mesma pasta sem apagar data, .runtime ou documentos e execute PREPARAR-CENTRAL.cmd uma vez. Depois use o atalho: ele consulta este canal a cada seis horas e atualiza quando não há consulta ou gravação em andamento. Atualizar-Central.cmd força uma verificação.

Os pacotes contêm o código necessário para executar o programa e suas marcas visuais. Não contêm PDFs de empresas, histórico de consultas, perfis de navegador, credenciais nem o histórico do repositório de desenvolvimento.

O arquivo latest.json identifica o pacote aprovado e seu SHA-256. A execução das consultas permanece local; este repositório não recebe os documentos gerados.
