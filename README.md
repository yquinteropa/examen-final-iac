# Examen Final - Cloud Computing (IaC con AWS CloudFormation y GitHub Actions)

Repositorio de Infraestructura como Código para **CloudComputing Electiva S.A.** mediante AWS CloudFormation y GitHub Actions. El sitio web estático o aplicación va en un repositorio separado a cargo de Kevin Bermudez.

## Integrantes ..

- **Yorly Quintero** (Código: 0192277)
- **Kevin Bermudez** (Código: 0192299)

## Asignatura y docente

- **Programa:** Ingeniería de Sistemas
- **Asignatura:** Cloud Computing
- **Docente:** Wilder Andrés Duarte Neira
- **Fecha:** 4 de diciembre de 2026

## Estructura del repositorio

```text
examen-final-iac/
├── .github/
│   └── workflows/
│       ├── deploy.yml
│       └── destroy.yml
├── templates/
│   ├── s3.yml
│   ├── iam.yml
│   ├── security.yml
│   ├── ec2.yml
│   ├── alb-asg.yml
│   └── automation.yml
└── README.md
