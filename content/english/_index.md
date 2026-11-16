---
title: "Freelance Data Engineer & Cloud Infrastructure Architect | DataFortress.cloud"
description: "Senior freelance data engineer & cloud architect bridging petabyte data pipelines, BaFin-compliant Kubernetes, and autonomous AI systems. Munich & remote."
####################### Banner #########################
banner:
  title : "Senior Freelance Data Engineer & Enterprise Cloud Consultant"
  image : "images/banner-art.svg"
  imagetwo: "images/justin-guese-bg-removed.png"
  content : "Senior freelance data engineer & consultant bridging petabyte data engineering, BaFin compliance, and autonomous AI. Scaling secure, high-performance infrastructure and data platforms for automotive giants, banking networks, and regulated enterprises."
  button:
    enable : true
    label : "Book an Architecture Review"
    link : "contact/"


########################## Clients Logo Slider #########################
clients_logo_slider:
  enable : true
  title: "Trusted by the world's best companies"
  logos:
  - "images/client-logo/bmw.png"
  - "images/client-logo/volksbank.png"
  - "images/client-logo/hpe-small.png"
  - "images/client-logo/porsche-holding.png"
  - "images/client-logo/vw.png"
  - "images/client-logo/atruvia.png"
  - "images/client-logo/buchinger-wilhelmi.png"
  - "images/client-logo/ottoai.png"
  - "images/client-logo/summai.png"


##################### Feature ##########################
feature:
  enable : true
  title : "Three pillars. Petabytes of data. Zero room for downtime."
  content : "
We architect mission-critical systems across three disciplines: <strong>BaFin-compliant Kubernetes/OpenShift</strong> for regulated industries, <strong>petabyte-scale data engineering</strong> spanning 60+ countries, and <strong>agentic AI</strong> that runs autonomously on-premise. Public cloud is often too costly - and frequently off-limits under German finance and healthcare regulations. We bridge that gap for VW, HPE, BMW, Porsche, and Germany's largest banking network."
  button:
    enable : true
    label : "Book an Architecture Review"
    link : "contact/"
  feature_item:
  # feature item loop
  - name : "Big Data"
    icon : "fa fa-database"
    content : "Data Warehousing, Data Lakes, Data Marts, ETL Pipelines and Trino/Hadoop. We can ingest and process any data!"
    link : "/services/data-engineering-analytics/"
    
  # feature item loop
  - name : "Cloud/Kubernetes"
    icon : "fa fa-cloud"
    content : "Kubernetes on bare-metal and in the (Hybrid-)Cloud. Not sure which to choose? Give us a call!"
    link : "/services/cloud-infrastructure-devops/"
    
  # feature item loop
  - name : "AI/ML"
    icon : "fas fa-robot"
    content : "EU compliant and scalable AI solutions. ML Ops to scale your AI workloads."
    link : "/services/agentic-ai-automation/"
    
  # feature item loop
  - name : "end-to-end services"
    icon : "far fa-thumbs-up"
    content : "We offer comprehensive, end-to-end services, covering everything from consulting and architecture to programming."
    link : "/services/"
      
      
######################### Intro Video #####################
intro_video:
  enable: true
  title: "DataFortress.cloud in 60 seconds"
  content: "because sometimes, a video says more than words ever could."
  video_url: "https://www.youtube.com/embed/eEWvARX0FT0"
  video_thumbnail: "images/video-popup.png"

      
      
######################### Service #####################
service:
  enable : true
  service_item:
  # service item loop - Atruvia DevOps modernization (headline case)
  - title : "DevOps Modernization at Atruvia: Spring Boot Microservices, Jenkins → GitLab, Finanzamt Integration"
    images:
    - "images/client-logo/atruvia.png"
    - "images/client-logo/volksbank.png"
    content : "Multi-year DevOps engagement at Atruvia, the IT backbone for 120+ German cooperative banks. We led the migration from Jenkins to GitLab CI across hundreds of pipelines, refactored monolithic services into Java Spring Boot microservices on OpenShift, and engineered the secure communication layer between core banking systems and the German Finanzamt (federal tax authority) reporting endpoints.
