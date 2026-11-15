# Web Clientes

**Interface Angular para o sistema de controle de clientes.**

O `web-clientes` é o front-end do projeto [api-clientes](https://github.com/Safforcks/api-clientes). A aplicação permite cadastrar, consultar, editar e excluir clientes em uma interface com tabela, contador de registros e formulários em modais.

O projeto integra **Angular, formulários reativos, signals, HttpClient e Bootstrap**. Os dados são enviados à API Java com Spring Boot, responsável pelo acesso ao PostgreSQL.

[Interface](#o-que-a-interface-oferece) · [Validações](#regras-dos-formulários) · [Integração HTTP](#comunicação-com-a-api) · [Banco de dados](#como-os-dados-são-armazenados) · [Execução](#como-executar) · [Fontes](#fontes-e-referências)

## Telas do projeto

Capturas preservadas da documentação original. Clique nas imagens para abrir os arquivos originais.

<p align="center">
  <a href="https://github.com/user-attachments/assets/9248fe40-045e-4c22-af26-dfa167aa9ed0">
    <img src="https://github.com/user-attachments/assets/9248fe40-045e-4c22-af26-dfa167aa9ed0" alt="Captura de tela do Web Clientes" width="100%" />
  </a>
</p>

<details>
<summary>Ver as outras três capturas de tela</summary>

<p align="center">
  <a href="https://github.com/user-attachments/assets/fd646de5-a483-40e3-aa55-5d8fc5557d68">
    <img src="https://github.com/user-attachments/assets/fd646de5-a483-40e3-aa55-5d8fc5557d68" alt="Segunda captura de tela do Web Clientes" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/user-attachments/assets/40f3d9e7-4e69-45b7-9afa-dd12bb3d5c6b">
    <img src="https://github.com/user-attachments/assets/40f3d9e7-4e69-45b7-9afa-dd12bb3d5c6b" alt="Terceira captura de tela do Web Clientes" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/user-attachments/assets/78f9b054-786e-407e-bce6-adf01e23b670">
    <img src="https://github.com/user-attachments/assets/78f9b054-786e-407e-bce6-adf01e23b670" alt="Quarta captura de tela do Web Clientes" width="100%" />
  </a>
</p>

</details>

## O que a interface oferece

A aplicação apresenta a tela **Sistema de controle de clientes**. As operações acontecem nessa mesma interface; o arquivo de rotas está vazio, sem páginas separadas para cada ação.

| Recurso | Funcionamento |
| --- | --- |
| Listagem | Carrega os clientes ativos ao inicializar o componente. |
| Tabela | Exibe nome, CPF, e-mail, telefone e botões de ação. |
| Contador | Mostra `clientes().length`, a quantidade de registros carregados na lista. |
| Cadastro | O botão **Adicionar cliente** abre o modal de cadastro. |
| Edição | O botão **Editar** busca os dados pelo ID e preenche o modal de edição. |
| Exclusão | O botão **Excluir** solicita confirmação antes de chamar a API. |
| Validação | Os formulários apresentam mensagens e desabilitam o envio enquanto estão inválidos. |
| Atualização da lista | Após uma operação de escrita bem-sucedida, realiza uma nova consulta à API. |

A quantidade exibida corresponde aos clientes retornados pela API. Ela não inclui os registros desativados no banco. Não há filtro, paginação ou ordenação adicional implementados na interface.

### Fluxo de cadastro

1. O usuário abre o modal e preenche nome, e-mail, CPF e telefone.
2. O formulário aplica as validações configuradas.
3. Ao enviar, `cadastrarCliente()` realiza um `POST`.
4. No sucesso, a interface apresenta a mensagem da API com `alert`.
5. O formulário é limpo com `reset()` e a listagem é consultada novamente.

### Fluxo de edição

1. O usuário escolhe **Editar** na linha do cliente.
2. `obterCliente(id)` executa um `GET` por ID.
3. Os dados recebidos preenchem `formEdicao` com `patchValue`.
4. O usuário altera os campos e envia o formulário.
5. `atualizarCliente()` realiza um `PUT`, apresenta a mensagem e recarrega a lista no sucesso.

O formulário de edição mantém o ID em um campo oculto. Esse valor é utilizado na URL da atualização.

### Fluxo de exclusão

1. O usuário seleciona **Excluir**.
2. O navegador apresenta `Deseja realmente excluir este cliente?` com `confirm`.
3. Se houver confirmação, o Angular envia o `DELETE`.
4. No sucesso, mostra a mensagem e consulta a lista novamente.

Cancelar a confirmação não envia a requisição. No back-end, a operação é uma **exclusão lógica**: a linha permanece no banco com `ativo = 0`.

## Regras dos formulários

As mesmas validações são aplicadas no cadastro e na edição, conforme [app.ts](src/app/app.ts).

| Campo | Regras no Angular | Exemplo de entrada |
| --- | --- | --- |
| Nome | Obrigatório e com pelo menos 6 caracteres. | `Cliente Exemplo` |
| E-mail | Obrigatório e aceito por `Validators.email`. | `cliente@example.com` |
| CPF | Obrigatório e com exatamente 11 dígitos numéricos. | `00000000000` |
| Telefone | Obrigatório e com exatamente 11 dígitos numéricos. | `21999990000` |

Os dados acima são ilustrativos. O CPF de exemplo não é válido: a aplicação verifica apenas o formato de 11 dígitos, sem calcular dígitos verificadores.

### Como a validação aparece na tela

Cada campo é associado a um `FormControl`. O template usa `touched` e `invalid` para mostrar a mensagem depois que o usuário interage com o campo. Os botões **Realizar cadastro** e **Salvar alterações** ficam desabilitados enquanto o respectivo formulário está inválido.

CPF e telefone utilizam a expressão `^[0-9]{11}$`. Portanto, devem ser informados sem pontos, traços, parênteses ou espaços.

Embora a mensagem visual do telefone mencione “pelo menos 11 números”, a expressão implementada exige **exatamente 11**. O comportamento descrito aqui segue o validador do código.

### Relação com as regras do back-end

As validações acima pertencem ao front-end. A API atual recebe os campos e depende principalmente das restrições da tabela:

- Nome: até 150 caracteres.
- E-mail: até 100 caracteres.
- CPF: até 11 caracteres.
- Telefone: até 15 caracteres.

Os formulários não possuem validadores de tamanho máximo para esses campos. O banco também não possui unicidade para CPF ou e-mail, então o cadastro não impede valores duplicados.

O nome não é normalizado com `trim()` pelo componente; o mínimo de 6 caracteres não equivale a verificar o conteúdo ou o nome completo.

## Comunicação com a API

### Endereços utilizados

| Parte | Endereço local |
| --- | --- |
| Front-end Angular | [http://localhost:4200](http://localhost:4200) |
| API de clientes | `http://localhost:8080/api/v1/clientes` |
| PostgreSQL, acessado pelo back-end | `localhost:5435` |
| pgAdmin, para administração | [http://localhost:5052](http://localhost:5052) |

O endereço da API está definido em `apiUrl`, dentro de [app.ts](src/app/app.ts). A configuração atual utiliza URL absoluta e não possui proxy de desenvolvimento nem arquivos de ambiente para selecionar o endereço.

O [app.config.ts](src/app/app.config.ts) registra `provideHttpClient()`, permitindo injetar `HttpClient` no componente.

### Mapeamento entre interface e endpoints

| Método do componente | Método HTTP | Rota | Resposta esperada |
| --- | --- | --- | --- |
| `ngOnInit()` | `GET` | `/api/v1/clientes` | Array JSON de clientes ativos. |
| `cadastrarCliente()` | `POST` | `/api/v1/clientes` | Mensagem em texto. |
| `obterCliente(id)` | `GET` | `/api/v1/clientes/{id}` | Objeto JSON para preencher a edição. |
| `atualizarCliente()` | `PUT` | `/api/v1/clientes/{id}` | Mensagem em texto. |
| `excluirCliente(id)` | `DELETE` | `/api/v1/clientes/{id}` | Mensagem em texto. |

As operações `POST`, `PUT` e `DELETE` usam `responseType: "text"`, pois o controller devolve mensagens, não objetos JSON. As consultas utilizam a interpretação JSON padrão.

Todas as chamadas são assinadas com `subscribe`. Após cadastro, edição e exclusão bem-sucedidos, o componente chama novamente `ngOnInit()` para atualizar a lista.

### Dados enviados e recebidos

O cadastro envia os valores de `formCadastro`:

```json
{
  "nome": "Cliente Exemplo",
  "email": "cliente@example.com",
  "cpf": "00000000000",
  "telefone": "21999990000"
}
```

A consulta retorna objetos como:

```json
{
  "id": "cbb1cf42-a098-4f13-8dc8-3371bc9a685c",
  "nome": "Cliente Exemplo",
  "email": "cliente@example.com",
  "cpf": "00000000000",
  "telefone": "21999990000"
}
```

O UUID é gerado pela API e tratado como string pelo front-end. Na edição, `formEdicao.value` também contém o ID, mas o controller utiliza o UUID informado na URL.

A entidade Java oculta `ativo` e `dataCadastro` com `@JsonIgnore`. Esses campos não são apresentados na tabela Angular.

### Respostas e erros no funcionamento atual

No sucesso das operações de escrita, o componente apresenta a mensagem recebida com `alert`. Não há callbacks de erro específicos nas chamadas HTTP do componente, nem indicador próprio de carregamento.

Por isso, uma lista vazia na tela não é suficiente para distinguir ausência de clientes de uma consulta que falhou. Em caso de problema, confira a aba **Network/Rede** e o console do navegador.

No contrato atual da API, editar ou excluir um cliente inexistente ou inativo retorna 404. A consulta por ID não encontrado retorna 200 sem objeto. O componente não implementa uma mensagem específica para esse último caso; o fluxo de edição foi construído para usar os IDs das linhas listadas.

### CORS

A API permite a origem `http://localhost:4200`. Execute o front-end nesse endereço para corresponder à configuração.

`http://127.0.0.1:4200`, outro protocolo ou outra porta são origens diferentes. Para outro ambiente, a configuração de CORS da API e o endereço `apiUrl` precisam corresponder à implantação.

O CORS permite a comunicação entre origens no navegador; ele não representa autenticação. A solução atual não envia token de acesso nem possui tela de login.

## Como os dados são armazenados

O front-end não possui conexão JDBC nem credenciais do PostgreSQL. O caminho dos dados é:

1. A interface captura ou solicita os dados por HTTP.
2. O controller da API recebe a requisição.
3. O repositório Java executa SQL parametrizado no PostgreSQL.
4. A API devolve o resultado para o Angular atualizar a tela.

O signal `clientes` mantém a lista em memória durante a execução da interface. Não há persistência de clientes em `localStorage` ou `sessionStorage`; ao recarregar a página, os dados são buscados novamente na API.

### Estrutura persistida pela API

O banco `bd-apiclientes` contém a tabela `clientes`:

| Coluna | Tipo PostgreSQL | Função |
| --- | --- | --- |
| `id` | `UUID` | Chave primária, gerada no cadastro pela API. |
| `nome` | `VARCHAR(150) NOT NULL` | Nome do cliente. |
| `email` | `VARCHAR(100) NOT NULL` | E-mail. |
| `cpf` | `VARCHAR(11) NOT NULL` | CPF em texto, preservando zeros iniciais. |
| `telefone` | `VARCHAR(15) NOT NULL` | Telefone em texto. |
| `datacadastro` | `TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | Data e hora geradas no banco. |
| `ativo` | `INT DEFAULT 1` | Status utilizado na exclusão lógica. |

As consultas da API retornam somente registros com `ativo = 1`. O `DELETE` altera esse valor para `0`, sem apagar fisicamente a linha.

O esquema, o Docker Compose e a configuração JDBC pertencem ao repositório [api-clientes](https://github.com/Safforcks/api-clientes). Consulte seu [README](https://github.com/Safforcks/api-clientes/blob/main/README.md) e o [schema.sql](https://github.com/Safforcks/api-clientes/blob/main/src/main/resources/scripts/schema.sql) para os detalhes do banco.

As credenciais ficam no ambiente do back-end e do banco; não precisam ser configuradas no projeto Angular.

## Organização do front-end

| Arquivo | Responsabilidade |
| --- | --- |
| [src/main.ts](src/main.ts) | Inicializa a aplicação com `bootstrapApplication`. |
| [src/app/app.config.ts](src/app/app.config.ts) | Configura o HttpClient, o roteador e os listeners globais de erro. |
| [src/app/app.ts](src/app/app.ts) | Componente principal: estado, formulários e chamadas à API. |
| [src/app/app.html](src/app/app.html) | Tabela, contador, modais, mensagens e eventos dos formulários. |
| [src/app/app.css](src/app/app.css) | Arquivo de estilos do componente, atualmente vazio. |
| [src/app/app.routes.ts](src/app/app.routes.ts) | Configuração de rotas, atualmente sem rotas cadastradas. |
| [src/styles.css](src/styles.css) | Arquivo de estilos globais. |
| [src/index.html](src/index.html) | Documento HTML que contém `app-root`. |
| [angular.json](angular.json) | Configura build, servidor de desenvolvimento, testes e recursos Bootstrap. |
| [package.json](package.json) | Dependências e scripts npm. |
| [package-lock.json](package-lock.json) | Versões resolvidas das dependências. |
| [src/app/app.spec.ts](src/app/app.spec.ts) | Testes do componente incluídos no projeto. |

### Formulários, estado e template

O componente importa `ReactiveFormsModule` e utiliza dois grupos independentes: `formCadastro` e `formEdicao`. `formControlName` associa os campos visuais aos controles.

O estado da listagem é `clientes = signal<any[]>([])`. O template utiliza `clientes()` para ler os valores e `@for` para montar as linhas. As mensagens de validação são condicionadas com `@if`.

As requisições estão diretamente no componente `App`; não há um serviço HTTP separado no código atual.

O Bootstrap é carregado pelo `angular.json`, incluindo CSS e `bootstrap.bundle.min.js`. Os modais são acionados pelos atributos `data-bs-toggle` e `data-bs-target` presentes no template.

## Como executar

### Requisitos

As dependências registradas no lockfile para Angular Core e Angular CLI declaram a faixa de Node.js:

```text
^20.19.0 || ^22.12.0 || >=24.0.0
```

Utilize uma versão compatível de Node.js e npm. O projeto declara `packageManager: npm@11.21.2`.

Para executar a solução completa, também são necessários os requisitos do back-end: JDK 21, Docker com Compose e o código de `api-clientes`.

Confira seu ambiente:

```bash
node --version
npm --version
java -version
docker compose version
```

### 1. Preparar a API e o banco

Clone o back-end:

```bash
git clone https://github.com/Safforcks/api-clientes.git
cd api-clientes
docker compose up -d
```

Aguarde os serviços iniciarem e execute o script de criação da tabela `clientes` no banco `bd-apiclientes`, conforme o [passo a passo da API](https://github.com/Safforcks/api-clientes/blob/main/README.md).

A tabela precisa ser criada manualmente: subir o Compose não executa automaticamente o script do repositório.

No Windows PowerShell, inicie o back-end:

```powershell
.\mvnw.cmd spring-boot:run
```

No Linux/macOS:

```bash
chmod +x mvnw
./mvnw spring-boot:run
```

Mantenha a API em execução na porta `8080`. O Compose inicia PostgreSQL e pgAdmin; o Java é executado separadamente.

### 2. Preparar o front-end

Em outro terminal, na pasta em que deseja clonar o front-end:

```bash
git clone https://github.com/Safforcks/web-clientes.git
cd web-clientes
npm ci
npm start
```

O `npm ci` instala as dependências conforme o lockfile. O script `npm start` executa `ng serve`, usando o CLI local do projeto; não é necessário instalar o Angular CLI globalmente para esse comando.

### 3. Acessar a interface

Abra [http://localhost:4200](http://localhost:4200). A inicialização do componente executa a consulta dos clientes.

Para utilizar outro endereço de back-end, ajuste `apiUrl` em `src/app/app.ts`. O projeto atual não faz essa troca automaticamente por variável de ambiente ou configuração de proxy.

## Comandos do projeto

| Comando | O que executa |
| --- | --- |
| `npm start` | Servidor de desenvolvimento com `ng serve`. |
| `npm run build` | Build com `ng build`; o padrão do projeto é a configuração de produção. |
| `npm run watch` | Build contínuo com configuração de desenvolvimento. |
| `npm test` | Testes configurados por `ng test`. |

O build utiliza `@angular/build:application`, com saída padrão em `dist/web-clientes`; os arquivos de navegador ficam no subdiretório `browser`. Confira o caminho informado pelo CLI após a compilação.

A configuração de produção utiliza hashing dos arquivos e limites de tamanho: o pacote inicial tem aviso em 500 kB e erro em 1 MB; estilos de componente têm aviso em 4 kB e erro em 8 kB.

O build não inicia a API nem o PostgreSQL. O endereço `apiUrl` permanece o valor definido no código, inclusive em uma compilação de produção.

### Testes existentes

O projeto declara Vitest e jsdom e configura o builder `@angular/build:unit-test`.

O arquivo `app.spec.ts` contém testes de criação do componente e de título. A verificação de título ainda procura `Hello, web-clientes`, enquanto o template da aplicação apresenta a interface de controle de clientes. Esse arquivo não constitui uma verificação do fluxo integrado de cadastro, edição e exclusão.

O teste também não configura explicitamente um substituto de `HttpClient` ou respostas simuladas da API. Não se deve interpretar a presença do arquivo como evidência de testes passando ou de cobertura das operações.

## Roteiro de conferência da solução

1. Com a API e o banco disponíveis, abra a interface e confira a consulta inicial.
2. Clique em **Adicionar cliente** e verifique que o envio fica desabilitado com campos inválidos.
3. Preencha nome com pelo menos 6 caracteres, um e-mail válido, CPF e telefone com 11 dígitos.
4. Conclua o cadastro e confira a mensagem, a nova linha e o contador.
5. Use **Editar**, altere um campo e confira a atualização após salvar.
6. Clique em **Excluir** e cancele; o registro deve permanecer.
7. Repita a exclusão e confirme; após o sucesso, o cliente deve deixar de aparecer.
8. Confira no banco que a linha permanece com `ativo = 0`.

Os exemplos de dados podem usar `Cliente Exemplo`, `cliente@example.com`, `00000000000` e `21999990000`. São dados fictícios; a validação de formato do CPF não verifica sua autenticidade.

## Diagnóstico de problemas

| Situação | O que conferir |
| --- | --- |
| Falha ao instalar dependências | Verifique a versão de Node.js, acesso ao registro npm e a mensagem exibida por `npm ci`. |
| A página abre, mas a lista está vazia | Confira a requisição GET na aba Network. Pode não haver clientes ativos ou a consulta pode ter falhado. |
| Conexão recusada na porta 8080 | Inicie o Java; subir somente o Compose não inicia a API. |
| Erro de CORS | Use `http://localhost:4200` e confira a origem liberada no back-end. |
| Cadastro ou edição retorna 500 | Verifique a resposta da API, comprimentos dos campos e a tabela no PostgreSQL. |
| CPF ou telefone não é aceito | Digite exatamente 11 números, sem máscara ou espaços. |
| Nome parece preenchido, mas o envio está desabilitado | Confira se possui pelo menos 6 caracteres e se os demais campos são válidos. |
| Modal não abre | Confira a instalação das dependências e o carregamento do bundle Bootstrap configurado em `angular.json`. |
| Cliente excluído ainda aparece no banco | É o comportamento esperado da exclusão lógica; confira `ativo = 0`. |
| A edição não carrega dados | Confira o GET por ID. Um registro inexistente ou desativado não retorna objeto no contrato atual. |
| `no configuration file provided` no Compose | Execute o comando na pasta `api-clientes`, onde está o arquivo Compose. |
| Teste de título não corresponde à tela | O teste versionado ainda contém a expectativa do texto inicial do Angular. |
| Interface publicada tenta acessar localhost | `apiUrl` está fixo no componente; o navegador utiliza o localhost da máquina de quem abriu a página. |

## Tecnologias e versões declaradas

| Tecnologia | Faixa no package.json | Uso |
| --- | --- | --- |
| Angular | `^21.2.0` | Componentes, forms, HTTP, signals e configuração da aplicação. |
| Angular CLI / Build | `^21.2.29` | Execução e compilação. |
| TypeScript | `~5.9.2` | Código do front-end. |
| Bootstrap | `^5.3.8` | Layout, tabela, botões e modais. |
| RxJS | `~7.8.0` | Observables das chamadas HTTP. |
| Vitest | `^4.0.8` | Infraestrutura de testes. |
| jsdom | `^28.0.0` | Ambiente DOM para testes. |

As faixas são as declaradas no `package.json`; as versões efetivamente resolvidas estão no `package-lock.json`. A persistência pertence à solução Java com Spring Boot e PostgreSQL 16, no repositório da API.

## Fontes e referências

O funcionamento descrito foi conferido nos arquivos do próprio front-end:

- [Componente principal, formulários, validadores e requisições](src/app/app.ts)
- [Template, tabela, modais e mensagens](src/app/app.html)
- [Configuração de HttpClient](src/app/app.config.ts)
- [Rotas](src/app/app.routes.ts) e [inicialização](src/main.ts)
- [Dependências e scripts](package.json), [lockfile](package-lock.json) e [configuração Angular](angular.json)
- [Testes versionados](src/app/app.spec.ts)

As regras de persistência e o contrato HTTP foram conferidos no back-end:

- [README da api-clientes](https://github.com/Safforcks/api-clientes/blob/main/README.md)
- [Controller e respostas HTTP](https://github.com/Safforcks/api-clientes/blob/main/src/main/java/br/com/software/api_clientes/controllers/ClienteController.java)
- [Repositório e exclusão lógica](https://github.com/Safforcks/api-clientes/blob/main/src/main/java/br/com/software/api_clientes/repositories/ClienteRepository.java)
- [Entidade e campos ocultos no JSON](https://github.com/Safforcks/api-clientes/blob/main/src/main/java/br/com/software/api_clientes/entities/Cliente.java)
- [Configuração CORS](https://github.com/Safforcks/api-clientes/blob/main/src/main/java/br/com/software/api_clientes/config/CorsConfiguration.java)
- [Esquema da tabela](https://github.com/Safforcks/api-clientes/blob/main/src/main/resources/scripts/schema.sql)
- [Docker Compose](https://github.com/Safforcks/api-clientes/blob/main/docker-compose.yml)

Documentação oficial para aprofundamento:

- [Angular — Formulários reativos](https://angular.dev/guide/forms/reactive-forms)
- [Angular — Validação de formulários](https://angular.dev/guide/forms/form-validation)
- [Angular — HttpClient](https://angular.dev/guide/http/making-requests)
- [Angular — Signals](https://angular.dev/guide/signals)
- [Angular — Build](https://angular.dev/tools/cli/build)
- [Angular — Publicação](https://angular.dev/tools/cli/deployment)
- [Bootstrap 5.3 — Modais](https://getbootstrap.com/docs/5.3/components/modal/)
- [npm — npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci)
