# Clima no Lab

Plataforma experimental para **aquisição e observação de dados ambientais em laboratório**.

O projeto integra sensores baseados em **ESP32**, uma **API em nuvem** e uma **interface web** para visualização e controle dos dados coletados.

O objetivo é fornecer uma infraestrutura simples para:

- monitoramento ambiental
- experimentação com sensores
- observação remota de dados
- integração com serviços web

---

# Arquitetura do sistema

```
ESP32 Sensor
     │
     │ WiFi
     ▼
API (Node.js / Express)
     │
     │ HTTP / JSON
     ▼
Banco de Dados (PostgreSQL)
     │
     ▼
UI Web (Dashboard)
```

Descrição:

| Componente | Função |
|------|------|
| Sensor ESP32 | Captura dados ambientais |
| API | Recebe e armazena dados |
| Banco de dados | Persistência das leituras |
| UI Web | Visualização e interação |

---

# Estrutura do repositório

Este repositório utiliza **Git Submodules** para organizar os componentes do sistema.

```
clima-no-lab
│
├── firmware-esp32
│   Firmware para captura de dados e envio para a API
│
├── api
│   Serviço web responsável por receber e armazenar os dados
│
├── ui
│   Interface web para visualização e configuração do sistema
│
└── README.md
```

Cada módulo possui seu próprio repositório e documentação.

---

# Componentes

## Firmware ESP32

Responsável por:

- leitura de sensores ambientais
- conexão WiFi (personal ou enterprise)
- envio de dados para API
- configuração via UART

---

## API

Serviço responsável por:

- receber dados dos sensores
- validar requisições
- armazenar dados no banco
- disponibilizar endpoints para visualização

---

## Interface Web (UI)

Interface web utilizada para:

- visualizar dados ambientais
- acompanhar leituras recentes
- futuramente configurar parâmetros dos sensores

---

# Clonando o projeto

Como o projeto utiliza **submodules**, é necessário clonar com a opção apropriada.

```
git clone --recurse-submodules https://github.com/seuusuario/clima-no-lab.git
```

Caso o repositório já tenha sido clonado:

```
git submodule update --init --recursive
```

---

# Atualizando submodules

Para atualizar os módulos:

```
git submodule update --remote
```

---

# Tecnologias utilizadas

- ESP32
- ESP-IDF
- Node.js
- Express
- PostgreSQL
- JavaScript
- HTML

---

# Objetivo do projeto

O **Clima no Lab** foi desenvolvido como uma plataforma experimental para:

- estudo de sensores ambientais
- integração com sistemas web
- desenvolvimento de aplicações IoT

O projeto prioriza simplicidade e modularidade para facilitar experimentação e expansão.

---

# Status

Projeto em desenvolvimento.

Componentes atualmente disponíveis:

- captura de dados via ESP32
- envio para API
- visualização básica via interface web

---

# Licença

Este projeto foi criado para fins educacionais.

O uso, modificação e redistribuição são permitidos livremente **desde que a autoria original seja mantida**.

Remover ou ocultar a autoria original é expressamente proibido. Caso a autoria seja removida, **você não tem permissão para usar este código em nenhuma forma**.