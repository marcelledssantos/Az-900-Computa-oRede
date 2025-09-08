# Resumo do Lab – Computação e Rede no Microsoft Azure  

Este repositório contém um resumo do que aprendi nas aulas e laboratórios sobre computação e rede no Azure, servindo também como base de estudo para a certificação AZ-900.  

## Serviços de Computação e Máquinas Virtuais  

- As Máquinas Virtuais (VMs) são recursos fundamentais de IaaS (Infrastructure as a Service).  
- Permitem criar ambientes completos de computação com sistema operacional, CPU, memória e rede de forma rápida.  
- São úteis para migração de workloads, desenvolvimento, testes e aplicações que exigem controle total do sistema operacional.  
- O custo é baseado no tempo de execução e nos recursos provisionados.  

## Conjuntos de Disponibilidade  

- Garantem alta disponibilidade das máquinas virtuais.  
- As VMs são distribuídas em domínios de falha, que protegem contra problemas de hardware, e em domínios de atualização, que evitam que todas as VMs fiquem indisponíveis durante manutenções.  
- Esse recurso aumenta a resiliência dentro de um datacenter, mas não substitui soluções de recuperação de desastres.  

## Área de Trabalho Virtual e Contêineres  

### Azure Virtual Desktop  
- Permite disponibilizar desktops e aplicativos remotos de forma segura.  
- Pode ser acessado de qualquer dispositivo, integrado ao Azure AD.  
- Ajuda a reduzir custos com infraestrutura local e facilita o trabalho remoto.  

### Contêineres  
- São uma alternativa mais leve em comparação com VMs, pois empacotam aplicação e dependências de forma isolada.  
- Podem ser executados diretamente com Azure Container Instances ou orquestrados com Azure Kubernetes Service.  
- São indicados para cenários que exigem escalabilidade, portabilidade e rapidez no provisionamento.  

## Azure Functions e App Services  

### Azure Functions  
- Serviço serverless que executa código apenas quando necessário.  
- Escala automaticamente conforme a demanda.  
- O pagamento é feito apenas pelo tempo de execução.  
- Útil para tarefas baseadas em eventos, como processar dados de uma fila ou responder a gatilhos.  

### App Service  
- Serviço de PaaS para hospedar aplicações web e APIs.  
- Suporta diferentes linguagens, como C#, Java, Python e Node.js.  
- Inclui escalabilidade automática, integração com pipelines de CI/CD e monitoramento nativo.  
- Diferente das VMs, não exige que o desenvolvedor cuide do sistema operacional ou da infraestrutura.  

## Conceitos de Rede no Azure  

- VNet (Virtual Network) é a rede privada que conecta recursos no Azure.  
- Subnets segmentam a rede para organizar e isolar recursos.  
- NSGs (Network Security Groups) aplicam regras de entrada e saída no tráfego.  
- Endereços IP podem ser públicos (expostos à internet) ou privados (restritos à rede interna).  
- VPN Gateway conecta redes locais ao Azure com segurança.  

## Custos e Modelos de Consumo  

- CapEx (gasto de capital) é o modelo tradicional, quando se compra hardware local.  
- OpEx (gasto operacional) é o modelo da nuvem, no qual se paga pelo uso dos recursos.  
- O modelo do Azure é baseado em OpEx, permitindo maior flexibilidade, previsibilidade de custos e eliminação do investimento inicial em infraestrutura.  

## Conclusão  

O laboratório de computação e rede ajudou a entender os principais serviços de infraestrutura, rede e aplicação oferecidos pelo Azure. Foi possível compreender como garantir disponibilidade, modernizar aplicações com contêineres e serverless, além de avaliar como o modelo de custos baseado em consumo é mais vantajoso em relação ao modelo tradicional. Esse conteúdo também fornece base para a certificação AZ-900, cobrindo desde IaaS, PaaS e SaaS até os principais recursos de rede e disponibilidade.  
