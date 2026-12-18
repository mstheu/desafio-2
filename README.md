# Documentação do Desafio: Ransomware e Keylogger Simulados

Dec 18, 2026 · @matheus

## Introdução e contexto do desafio

Este documento registra o estudo e a reflexão produzidos a partir do desafio de implementar, documentar e compartilhar um projeto prático em Python que simula o comportamento de dois tipos de malware — ransomware e keylogger — em ambiente controlado.

O objetivo aqui não é entregar código funcional desses malwares, e sim demonstrar o entendimento conceitual de como esses ataques funcionam, como exploram vulnerabilidades técnicas e humanas, e quais medidas de defesa e prevenção existem contra eles. Essa abordagem segue a própria flexibilidade proposta no desafio, que permite documentar em detalhes os estudos e aprendizados em vez de implementar os exemplos completos.

## Conceitos: como funciona um ransomware

Ransomware é um tipo de malware que restringe o acesso da vítima aos seus próprios dados, normalmente por meio de criptografia, e exige o pagamento de um resgate para liberar o acesso. Em linhas gerais, seu funcionamento segue estas etapas:

1. **Infecção**: o malware chega à máquina da vítima, geralmente por phishing, anexos maliciosos, downloads comprometidos ou exploração de vulnerabilidades no sistema.
2. **Varredura de arquivos**: o programa percorre o sistema de arquivos em busca de documentos, imagens, planilhas e outros tipos de arquivo valiosos para a vítima.
3. **Criptografia**: cada arquivo encontrado é cifrado com um algoritmo de criptografia (simétrica, assimétrica ou uma combinação das duas), tornando o conteúdo original inacessível sem a chave correspondente.
4. **Nota de resgate**: o malware exibe uma mensagem informando que os arquivos foram sequestrados, geralmente com instruções de pagamento (muitas vezes em criptomoeda) e um prazo.
5. **Persistência da ameaça**: em alguns casos, o ransomware também ameaça vazar os dados roubados caso o pagamento não seja feito (dupla extorsão).

No contexto de uma simulação segura e controlada, o mesmo conceito pode ser demonstrado usando arquivos de teste próprios e uma rotina que aplica e reverte a criptografia, sem qualquer propagação, exfiltração ou impacto fora do ambiente isolado.

## Conceitos: como funciona um keylogger

Um keylogger (registrador de teclas) é um software (ou, em alguns casos, dispositivo de hardware) que monitora e registra tudo o que é digitado no teclado de um dispositivo, sem o conhecimento do usuário. Seu funcionamento típico envolve:

1. **Captura de eventos de teclado**: o programa se conecta às rotinas do sistema operacional que processam cada tecla pressionada (hooks de teclado, no Windows, ou leitura de eventos de entrada, no Linux).
2. **Armazenamento local**: as teclas capturadas são salvas em um arquivo de log, geralmente em texto simples ou em um formato ofuscado para dificultar a detecção.
3. **Técnicas de furtividade**: para não ser percebido, o keylogger pode rodar em segundo plano sem interface visível, se registrar para iniciar junto com o sistema, e tentar se mascarar como um processo legítimo.
4. **Exfiltração dos dados**: periodicamente, o conteúdo capturado é enviado para fora da máquina da vítima — por e-mail, upload para um servidor remoto ou outro canal — permitindo que o atacante acesse senhas, mensagens e outras informações sensíveis digitadas.

A parte mais sensível desse malware, do ponto de vista de segurança, é justamente a combinação de captura silenciosa + envio automático dos dados para terceiros, pois é isso que transforma uma ferramenta de monitoramento em uma ameaça real à privacidade e à segurança da vítima.

## Como esses malwares exploram vulnerabilidades e brechas humanas

