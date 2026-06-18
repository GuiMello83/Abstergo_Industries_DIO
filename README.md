# Abstergo_Industries_DIO
Entrega do projeto da DIO para apresentação do processo de implementação de ferramentas AWS
# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 17/06/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Guilherme

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Guilherme**. O objetivo do projeto foi selecionar e implementar **3 serviços AWS** com foco em **redução de custos imediatos** e melhoria da eficiência operacional, mantendo segurança e disponibilidade.

## Objetivos do Projeto
- Reduzir custos operacionais com armazenamento e processamento.
- Garantir durabilidade e disponibilidade dos dados.
- Automatizar backups e políticas de ciclo de vida.
- Documentar a arquitetura e fornecer artefatos reprodutíveis.

## Serviços selecionados e justificativa

### Serviço 1 — **Amazon S3 com Intelligent‑Tiering**
**Foco:** Armazenamento de objetos grandes (vídeos, backups).  
**Caso de uso:** Armazenamento dos arquivos de vídeo editados (60–80 GB) e ativos estáticos.  
**Justificativa:** Intelligent‑Tiering ajusta automaticamente a classe de armazenamento conforme o padrão de acesso, evitando decisões manuais e reduzindo custos quando o padrão de acesso é desconhecido.

### Serviço 2 — **Amazon EC2 com Spot Instances e Auto Scaling**
**Foco:** Processamento batch e renderização de vídeo.  
**Caso de uso:** Servidores de processamento de logs e jobs de edição/renderização que toleram interrupções.  
**Justificativa:** Spot Instances reduzem custos de computação significativamente para workloads tolerantes a interrupções; Auto Scaling garante capacidade conforme demanda.

### Serviço 3 — **Amazon Aurora Serverless (MySQL/PostgreSQL compatível)**
**Foco:** Banco de dados relacional com escalabilidade automática.  
**Caso de uso:** Data warehouse operacional e metadados de projetos de vídeo.  
**Justificativa:** Aurora Serverless ajusta capacidade conforme demanda, reduzindo custos em períodos de baixa atividade; oferece alta disponibilidade e recuperação.

## Arquitetura proposta
- **Upload e armazenamento:** Usuário/serviço envia vídeo final para **S3 (Intelligent‑Tiering)**.  
- **Processamento:** Jobs de renderização executam em **EC2 Spot**; volumes temporários EBS para edição; ao final, resultado enviado para S3.  
- **Banco de metadados:** **Aurora Serverless** para metadados, histórico de jobs e orquestração.  
- **Backups e ciclo de vida:** Snapshots EBS automatizados; políticas de lifecycle do S3 para mover objetos antigos para Glacier conforme necessidade.

## Plano de implementação resumido
1. Criar bucket S3 com **Intelligent‑Tiering** e política de versionamento e criptografia SSE‑S3.  
2. Configurar **IAM roles** para EC2 e serviços com princípio de menor privilégio.  
3. Provisionar **Auto Scaling Group** com Spot Instances e políticas de fallback para On‑Demand.  
4. Criar cluster **Aurora Serverless** com parâmetros de segurança e backups automáticos.  
5. Implementar **Data Lifecycle Manager** para snapshots EBS e políticas de retenção.  
6. Testes de carga, failover e restauração de backups.  
7. Documentação e custos estimados.

## Benefícios esperados
- **Redução de custos** com armazenamento e computação.  
- **Escalabilidade automática** para picos de processamento.  
- **Alta durabilidade** dos dados (S3) e **recuperação** (snapshots e backups).  
- **Menor esforço operacional** com automações e políticas.

## Riscos e mitigação
- **Interrupção de Spot Instances** — mitigado com Auto Scaling e fallback para On‑Demand.  
- **Custo de egress** — monitorar transferências e usar CloudFront quando necessário.  
- **Segurança** — aplicar criptografia em trânsito e em repouso, políticas IAM restritivas e logging (CloudTrail).

## Conclusão
A implementação das ferramentas propostas (S3 Intelligent‑Tiering, EC2 Spot com Auto Scaling e Aurora Serverless) deve reduzir custos imediatos e tornar a infraestrutura mais elástica e resiliente. Recomenda‑se executar um piloto com dados reais, medir economia e ajustar políticas de lifecycle e escalonamento.

## Anexos
- Arquivos Terraform/CloudFormation para provisionamento.  
- Diagramas de arquitetura (PNG / draw.io).  
- Políticas IAM de exemplo.  
- Scripts de deploy e testes.  

**Assinatura do Responsável pelo Projeto:**  
Guilherme
