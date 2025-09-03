\documentclass[10pt,a4paper]{article}
\usepackage[margin=0.7in]{geometry}
\usepackage{enumitem}
\usepackage{titlesec}
\usepackage{hyperref}
\usepackage{xcolor}

% Define colors
\definecolor{darkblue}{RGB}{0,51,102}

% Configure hyperlinks
\hypersetup{
    colorlinks=true,
    linkcolor=darkblue,
    urlcolor=darkblue,
    citecolor=darkblue
}

% Customize section headings
\titleformat{\section}{\large\bfseries\color{darkblue}}{}{0em}{}[\titlerule]
\titlespacing*{\section}{0pt}{10pt}{6pt}

% Remove page numbering
\pagestyle{empty}

% Reduce spacing in lists
\setlist{nosep, itemsep=2pt, topsep=3pt}

\begin{document}

% Header
\begin{center}
    {\huge\bfseries Varun Kumar}\\[0.3cm]
    \href{mailto:varunnrk@gmail.com}{varunnrk@gmail.com} |
    \href{https://www.linkedin.com/in/varunkumarnr/}{LinkedIn} |
    \href{https://github.com/varunkumarnr}{Github} |
    +91 9845124184 | 
    Bangalore, India
\end{center}

\vspace{4pt}

% Summary Section
\section{Summary}
Backend Engineer with \textbf{3 years} of experience in cloud-native microservices (\textbf{Java, Spring Boot}) and high-throughput event-driven systems (\textbf{Kafka, Docker, Kubernetes}). Delivered large-scale ETL and data unification solutions that improved targeting, reduced costs, and accelerated insights for e-commerce and retail clients. Skilled in full SDLC, cross-team collaboration, and applying \textbf{GenAI} to solve real-world business problems.

\vspace{2pt}

% Experience Section
\section{Experience}

\textbf{Publicis Sapient} \hfill Bangalore\\
\textit{Associate Software Development Engineer II} \hfill July 2022 -- Present

\vspace{2pt}

\begin{itemize}[leftmargin=0.4cm]
    \item Architected enterprise-grade event-driven microservices in Java, Spring Boot, Hibernate and Kafka to process\textbf{ 1.5M+  transactions/day}, boosting throughput by \textbf{20\%} and accelerating checkout speeds.
    \item Led legacy ESB-to-Spring Boot migration using AI automation, demonstrating \textbf{30\% reduction} in development time and operational overhead.
    \item Engineered Kafka pipelines processing \textbf{1M+ records/day} from 10+ sources, enabling real-time customer insights for marketing and analytics teams.
    \item Optimized Kafka–BigQuery pipelines, reducing cloud costs by \textbf{30\%(\$5K reduction)} through smart polling while maintaining real-time data availability for business intelligence.
    \item Built Spring reactive microservice integrating with Agentic AI platform to enrich vendor data, driving \textbf{SEO improvements} and personalized experiences across web and mobile customer touchpoints.
    \item Designed and implemented secure customer identity resolution system handling \textbf{100M+ records daily}, achieving \textbf{20\% faster} runtimes and enabling quicker, more accurate marketing campaigns.
    \item Architected persistent ID framework reducing customer ID volatility by\textbf{ 70x (0.07\% to 0.001\%)}, directly improving marketing campaign targeting accuracy.
    
    
\end{itemize}

\vspace{3pt}

% Technical Skills Section
\section{Technical Skills}

\textbf{Languages:} Java, Python\\[2pt]
\textbf{Frameworks:} Spring Boot APIs, Spring Reactive, Spring MVC, Apache Kafka, JPA, Hibernate\\[2pt]
\textbf{Databases:} SQL, NOSQL, Google Firestore, BigQuery\\[2pt]
\textbf{Cloud \& DevOps:} Google Cloud Platform (GCP), AWS, Docker, Kubernetes, Terraform, CI/CD\\[2pt]
\textbf{Testing \& Tools:} Unit Testing (JUnit), TDD, Integration Testing, Maven, Git, Grafana, Prometheus, Linux\\[2pt]
\textbf{Specializations:} Scrum, Event-Driven Microservices, REST APIs, Distributed Systems, GenAI

\vspace{3pt}

% Projects Section
\section{Personal Projects}

\textbf{AgentORC}  \hfill ReactJS, Python, Postgres, Langchain, OpenAI, GCP, RAG 

\vspace{2pt}

\begin{itemize}[leftmargin=0.4cm]
    \item Developed a custom AI agent framework with capabilities to create, manage, and execute agents.
    \item Built an intuitive React UI enabling no-code creation and management of AI agent pipelines with seamless integration of third-party tools like Jira, Confluence, etc.
    \item Implemented automated agent selection and coordination, optimizing task execution and delivery.
\end{itemize}

\vspace{3pt}

% Achievements Section
\section{Achievements}

\begin{itemize}[leftmargin=0.4cm]
    \item Awarded Best Contributor of the Year 2023 at Academy Sports for outstanding performance and impact.
    \item Recognized multiple times as Star Performer of the Month for consistently exceeding expectations.
    \item Honored with Learning Mindset and Partnering for Client Impact award for continuous growth.
\end{itemize}

\vspace{3pt}

% Education Section
\section{Education}

\textbf{Alliance University} \hfill Bangalore, India\\
\textit{Bachelor of Technology in Computer Science Engineering} \hfill August 2018 -- July 2022\\
CGPA: 7.88 | \textbf{Relevant Coursework}: Data Structures, Algorithms, Database Systems, Software Engineering

\end{document}
