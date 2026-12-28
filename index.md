# Política de privacidade — Image Size Analyzer

**RASCUNHO PARA REVISÃO E PUBLICAÇÃO.** Substitua os campos entre colchetes por dados reais, revise as práticas do responsável e a versão final do software. Este arquivo local não é uma URL pública e não deve ser informado como política no painel.

Responsável: [NOME OU RAZÃO SOCIAL]
Contato de privacidade: [E-MAIL OU CANAL PÚBLICO DE CONTATO]
Última atualização: [DATA]

## O que a extensão faz

O Image Size Analyzer analisa, a pedido do usuário, as imagens da página selecionada, compara dimensões com o espaço exibido e permite preparar cópias de imagens acessíveis. O processamento da análise e a geração de cópias ocorrem no navegador.

## Dados tratados

Para analisar uma página, a extensão lê seu endereço e informações das imagens e fundos encontrados, incluindo URLs, nomes, formatos, dimensões, atributos, tamanhos de arquivo quando disponíveis e, quando possível, prévias reduzidas. Esses dados podem revelar informações sobre a página analisada. O usuário escolhe quando iniciar a análise; a extensão não precisa ler o histórico geral de navegação.

## Uso e armazenamento

As informações são usadas para produzir o relatório, localizar imagens e permitir a edição solicitada. Relatórios, prévias e dados temporários do editor são guardados no armazenamento de sessão do navegador. Os registros vinculados às abas temporárias são removidos quando essas abas são fechadas; registros órfãos antigos podem ser limpos em operações posteriores. O navegador também controla a duração do armazenamento de sessão. A preferência de idioma e a dispensa do convite de apoio são guardadas localmente e persistem até serem alteradas ou removidas.

Ao exportar um CSV, parâmetros e fragmentos das URLs são omitidos por padrão; o usuário pode optar por incluí-los. O arquivo baixado passa a ser controlado pelo usuário.

## Requisições e terceiros

Ao percorrer a página, o carregamento sob demanda e a medição de recursos já carregados podem gerar requisições de acordo com as políticas da página. Ao abrir o editor, a extensão tenta buscar a URL direta da imagem no servidor de origem sem enviar cookies ou referenciador e sem seguir redirecionamentos automaticamente. Quando necessário, o Chrome pode solicitar ao usuário permissão para acessar o servidor específico. O servidor pode receber a requisição e dados técnicos de rede, como endereço IP, conforme suas próprias práticas. URLs HTTP não oferecem a mesma proteção de transporte que HTTPS.

A extensão contém links opcionais para serviços de terceiros, como apoio, avaliação e conversão de imagem. Ao abrir esses links, o usuário passa a interagir com os respectivos serviços e suas políticas. O código analisado não contém envio de relatórios para um servidor do desenvolvedor nem telemetria própria. [CONFIRMAR E COMPLETAR COM QUALQUER SERVIÇO OU COLETA DO RESPONSÁVEL NÃO VISÍVEL NO CÓDIGO.]

## Permissões

A extensão usa acesso temporário à aba ativa e execução de scripts para examinar a página escolhida; armazenamento para preferências e relatórios temporários; e a permissão de depuração para simular tamanhos de tela quando o usuário solicita a comparação entre dispositivos. O acesso a servidores de imagens é opcional e solicitado por origem quando necessário no editor.

## Controle e contato

O usuário pode fechar as abas de relatório e editor, limpar dados da extensão ou desinstalá-la pelas configurações do navegador e revogar permissões concedidas. Para dúvidas ou solicitações relativas à privacidade, entre em contato pelo canal informado acima.

## Alterações

Esta política pode ser atualizada para refletir mudanças na extensão ou nas práticas do responsável. A data da versão vigente será indicada no início desta página.
