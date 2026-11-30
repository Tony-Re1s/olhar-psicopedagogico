# Como contribuir

Este repositório é **público**. Qualquer coisa que entra aqui (código, comentário, exemplo, imagem, nome de
arquivo, mensagem de commit) pode ser lida por qualquer pessoa e continua no histórico mesmo depois de apagada.
Por isso, antes de qualquer alteração, valem as regras abaixo.

## Privacidade (obrigatório)

1. **Nenhum dado pessoal real**, em lugar nenhum do repositório: nomes de pessoas, clientes, alunos ou familiares,
   e-mails, telefones, endereços, bairros, CPF/CNPJ, dados bancários, valores financeiros reais, nomes de
   empresas ligadas a contratos pessoais, placas, fotos de pessoas.
2. **Exemplos e dados de teste são sempre fictícios.** Use nomes genéricos (Ana, Bruno, Lucas), e-mails do tipo
   `ana@exemplo.com`, CPF `000.000.000-00` e endereços inventados.
3. **Segredos ficam fora do código.** Chaves de API, tokens, senhas, URLs de banco de dados e endereços de apps
   que não são públicos vão para os *Secrets* (GitHub Actions / hospedagem) ou variáveis de ambiente, nunca no
   código nem no arquivo do workflow.
4. **Os registros do GitHub Actions são públicos.** Scripts que rodam nos workflows não imprimem nomes, e-mails,
   ids, endereços de apps nem detalhes de erro que possam conter dados. Use rótulos neutros ("app 1", "conta 2").
5. **Arquivos de dados não entram no repositório:** planilhas, CSV, exportações, backups e prints com dados reais.
   Prints de tela só com dados de demonstração.
6. **Mensagens de commit descrevem a mudança técnica**, sem citar pessoas, valores, clientes ou empresas.
7. **Imagens:** sem pessoas reais e sem metadados de localização (remova o EXIF de fotos de celular).

## Antes de enviar

- Revise o diff procurando dados pessoais, segredos e arquivos de dados.
- Em caso de dúvida sobre se algo é pessoal, trate como pessoal e deixe fora do repositório.
- Se um dado pessoal entrar por engano, avise o responsável pelo repositório antes de qualquer outra alteração:
  apagar num commit novo não remove do histórico.
