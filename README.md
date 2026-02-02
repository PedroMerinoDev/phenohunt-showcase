# PhenoHunt App (Showcase) 🧬

> **Sistema de Apoio à Decisão Científica - Android Nativo**

**PhenoHunt** é uma ferramenta especializada desenhada para cientistas de campo (agrônomos e fenotipadores) que precisam tomar decisões de seleção complexas em ambientes offline. Ele embarca o **Motor Neuro-Simbólico ParaSense** diretamente no dispositivo (Edge AI).

[![Disponível no Google Play](https://play.google.com/intl/en_us/badges/static/images/badges/pt_badge_web_generic.png)](https://play.google.com/store/apps/details?id=com.phenohunt)

## Funcionalidades Chave

- **🛡️ 100% Offline-First:** Construído com SQLite e sincronização localizada. Zero dependência de nuvem para a lógica de decisão crítica.
- **🧠 Motor Lógico Embarcado:** Executa análise paraconsistente localmente na JVM (Android), permitindo decisões multicritério complexas em milissegundos.
- **⚡ Android Nativo:** Escrito em Java/Kotlin para máxima performance e integração com hardware.

## Destaques Técnicos

### Arquitetura
O app segue uma arquitetura rígida **MVVM (Model-View-ViewModel)** com **Repository Pattern** para abstração de dados.

- **Camada de Dados:** Room Database (SQLite) + Retrofit (Sync).
- **Camada de Domínio:** Integração com ParaSense Core (Lógica Java Pura).
- **Camada de UI:** Views Nativas / Material Design.

### O Desafio: Dados Subjetivos no Campo
Cientistas frequentemente discordam sobre a qualidade de um espécime.
- **Cientista A** avalia "Vigor" como 8/10.
- **Cientista B** avalia "Vigor" como 4/10.
- **Dados Ambientais** sugerem estresse hídrico.

O PhenoHunt agrega esses inputs em um **Reticulado de Decisão Unificado**, destacando o conflito para o pesquisador líder em vez de apenas tirar a média (o que esconderia a anomalia).

## Galeria

*(Espaço reservado para screenshots - Adicionar imagens na pasta /screenshots)*
- `Dashboard`: Visão geral dos ensaios de campo.
- `Reticulado de Decisão`: Visualizando o trade-off.
- `Mecanismo de Sync`: Tela de resolução de conflitos.

---
*Desenvolvido por [Pedro Merino](https://github.com/PedroMerinoDev)*
