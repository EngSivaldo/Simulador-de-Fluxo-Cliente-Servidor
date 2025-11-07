# 🌐 Simulador de Arquitetura Cliente/Servidor (Foco na Rede)

Este projeto é uma ferramenta visual e interativa que demonstra o fluxo de comunicação entre o **Cliente** (Front-end) e o **Servidor** (Back-end), detalhando como o trabalho é dividido e processado internamente em uma arquitetura de quatro camadas.

O objetivo principal é ilustrar a diferença entre a comunicação de rede (Cliente → Servidor) e o processamento interno (Servidor → Banco de Dados).

## 💡 Modelo de Arquitetura Visualizado

O simulador agrupa as camadas da seguinte forma:

| Componente   | Camadas Envolvidas          | Foco Principal                                                                 |
| :----------- | :-------------------------- | :----------------------------------------------------------------------------- |
| **CLIENTE**  | Camada 1: Apresentação (UI) | Inicia a Requisição HTTP e interpreta a Resposta.                              |
| **SERVIDOR** | Camadas 2, 3 e 4            | Recebe a Requisição, processa a lógica de negócio e gerencia o acesso a dados. |

### Fluxo Detalhado no Simulador:

1.  **Requisição (Ida):** O Cliente envia a Requisição HTTP (`🌐` - Pacote de Rede) para o Servidor.
2.  **Processamento Interno:** O Servidor divide o trabalho (Negócio → Persistência → Database).
3.  **Resposta (Volta):** O Servidor formula a Resposta (ex: Status 201) e a envia de volta ao Cliente (`✔️ - Confirmação HTTP`).

## 🚀 Como Testar

Este projeto é puramente Front-end (HTML, CSS e JavaScript) e pode ser executado em qualquer navegador.

### 1. Via GitHub Pages (Recomendado)

Acesse a demonstração online (o link será gerado após você configurar o GitHub Pages):

https://github.com/EngSivaldo
https://github.com/EngSivaldo/Simulador-de-Fluxo-Cliente-Servidor

### 2. Localmente

1. Clone este repositório.
2. Abra a pasta clonada e clique duas vezes no arquivo **`index.html`** para iniciá-lo no seu navegador.

## 🧪 Casos de Teste (Simulação de Falhas)

Use os seguintes cenários para ilustrar a robustez do Servidor:

| Status HTTP           | Tipo de Fluxo           | Dados de Teste                                               | Onde a Falha Ocorre              |
| :-------------------- | :---------------------- | :----------------------------------------------------------- | :------------------------------- |
| **201 (Sucesso)**     | Completo                | Dados válidos (Ex: Autor: José Silva, ISBN: 1234567890123)   | Nenhuma                          |
| **400 (Bad Request)** | Interrupção na Camada 2 | Digite **"Desconhecido"** no campo Autor.                    | **Camada de Negócio** (Servidor) |
| **409 (Conflict)**    | Interrupção na Camada 4 | Digite um ISBN que termine com **`000`** (Ex: 999999999000). | **Camada de Dados** (Database)   |

---

Feito com 💚 em JavaScript puro.
