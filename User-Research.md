# Preface 

 

The informal caregiver is a key actor of an effective and integrated service to people living with dementia (PLWD), but support is often lacking. The overall goal of the project is to diminish the burden of informal caregivers of PLWD by providing professional and structural assistance, and tailor-made technological solutions. In this work package, the different (informal) caregivers were iteratively involved to help create a remote monitoring prototype with technology readiness level 7 (TRL7). The prototype combines existing technology platform solutions, and ad-hoc developed modules to adapt the technology to the needs of the end user. Imec (pilot partner 3 or PP3) enabled the ad-hoc module development and generated a list of available and suitable technologies. Taken together, the aim is to strengthen the resilience and perseverance of the informal caregivers allowing people with dementia to continue to live at home. This chapter describes the process, outcomes, and future perspectives for a customised remote monitoring application for PLWD. See Deliverable D2.2.3 Iterative testing, evaluating and design of a remote monitoring prototype for a detailed overview of the iteration process. 

 

 
During this deliverable when we mention informal caregivers, we define them as follows:  

People who provide care to an ill person because of their relationship with them, but without training and salary. Informal care is mainly provided by family members or others who are close to the PLWD, such as neighbours and friends. 


# Gap analysis and opportunity identification  

The goal of this work package is to develop professional and structural support for informal caregivers of PLWD using technological solutions tailored to their needs. To get a comprehensive view on these needs we conducted a state of the art. We gathered information from literature and other dementia-related resources such as the Alzheimer’s Society1 and verified our findings through expert interviews including informal caregivers. The identified needs were categorized in agreement with the existing problem classification published by the Alzheimer’s Society.  Next, we mapped available technologies that might accommodate the identified needs. Although present technologies could help informal caregivers with certain activities, the state of the art indicated these technologies are currently underused. This is due to a lack of awareness on the one hand and a mismatch between the technology and the constantly evolving needs of the caregiver – depending on the symptoms and stage of dementia – on the other.  

Increasing awareness among caregivers could be facilitated by the Odense house in Mechelen by making demonstrators available. To meet the changing needs of the caregiver, we decided to develop a centralized platform that integrates multiple applications with a modular character. In the next paragraph we elaborate on the identified needs and possible solutions. 

## Problem identification – the needs of the informal caregiver 
The state of the art highlighted that the most common problems correspond to four categories listed by the Alzheimer’s Society: daily activities, safety, communication, and social and leisure activities. Resilience of the informal caregiver was added as an additional category in line with the overall scope of the project. Here were provide a summary of the identified problem categories and the assistive technologies that might offer a solution.

* **Caregiver resilience** – health & wellbeing: Informal caregivers are a very important element in the care system. But increasing tasks and responsibilities often decreases their resilience. This in turn determines whether a PLWD can continue living at home or needs to shift to assisted living conditions. To strengthen the caregiver’s resilience, several digital solutions exist, mainly platforms and online communities, providing them with information and access to support groups.
*** Daily activities:** As the stage of dementia progresses over time, the informal caregiver becomes more responsible for the various daily activities of PLWD and this can put a high strain on the informal caregiver. Tasks like cooking, washing, and medication adherence rely on memory, orientation, or communication. Assisted technologies guiding PLWD in their daily tasks, help the informal caregiver to reduce the workload and increase quality time. 
*** Safety: ** It is important that informal caregivers of people with dementia know they are safe, especially when they live alone or are left alone for a couple of hours. Technology that supports and monitors the safety of PLWD can help them to live at home longer and improves the mental health of the caregiver. Safety devices like fall detection mechanisms can additionally be linked to telecare systems to ensure continuous follow-up. 
* **Communication:** Telecare usually refers to a system or devices that remotely monitors people living in their home, enabling them to access support or responder services when necessary. The various pieces of technology are connected via a telephone line or over the internet. Telecare systems mostly include community alarms, sensors and movement detectors, and video conferencing, monitoring a person’s activities. When a problem occurs or someone presses the alarm button, an alarm is triggered which notifies the caregiver or alarm center. 
* **Social and leisure activities:** With the increasing availability of tablets, smartphones and apps, there are many new options to help people stay in touch and engage with friends and family. They also offer opportunities for creative activities such as playing music or life story work, which is important for the wellbeing of a person with dementia. 

(Source: https://www.alzheimers.org.uk/sites/default/files/migrate/downloads/factsheet_assistive_technology_%25E2%2580%2593_devices_to_help_with_everyday_living.pdf )

During the one-on-one interviews we asked the informal caregivers (n=7) to exemplify how the identified problems interfere with their caring activities and plot the problem on a graph according to the frequency and impact on their lives (see figure 1). The mapping exercise allows us to estimate which solutions would improve the lives of the informal caregiver the most and is worth investing is (need-solution fit).

![image](https://user-images.githubusercontent.com/67425520/210588520-c3bbeaf1-7814-4ef9-8919-ee44c68575a8.png)
_Figure 1:Graph representing how informal caregivers plot the problems they encounter in terms of frequency and impact.  _ 

Overall, informal caregivers master daily tasks and challenging situations related to safety (see appendix A), but they experience difficulties with health and wellbeing, communication, and social and leisure activities, in that order of importance. The caregivers however indicated that communication solutions should focus on communication with the PLWD instead of telecare systems that rather aim at supporting safety. The interview also pointed out that both the safety of the PLWD and the informal caregiver should be taken into consideration.

Health and wellbeing of the informal caregiver seemed the most impactful for three reasons (see figure 2): (1) they feel like they are slowly losing their partner and the (intimate) connection they used to have. The grief of losing someone that is mentally gone but physically still there makes them search for different ways in which they can still hold on to the past. Informal caregivers search for alternative ways to revive the connection via songs they both like, showing pictures of the past, or finding new activities. While the grief evolves, (2) the loneliness increases. Informal caregivers are often withdrawn from previous habits and lifestyles, and their social circle cannot provide the (emotional) support they need. They start feeling lonely and want to connect with likeminded individuals that truly understand what they are going through (e.g., the loss, the frustration, the challenges and how to cope) and want to be able to express their feelings (e.g., ability to vent without feeling guilty). Informal caregivers that regularly visit their psychologist or belong to a community of other caregivers report more positive on their wellbeing. As taking care of a person living with dementia becomes a fulltime job, (3) it also becomes harder to relax and take some time for themselves. They feel like they are continuously occupied with the PLWD and struggle to switch off in their own free time.

> ![image](https://user-images.githubusercontent.com/67425520/210588771-f2584e04-b744-4c1d-90f3-e0a81ea5141b.png)
***


_Figure 2: Overview of health and wellbeing challenges and current practices that are implemented to improve the problem._


