# Kito Locações | Documentos em PDF

**Problema e público.** A equipe de locações precisa registrar informações que se repetem de um atendimento para outro, como o período da locação e os itens contratados. A aplicação concentra esse preenchimento em um formulário e organiza os dados em um modelo de PDF, sem exigir que a equipe formate cada arquivo à mão.

**Como funciona.** A interface tem uma entrada para gerar documentos e outra para visualizá-los. No formulário, a equipe pode informar o período, o valor e as quantidades de mesas e cadeiras. O JavaScript reúne esses campos e os transforma em um PDF com layout padronizado. O histórico do projeto também registra trabalho no texto de cláusulas e nos campos de assinatura.

**Como as partes se conectam.** O navegador exibe as telas e monta o arquivo. Separadamente, o repositório contém uma função de API preparada para salvar e listar registros em PostgreSQL. O código documenta o banco hospedado no Neon e a execução da função na Vercel. A presença dessa função não comprova que o armazenamento esteja funcionando no deploy atual.

**Tecnologias.** HTML monta o formulário, CSS controla a apresentação e JavaScript processa o preenchimento. A biblioteca jsPDF produz o arquivo no navegador. A função da Vercel usa o driver `pg` para consultar o PostgreSQL.

**Escopo fiscal.** O projeto gera PDFs de documentos. Embora uma tela use o rótulo “Nota Fiscal”, o código inspecionado não demonstra integração com a SEFAZ nem emissão fiscal oficial.
