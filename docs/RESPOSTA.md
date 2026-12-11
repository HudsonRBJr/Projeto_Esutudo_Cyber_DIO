# Resposta ao desafio de cibersegurança

Kali Linux e Medusa: minha jornada de aprendizagem e análise dos cenários

Aluno: Hudson Ribeiro Barbara Junior
Curso: Santander Cibersegurança do Zero à Prática - DIO
Data: 11 de dezembro de 2026

### Apresentação da minha resposta

Recorte da jornada: os 19 cursos anteriores ao projeto Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux, distribuídos nos quatro blocos apresentados a seguir.

Ao longo dos estudos, compreendi que uma auditoria de segurança exige mais do que conhecer o nome de uma ferramenta. É necessário entender o serviço, organizar as verificações e interpretar o que cada resposta realmente demonstra. Nesta atividade, reuni esse aprendizado para analisar ataques por dicionário em FTP e no DVWA, além de enumeração de usuários e password spraying em SMB.

O ponto que mais me interessa é a relação entre o funcionamento da autenticação e as decisões de proteção. Na minha avaliação, entender como um acesso pode ser tentado ajuda a perceber falhas que uma análise superficial de configurações deixaria passar. Por isso, apresento minhas explicações, opiniões e conclusões junto de exemplos técnicos comentados.

### Contexto da parte prática

Estudei os conteúdos relacionados ao desafio, mas não consegui realizar a etapa prática porque o computador disponível não possui recursos suficientes para executar as máquinas virtuais exigidas. Essa limitação impediu a reprodução do laboratório com Kali Linux e Metasploitable 2. Utilizei, então, a alternativa de documentação detalhada prevista na atividade para demonstrar o que aprendi.

As reflexões deste arquivo se referem aos estudos realizados. Os comandos e as listas do anexo explicam os procedimentos, enquanto a confirmação de acessos e os resultados de execução dependerão da futura reprodução do laboratório.

## 1. IA, agentes e minha forma de estudar

Bloco estudado: Potencializando Sua Jornada com Inteligência Artificial e Agentes.

| Curso da minha jornada | Minha interpretação e opinião |
| --- | --- |
| Boas vindas ao Bootcamp Santander Cibersegurança do Zero a Prática | As boas-vindas me ajudaram a organizar o propósito da formação. Considero importante ligar cada etapa à seguinte e transformar os estudos em uma explicação que outra pessoa consiga acompanhar, inclusive na documentação de um projeto. |
| Fundamentos da IA Moderna: Machine Learning, LLMs, IA Generativa e Agentes | Distinguir Machine Learning, LLMs, IA generativa e agentes ampliou meu interesse pelo funcionamento das soluções. Na minha avaliação, conhecer esses termos ajuda a fazer perguntas melhores e a revisar as limitações de uma resposta automatizada. |
| Potencializando Seus Estudos e Carreira com IA (Chatbots, Copilotos e Agentes) | Vejo chatbots, copilotos e agentes como recursos para comparar explicações e estruturar dúvidas. O uso que considero mais produtivo é aquele em que consigo justificar a resposta obtida e conferir suas referências antes de aplicar uma orientação técnica. |
| Introdução à Engenharia de Prompts | Aprendi a valorizar pedidos com objetivo, contexto e limites. Para estudar este desafio, por exemplo, considero mais útil pedir a explicação de um parâmetro e de seu efeito do que receber uma sequência de comandos sem entender as escolhas. |
| DIO Agent: Nunca Mais Estude Sozinho | O DIO Agent me fez pensar no valor de ter apoio para revisar um assunto durante a formação. O que mais me interessa nesse tipo de recurso é a possibilidade de aprofundar o raciocínio e conferir se consigo explicar o tema com minhas palavras. |

### Como esse bloco se conecta à atividade

A opinião que formei nesse bloco é que a IA pode apoiar a organização do estudo e a revisão técnica, desde que eu mantenha a capacidade de conferir e explicar as respostas. Levo isso para o Medusa na leitura dos parâmetros e na interpretação dos resultados, sem transformar uma sugestão automatizada em uma conclusão pronta.

## 2. Linux, arquivos e contas de acesso

