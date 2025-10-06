# 📈 Exigo Platform Support – KPI Project

## 🎯 Objective
Establish and implement a consistent set of **Key Performance Indicators (KPIs)** for the Platform Support team to measure productivity, efficiency, and quality of service.  
This initiative aims to provide visibility, accountability, and continuous improvement across all support operations.

---

## 🧭 Scope
Applies to **Platform Support Analysts (Level 2)** and includes tickets handled in **Azure DevOps**, **internal QA**, and **cross-team collaboration** with Development, DBA, and Infrastructure teams.

---

## ⚙️ KPI Dimensions and Metrics

### 1. Team Productivity
| KPI | Description | Goal / Target | Source |
|-----|--------------|----------------|--------|
| Tickets closed per analyst | Average of tickets closed per week | Measure individual performance | Azure DevOps Queries |
| Active backlog | Open vs. closed tickets | Identify workload balance | Azure DevOps |
| First Response Time (FRT) | Average time to first response | Improve response speed | Azure DevOps + SLA |
| Mean Time to Resolution (MTTR) | Average resolution time per ticket | Improve efficiency | Azure DevOps |

---

### 2. Quality and Customer Experience
| KPI | Description | Goal / Target | Source |
|-----|--------------|----------------|--------|
| CSAT | Post-resolution satisfaction survey | Maintain >90% satisfaction | Surveys / Forms |
| Ticket reopen rate | % of reopened tickets | Reduce rework | Azure DevOps |
| Escalations | % of cases escalated to other teams | Improve autonomy | Azure DevOps |
| Rework / Resolution errors | Issues reopened due to incorrect handling | Minimize rework | QA Review |

---

### 3. Operational Effectiveness
| KPI | Description | Goal / Target | Source |
|-----|--------------|----------------|--------|
| SLA compliance | % of tickets resolved within SLA | Maintain >95% | Azure DevOps |
| Distribution by type | % of tickets by category (DB, Infra, App, etc.) | Identify critical areas | Azure DevOps |
| Internal vs. client tickets | Ratio of internal tasks (Exigo, Epic, JA) vs. external clients | Control internal workload | Azure DevOps |
| Triage time | Average time to categorize and assign a ticket | Optimize initial flow | Azure DevOps |

---

### 4. Individual and Team Performance
| KPI | Description | Goal / Target | Source |
|-----|--------------|----------------|--------|
| Balanced workload | Comparison between analysts | Ensure fair ticket distribution | Azure DevOps |
| Documentation created | Knowledge Base / Hub articles created | Encourage knowledge sharing | Exigo Hub |
| Training completed | Courses completed per analyst | Strengthen technical growth | Pluralsight / Hub |
| Cross-team participation | Involvement in War Rooms, QA or projects | Foster collaboration | Internal Records |

---

## 📊 Reports

A consolidated report combines all **open tickets for the Platform department** with the related **Work Item IDs (WIDs)**.  
This data enables trend analysis and progress tracking across multiple categories.

### Report capabilities and goals:
- **Global and per-member view:** Track total ticket volume and trends for the entire PST team and individual analysts.  
- **Tickets in PST queue with WID associated:** Measure progress and status evolution over time.  
- **Tickets with WID ready for QA:** Identify cases where QA readiness is managed by the PST team.  
- **Tickets with WID in “Information Required” status:** Identify tickets pending client feedback (managed by Jorge).  
- **Web and Services separation:** Segment tickets to better track specific service areas.  
- **Internal vs. external categorization:** Separate internal (Exigo, Epic, JA) from client-related tickets for clearer statistics.  
- **Aging analysis by range:** Group open tickets by aging ranges for better filtering and prioritization:
  - 0–10 days  
  - 11–20 days  
  - 21–30 days  
  - 31–60 days  
  - 61–90 days  
  - 90+ days  

This structure will help visualize workload trends, bottlenecks, and areas needing operational improvement.

---

## 🔍 Best Practices
- Focus on **5–8 main KPIs** for executive visibility.  
- Publish **weekly reports** with **monthly accumulative summaries**.  
- Combine metrics of **speed, quality, and effectiveness**.  
- Automate dashboards using **Power BI or Excel connected to ADO queries**.  
- Review metrics in weekly team syncs and define **improvement actions**.  

---

## 🧩 Next Steps
1. Define the **Top 6 strategic KPIs** to present to leadership.  
2. Map **data sources and Azure DevOps queries**.  
3. Build **base reports and dashboards**.  
4. Establish **baseline values and initial targets**.  
5. Implement **weekly and monthly reviews**.  
6. Add **To-Do list and pending reports** (next update).  

---

## 🗂️ Document History
| Date | Author | Description |
|------|--------|--------------|
| 2025-10-06 | Jorge Robles | Initial version of the KPI Project document with metrics and report structure |