| Fator explorado | Ransomware | Keylogger |
| --- | --- | --- |
| Engenharia social | E-mails de phishing com anexos ou links maliciosos disfarçados de documentos legítimos | Links ou anexos que induzem a instalação de um “aplicativo útil” que na verdade é o monitor |
| Vulnerabilidades técnicas | Falhas não corrigidas em sistemas operacionais ou serviços expostos (ex.: portas RDP abertas) | Falta de controle de permissões, permitindo que qualquer programa capture eventos de teclado |
| Falta de atualização | Sistemas e softwares desatualizados sem os patches de segurança mais recentes | Sistemas sem antivírus ou EDR capazes de identificar comportamento anômalo |
| Comportamento do usuário | Clicar em links suspeitos, reutilizar senhas, ignorar alertas de segurança | Baixar programas de fontes não confiáveis, ignorar permissões solicitadas na instalação |
| Ausência de backups | Backups desatualizados ou armazenados no mesmo ambiente afetado, perdendo a proteção contra o sequestro | Não se aplica diretamente, mas a falta de segmentação de rede facilita a exfiltração dos dados capturados |

Em ambos os casos, a tecnologia por trás do ataque costuma ser simples; o que viabiliza o sucesso é, na maior parte das vezes, a combinação de uma falha técnica com um erro humano — é por isso que a defesa eficaz exige medidas técnicas e também educação do usuário.

## Reflexão sobre defesa e prevenção

**Antivírus e EDR (Endpoint Detection and Response)**\
Soluções de antivírus modernas não dependem só de assinaturas conhecidas de malware; usam análise comportamental para identificar padrões suspeitos, como um processo criptografando em massa arquivos do usuário ou um programa capturando eventos de teclado sem justificativa aparente. Isso é o que permite detectar até variantes novas de ransomware e keyloggers.

**Firewall e segmentação de rede**\
Um firewall bem configurado ajuda a impedir que um keylogger consiga exfiltrar os dados capturados para um servidor externo, bloqueando conexões não autorizadas de saída. A segmentação de rede também limita o alcance de um ransomware, dificultando que ele se espalhe de uma máquina infectada para o restante da rede corporativa.

**Sandboxing**\
Executar arquivos suspeitos em um ambiente isolado (sandbox) antes de permitir sua execução no sistema real é uma camada importante de defesa, especialmente contra anexos de e-mail e downloads de fontes não totalmente confiáveis. Esse é, inclusive, o mesmo princípio usado neste desafio: qualquer simulação de malware deve rodar isolada, sem contato com dados ou redes reais.

**Backups e política de recuperação**\
Contra ransomware especificamente, a defesa mais eficaz na prática costuma ser a prevenção combinada com backups regulares, armazenados offline ou em um local isolado da rede principal. Isso reduz drasticamente o poder de barganha do atacante, já que a vítima pode restaurar os dados sem pagar o resgate.

**Conscientização do usuário**\
Como a maioria dos ataques de ransomware e keylogger começa com engenharia social (phishing, links e anexos maliciosos), treinar os usuários para reconhecer esses sinais é tão importante quanto qualquer controle técnico. Isso inclui desconfiar de e-mails inesperados, verificar remetentes, evitar instalar programas de fontes não oficiais e manter o hábito de observar permissões solicitadas por aplicativos.

**Atualizações e gestão de vulnerabilidades**\
Manter sistemas operacionais e softwares atualizados fecha brechas técnicas conhecidas antes que possam ser exploradas, reduzindo a superfície de ataque disponível tanto para ransomware quanto para outros malwares.

## Conclusão e aprendizados

Estudar ransomware e keyloggers sob a ótica de como eles funcionam — e não de como construí-los para uso real — deixa claro que a maior parte do poder desses ataques vem da combinação de uma falha técnica simples com uma brecha humana (um clique, uma senha reutilizada, uma permissão concedida sem atenção).

Isso reforça que defesa em segurança da informação não é um único produto ou configuração, e sim um conjunto de camadas: prevenção técnica (atualizações, firewall, segmentação), detecção comportamental (antivírus/EDR), contenção (sandboxing), recuperação (backups) e, acima de tudo, o fator humano (conscientização e boas práticas do usuário). Nenhuma camada sozinha é suficiente; é a soma delas que reduz o risco de um ataque bem-sucedido.

Para o portfólio técnico, este documento serve como registro do raciocínio e da pesquisa por trás do desafio, demonstrando compreensão prática de dois dos vetores de ataque mais comuns hoje, sem reproduzir ferramentas ofensivas funcionais.