Bloco estudado: O Essencial Sobre Linux e Máquinas Virtuais.

| Curso da minha jornada | Minha interpretação e opinião |
| --- | --- |
| Introdução ao Sistema Operacional Linux | O estudo do Linux deu contexto ao ambiente usado em auditoria. Entendi melhor a importância de reconhecer o sistema, os diretórios e o terminal antes de interpretar o comportamento de uma ferramenta como o Medusa. |
| Instalando o Linux | O conteúdo sobre instalação reforçou, para mim, a necessidade de planejar o ambiente e sua compatibilidade. A limitação de recursos do computador para as duas VMs tornou essa preocupação concreta neste desafio, embora o conteúdo tenha sido estudado. |
| Acesso Remoto a Máquinas Linux | O acesso remoto me levou a relacionar conectividade e autenticação. Considero importante distinguir um problema de rede, um serviço indisponível e uma credencial rejeitada, porque essas situações exigem explicações e providências diferentes. |
| Manipulando Arquivos no Linux | O estudo de arquivos se conecta diretamente à preparação de wordlists e à organização de registros. Minha opinião é que nomes claros, caminhos consistentes e entradas revisadas ajudam tanto na reprodução de um teste quanto na qualidade da documentação. |
| Gerenciando Usuários no Linux | O gerenciamento de usuários me ajudou a separar identidade de permissão. Uma conta autenticada pode ter acesso limitado; por isso, considero necessário verificar quem entrou e o que essa identidade pode fazer antes de concluir o impacto de uma falha. |

### Como esse bloco se conecta à atividade

Esse bloco aproximou o desafio de uma base concreta: sistema operacional, conexão, arquivos e contas. Para mim, saber explicar esses elementos é o que torna um comando de auditoria compreensível. A execução das duas VMs continua dependendo de equipamento adequado, mas a relação entre os conceitos já pode ser documentada.

## 3. Fundamentos que deram sentido à segurança

Bloco estudado: Fundamentos de Cibersegurança.

| Curso da minha jornada | Minha interpretação e opinião |
| --- | --- |
| Princípios da Cibersegurança | Os princípios da cibersegurança deram base à minha análise de confidencialidade, integridade e disponibilidade. Hoje, procuro relacionar uma falha a suas consequências e ao recurso protegido, para que a recomendação tenha uma finalidade clara. |
| Conceitos e Práticas de Sistemas Operacionais e Máquinas Virtuais | O conteúdo de sistemas operacionais e VMs mostrou a importância de compreender o isolamento e as condições de execução. Na minha avaliação, um laboratório exige escolhas de rede, recursos e recuperação coerentes com o objetivo do estudo. |
| Fundamentos de Redes de Computadores | Os fundamentos de redes ajudaram a ligar endereço, porta e serviço. Essa relação é essencial para mim ao interpretar uma varredura: encontrar uma porta é uma informação inicial, enquanto a conclusão sobre o serviço depende de verificações adicionais. |
| Introdução à Deep Web e Anonimato | O tema Deep Web e anonimato ampliou minha atenção à privacidade e à exposição de informações. A reflexão que levo para o pentest é a necessidade de manter autorização, finalidade e responsabilidade mesmo quando se discute anonimato. |

### Como esse bloco se conecta à atividade

O aprendizado que mais valorizo nessa etapa é relacionar funcionamento e consequência. O mesmo teste pode envolver exposição de dados, permissões indevidas ou interrupção de acesso. Considero que a justificativa de uma defesa deve indicar qual desses problemas ela pretende reduzir e como sua aplicação seria conferida.

## 4. O caminho do pentest até este projeto

Bloco estudado: Pentest e Análise de Vulnerabilidades.

