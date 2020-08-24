# COVID-19 Concepts Annotation Guidelines 

This annotation guideline was developed in collaboration with the Coronavirus Infectious Disease Ontology (CIDO) team led by Dr. Yongqun He. 
Reference: https://www.nature.com/articles/s41597-020-0523-6

Download: [v3.0](https://docs.google.com/document/d/1es9MaUOfnQDb3oeOiSZFLEogxCp3K6q1ccZhhpQuGXQ/edit?usp=sharing)

 
## Table of Contents
Background	 
Annotation Tool	 
Signs and Symptoms	 
1) FEVER	 
2) CHILL	 
3) COUGH	 
4) FATIGUE	 
5) NASAL OBSTRUCTION	 
6) LOSS OF APPETITE	 
7) DIARRHEA	 
8) ABDOMINAL PAIN	 
9) NAUSEA	 
10) VOMITING	 
11) SORE THROAT	 
12) HEADACHE	 
13) MYALGIA	 
14) LOSS OF TASTE	 
15) LOSS OF SMELL	 
16) DYSPNEA	
17) CHEST PAIN	 
18) DELIRIUM	 
19) HYPERSOMNIA	 
20) CYANOSIS	 
Risk factors for severe diseases	 
1) PREGNANCY	 
Attributes:	 
1) CERTAINTY	 

 
## Background 
The fast spread of the emerging infectious coronavirus disease-2019 (COVID-19), caused by severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2), led to a worldwide pandemic with high morbidity and mortality rates 1. This guideline describes the specific types of information that should be annotated for detecting essential concepts in COVID-19 including signs and symptoms, some risk factors of severe disease, etc. For indication keywords, the corresponding attributes should be also annotated (details are in the Attributes section). This annotation guideline was developed in collaboration with the Coronavirus Infectious Disease Ontology (CIDO) team led by Dr. Yongqun He. Reference: https://www.nature.com/articles/s41597-020-0523-6


## Annotation Tool
The annotation tool for this project is the Multi-document Annotation Environment (MAE), a Java-based natural language annotation software package. MAE is a non-web-based annotation tool. All annotation tasks will be defined in a document type definition (DTD) file. Due to its lightweight feature, the software can be easily shared and updated across multiple sites without configuration and testing. 

Application: MAE_v2.2.9.jar
DTD version: covid_XX.dtd
Download: https://github.com/keighrim/mae-annotation

 
## Signs and Symptoms

The following signs and symptoms were collected from CDC and Mayo Clinic website as well as literature review.
https://www.cdc.gov/coronavirus/2019-ncov/symptoms-testing/symptoms.html
https://www.mayoclinic.org/diseases-conditions/coronavirus/symptoms-causes/syc-20479963
Wang, D. et al. Clinical Characteristics of 138 Hospitalized Patients With 2019 Novel Coronavirus-Infected Pneumonia in Wuhan, China. JAMA, doi:10.1001/jama.2020.1585 (2020).
Wang, F.-S. & Zhang, C. What to do next to control the 2019-nCoV epidemic? The Lancet 395, 391-393, doi:10.1016/s0140-6736(20)30300-7 (2020).

1) FEVER
Elevated body temperature due to failed thermoregulation.|Hyperthermia is defined as a temperature greater than 37.5-38.3 degree celsius (100-101 degree Fahrenheit).
HPO code in CIDO: HP:0001945
Cross References:    UMLS:C0015967, SNOMEDCT_US:50177009, SNOMEDCT_US:386661006, MSH:D005334

Mentions of the following:
•	fever
•	high temperature
•	high body temperature
•	hyperthermia
•	elevated temperature
•	elevated body temperature
•	febrile
•	febris
•	pyrexia
•	pyrexial
•	temperature greater than 37.5-38.3 degree celsius (100-101 degree Fahrenheit).

Or any other mention of fever.
Example: Temperature 38.5° temporal, recheck
Exclusion: allergy reaction.

2) CHILL
A sudden sensation of feeling cold.|The word chills can also refer to an episode of shivering, accompanied by paleness and feeling cold.
HPO code in CIDO: HP:0025143
Cross References: NONE

