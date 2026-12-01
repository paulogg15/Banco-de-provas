# Banco de provas

Site estático que ajuda estudantes de medicina a estudar a partir de provas antigas.
Feito por Paulo, estudante de medicina na UNIFOR, para uma turma de cerca de 100 alunos por semestre.

## O que faz

- Reúne as provas do semestre em um só lugar.
- O aluno resolve a prova no navegador.
- Mostra o desempenho por tópico, do mais fraco para o mais forte, com estatística simples (acertos / total).
- O histórico fica salvo só no aparelho do aluno (`localStorage`). Nenhum dado é enviado a servidor.

## Como usar

1. Abra `index.html` no navegador (ou publique com GitHub Pages).
2. Para usar suas próprias provas, edite `data/exams.js` seguindo o formato do exemplo.

## Dados

As questões em `data/exams.js` são exemplos inventados. Provas reais da faculdade podem ter direitos autorais e
restrições institucionais, então **não são publicadas neste repositório**.

## Ideias para contribuir

- Questões geradas no estilo de cada prova
- Modo de flashcards
- Exportar o desempenho em CSV
- Importar provas a partir de um arquivo JSON

## Licença

MIT. Veja `LICENSE`.