| Curso da minha jornada | Minha interpretação e opinião |
| --- | --- |
| Fundamentos de Testes de Invasão (Pentest) | O pentest passou a fazer mais sentido para mim como uma investigação com objetivo e escopo. O que mais valorizo é conseguir ligar a pergunta inicial, o procedimento adotado e a conclusão sustentada pelas evidências. |
| Introdução à Coleta e Análise de Segurança Cibernética | A coleta e a análise me fizeram valorizar a origem e o contexto de cada informação. Para este desafio, isso significa diferenciar os dados planejados para uma wordlist dos usuários que uma enumeração realmente viesse a revelar. |
| Tópicos em Engenharia Social | A engenharia social ampliou minha atenção à exposição das contas e às decisões humanas. Na minha opinião, uma análise de autenticação precisa considerar orientação, confiança e recuperação, além das configurações do serviço. |
| Conceitos e Técnicas de Varredura de Rede | A varredura de rede conecta os fundamentos de redes à identificação da superfície de teste. Considero essa preparação decisiva para escolher o módulo adequado e evitar que um erro de alvo ou de serviço comprometa a interpretação. |
| Princípios de Enumeração e Exploração de Vulnerabilidades | A enumeração e a exploração reforçaram minha atenção à diferença entre indício e confirmação. Um nome de usuário, uma porta aberta e uma autenticação aceita são informações distintas; cada conclusão precisa permanecer ligada ao que foi verificado. |

### Como esse bloco se conecta à atividade

Ao chegar ao projeto com Medusa, conecto essas etapas em uma sequência: delimitar o ambiente, identificar os serviços, organizar as informações, avaliar a autenticação e fundamentar a recomendação. Esse encadeamento é o que mais me interessa na atividade e explica o foco técnico da minha resposta.

## 5. Meu entendimento das ferramentas e do ambiente