<br/><br/>
Every component is BaFin-aware by design - pipeline-as-code with auditable promotion gates, secrets-driven deploys via HashiCorp Vault, and an Istio service mesh enforcing strict service-to-service authorization across data centers. The result: deploy frequency up, lead time down, and a platform that holds up under regulatory review.
<br/><br/>
This is the kind of work we get called for: high-stakes, regulated, and engineered to be boring."

  # service item loop
  - title : "Enterprise Solution Architecture: Revolutionizing Data Flow in VW’s Sampling Process with HPE"
    images:
    - "images/client-logo/vw.png"
    - "images/client-logo/hpe-small.png"
    - "images/service-3.png"
    content : "In collaboration with Hewlett Packard Enterprise (HPE) and Volkswagen (VW), we engineered a cutting-edge solution architecture that transformed VW’s enterprise material sampling process. By integrating a SaaS platform into VW’s complex system architecture, we significantly increased the speed-to-market of new vehicle models while streamlining the entire sampling workflow.
<br/><br/>
Our solution leveraged a modular microservice architecture, enabling secure, compliant data transfer between diverse VW systems and the new platform. The result? A remarkable 64% reduction in sampling time and error rates, all while meeting VW and VDA compliance standards. This project showcases our expertise in tackling technological challenges, improving efficiency, and delivering impactful solutions for global leaders like VW."
      
  # service item loop
  - title : "Data Engineering: Transforming Data Management for Atruvia and Volksbank"
    images:
    - "images/client-logo/volksbank.png"
    - "images/client-logo/volksbank.png"
    - "images/client-logo/atruvia.png"
    content : "In collaboration with Atruvia, the IT provider for the Volksbank, we replaced an expensive Hadoop-based infrastructure with a modern, open-source data warehouse. Built on Trino and S3 autoscaling clusters, this BaFin-compliant architecture handles vast amounts of finance data from millions of customers while delivering exceptional performance at a reduced cost.
<br/><br/>
By designing a microservice architecture and providing user-friendly analytics environments, we empowered Atruvia’s teams to seamlessly analyze large datasets without complex configurations. Our solution not only enhanced scalability and data performance but also ensured regulatory compliance, positioning Atruvia for future growth. This project showcases our ability to deliver innovative, cost-efficient data architectures that meet the highest industry standards."
      
  # service item loop
  - title : "Open Source: Enhancing Google’s TimesFM with CI/CD and Python Poetry"
    images:
    - "images/client-logo/googleresearch.jpg"
    content : "As part of my open-source contributions to Google Research’s TimesFM project, I implemented key improvements that streamlined the development process and enhanced user accessibility. TimesFM, a cutting-edge forecasting model pre-trained on 100 billion real-world time points, offers impressive zero-shot performance for time-series forecasting across industries like retail, finance, and healthcare. Despite its robust capabilities, the project needed improvements in deployment and dependency management to maximize its impact.
<br/><br/>
I contributed by integrating a Continuous Integration/Continuous Deployment (CI/CD) pipeline using GitHub Actions, automating testing and deployment workflows, and ensuring consistent code quality. Additionally, I implemented Python Poetry for seamless dependency management, simplifying installation and enhancing reproducibility. These enhancements lowered the barrier for new users and developers, improved productivity, and fostered better collaboration, allowing TimesFM to remain at the forefront of time-series forecasting innovation.
<br/><br/>
By optimizing the development environment and deployment processes, my contributions have ensured that TimesFM can continue to deliver powerful forecasting capabilities with greater efficiency and ease."
      
  # service item loop
  - title : "Enterprise Solution Architecture: BMW / HPE: Worldwide backup solution for VMs"
    images:
    - "images/client-logo/bmw.png"
    content : "In partnership with BMW and HPE, we designed a scalable and cost-efficient global backup solution to support BMW’s extensive virtual machine (VM) systems and file sharing infrastructure. Faced with the challenge of managing hundreds of petabytes of data across a worldwide network, we developed a hybrid strategy that seamlessly integrated cloud storage providers with on-premises HPE deduplication servers.
