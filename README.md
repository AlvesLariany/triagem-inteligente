# Triagem Inteligente

Sistema de atendimento inteligente que usa IA para classificar mensagens de clientes e encaminhá-las automaticamente ao setor responsável.

## O cenário

Uma empresa recebe muitas mensagens por dia, sobre os mais diversos assuntos, como:

- reclamações;
- produtos não entregues;
- cobranças duplicadas.

Normalmente, classificar essas mensagens e encaminhá-las ao setor certo é tarefa de uma pessoa, o que gera uma sobrecarga enorme.

O objetivo do sistema é **automatizar essa classificação e esse encaminhamento**, deixando a atenção humana para os casos que realmente precisam dela, como mensagens ambíguas ou situações mais delicadas.

## Fluxo

![Fluxo do sistema: Cliente envia a mensagem → Backend recebe a mensagem → IA analisa → Departamento recebe o atendimento](docs/fluxo.gif)

1. O **cliente** envia a mensagem.
2. O **backend** recebe a mensagem.
3. A **IA** analisa e classifica o conteúdo.
4. O **departamento** responsável recebe o atendimento.

## Perguntas norteadoras

- Como validar a resposta da IA?
- Como tratar uma resposta inválida?
- Como a API se comporta quando a IA fica fora do ar?
- Como saber se a IA está classificando corretamente?

## Inspiração

Projeto inspirado no vídeo [**3 Projetos Que Eu Gostaria de Ver no GitHub de um Júnior**](https://www.youtube.com/watch?v=WrtiYlSzXuI), do Loid Padre.
