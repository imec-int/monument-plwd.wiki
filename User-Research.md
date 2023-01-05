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


## First iteration – prototype with sensory monitor and diary 

The solution monitors several parameters of PLWD: number of steps, sleep, heart rate and mood. The first three parameters can be measured using wearables, whereas the mood is determined by the informal caregiver with a scoring mechanism. To detect disease evolutions over time, notes can be added in the system and linked with an activity or event. Figure 9 and figures A4 - A5 display the mobile application wireframes developed for this concept.

>![image](https://user-images.githubusercontent.com/67425520/210746973-ac1b2373-6afb-4e2a-bae5-7ca294352459.png)
***
_Figure 9: Wireframes developed for the initial concept displayed on a smartphone. The wireframe on the left shows the homepage with an overview of measured parameters, the wireframe on the right indicates the mood scoring page_

According to the Global Deterioration Scale (CGS) there are 7 stages of dementia :
1.	No cognitive decline 
2.	Very mild cognitive decline
3.	Mild cognitive decline
4.	Moderate cognitive decline
5.	Moderately severe cognitive decline
6.	Severe cognitive decline
7.	Very severe cognitive decline

In line with the goal of the project, the prototype will mainly focus on early and mid-stages (stages 4, 5 and 6) as these are the stages for which the person has received a diagnosis but still functions independent and/or lives at home. During the interviews we’ve noticed that depending on the stages, the primary informal caregiver of a person living with young onset dementia will be interested in different features. Therefore, we’ve decided to develop a modular prototype that can be adjusted to the caregiver’s needs instead of the stage of dementia. To estimate which functionalities are most interesting to include, we summarize the most common symptoms for PLWD stage 4-6 below. 

In stage 4, PLWD have a moderate cognitive decline which can lead to the following symptoms: 
-	Difficulty concentrating
-	Forgets recent events
-	Cannot manage finances
-	Cannot travel alone to new places
-	Difficulty completing tasks
-	In denial about symptoms
-	Socialization problems, resulting in withdrawal from friends or family
-	Physician detects cognitive problems
Stage 4 lasts approximately 2 years and PLWD in this stage still try to perform their activities independently. 

In stage 5, the mid-stage with moderately severe cognitive decline which lasts on average 1,5 years, we witness following signs and symptoms: 
-	Major memory deficiencies
-	Need assistance with activities of daily living (ADL) like dressing, bathing, etc.
-	Forgets details like address or phone number
-	Doesn’t know time or date
-	Doesn’t know where they are
The caring responsibility of the primary informal caregiver slowly grows during this stage, as well as anxiety when not around.

Stage 6 lasts 2,5 years and is characterized by severe cognitive decline and displays following symptoms:
 
-	Cannot carry out ADL without help
-	Forgets names of family members
-	Forgets recent events
-	Forgets major events in past
-	Difficulty counting down from 10
-	Incontinence (loss of bladder control)
-	Difficulty speaking
-	Personality and emotional changes
-	Delusions
-	Compulsions
-	Anxiety


At stage 6 it becomes nearly impossible for PLWD to stay home alone. Therefore, the primary informal caregiver must either stay at home or rely on other caregivers like friends and family or professional caregivers such as volunteers, nurses, or day-care to support in the caring activities. 

The primary informal caregivers found sensory monitoring important especially for stage 4 and 5. The secondary informal caregivers on the other hand showed more interest in the journaling possibility of the concept - they only get part-time involved in a later stage (5-6) and could use this tool to inform and be informed. Because the primary informal caregiver, our main target, is not yet convinced about the added value of the journaling aspect (see appendix A, figures A6-A7) we decided to focus on the sensory part of the prototype.


## Second iteration – location tracker prototype

The primary informal caregivers are mainly interested to monitor location, activity, sleep, and hygiene, without acting as ‘Big Brother’. Monitoring reassures the caregiver that the PLWD is self-reliant when home alone, which contributes to the (mental) health and wellbeing of the caregiver. 

Knowing the exact whereabouts of PLWD via location tracking is desirable at different stages of the disease (see figure 10). Insight into the daily activities of PLWD such as sleeping and showering are informative for the caregiver but are not perceived as a must. To safeguard the patient’s privacy, the prototype will focus on location tracking. 

>![image](https://user-images.githubusercontent.com/67425520/210749310-13497ca3-4ecd-47c4-988e-6efd40dddc48.png)
***
_Figure 10: Picture demonstrating the risk of getting lost at the different stages of dementia. When you live at home with family, which is a typical situation during the early stages of young onset dementia, the risk is medium level. To reduce the risk, PLWD should be accompanied or tracked using location technology. (Source: https://brainxchange.ca/Public/Files/Safety/PLWD-who-go-missing.aspx)_

Especially in the early stages informal caregivers motivate PLWD to remain active throughout the day as this contributes to slower cognitive decline, greater social interactions, independence, improved self-esteem, and a better mood . PLWD are stimulated to leave the house to go to the bakery, ride the bike, visit friends, and more. To ensure PLWD remember the way back home, the informal caregiver works out fixed routes and routines with them. 

Currently, common GPS locators incorporated in smartphones are being used, but these tracking devices do not fulfil the needs of PLWD and the informal caregiver. These applications require the carer to log in if they wish to access the location data, implying that unexpected situations will most likely remain unnoticed. PLWD on the other hand want to maintain their independence but existing applications need action from their side – push an alarm button – to notify the informal caregiver when they get lost.  

Feedback provided by the primary informal caregivers point towards a system that generates notifications when PLWD deviate from their usual pattern, potentially indicating PLWD are lost or wandering. Adding other caregivers involved to the prototype is also specified as a desirable feature so location data can be shared (see figure 11-12). 

>![image](https://user-images.githubusercontent.com/67425520/210749506-86af7d26-3de3-4f19-ae13-e1b526963090.png)
***
 
_Figure 11: Example of the caregiver wireframe. The primary informal caregiver can add other informal caregivers to the prototype and indicate if they should be able to track and share location data of the PLWD._

>![image](https://user-images.githubusercontent.com/67425520/210749641-31528367-4239-4276-8f51-fe264bd26467.png)
***
 
_Figure 12: Example of the wireframe to track the location of Frank, a person diagnosed with dementia. The activity log is available for review and notifications are sent to the responsible informal caregiver when Frank deviates from the predicted route._

Informal caregivers had an overall preference for a smartwatch to monitor location. An elegant and discrete design, and an easy-to-read clock to help PLWD orient in time, could motivate them to wear the tracker continuously. The insights gathered so far made it possible to determine the minimal scope for prototype development (see figure 13):
* The prototype will make use of a smartwatch
* The application is used to track the location of PLWD
* Calendar events can be added in the application
* Other caregivers can be added in the application
* The application sends a notification to the indicated contact person when the PLWD deviates from their normal/expected behavior

>![image](https://user-images.githubusercontent.com/67425520/210749854-7a28e448-b9a2-4482-a99c-5e33ac5c45d9.png)
***
_Figure 13: Visual representation of the minimal scope to develop the remote monitoring prototype._

## Third iteration – remote tracking devices

According to the state of the art, several off the shelf devices are available that allow location tracking of PLWD. Some of these tracking devices include an alarm button as a safety mechanism for PLWD to press when they are lost. Others enable two-way voice communication, which allows to make a connection and the ability to help the PLWD from a distance. These devices come in different forms and shapes like watches, necklace or inserts in the shoe. 

Devices as described above often have a stigmatizing effect and don’t fit in everyday life. As a pragmatic solution, PLWD use smartphone applications such as WhatsApp location tracking. This however implies PLWD should carry their smartphone with them all the time. The informal caregivers indicated during earlier iterations that some PLWD, especially in early-stage young dementia, would prefer a regular smartwatch without alarm button as a location tracker. Having a smartwatch including a tracker and SIM card has the advantage to monitor location even when a smartphone is not in the vicinity. When the device can integrate other systems, extra functionalities could be added with a user-friendly interface.  

We added an addendum to the state-of-the-art study and created a new search for smartwatches that have these functionalities. Table 1 provides an overview of the most relevant features of the currently available smartwatches that meet our requirements. 

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

WEAR OS smartwatches | Price (euro) | SIM card | Activity | Battery in smart mode (days) | Sleep tracking | Heart rate monitoring | Google assistance | GPS | Waterproof (minutes)
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Fossil Gen 5LTE | 300 | yes | yes | 1.5 | yes | yes | yes | yes | Yes
Galaxy watch4 | 200 | yes | yes | 2 | yes | yes | yes | yes | yes (30’)
Galaxy watch4 classic LTE | 300 | yes | yes | 2 | yes | yes | yes | yes | yes (30’)
Mobvoi TicWatch Pro LTE | 300 | yes | yes | 3 (or 2) | yes | yes | yes | yes | yes
Montblanc Summit 2 | 1200 | yes | yes | 1 | yes | yes | yes | yes | yes
Montblanc Summit Lite | 800 | yes | yes | 1 | yes | yes | yes | yes | yes

</html>

_Table 1: Overview of smartwatches that can be used as independent location tracker and their functionalities._


During one of the study visits presented by HZ University of Applied Sciences in February 2022 an additional system was introduced to the MONUMENT partners, namely [FreeWalker – Moving Safely, Living Independently – AAL Programme (freewalker-aal.eu)](https://www.sciencedirect.com/science/article/pii/S2214782921000828). FreeWalker remains in a research stage, but some elements were made commercially available by SafetyTracer (https://www.safetytracer.eu/). SafetyTracer has several devices – kompy devices (see figure 14) – with similar functionalities and different formfactors which complies with the personalised preferences of PLWD.

>![image](https://user-images.githubusercontent.com/67425520/210752919-a67f69ff-3b10-40be-8898-3523eb5b99b6.png)
***
_Figure 14: Overview of available kompy devices and applications. (Source: https://www.safetytracer.eu/de-kompy)_

The functionalities of the SafetyTracer platform were very similar to the requirements identified during the iterations. Therefore, we decided to initially create and test the prototype with the kompy watch. Through minimal changes we could add features such as linking the location to certain calendar events and allowing multiple (temporary) caregivers to receive a notification and (temporary) link to the location of the PLWD. Eventually, integration of any type of device with an open API should allow the informal caregiver and PLWD to use it with a tracking device of their choice. Therefore, the codebase will be made available as open source. 

## Fourth iteration – minimal scope prototype

For the minimal scope prototype, we developed a web application integrating the kompy watch. The web application is available on both a computer and a smartphone. The functioning prototype is based on the wireframes mentioned above and has the following features:

1.	Login/sign-up page 
2.	Homepage 
3.	Map with the last known location
4.	Overview of the care circle
5.	Calendar
6.	Notification system via email and text message 

### 1.	Login/sign-up page
The login/sign-up page indicates what the website can be used for. To use the application, the informal caregiver must first create an account in three steps: add personal information, information about the PLWD, and the setup of the kompy watch (can be skipped) (see figure 15).

>![image](https://user-images.githubusercontent.com/67425520/210753263-52597499-37a7-480b-be09-f9860fdc6249.png)
***
_Figure 15: Screenshots from the web application developed for the remote monitoring prototype. After entering the welcoming page (upper image), the informal caregiver must sign up and create an account through 4 consecutive steps (lower images, from left to right)_

### 2.	Homepage

Once the informal caregiver has logged in, they arrive at the homepage. This page gives an overview of the calendar and the care circle. The menu bar at the top, allows the user to navigate between the different features (see figure 16). 

>![image](https://user-images.githubusercontent.com/67425520/210753744-b83c46d2-7318-44fb-9805-979bdd17fb17.png)
***
_Figure 16: Screenshot from the web application’s homepage, providing an overview of the care circle and the calendar._

### 3.	Location 
The location page indicates the current position of the kompy watch using an address stamp. If the location cannot be found, the last known position is displayed with a timestamp (see figure 17). It is important to note that the kompy watch uses a GPS signal, making it more difficult to track locations inside a building, and it can take up to five minutes to detect a GPS signal when going outside. 

>![image](https://user-images.githubusercontent.com/67425520/210753913-60f1623c-24f9-4b73-8882-19bddc3457a6.png)
***
_Figure 17: Screenshot from the location page of the web application. The last known position of the PLWD is indicated with a blue dot on a map._

### 4.	Care circle
The informal caregiver can create a care circle, containing a group of people involved in the care of PLWD (e.g., family members, friends, neighbours) (see figure 18). When someone has been added to the care circle, this person will get an invite to create an account for the web application to get access to the page of the PLWD. The informal caregiver can assign the appropriate access rights for each caregiver, being: 
* Access to location: always/when assigned as a contact person
* Access to calendar: never/read/read and edit
* Access to care circle: never/read/read and edit

>![image](https://user-images.githubusercontent.com/67425520/210754117-ad0b42ad-4d12-414c-b721-61a3055f9569.png)
***
_Figure 18: Screenshot from the webapplication providing information about the PLWD's care circle (top) and showing the option to add other informal caregivers or contact persons (bottom) _

### 5.	Calendar

The calendar feature allows the informal caregiver to schedule an event or an appointment for PLWD (see figure 19). When adding a new appointment, a contact person has to be assigned so a notification can be sent in case the PLWD is late. Contact persons can be part of the care circle but also external people like a hairdresser or physiotherapist. 

>![image](https://user-images.githubusercontent.com/67425520/210754626-1677004d-5e92-43e2-9809-f7dd86c6e13b.png)
***
Figure 19: Screenshot from the calendar page providing an overview of the PLWD's planned events (top) and the option to add an event (bottom)

### 6.	Notification system
When the PLWD is 10 minutes late for a registered appointment, the informal caregiver and the assigned contact persons receive a text message and an email (see figure 20). The message contains a link to the location page of the web app to check the actual position of the PLWD, the phone number of the PLWD (if available) and the phone numbers of the other contact persons. The web link remains valid until 20 minutes after the end of the appointment. 

>![image](https://user-images.githubusercontent.com/67425520/210754840-428333b3-342d-4852-a0d6-db96010288be.png)
***
_Figure 20: Example of an email notification generated by the web application when the PLWD is late for a scheduled appointment._

### 7.	User interactions
We organised several user experience (UX) tests with informal carers to validate the requirements and collect input for further improvements. Throughout the UX test we asked the end users to create an account, add someone to the care circle and add a relevant calendar event. During the first round of user testing, the integration with the kompy watch seemed unsuccessful. Therefore, we’ve included a feature to simulate that a PLWD is late for a calendar event to be able to trigger notifications (see figure 21). The figure below (figure 21) shows a visual presentation of this simulation feature.

>![image](https://user-images.githubusercontent.com/67425520/210755008-26c10dfe-4c29-42f3-9b0d-cce24953ca89.png)
***
_Figure 21: Screenshot from the web application showing the simulation feature to test the notification system._

Based on the end users' feedback we made the following changes to improve the user interface:
* A calendar week overview instead of a day overview on the homepage.
* Possibility to add events without a contact person and location for a complete overview of the week planning, including in-house visits or other recurring events such as a doctor visit at home or cleaning aid. 
* Feature to add the current location to google maps and start navigation.
* Possibility to choose whether the primary caregiver receives a notification or not.

After implementation of these requirements, we demonstrated our prototype at the Dementia XL Day at the Odense House in Mechelen to a group of seven informal caregivers. In general, they were enthusiastic about the prototype and indicated that the simplicity of the prototype makes it low-key and accessible for many (elderly) end users. Also, the possibility to add a contact person on site of the appointment is perceived as an advantage towards anticipation. They believe this innovation can save time for the informal caregiver and give the PLWD a better sense of independence. 

Beside those positive aspects there were also some remarks. First, the informal caregivers are worried that PLWD will not wear the watch because of possible shame, stigmatization, and the feeling of being controlled. To accommodate this, they suggest PLWD could receive messages through the watch (e.g., “it's time to leave for your appointment at the Odense house”). Informal caregivers also indicated that adding events to the calendar feels as another task, although they believe this innovation can save time. Lastly, the informal caregivers made us aware that the prototype will be most useful for PLWD stage 4, when the patient has only a moderate cognitive decline. For PLWD with a more advanced stage of dementia, more precautions are often needed to prevent them to go out alone.




























 






 