<br/><br/>
By leveraging the strengths of AWS, Google Cloud, and Azure, combined with HPE’s advanced deduplication technology, we overcame bandwidth limitations and significantly reduced storage costs. Our solution ensured data reliability through multi-cloud redundancy and allowed for scalable growth in line with BMW’s future needs. This project highlights our expertise in architecting global data backup systems that deliver robust performance, cost-efficiency, and long-term sustainability."
       
       
################### Testimonials ########################
testimonials:
  enable: false
  title: "Trusted by leading enterprises"
  content: ""
  
  testimonials_quotes:
  - quote: "Lorem ipsum dolor amet, conseetur adipiscing elit. Ornare quam porta arcu congue felis volutpat. Vitae lectudbfs dolor faucibus"
    name: "Ryder Stewart"
    designation: "Lynch, Marquardt"
    image: "images/avatar/02.jpg"

  - quote: "Conseetur adipiscing elit. Ornare quam porta arcu congue felis volutpat. Vitae lectudbfs pellentesque vitae dolor faucibus"
    name: "Kade Kim"
    designation: "Champlin Group"
    image: "images/avatar/03.jpg"

  - quote: "Lorem ipsum dolor amet, conseetur adipiscing elit. Ornare quam porta arcu congue felis volutpat. Vitae lectudbfs pellentesque vitae dolor"
    name: "David Cameron"
    designation: "CEO, Nexuspay"
    image: "images/avatar/04.jpg"
        

################### tools_intregrate ########################
tools_intregrate:
  enable : true
  title : "Integrates with all the tools your team loves using"
  content: "From public cloud providers to simple Excel - we can process and integrate any data source."
  image : "images/screenshot.svg"

  tools:
    - "images/tools/Amazon_Web_Services-Logo.wine.png"
    - "images/tools/hetzner.png"
    - "images/tools/sap.png"
    - "images/tools/azure.svg.png"
    - "images/tools/jupyter-notebook.png"
    - "images/tools/snowflake.svg.png"
    - "images/tools/docker.png"
    - "images/tools/kubernetes.jpg"
    - "images/tools/trino-logo.png"
    - "images/tools/excel.jpeg"
    - "images/tools/linux.png"
    - "images/tools/google-cloud-logo-3.png"
    - "images/tools/python.svg.png"

  

##################### FAQ Section #####################
faq_section:
  enable : true
  title : "Frequently Asked Questions"
  subtitle : "Clear answers on BaFin compliance, hybrid cloud architecture, on-premise AI, and pricing."
  items:
  - question: "Do you work on-premise or only in public cloud?"
    answer: "Both. A large share of our work is 100% on-premise Kubernetes/OpenShift for clients in regulated industries (BaFin-supervised banking, healthcare, automotive) where public cloud is either too costly or not permitted. We also architect AWS, GCP, Hetzner, and hybrid deployments where the constraints allow it."
  - question: "Are you BaFin- and GDPR-aware?"
    answer: "Yes. We have run BaFin-supervised infrastructure for Germany's largest cooperative banking network and survived reportable-event windows under 2-hour federal deadlines. Defense-in-depth, audit trails, data residency, and on-premise deployments are core to how we work."
  - question: "How does pricing work?"
    answer: "Engagements start with a free 1-hour discovery call. If there's fit, we propose a fixed-price 1-3 week audit with a written deliverable. Implementation engagements are scoped fixed-price or fractional architect retainer — no open-ended retainers unless you ask for one."
  - question: "Can you fine-tune LLMs on private data without sending it to public APIs?"
    answer: "Yes. We run fine-tuning workloads on Kubernetes-managed GPU clusters fully on-premise for clients whose data cannot leave the building. This includes the orchestration, evaluation harnesses, and ongoing model lifecycle management."


##################### Call to action #####################
call_to_action:
  enable : true
  title : "I don't just write code. I build fortresses for your data."
  content : "<strong>Free 1-hour infrastructure audit.</strong> If we don't surface at least €100K in cost savings, compliance risk, or scaling headroom - we tell you so, and walk away. Based in Munich, available globally for BaFin-regulated, automotive, healthcare, and agentic-AI engagements."
  button:
    enable : true
    label : "Book an Architecture Review"
    link : "contact/"
---