Compreendi o Kali Linux como a estação que reúne as ferramentas de auditoria e o [Medusa](https://www.kali.org/tools/medusa/) como o programa que automatiza tentativas de autenticação por módulos. O [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/) é o alvo intencionalmente vulnerável, e o [DVWA](https://github.com/digininja/DVWA) fornece o exercício web. Essa divisão de funções ajuda a explicar o cenário sem atribuir à ferramenta capacidades que dependem do serviço e de sua configuração.

| Elemento | O que representa na atividade | Como interpreto seu uso |
| --- | --- | --- |
| Kali Linux | Ambiente de auditoria. | Organização dos recursos de análise. |
| Medusa | Automação de autenticações. | Repetição controlada, com parâmetros explícitos. |
| Metasploitable 2 | Alvo vulnerável de treinamento. | Contexto próprio para examinar falhas. |
| DVWA | Aplicação web didática. | Estudo do formulário e da sessão. |
| VirtualBox | Execução e rede das duas VMs. | Separação entre origem e alvo. |

### Por que a rede isolada importa

O enunciado menciona host-only. A [documentação da Oracle](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html) diferencia esse modo de Internal Network: Host-only permite a comunicação das VMs entre si e com o hospedeiro, enquanto Internal Network comunica as VMs participantes. Para este desafio, interpreto Host-only como o modo de referência, sem adaptadores adicionais que exponham o alvo a outras redes.

A organização estudada considera as duas VMs na mesma rede, conferência dos IPs, desativação de conexões extras na fase de laboratório e snapshots antes de alterações. O endereço 192.168.56.20, utilizado nos anexos, serve somente para representar a VM-alvo.

### Minha avaliação sobre a limitação encontrada

A insuficiência de recursos do computador mostrou que o planejamento de um laboratório também envolve condições de execução. Ela não altera os conceitos estudados, mas impede a confirmação prática do comportamento. O aprendizado que consigo apresentar agora é a explicação do método; a etapa que pretendo retomar é confrontar essa explicação com respostas reais do ambiente.

## 6. O que compreendi nos três cenários

### FTP: a simplicidade da tentativa e o risco da repetição

No FTP, o aspecto que mais me chamou a atenção foi a combinação entre um serviço alcançável e uma credencial previsível. O módulo [FTP do Medusa](https://jmk-foofus.github.io/medusa/medusa-ftp.html) permite estudar esse fluxo. Duas contas e quatro senhas formam oito pares distintos para análise; isso explica a lógica do dicionário, sem representar uma busca por todas as senhas possíveis.

Na minha opinião, esse cenário deixa claro por que manter uma senha padrão é uma decisão de risco. Ao mesmo tempo, uma indicação de sucesso precisaria ser confirmada com a mesma conta em uma sessão manual. Acesso anônimo ou uma sessão de outra identidade não resolveriam essa verificação.

### DVWA: interpretar o formulário faz parte do teste

O estudo do DVWA ampliou minha atenção para o caminho que a requisição percorre. A tela inicial de login e a página Brute Force têm funções diferentes. No [nível Low da referência consultada](https://github.com/digininja/DVWA/blob/master/vulnerabilities/brute/source/low.php), o exercício usa os campos username e password por GET. A sessão externa da aplicação também precisa estar válida.

O aprendizado mais relevante para mim foi que HTTP 200 não demonstra, sozinho, que uma senha foi aceita. Uma sessão expirada, uma página diferente ou um texto de falha mal definido podem distorcer a interpretação. Prefiro um procedimento que confirme o conteúdo protegido a um relatório que apenas repita a palavra sucesso exibida por uma ferramenta.

### SMB: uma mesma senha pode distribuir o risco

No SMB, compreendi a diferença entre identificar usuários e autenticar uma conta. A enumeração fornece informações; o password spraying testa uma senha candidata contra várias identidades. O [MITRE ATT&CK](https://attack.mitre.org/techniques/T1110/003/) descreve esse padrão. No exemplo do anexo, três contas e uma senha representam três pares distintos.

Considero esse cenário especialmente interessante porque mostra que a defesa precisa observar relações entre tentativas. Poucas falhas em cada conta podem formar uma sequência relevante quando vistas em conjunto. Bloquear apenas uma identidade depois de muitas falhas não resolve toda essa análise.

## 7. Minha opinião e minhas conclusões sobre a jornada

A principal conclusão que tiro é que aprender a explicar um teste muda a forma de avaliar sua qualidade. Hoje, considero essencial saber por que determinado módulo foi escolhido, o que as entradas representam e qual evidência sustentaria a conclusão. Essa é a contribuição que busquei demonstrar nesta resposta.

### Quais medidas eu priorizaria

| Prioridade que adoto | Justificativa |
| --- | --- |
| Retirar senhas padrão e contas desnecessárias | Reduzir condições previsíveis de acesso indevido. |
| Restringir o alcance dos serviços | Limitar quais origens precisam chegar ao FTP e ao SMB. |
| Controlar repetição e adotar MFA onde houver suporte | Diminuir a dependência de uma única senha. |
| Correlacionar eventos e confirmar acessos | Produzir uma análise que possa ser explicada e revisada. |

Essas prioridades dialogam com as orientações da [OWASP sobre autenticação](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html). Eu também avaliaria o funcionamento para o usuário legítimo, pois uma defesa que bloqueia indiscriminadamente pode prejudicar a disponibilidade. A melhoria precisa ser conferida no fluxo real, em vez de ser presumida pela existência de uma configuração.

### Como relaciono isso ao contexto de formação

Na sequência que estudei, o bloco de IA e agentes ajudou a organizar as perguntas; Linux deu contexto aos arquivos e às contas; os fundamentos esclareceram os riscos; e o pentest relacionou reconhecimento, análise e validação. Minha opinião é que essa ligação entre os 19 cursos anteriores e o desafio torna a documentação uma forma útil de demonstrar compreensão.

### O que levo e o que pretendo aprofundar

Levo desta etapa uma visão mais organizada da relação entre serviço, credencial e validação. O conhecimento técnico me interessa principalmente quando permite justificar uma decisão de proteção. Quando houver equipamento adequado, quero reproduzir o laboratório, conferir os acessos com os critérios estudados e comparar o comportamento antes e depois de uma medida de defesa.

A dificuldade com o computador interrompeu a prática, mas não o estudo. Esta resposta apresenta o entendimento que construí até o desafio e os exemplos necessários para explicar o procedimento. Ela atende à alternativa documental do enunciado, com reflexão pessoal e fundamentação técnica.

## Anexo A. Ambiente, listas e exemplo FTP

A organização técnica dos exemplos torna mais claro o que cada etapa pretende verificar. Eles são referências comentadas para o laboratório, cuja execução foi impedida pela insuficiência de recursos do computador.

O ambiente estudado utiliza duas VMs no VirtualBox, Kali como origem e Metasploitable 2 como alvo, conectadas à mesma rede Host-only. A montagem envolve importar o Kali, extrair o disco do Metasploitable e associá-lo a uma VM compatível, selecionar a rede comum e conferir os endereços. Durante o laboratório, os demais adaptadores ficam desabilitados e snapshots permitem retornar ao estado inicial.

```bash
# Exemplos de identificação e consulta às ferramentas
ip -br addr
ip route
medusa -V
medusa -d
medusa -M ftp -q
medusa -M web-form -q
medusa -M smbnt -q
nmap -sT -sV -p 21,80,139,445 192.168.56.20
```

Os endereços são ilustrativos. A opção [-p do Nmap](https://nmap.org/book/man-port-specification.html) limita as portas. No Medusa, -M seleciona o módulo, -u e -p indicam valores únicos, -U e -P indicam arquivos e -t 1 define uma tentativa concorrente, sem estabelecer intervalo fixo entre logins. A opção -r se refere a repetição de conexão.

| Arquivo em wordlists/ | Conteúdo didático |
| --- | --- |
| usuarios_ftp.txt | msfadmin; ftp_teste |
| senhas_ftp.txt | 123456; password; msfadmin; Lab@123 |
| senhas_web.txt | 123456; senhaerrada; password; admin123 |
| usuarios_smb.txt | msfadmin; aluno_lab; visitante_lab |
| senha_spray.txt | Lab@2026 |

Cada entrada ocupa uma linha no arquivo. As contas adicionais são fictícias e as listas não utilizam dados vazados. Na futura execução, os nomes precisam corresponder a contas de teste autorizadas.

```bash
medusa -h 192.168.56.20 \
  -U wordlists/usuarios_ftp.txt \
  -P wordlists/senhas_ftp.txt -M ftp -t 1
```

FTP: dois usuários e quatro senhas correspondem a oito pares distintos planejados, sem contar novas tentativas de conexão. A confirmação seria feita com ftp 192.168.56.20, senha no prompt e leitura autorizada com pwd e ls, encerrando com bye.

## Anexo B. Exemplo comentado do DVWA

O fluxo estudado pressupõe login externo no DVWA, seleção de DVWA Security em Low e abertura da página Brute Force. Antes da automação, é necessário comparar uma conta de teste conhecida e uma tentativa inválida, conferindo o método, os campos e o texto de falha nas ferramentas do navegador.

```bash
medusa -h 192.168.56.20 -u admin \
  -P wordlists/senhas_web.txt -M web-form -t 1 \
  -m FORM:"dvwa/vulnerabilities/brute/" \
  -m FORM-DATA:"get?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=SESSAO_LOCAL; security=low"
```

O exemplo segue o módulo [web-form](https://jmk-foofus.github.io/medusa/medusa-web-form.html) e sua [implementação de referência](https://sources.debian.org/src/medusa/2.2-7/src/modsrc/web-form.c/). FORM é apresentado sem a barra inicial; FORM-DATA define GET e coloca os campos de usuário e senha primeiro. O Medusa insere os valores candidatos nesses campos. O parâmetro Login pertence ao exercício Brute Force considerado.

SESSAO_LOCAL representa o PHPSESSID da própria sessão do laboratório. É um marcador explicativo, e não um cookie real. O cookie mantém o contexto externo da aplicação; o nível Low é uma condição do exemplo. Uma versão antiga do DVWA pode exigir ajuste do caminho ou dos campos.

| Verificação | Interpretação |
| --- | --- |
| Quatro candidatas para admin | Quatro pares distintos no planejamento. |
| Texto de falha reconhecido | Rejeição no formulário correto. |
| Texto de falha ausente | Indicação a revisar, sem conclusão isolada de acesso. |
| Sessão expirada ou redirecionamento | Conferir o fluxo antes de avaliar a credencial. |
| Conteúdo protegido e mesma identidade | Critério de confirmação manual do par candidato. |

Tokens dinâmicos e alterações de sessão podem invalidar uma repetição simplificada. Um token CSRF trata de outro contexto de abuso e não substitui o controle de tentativas. A validação precisa observar o conteúdo e o estado da sessão, em vez de usar apenas o código HTTP.

## Anexo C. Enumeração e exemplo SMB

O [enum4linux com -U](https://www.kali.org/tools/enum4linux/) representa a consulta de usuários no alvo autorizado. Uma consulta negada indicaria restrição àquela forma de enumeração; não provaria que o serviço não possui contas.

```bash
enum4linux -U 192.168.56.20
```

O arquivo usuarios_smb.txt contém nomes didáticos. Em uma prática, seria necessário conferir a origem das contas e manter apenas identidades autorizadas, sem copiar cabeçalhos ou identificadores da saída do enumerador.

```bash
medusa -h 192.168.56.20 \
  -U wordlists/usuarios_smb.txt -p 'Lab@2026' \
  -M smbnt -m GROUP:LOCAL -t 1
```

O módulo [smbnt](https://jmk-foofus.github.io/medusa/medusa-smbnt.html) e GROUP:LOCAL representam a verificação de contas locais. A senha fornecida em -p é a mesma de senha_spray.txt. São três usuários e uma senha: três pares distintos previstos em uma rodada. Esse é o ponto que diferencia o exemplo de uma lista com várias senhas para cada conta.

```bash
smbclient -L //192.168.56.20 -U msfadmin
```

O [smbclient](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) auxilia a conferência manual com a senha no prompt. A análise precisa distinguir a conta autenticada, eventual sessão de convidado e as permissões de cada recurso. Erros de negociação de protocolo representam uma situação diferente de senha rejeitada; a compatibilidade com imagens antigas deve ser avaliada dentro da VM de treinamento.

### O que eu registraria ao retomar a prática

Eu registraria o alvo, as versões, as entradas e a autenticação confirmada, mantendo a conclusão limitada ao que o serviço demonstrasse.

A documentação de uma futura execução deve acompanhar suas condições e evidências próprias. Nesta entrega, o material apresentado consolida os estudos e explicita a limitação técnica informada, sem substituir o aprendizado por resultados de acesso que não puderam ser observados.

## Referências

Base de formação: trilha do curso, com os 19 cursos anteriores a este projeto apresentados nas páginas fornecidas pelo aluno. Os quatro blocos e a sequência foram mantidos nesta resposta. O enunciado fundamenta a alternativa de documentar estudos, reflexões e exemplos. As fontes técnicas abaixo complementam a interpretação dos cenários.

- [DIO. Santander Cibersegurança do Zero à Prática: trilha de formação](https://web.dio.me/track/bootcamp-santander-ciberseguranca-do-zero-a-pratica)
- [Kali Linux. Medusa: opções e módulos](https://www.kali.org/tools/medusa/)
- [Rapid7. Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [DVWA. Repositório oficial do projeto](https://github.com/digininja/DVWA)
- [Oracle. VirtualBox: Virtual Networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
- [Foofus Networks. Módulo FTP do Medusa](https://jmk-foofus.github.io/medusa/medusa-ftp.html)
- [Foofus Networks. Módulo Web-Form do Medusa](https://jmk-foofus.github.io/medusa/medusa-web-form.html)
- [Medusa. Código do módulo web-form, versão 2.2-7, distribuído pelo Debian](https://sources.debian.org/src/medusa/2.2-7/src/modsrc/web-form.c/)
- [DVWA. Brute Force: código do nível Low](https://github.com/digininja/DVWA/blob/master/vulnerabilities/brute/source/low.php)
- [Foofus Networks. Módulo SMBNT do Medusa](https://jmk-foofus.github.io/medusa/medusa-smbnt.html)
- [Kali Linux. Enum4linux](https://www.kali.org/tools/enum4linux/)
- [Samba. Manual do smbclient](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html)
- [Nmap. Port Specification and Scan Order](https://nmap.org/book/man-port-specification.html)
- [Nmap. Service and Version Detection](https://nmap.org/book/man-version-detection.html)
- [OWASP. Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP. Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
- [MITRE ATT&CK. Password Spraying, T1110.003](https://attack.mitre.org/techniques/T1110/003/)

Referências de formato verificadas em 11 de dezembro de 2026. A implementação web-form 2.2-7 é citada para explicitar o formato do exemplo; uma futura prática deverá conferir a ajuda local e a versão efetiva do DVWA.

