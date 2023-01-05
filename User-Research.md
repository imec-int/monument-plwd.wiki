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

>![image](https://user-images.githubusercontent.com/67425520/210588520-c3bbeaf1-7814-4ef9-8919-ee44c68575a8.png)
***
_Figure 1:Graph representing how informal caregivers plot the problems they encounter in terms of frequency and impact.  _ 

Overall, informal caregivers master daily tasks and challenging situations related to safety (see appendix A), but they experience difficulties with health and wellbeing, communication, and social and leisure activities, in that order of importance. The caregivers however indicated that communication solutions should focus on communication with the PLWD instead of telecare systems that rather aim at supporting safety. The interview also pointed out that both the safety of the PLWD and the informal caregiver should be taken into consideration.

Health and wellbeing of the informal caregiver seemed the most impactful for three reasons (see figure 2): (1) they feel like they are slowly losing their partner and the (intimate) connection they used to have. The grief of losing someone that is mentally gone but physically still there makes them search for different ways in which they can still hold on to the past. Informal caregivers search for alternative ways to revive the connection via songs they both like, showing pictures of the past, or finding new activities. While the grief evolves, (2) the loneliness increases. Informal caregivers are often withdrawn from previous habits and lifestyles, and their social circle cannot provide the (emotional) support they need. They start feeling lonely and want to connect with likeminded individuals that truly understand what they are going through (e.g., the loss, the frustration, the challenges and how to cope) and want to be able to express their feelings (e.g., ability to vent without feeling guilty). Informal caregivers that regularly visit their psychologist or belong to a community of other caregivers report more positive on their wellbeing. As taking care of a person living with dementia becomes a fulltime job, (3) it also becomes harder to relax and take some time for themselves. They feel like they are continuously occupied with the PLWD and struggle to switch off in their own free time.

> ![image](https://user-images.githubusercontent.com/67425520/210588771-f2584e04-b744-4c1d-90f3-e0a81ea5141b.png)
***


_Figure 2: Overview of health and wellbeing challenges and current practices that are implemented to improve the problem._


**Communication** is directly linked to the wellbeing of the informal caregiver. As the disease evolves over time, it becomes very challenging to interact with PLWD. Dementia affects the brain's temporal lobe which influences the ability to process language. Even in early-stage dementia, caregivers may notice a decline in formal language (vocabulary, comprehension, and speech production), something all humans rely on to communicate verbally . By asking questions and trying to understand context by making PLWD to point out important elements, together with lots of patience, the informal caregivers uncover what the PLWD is trying to say. 
Dementia also changes a person’s ability to use reason and logic, which may lead to arguments. Because you cannot win an argument from someone whose brain is incapable of processing logic, caregivers often simply acquiesce or avoid discussion with PLWD (see figure 3 for an overview).

>![image](https://user-images.githubusercontent.com/67425520/210733606-bea73ff5-5a6d-4329-9454-d530f811df06.png)
***
_Figure 3: Overview of tasks and challenges related to communication and current practices that are implemented to improve the problem._

**Social and leisure activities** are closely related to the wellbeing of the informal caregiver. Finding appropriate social and leisure activities for PLWD is challenging. The disease impacts the ability to execute certain activities so informal caregivers search for new activities to do together or that give PLWD a feeling of pleasure and purpose. Moreover, as the disease evolves, the social network of PLWD might fade away as people often don’t know how to cope with the changing situation (see figure 4 for an overview). 

Although supporting the PLWD in their daily activities takes up a lot of time of the informal caregiver and daily problems occur (e.g., resistance to wash themselves), the impact on the informal caregiver remains limited (see appendix A, figure A1). The same applies to the PLWD’s safety (see appendix A, figure A2), although anticipating to unsafe situations is very difficult because it is not based on a habit or recurring behavior. Once the endangering behavior starts to repeat itself (e.g., repeated falling), PLWD have reached the tipping point where they can no longer live at home. In certain cases, the safety of the informal caregiver may also be compromised. This often occurs when the PLWD is suffering from psychotic attacks and becomes aggressive towards the caregiver.

>![image](https://user-images.githubusercontent.com/67425520/210734209-d7db5c0a-bade-4c2e-a22d-e5f8ebda1754.png)
***
 
_Figure 4: Overview of tasks and challenges of caregivers' social and leisure activities and current practices that are implemented to improve the problem._

# Conceptual solutions

To start, we drew four conceptual solutions that potentially contribute to the health and wellbeing, communication, and social and leisure activities of the informal caregiver and PLWD. 
To verify whether these concepts could increase resilience, informal caregivers were asked via one-on-one interviews (n=7) to examine the concept and share their initial thoughts. Afterwards we explained the concept, asked for feedback and a ranking of all concepts in relevance for informal caregivers. We focussed on solution for sleep, safety, stress/agitation and executing tasks.  

## Conceptual solution 1:  Sleep & night wandering monitor

Night wandering is a common trade for the person living with dementia. They lose their ability to distinguish day and night which can result in (multiple) visits to the bathroom or casual wanders around the house during the night (source: https://www.alz.org/help-support/caregiving/stages-behaviors/sleep-issues-sundowning). Moreover, dementia is known to impact eyesight, which can cause for instance falling or bumping into things. Changes in eyesight is caused by alterations in the brain, including basic eye functions like perception, and how the brain processes the information received by the eyes (source::https//dailycaring.com/dementia-and-eyesight-an-expert-explains-common-changes-and-behaviors-video/). There are three common changes and behaviors associated:
1.	the field of vision narrows as they would be wearing binoculars, 
2.	the brain shuts down information making it harder to distinguish between 2 or 3-dimensional objects 
3.	the changes in their vision, impact their motor skills. 


Altogether, this behavior has a high impact on informal caregivers living together with PLWD. They often remain alert during sleep to ensure PLWD do not endanger themselves during the night. 
To avoid incidents, the informal caregiver removes certain objects to prevent bumping into them or extra barriers are installed for the safety of the PLWD (e.g., stairs safety gate). 
Besides these mechanical solutions, digital alternatives also support PLWD at night:   
-	Lighting up certain areas for visibility and guidance
	* Leave on the bathroom lights
        * Motion sensors with lights 
        * Mobile lights placed in such a way they light up the direction towards the bathroom for example
-	Special alarm clocks projecting and indicating time of day, trying to orient PLWD in time and space

Despite these preventive actions, informal caregivers indicate they remain in a sort of ‘wake’ mode at night in case intervention should be required. Also, when the PLWD suffers from occasional psychotic attacks, the caregiver stays alert during the night, to safeguard both the safety of the PLWD and themselves. 

Inadequate sleep has an impact on mood and behavior of the PLWD and informal caregiver.  As such providing a solution that contributes to better sleep, could increase the health and wellbeing of the informal caregiver. The first conceptual solution monitors whether a person with dementia is getting up at night (see figure 5). When this happens, the lights in the room towards the bathroom automatically switch on. The caregiver also receives an alarm so they can help the PLWD. In the bedroom a special alarm clock is present to indicate the right time of day and orient the PLWD in time and space. 


![image](https://user-images.githubusercontent.com/67425520/210735608-54fb966a-b72b-48b5-adf3-9229f45e56d9.jpeg)

_Figure 5: Conceptual solution to monitor sleep and night wandering of PLWD._


To adjust the monitoring to the caregiver’s needs, a flexible alarm system can be linked. 
For example, having the ability to receive notifications when they deviate from their regular route (e.g., the way to the bathroom). Therefore, the solution requires a geofencing mechanism. Informal caregivers also prefer personalized light settings: bright for the elderly, but soft for people with young dementia. The solution should also turn off the lights automatically when the PLWD is back in bed. 
A nice add on could be that the system nudges the PLWD to behave a certain way: guide them in the toileting process, remember to hold the handle to prevent falling, or help them back to bed. This could be done through pre-recorded speech of the informal caregiver. 
To improve overall care, incorporated automatic alerts could help identify if the PLWD has experienced multiple consecutive nights of poor sleep. Together with planned activities and tracked symptoms of that period, the caregiver can explore the triggers of poor sleep quality.


## Conceptual solution 2: Safety system

In general, informal caregivers try to avoid unsafe situations by taking precautions, going from hiding the car keys to installing sensor-based systems such as door locks or a camera system to monitor the person living with dementia. Safety may be affected by changes in the environment but also by dementia-related symptoms like confusion, memory loss and disorientation, limited mobility and coordination (source: https://www.betterhealth.vic.gov.au/health/conditionsandtreatments/dementia-safety-issues#safety-inside-the-home-for-people-with-dementia). Many technological solutions exist to help prevent dangerous situations (e.g., smart button for cooking top) or warn the care circle in case a dangerous event takes place (e.g., fall monitor system). But unsafe events are unpredictable and inconsistent so there is no one-size-fit-all solution, which creates concern and puts a brake on the caregiver’s personal activities. 

![image](https://user-images.githubusercontent.com/67425520/210735846-808d92ed-466b-487b-b135-ef4a47d25eef.jpeg)

 
_Figure 6: Conceptual solution to increase the safety of PLWD._


The concept for safety (see figure 6) was built to increase the caregiver’s health and safety as well as their social and leisure activities. Imagine a modular solution that uses sensors to monitor whether a dangerous situation occurs – the tap water keeps running, the cooking stove is on for too long, etc. After detection of a potentially dangerous situation, the system sends a warning to your smartphone. In turn you can start a video call (one way) with the PLWD to nudge them towards the right behavior. 

Several informal caregivers indicated this solution as the least attractive and suggested a more flexible approach in which different sensors could be added. Moreover, the informal caregiver would need contextual information upon a notification to assess the danger. This could be done with cameras, but they feel uncomfortable with the ‘Big Brother’ aspect. The (un)predictive nature makes the return on investment questionable. Nevertheless, the unidirectional and automatic opening of a communication channel by the caregiver while no interaction is required from the PLWD sparked interest among caregivers.


## Conceptual solution 3: Guiding task execution

Participating in suitable activities can help a person with dementia to achieve purpose and pleasure. It can also play a role in in dealing with challenging behaviors . Exercise for example has a positive impact on their mood, sleep, maintenance of motor skills and social skills. Considering the positive impact, informal caregivers try to stimulate activities and task performance in the person living with dementia. Yet, dementia is also known to make everyday tasks difficult, especially as the disease evolves over time . There are several actions the informal caregivers already take to make task execution easier for PLWD. This can go from reminders (e.g., a note on the table or day calendar), to a step-by-step guide for simple tasks or even a demonstration for more complex actions allowing the PLWD to mirror the behavior (e.g., gardening). A solution that supports PLWD to execute tasks independently can contribute to the health and wellbeing of PLWD and expand their social and leisure activities. 

>![image](https://user-images.githubusercontent.com/67425520/210741523-fb92dfef-23e7-435f-917c-6a52c8dae52d.jpeg)
***
_Figure 7: Conceptual solution to guide PLWD in performing daily tasks and social activities._

The concept was presented as a step-by-step guide tailored to the needs of PLWD (see figure 7). The PLWD wears a watch that guides them via speech to execute the tasks. The informal caregiver can schedule tasks and the PLWD are notified when the task starts. PLWD subsequently receive a spoken message from the caregiver that helps them perform the task. Like this, the informal caregiver can split complex tasks into multiple small tasks and support PLWD step-by-step through voice recording. 

Caregivers confirm that PLWD can no longer perform complex tasks which leads to additional responsibilities for the caregiver – either to perform the task for PLWD or via step-by-step guidance. They feel the concept can help them in having PLWD to perform activities such as personal hygiene that otherwise would lead to resistance/anger. Ideally, the solution does not require any interaction from the PLWD, and it should focus on very simple tasks. According to the informal caregivers the conceptual idea can also be linked to activities related to the sleep and safety solutions (e.g., hold on to the bar before sitting down on the toilet). Also, the caregivers suggested to integrate a motivational component for PLWD into this concept (e.g., good job, you are doing well). 


## Conceptual solution 4: Stress/Agitation Monitor

Restlessness and agitation are common behaviors in people living with dementia and understanding the root cause supports appropriate care. For example, when a strange noise causes agitation the caregiver knows how to reassure the PLWD .  Recognizing what is going on with PLWD can contribute to health and wellbeing, and communication between informal carers and PLWD. 

>![image](https://user-images.githubusercontent.com/67425520/210741801-8a6cc4c4-f962-428c-b299-f27a551f53af.jpeg)
***
 
_Figure 8: Conceptual solution that allows the informal caregiver to monitor the stress level of PLWD_


The solution was presented as a watch measuring heart rate and galvanic skin response as an indication of agitation. The output can be seen on a smartwatch or online platform. Caregivers acknowledge it would be useful to have insights in situations where PLWD are experiencing increased stress levels so they can act accordingly: 
	* Indication of psychosis attack
        * Indication of panic mode
        * Indication of boredom

The informal caregivers would like to receive a notification (rule based) via a smartphone application or online platform when stress levels of the patient are elevated, together with suggestions on how to react (e.g., change activity). In case of psychosis, these notifications should alert the carer to take precautions for self-protection. Additionally, they see benefits for usage in care centres as employees have to follow up multiple individuals and it would provide them with insights into prioritization. 
The possibility to measure more parameters like blood pressure and heartrate, would make it easier to follow up on the general health of PLWD and an easy-to-read time indication would help PLWD to orient themselves. Ideally this solution also operates with a cascading system indicating who to contact in case the primary caregiver cannot (re)act in time. Linking the concept to an alarm center ensures the safety of PLWD (when no caregiver is available) and the caregiver (for example in the case of psychosis).

## Conclusions of the prior study
The interviewed informal caregivers were all primary caregivers living with PLWD. Among the caregivers there was no consensus when ranking the conceptual solutions. This is due to the differences in the stage of dementia as well as the affected brain area. Each situation is unique and evolves over time meaning there is no one solution to support all informal caregivers equally. Instead, a modular tool to adjust the type of sensors depending on the caregiver’s need would contribute to their health, wellbeing, and overall resilience. This led to a new remote monitoring prototype design including personas and a scenario.


# MONUMENT remote monitoring prototype design

The primary informal caregiver, often the life partner, has the main responsibility and takes on most of the caring tasks. As the disease evolves more activities are added, but also the type of care depends on the disabilities of PLWD. The intensity of the different tasks grows over time, as well as their concerns for PLWD. Primary caregiver experiences a lot of distress trying to fulfil several roles simultaneously – studying or working, household, and caring. 

The remote monitoring concept deploys technology to assist and track PLWD from a distance, follow up on the situation and gather relevant data using an online platform (see appendix A, figure A3). Through the platform, information can be easily exchanged between the primary and other informal caregivers like friends and family. This approach should reduce the number of tasks for the primary caregiver, leaving room to focus on work or studies and pursue private activities. Increasing resilience of the primary caregiver ensures that PLWD can continue living at home. 

Based on the state of the art and the interview, the prototype aims for (primary) informal caregivers living with a person with young onset dementia who are open to use technology to cover (part of) their tasks. The older informal caregivers are more resistant because they fear technology might replace human contact and are more protective of their caring experience. The wireframes developed for this concept were evaluated with the informal caregivers in multiple iterations to improve the application.




 






 











