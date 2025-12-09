# Lab 9: Milestone 3 Demo Preparation
## 1. Demo-Data Strategy (Content & Use-Case Alignment)

### 1.1 User Profiles
- Bahadır Kuşcan (bahadirkuscan, Moderator)
- Muhammet Kartepe (AdANaLi01, user to be banned)
- Şeyda Ceylan Yılmaz (seyda_ylmz, user who reports AdANaLi01)
- Salim Fatih Kumcu (salimf0670, user that posts misinformation comment)
- Yiğit Ulusoy (yigit.png, user that reports misinformation comment)
- Ayşe Diler (sevdam.eskisehir, user that gets reported for no reason)
- Eren Tavacı (tavaci_eren, user that reports people for no reason)
- Zeynep Kantarcı (zeynos1212, user whose garden is going to be banned)
- Eymen Çeliktürk (eymencelikturk, user who reports a garden)

### 1.2 Pre-Populated System State
- The user Muhammet Kartepe will have an absurd amount of finished tasks, which implies that the user had been abusing the "impact point" system.
- The user Salim Kumcu will have a comment on the forum page which contains misinformation about carrots.
- There will be a garden owned by the user Zeynep Kantarcı which has an absurd location, which implies that the garden is in fact fake.
---

### 1.3 Edge-Case & Validation Data

- **False User Report Rejected by Moderator**  
  - User **Eren Tavacı (`tavaci_eren`)** will submit a report against **Ayşe Diler (`sevdam.eskisehir`)** with no meaningful description and no clear policy violation.
  - This allows us to demonstrate how moderators review low-quality / bad-faith reports and **explicitly reject** them instead of blindly enforcing every report.
- **Suspicious Impact Points with Edge Statistics**  
  - In addition to **Muhammet Kartepe (`AdANaLi01`)** having an absurd number of finished tasks, we will include:
    - Tasks finished at unrealistic timestamps (e.g., multiple tasks completed at exactly the same second).
    - A very skewed distribution of task types (e.g., only the fastest / easiest tasks being completed).
  - This lets us show how the **Impact Summary** page helps moderators detect abnormal patterns and conclude that the user is abusing the impact system, which justifies banning the account.

---

## 2. Demo Plan (Presentation Flow & Key Scenarios)

### 2.1 Structure & Timing
- 15 Minutes
- Presenter: Bahadır Kuşcan & Eymen Çeliktürk
- The mobile demo and the web demo will be interconnected with the same scenario flow.

### 2.2 Step-by-Step Flow

## Mobile Demo Starts

### Features to be Presented
1. Garden Location on Map & Get Directions
2. Garden Reporting

### Presentation Flow

- **00:00 Step 1:** Look at Gardens Tab  
- **01:00 Step 2:** Check garden adress  
- **02:00 Step 3:** Report garden  

## Web Demo Starts
### Features to be Presented
1. Moderation
2. Impact Summary
3. Info Hub
4. Forum Like

### Presentation Flow

- **03:00 Step 4:** Moderator logs in.  
- **03:30 Step 5:** Moderator sees 4 reports in moderation dashboard.(a forum post reported, a user reported, a garden reported, and an empty report)   
- **04:00 Step 6:** Moderator takes a look at garden report.   
- **04:30 Step 7:** Garden does not exist and it gets deleted.
- **05:30 Step 8:** Moderator takes a look at forum report. 
- **06:30 Step 9:** Then he examines the said post comment in the forum.   
- **06:30 Step 10:** He fact checks from the info hub and concludes that the comment was indeed containing misinformation.   
- **07:30 Step 11:** The moderator sees another report which in fact is not really a guideline violation so he rejects the report.
- **08:15 Step 12:** Moderator takes a look at user report. 
- **09:00 Step 13:** Moderator inspects the profile of the reported user and checks impact scores. He sees that the user has an absurd amount of tasks completed, so he concludes that the user is abusin the "impact point" system and bans him.
