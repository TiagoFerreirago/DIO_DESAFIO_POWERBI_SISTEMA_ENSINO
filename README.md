# Sistema de Ensino – Modelo Estrela no Power BI

Projeto de modelagem dimensional (esquema estrela) para análise de professores, disciplinas e cursos de uma universidade.

## Diagrama do modelo

![Diagrama do modelo estrela](https://github.com/TiagoFerreirago/DIO_DESAFIO_POWERBI_SISTEMA_ENSINO/blob/main/MODELO_STAR.png)

## Estrutura

| Tabela | Tipo | Descrição |
|---|---|---|
| Professor | Fato | Uma linha por professor × disciplina × curso, com a data da oferta |
| Disciplina | Dimensão | Disciplinas oferecidas |
| Curso | Dimensão | Cursos da universidade |
| Departamento | Dimensão | Departamentos, campus e coordenador |
| Calendario | Dimensão | Datas, anos, semestres e meses |

## Relacionamentos

Todos são 1:N, com filtro em direção única (da dimensão para a fato).

- Disciplina[idDisciplina] → Professor[idDisciplina]
- Curso[idCurso] → Professor[idCurso]
- Departamento[idDepartamento] → Professor[idDepartamento]
- Calendario[Date] → Professor[Data]

## Medidas

- **Qtd Professores**: contagem distinta de professores
- **Qtd Disciplinas**: contagem distinta de disciplinas
- **Qtd Cursos**: contagem distinta de cursos
- **Disciplinas por Professor**: Qtd Disciplinas ÷ Qtd Professores

## Relatório

- [Ver o relatório em PDF](desafio_powerBI_sistema_ensino.pdf)
- [Abrir no Power BI](https://app.powerbi.com/groups/me/reports/c7902aee-0009-4e31-95d4-413e02c9b1fa?ctid=d827550e-3c4c-4ae9-b9e3-32e772d5e73e&pbi_source=linkShare) (acesso restrito a quem recebeu o compartilhamento)