•	chill
•	chills
•	coldness

Or any other mention of chill.
Example: Currently XXX has the following symptoms: Chills, Myalgia, Sore throat, Headache.
Exclusion: allergy reaction.

3) COUGH
A sudden, audible expulsion of air from the lungs through a partially closed glottis, preceded by inhalation. It includes subclasses of productive cough, nonproductive cough, whooping cough
HPO code in CIDO: HP: 0012735
Cross References:    SNOMEDCT_US:49727002, MSH:D003371, UMLS:C0010200, SNOMEDCT_US:272039006, SNOMEDCT_US:263731006
•	dry cough
•	dry coughing
•	unproductive cough
•	non productive cough
•	non-productive cough
•	cough unproductive
•	cough non-productive
•	cough non productive
•	cough unproductive
•	productive cough
•	cough productive
•	whooping cough

Or any other mention of cough.

Example: Patient had the following symptoms at onset: fatigue, cough, runny nose, congestion and body aches
Exclusion: allergy reaction.

 4) FATIGUE

A subjective feeling of tiredness characterized by a lack of energy and motivation.|Fatigue is distinct from muscle weakness. 
HPO code in CIDO: HP:0012378
Cross References:    SNOMEDCT_US:84229001, UMLS:C0015672, SNOMEDCT_US:248274002, MSH:D005221

•	fatigue
•	tired
•	tiredness
•	fatigued
•	energy loss
•	lack of energy
•	no energy
•	weariness
•	exhausted
•	Malaise

Or any other mention of fatigue.
Example: Patient had the following symptoms at onset: fatigue, cough, runny nose, congestion and body aches
Exclusion: allergy reaction

5) NASAL OBSTRUCTION 
Reduced ability to pass air through the nasal cavity often leading to mouth breathing.
HPO code in CIDO: HP:0001742
Cross References:    UMLS:C0027429, UMLS:C0027424, MSH:D015508, SNOMEDCT_US:232209000, SNOMEDCT_US:68235000, SNOMEDCT_US:267100006

•	blocked nose
•	congested nose
•	nose block
•	nasal congestion
•	stuffy nose
•	runny nose
•	running nose
•	nasal blockage
•	blockage of nose
•	obstruction of nose
•	nasal obstruction
•	congestion of nose
Or any other mention of nasal obstruction.
Example: Patient had the following symptoms at onset: fatigue, cough, runny nose, congestion and body aches
Exclusion: allergy reaction

6) LOSS OF APPETITE 
A lack or loss of appetite for food (as a medical condition).
HPO code in CIDO: HP:0002039
Cross References:    UMLS:C0003123, SNOMEDCT_US:79890006, MSH:D000855

•	loss of appetite
•	appetite loss
•	no appetite
•	anorexia
•	food aversion
Or any other mention of appetite loss.
Example: Symptoms include loss of appetite and sleeping more. 
Exclusion: allergy reaction

7) DIARRHEA 
A reduced number of lymphocytes in the blood.
HPO code in CIDO: HP:0002014
Cross References:    UMLS:C0011991, SNOMEDCT_US:267060006, MSH:D003967, SNOMEDCT_US:62315008

•	diarrhea
•	loose bowel movement
•	watery stool
•	loose stool
•	diarrhoea
•	diarhea
•	diarhoea
•	diarrhea

Or any other mention of diarrhea.
Example: She has been eating and drinking food, no diarrhea (negated) or vomiting.
Exclusion: allergy reaction

8) ABDOMINAL PAIN 
An unpleasant sensation characterized by physical discomfort (such as pricking, throbbing, or aching) and perceived to originate in the abdomen.|Abdominal pain can be crampy, achy, dull, intermittent or sharp. The terms stomach ache and stomach cramps are nonmedical terms often used to describe pain in the mid- or upper abdominal area, even though it is not the case that the (smooth) muscles of the stomach or the abdomen have cramps. Stomach pain is another layperson term commonly used to refer to abdominal pain.
HPO code in CIDO: HP:0002027
Cross References:    MEDDRA:10000081, SNOMEDCT_US:21522001, UMLS:C0000737, MSH:D015746

