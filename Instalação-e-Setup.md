# Guia de Instalação Rápida (Quick Start)

Este guia apresenta as etapas necessárias para obter o CME Trâmites e preparar o ambiente de desenvolvimento, desde a instalação dos pré-requisitos até a verificação das ferramentas necessárias.

## 1. Pré-requisitos

Antes de começar, verifique se você possui os seguintes programas:

- **PHP:** linguagem principal utilizada no desenvolvimento e na execução do sistema.
- **Git:** necessário apenas se optar por clonar o repositório pelo terminal.
- **Navegador:** utilizado para acessar e testar a aplicação.
- **MySQL:** previsto como uma das opções de armazenamento de dados. O projeto também poderá utilizar SQLite ou arquivos, conforme a implementação.

O projeto também poderá utilizar **JavaScript** para implementar funcionalidades executadas no navegador. Não é necessária uma instalação separada dessa tecnologia para utilizá-la em aplicações web.

## 2. Obtendo o projeto

Existem duas maneiras de obter os arquivos do CME Trâmites.

### Opção 1: Download pelo GitHub

1. Acesse o [[repositório CME Trâmites](https://github.com/Mealissa1929/CME_tramites)](https://github.com/Mealissa1929/CME_tramites).
2. Clique no botão verde **Code**.
3. Selecione a opção **Download ZIP**.
4. Aguarde o download e extraia o arquivo ZIP para uma pasta do computador.

Após a extração, os arquivos do projeto estarão disponíveis localmente.

### Opção 2: Clonagem pelo Git

1. Abra o terminal do computador.
2. Navegue até a pasta onde deseja armazenar o projeto.
3. Execute o comando:

```bash
git clone https://github.com/Mealissa1929/CME_tramites.git
```

4. Entre na pasta do projeto:

```bash
cd CME_tramites
```

Após esses passos, o repositório estará disponível no computador.

## 3. Verificando a instalação do PHP

Para verificar se o PHP está instalado corretamente, abra o terminal e execute:

```bash
php -v
```

Esse comando exibe a versão do PHP instalada.

Para verificar as extensões disponíveis, execute:

```bash
php -m
```

Esse comando apresenta a lista de extensões habilitadas na instalação do PHP.

Caso o comando `php` não seja reconhecido, verifique se o PHP foi instalado corretamente e se seu caminho foi adicionado à variável de ambiente PATH do sistema.

## 4. Preparação do ambiente

Com o projeto obtido e o PHP instalado, o ambiente básico estará preparado para o desenvolvimento do CME Trâmites.

As configurações complementares de execução e armazenamento serão realizadas conforme os requisitos de utilização do framework.

---

**Pronto!** Com o repositório obtido e o PHP instalado, você terá o ambiente inicial preparado para trabalhar com o CME Trâmites.

[[voltar | CME Trâmites]]