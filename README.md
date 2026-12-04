<h1 align="center">Automação DRG</h1>

<p align="center">
  Integração automática entre o sistema hospitalar <b>MV (Oracle)</b> e o portal <b>DRG Brasil</b><br>
  <sub>Em produção em um hospital universitário público de Montes Claros/MG desde dezembro de 2026</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Oracle-ODBC-F80000?logo=oracle&logoColor=white">
  <img src="https://img.shields.io/badge/Selenium-headless-43B02A?logo=selenium&logoColor=white">
  <img src="https://img.shields.io/badge/openpyxl-xlsx-217346?logo=microsoftexcel&logoColor=white">
  <img src="https://img.shields.io/badge/CustomTkinter-GUI-1f6feb">
  <img src="https://img.shields.io/badge/PyInstaller-.exe-6B7280">
  <img src="https://img.shields.io/badge/status-em%20produ%C3%A7%C3%A3o-2ea44f">
</p>

> **Estudo de caso.** O código-fonte e os dados pertencem ao hospital e não são publicados aqui
> (há dados de pacientes, credenciais e detalhes da rede interna). Este repositório explica o
> problema, as decisões de engenharia e o resultado.

## O problema

O hospital precisa enviar ao **DRG Brasil** os dados de cada internação que recebe alta
(diagnósticos, procedimentos, médicos, CTI, recém-nascidos...). O processo era manual, duas vezes
por dia:

1. rodar consultas no banco do sistema MV pelo Microsoft Query;
2. tratar a planilha de trabalho à mão (numerar IDs, separar médicos, procedimentos, CTI, RN);
3. copiar tudo para o modelo oficial `.xlsx`, sem quebrar as listas suspensas;
4. entrar no portal, fazer o upload e acompanhar a importação.

Lento, repetitivo e sujeito a erro humano — um ID repetido ou uma planilha enviada duas vezes
duplica pacientes no indicador.

## A solução

Um programa Windows que faz o ciclo inteiro sozinho, cobrindo o dia todo em **dois períodos de 12 h**:
às **18:05** gera e envia as altas das **06:00 às 18:00**, e às **06:05** as das **18:00 às 06:00** do dia seguinte:

```mermaid
flowchart LR
    A[(Oracle<br>sistema MV)] -->|pyodbc| B[Consulta das altas<br>janela de 12 h]
    B --> C[Regras de negócio<br>IDs · médicos · CID sec.<br>procedimentos · CTI · RN]
    C -->|openpyxl| D[Modelo oficial .xlsx<br>preenchido]
    D --> E[Pasta de rede]
    E -->|Selenium headless| F[Portal DRG Brasil]
    F -->|confirmação do site| G[(Histórico / estado)]
```

### Decisões de engenharia

| Desafio | Como foi resolvido |
|---|---|
| Não duplicar pacientes | O envio só é marcado como feito quando o **site confirma** a importação. Depois disso o programa **nunca reenvia** aquele arquivo. |
| Rede ou site fora do ar | Nova tentativa a cada 10 min, **sem limite**, até o portal confirmar. Falhas antes do upload e depois do upload são tratadas de forma diferente. |
| Computador desligado por horas | As janelas de 12 h que ficaram para trás são **recuperadas em ordem**, uma por uma. |
| IDs sequenciais | O próximo ID vem do estado salvo **e** do maior ID encontrado nas planilhas da pasta de rede (protege contra planilhas feitas à mão). |
| Duas máquinas rodando juntas | Trava de instância única: a interface gráfica e o modo linha de comando nunca rodam ao mesmo tempo. |
| Senhas | Cifradas com a **DPAPI do Windows** — o arquivo de configuração copiado para outra máquina não revela nada. |
| Modelo oficial com validações | O `.xlsx` é preenchido preservando listas suspensas e formatação. |
| Implantação no servidor | Pasta portátil (caminhos relativos), `.exe` único via PyInstaller, LEIA-ME de implantação e tutorial em PDF para a equipe. |

### Interface

- **Painel:** próxima execução, etapas em tempo real (Oracle → tratamento → planilha → rede → site) e log.
- **Manual:** gerar e enviar qualquer período escolhido, ou enviar um arquivo avulso.
- **Histórico:** cada janela com contagens (internações, procedimentos, CTI, RN) e situação do envio, com botão de reenvio.
- **Configurações:** credenciais, testes de conexão com o Oracle e com o site, iniciar com o Windows.
- **Modo linha de comando** (`.bat`): contínuo, `--uma-vez` ou `--janela "dd/mm/aaaa hh:mm" "dd/mm/aaaa hh:mm"`.

<p align="center"><img src="imagens/painel.png" width="860" alt="Painel: modo automático, próxima execução, etapas e log"></p>
<p align="center"><sub>Painel: modo automático ligado, próxima execução e as 5 etapas do último ciclo concluídas.</sub></p>

<p align="center"><img src="imagens/historico.png" width="860" alt="Histórico das planilhas geradas e enviadas"></p>
<p align="center"><sub>Histórico: cada período de 12 h com as contagens e a confirmação do envio.</sub></p>

<p align="center"><img src="imagens/modo-manual.png" width="860" alt="Modo manual"></p>
<p align="center"><sub>Modo manual: gerar um período específico, enviar um arquivo pronto ou ajustar o ponto de partida.</sub></p>

<sub>Telas capturadas de uma cópia de demonstração, sem credenciais, endereços da rede interna ou dados de pacientes.</sub>

## Estrutura (sem o código)

```
app.py             interface (painel, manual, histórico, configurações, ajuda) e agendador
motor.py           janelas de 12 h, Oracle, tratamento, planilha, estado e envio
drg_tratamento.py  regras do processo manual — só lógica, sem banco e sem Excel (testável)
drg_pipeline.py    consultas SQL e utilitários
modelo_xml.py      preenche o modelo .xlsx sem perder as listas suspensas
envio_site.py      robô do portal (login, upload, tipo de importação, progresso, confirmação)
config.py          configuração, estado e senhas com DPAPI
automacao_cli.py   mesmo motor, sem janela
```

~2.600 linhas de Python.

## Resultado

- Duas importações por dia, sem ninguém precisar montar planilha nem acessar o portal.
- Primeiro dia em produção: 34 internações e mais de 420 procedimentos enviados e confirmados pelo site.
- O tempo da equipe que fazia o processo manual fica livre para análise dos indicadores.

## Como foi feito

Desenvolvido por **Felipe Soares Cavalcante** durante o estágio em Redes e Infraestrutura:
mapeei o processo manual com a equipe, defini as regras, testei cada etapa contra as planilhas
feitas à mão e cuidei da implantação no servidor.

<sub>Stack: Python 3.12 (32 bits, pelo driver ODBC do Oracle) · pyodbc · openpyxl · Selenium · CustomTkinter · PyInstaller · Windows Server</sub>