•	abdominal pain
•	stomach pain
•	gut pain
•	pain abdominal
•	stomachache
•	belly ache
•	bellyache
•	gastrointestinal pain
•	gastro pain
•	pain in stomach
•	abdominal discomfort
•	upset stomach

Or any other mention of abdominal pain.
Example: Her chief complaint is abdominal pain.
Exclusion: allergy reaction

9) NAUSEA
A sensation of unease in the stomach together with an urge to vomit.
HPO code in CIDO: HP:0002018
Cross References:    MEDDRA:10028813, UMLS:C0027497, SNOMEDCT_US:422587007, MSH:D009325

•	nausea
•	gagging
•	disgust

Or any other mention of nausea.
Example: XXX
Exclusion: allergy reaction

10) VOMITING
Forceful ejection of the contents of the stomach through the mouth by means of a series of involuntary spasmic contractions.
HPO code in CIDO: HP:0002013
Cross References:    UMLS:C0042963, SNOMEDCT_US:249497008, MEDDRA:10047700, MSH:D014839, SNOMEDCT_US:300359004, SNOMEDCT_US:422400008

•	vomiting
•	emesis
•	throwing up

Or any other mention of vomiting.
Example: She has been eating and drinking food, no diarrhea or vomiting (negated).
Exclusion: allergy reaction

11) SORE THROAT 
Inflammation (due to infection or irritation) of the pharynx.
HPO code in CIDO: HP:0025439
Cross References: NONE   
•	sore throat
•	throat soreness
•	throat pain
•	pharyngeal pain
•	pharyngeal discomfort
•	pharynx pain
•	pharynx discomfort
•	throat discomfort
•	difficulty swallowing

Or any other mention of sore throat.
Example: Throat discomfort and loss of taste.
Exclusion: allergy reaction

12) HEADACHE 
Cephalgia, or pain sensed in various parts of the head, not confined to the area of distribution of any nerve.|Headache is one of the most common types of recurrent pain as well as one of the most frequent symptoms in neurology. In addition to occasional headaches, there are well-defined headache disorders that vary in incidence, prevalence and duration and can be divided into two broad categories. In secondary headache disorders, headaches are attributed to another condition, such as brain tumour or head injury; for the primary disorders the headache is not due to another condition.
HPO code in CIDO: HP:0002315
Cross References:    SNOMEDCT_US:25064002, UMLS:C0018681, MSH:D006261

•	headache
•	cephalalgia
•	head pain
•	pain in head
•	head ache
•	aching head
•	head aching
•	migrane
•	migraine

Or any other mention of headache.
Example: CHIEF COMPLAINT: Headache
Exclusion: allergy reaction

13) MYALGIA 
Pain in muscle.
HPO code in CIDO: HP:0003326
Cross References: MSH:D063806, UMLS:C0231528, SNOMEDCT_US:68962001

•	myalgia
•	muscle pain
•	muscle pains
•	muscle ache
•	muscle aches
•	muscular aching
•	muscular pain
•	myalgic
•	myodynia
•	muscle discomfort
•	muscular discomfort
•	pain in muscle

Or any other mention of myalgia.
Example: Currently Ms. XXX has the following symptoms: Myalgia

14) LOSS OF TASTE 
A rare condition that is characterized by a complete loss of taste function of the tongue.
HPO code in CIDO: HP:0041051 
Cross References: NONE

•	impaired taste sensation
•	lost taste
•	absent sense of taste
•	loss of taste
•	ageusia

Or any other mention of loss of taste.
Example: Throat discomfort and loss of taste.

15) LOSS OF SMELL
An inability to perceive odors. This is a general term describing inability to smell arising in any part of the process of smelling from absorption of odorants into the nasal mucous overlying the olfactory epithelium, diffusion to the cilia, binding to olfactory receptor sites, generation of action potentials in olfactory neurons, and perception of a smell.
HPO code in CIDO: HP:0000458
Cross References:    UMLS:C0003126, SNOMEDCT_US:44169009, MSH:D000857


