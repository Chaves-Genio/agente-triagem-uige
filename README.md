# 🩺 Agente Pré-Triagem de Sintomas — Uíge (Agente Nakama)

![Estado](https://img.shields.io/badge/Estado-Em%20Desenvolvimento-yellow?style=for-the-badge)
![Curso](https://img.shields.io/badge/UNIKIVI-Inteligência%20Artificial%20I-0f6e4f?style=for-the-badge)
![Canal](https://img.shields.io/badge/Canal-WhatsApp%20(Twilio)-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)

> **Agente de IA para pré-triagem inicial de sintomas, ajudando a comunidade do Uíge a identificar sinais de alarme e a saber quando e onde procurar atendimento médico urgente.**

---

## Sobre o Projecto

O **Agente Pré-Triagem de Sintomas — Uíge(Agente Nakama)** é um assistente conversacional desenvolvido no âmbito da disciplina de **Inteligência Artificial I** da **Universidade Kimpa Vita (UNIKIVI)**. 

Muitos cidadãos no Município do Uíge enfrentam dúvidas sobre a gravidade dos seus sintomas e sobre qual unidade sanitária procurar (posto de saúde do bairro vs. banco de urgência hospitalar). Este projecto utiliza inteligência artificial aliada a regras clínicas de segurança para oferecer uma orientação rápida, acessível e em linguagem simples directamente por uma web page.

### Objectivos Principais
- **Identificação imediata de bandeiras vermelhas:** Detectar sinais de emergência clínica (ex.: dificuldade respiratória, convulsões, dor torácica, hemorragias, febre em lactentes) e encaminhar de imediato para o Banco de Urgência.
- **Classificação por níveis de urgência:** Organizar os casos em três níveis claros (**Vermelho** — Emergência, **Amarelo** — Urgente, **Verde** — Não urgente / Cuidados em casa).
- **Encaminhamento local:** Indicar a unidade de saúde mais adequada no Município do Uíge (Posto de Saúde, Centro de Saúde, Maternidade ou Hospital) e o respectivo bloco/especialidade de atendimento.
- **Educação e prevenção:** Fornecer recomendações seguras de cuidados gerais (hidratação, repouso, uso de rede mosquiteira, solução de reidratação oral) sem nunca prescrever medicamentos ou substituir o diagnóstico médico.

---

## Tecnologias Utilizadas

| Camada | Tecnologia | Função no Projecto |
| :--- | :--- | :--- |
| **Interface** | **HTML e CSS** | Página web para interação por texto com os utilizadores. |
| **Backend** | **n8n, Javascript** | Orquestração dos webhooks, validação de regras clínicas e gestão de sessões. |
| **Inteligência Artificial** | **Claude API** | Processamento de linguagem natural, recolha estruturada de sintomas e geração de respostas empáticas. |
| **Base de Dados** | **Google Sheets** | Armazenamento anónimo das triagens, registo de unidades de saúde do Uíge e histórico de sessão. |
| **Alojamento (Deploy)** | **Netlifly** | Infraestrutura cloud para execução contínua da API e integração com o Twilio. |

---

## Como Funciona o Fluxo de Triagem

1. **Recepção dos Dados:** O Agente Nakama recebe os dados a partir de um formulário com perguntas guiadas(idade, sexo, bairro, sintomas e duração)
2. **Verificação de Sinais de Alarme:** O sistema avalia prioritariamente a presença de bandeiras vermelhas. Caso exista risco imediato, interrompe o fluxo normal e instrui a ida urgente ao hospital.
3. **Recolha Estruturada:** De forma conversacional (uma pergunta de cada vez), o agente recolhe idade, sexo, bairro no Uíge, sintomas principais e duração.
4. **Classificação e Encaminhamento:** Com base nas regras e nos dados guardados no Supabase, o agente devolve:
   - Nível de urgência;
   - Bloco ou serviço hospitalar recomendado;
   - Unidade de saúde mais próxima;
   - Checklist de documentos a levar e cuidados de vigilância em casa.

---

## Aviso Legal e Ético

> **Importante:** Este sistema é um **protótipo académico** desenvolvido exclusivamente para fins educacionais e de investigação na UNIKIVI. **Não realiza diagnósticos médicos, não prescreve fármacos e não substitui a avaliação de um profissional de saúde.** Em caso de emergência médica, procure imediatamente a unidade hospitalar mais próxima.

---

## Equipa

- **Pedro Kiamesso Rodrigues Nzongo** - Gestor de Projecto.
- **Augusto Quiatucana Alberto** - Testes, Validação & Documentação.
- **António Chaves N. Monteiro** - Modelação do agente (IA) e Engenharia de Prompts.
- **Amen Kiala Kahumba** -  Levantamento de Unidades de Saúde.
- **Luis Manuel Marques** - Desenvolvedor Web.


---

##  Estado do Projecto

🚧 **Em desenvolvimento** — Projecto académico da cadeira de **Inteligência Artificial I**, **Universidade Kimpa Vita (UNIKIVI)**, Uíge, Angola.