•	Loss of smell
•	Lost smell

Or any other mention of loss of taste.
Example: Olfactory hallucinations, lost of taste and smell.

16) DYSPNEA
Difficult or labored breathing. This is an emergency warning sign.
HPO code in CIDO: HP:0002094
Cross References:    MSH:D004417, UMLS:C0013404, SNOMEDCT_US:230145002, SNOMEDCT_US:267036007

•	dyspnea
•	shortness of breath
•	sob
•	respiratory difficulty
•	breathing difficulties
•	difficult breathing
•	difficult to breathe
•	panting
•	hyperpnea
•	gasping
•	gasp
•	rapid breathing
•	breathing fast
•	fast breathing
•	trouble breathing
•	breathing difficulty
•	abnormal breathing

Or any other mention of dyspnea.
Example: URI (chest pain and tightness and difficult breathing, fatigue)
Exclusion: allergy reaction

17) CHEST PAIN
An unpleasant sensation characterized by physical discomfort (such as pricking, throbbing, or aching) localized to the chest. This is an emergency warning sign.
HPO code in CIDO: HP: 0100749
Cross References:    UMLS:C0008031, MSH:D002637, SNOMEDCT_US:29857009

•	thoracic pain
•	chest pain

Or any other mention of chest pain.
Example: URI (chest pain and tightness and difficult breathing, fatigue)
Exclusion: allergy reaction

18) DELIRIUM
A state of sudden and severe confusion. This is an emergency warning sign.
HPO code in CIDO: HP:0031258
Cross References:    NONE

•	new confusion 
•	delirium

Or any other mention of delirium.
Example: Events over the last 24 hours: No acute events and Delirium (negated).
Exclusion: allergy reaction

19) HYPERSOMNIA
Excessive sleepiness. This is an emergency warning sign.
HPO code in CIDO: HP:0100786
Cross References:    UMLS:C0917799, SNOMEDCT_US:77692006, MSH:D006970
 
•	inability to wake or stay awake
•	hypersomnia
•	excessive sleepiness

Or any other mention of hypersomnia.
Example: Symptoms include decreased appetite and sleeping more. 
Exclusion: allergy reaction

20) CYANOSIS
Bluish discoloration of the skin and mucosa due to poor circulation or inadequate oxygenation of arterial or capillary blood, especially bluish lips or face. This is an emergency warning sign. 
HPO code in CIDO: HP: 0000961
Cross References:    UMLS:C0010520, MSH:D003490, SNOMEDCT_US:3415004, SNOMEDCT_US:119419001
 
•	blue discoloration of the skin
•	blue color of face
•	Acrocyanosis
•	Circumoral cyanosis
•	bluish lips  
•	bluish face

Or any other mention of cyanosis.
Example: Head: Reveals a bluish lip discoloration with breathing with purse lips.
Exclusion: allergy reaction

## Risk factors for severe diseases
1) PREGNANCY

Pregnancy is the term used to describe the period in which a fetus develops inside a woman's womb or uterus.
https://www.nichd.nih.gov/health/topics/pregnancy/conditioninfo#:~:text=Pregnancy%20is%20the%20term%20used,segments%20of%20pregnancy%2C%20called%20trimesters.

•	pregnant
•	pregnancy
•	gestation

Example: 27 Weeks Gestation Pregnant
Exclusion: personal history

Note: see the file with ICD 10 codes for other risk factors.
 
Attributes:
1) CERTAINTY
Negated: the problem does not exist in the patient
•	Patient does not have chest pain.


Possible: patient may have a problem, but there is uncertainty expressed in the note. Possible takes precedence over negated, so terms like “probably not” or “unlikely” categorize problems as being possible just as “probably” and “likely” do
•	This is very likely to be dyspnea.
•	Questionable / small chance of dyspnea.
•	Dyspnea is possible / probable.
•	We are unable to determine whether she had delirium.
•	this is probably not delirium. 


Hypothetical: medical problems that the note asserts the patient may develop
•	If you had dyspnea.

Positive
•	Patient has cough.
•	He felt myalgia.


 
 
* yellow highlight is a default value

 


 

