Contains Nonbinding Recommendations

Deciding When to Submit a 510(k) for
a Change to an Existing Device

Guidance for Industry and
Food and Drug Administration Staff

Document issued on October 25, 2017.

The draft of this document was issued on August 8, 2016.

This document supersedes Deciding When to Submit a 510(k) for a Change to
an Existing Device, dated January 10, 1997.

For questions about this document regarding CDRH-regulated devices, contact the 510(k) Staff at
301-796-5640.

For questions about this document regarding CBER-regulated devices, contact the Office of
Communication, Outreach, and Development (OCOD) at 1-800-835-4709 or 240-402-8010.

U.S. Department of Health and Human Services
Food and Drug Administration

FDA

U.S. FOOD & DRUG
ADMINISTRATION

Center for Devices and Radiological Health
Center for Biologics Evaluation and Research

1

<!-- PAGE BREAK -->

Contains Nonbinding Recommendations

Note that the first question is whether the change is being made with the intent to significantly
improve the safety or effectiveness of the device, for example, to significantly improve clinical
outcomes, to mitigate a known risk, in response to adverse events, etc. (Figure 1 - Main Flowchart).
If so, the change likely could significantly affect safety or effectiveness and submission of a new
510(k) is likely required. If not, you should continue to follow the logic scheme shown in Figure 1,
below.

<figure type="FLOWCHART">Figure 1 - Main Flowchart
```diagram/mermaid
flowchart TD
n1["Change made with intent to<br>significantly improve the<br>safety or effectiveness of the<br>device"]
n2["New 510(k)"]
n3["Labeling change?"]
n4["Go to Chart A"]
n5["Technology, engineering,<br>or performance change?"]
n6["Go to Chart B,<br>or Chart D if IVD"]
n7["Materials change?"]
n8["Go to Chart C,<br>or Chart D if IVD"]
n9["Documentation"]
n1 -->|Yes| n2
n1 -->|No| n3
n3 -->|Yes| n4
n3 -->|No| n5
n5 -->|Yes| n6
n5 -->|No| n7
n7 -->|Yes| n8
n7 -->|No| n9
```
Reminder: Flowcharts are provided as a visual aid, but do not capture all necessary considerations. Refer to accompanying text when using this flowchart.
Refer to Section E as directed by the text for additional recommendations on use of risk assessment.</figure>

1 2

<!-- PAGE BREAK -->

<figure type="FLOWCHART"># Figure 2 - Flowchart A: Labeling Changes

```diagram/mermaid
flowchart TD
n1["From Main Chart"]
n2["A1<br>Is it a change in the indications for use statement?"]
n3["A1.1<br>Is it a change from a device labeled for single use only to a device labeled as reusable?"]
n4["A2<br>Does the change add or delete a contraindication?"]
n5["A1.2<br>Is it a change from Rx to over the counter OTC use?"]
n6["A3<br>Is it a change in the warnings or precautions?"]
n7["A4<br>Could it affect the directions for use?"]
n8["New 510(k)"]
n9["A1.3<br>Is it a change to the device name or to solely improve readability or clarity?"]
n10["Documentation"]
n11["A1.4<br>Does the change describe a new disease, condition, or pt pop that the device is intended in diagnosing, treating, preventing, curing or mitigating?"]
n12["A1.5<br>Does a risk-based assessment identify any new risks or significantly modified existing risks"]
n13["New 510(k) (If only adding a contraindication, submit CBE 510(k))"]
n1 --> n2
n2 -->|Yes| n3
n2 -->|No| n4
n3 -->|Yes| n8
n3 -->|No| n5
n5 -->|Yes| n8
n5 -->|No| n9
n9 -->|Yes| n10
n9 -->|No| n11
n11 -->|Yes| n13
n11 -->|No| n12
n12 -->|Yes| n13
n12 -->|No| n10
n4 -->|Yes| n13
n4 -->|No| n6
n6 -->|Yes| n3
n6 -->|No| n7
n7 -->|Yes| n3
n7 -->|No| n10
```

Contains Nonbinding Recommendations

Reminder: Flowcharts are provided as a visual aid, but do not capture all necessary considerations. Refer to accompanying text when using this flowchart.

Refer to Section E as directed by the text for additional recommendations on use of risk assessment.</figure>

1 6

<!-- PAGE BREAK -->

Contains Nonbinding Recommendations

<figure type="FLOWCHART">
```diagram/mermaid
flowchart TD
n1["From Main Chart"]
n2["B1<br>Is the device an IVD?"]
n3["Go to Chart D"]
n4["B2<br>Is it a control<br>mechanism, operating<br>principle, or energy<br>type change?"]
n5["New 510(k)"]
n6["B3<br>Is it a change in<br>sterilization, cleaning,<br>or disinfection?"]
n7["B3.1<br>Is it a change to a Cat. B<br>or novel method, does<br>it lower the SAL, or is it<br>a change to how the<br>device is provided?"]
n8["B3.2<br>Could the change<br>significantly affect<br>performance/<br>biocompatibility?"]
n9["B4<br>Is there a change in<br>packaging or expiration<br>dating?"]
n10["B4.1<br>Is the same<br>method or<br>protocol,<br>described in<br>previous 510(k),<br>used to support<br>change?"]
n11["Documentation"]
n12["B5<br>Is it any other change in design<br>(e.g., dimensions, performance<br>specifications, wireless<br>communications, components or<br>accessories, patient/user<br>interface)?"]
n13["Reminder: Flowcharts are provided as a visual aid, but do not capture all necessary considerations. Refer to accompanying text when using this flowchart."]
n14["Documentation"]
n15["B5.1<br>Does the change<br>significantly<br>affect the use of<br>the device?"]
n16["B5.2<br>Does a risk assessment<br>identify any new or<br>significantly modified<br>risks?"]
n17["B5.3<br>Is clinical data<br>necessary?"]
n18["B5.4<br>Any unexpected<br>issues from V&V<br>activities?"]
n19["Refer to Section E as directed by the text for additional recommendations on use of risk assessment."]
n1 --> n2
n2 -->|Yes| n3
n2 -->|No| n4
n4 -->|Yes| n5
n4 -->|Yes| n7
n4 -->|No| n6
n6 -->|Yes| n7
n6 -->|No| n9
n7 -->|No| n8
n8 -->|Yes| n5
n8 -->|No| n11
n9 -->|Yes| n10
n9 -->|No| n12
n10 -->|No| n5
n10 -->|Yes| n11
n12 -->|Yes| n15
n12 -->|No| n14
n15 -->|Yes| n5
n15 -->|No| n16
n16 -->|Yes| n5
n16 -->|No| n17
n17 -->|Yes| n5
n17 -->|No| n18
n18 -->|Yes| n5
n18 -->|No| n14
```
</figure>

Figure 3 - Flowchart B: Technology, Engineering, and Performance Changes

24

<!-- PAGE BREAK -->

Contains Nonbinding Recommendations

<figure type="FLOWCHART">
```diagram/mermaid
flowchart TD
n1["From Main Chart"]
n2["C1<br>Is the device an IVD?"]
n3["Go to Chart D"]
n4["C2<br>Change in material type, formulation, chemical composition,  or the material's processing?"]
n5["Documentation"]
n6["C3<br>Will the changed material directly or indirectly contact body tissues or fluids?"]
n7["C4<br>Does a risk assessment identify any new or increased biocompatibility concerns?"]
n8["C5<br>Could the change affect performance specifications?"]
n9["Go to B5"]
n10["New 510(k)"]
n11["C4.1<br>Has the manufacturer used the same material in a similar legally marketed device (including formulation, processing, type and duration of contact, etc.)?"]
n1 --> n2
n2 -->|Yes| n3
n2 -->|No| n4
n4 -->|Yes| n6
n4 -->|No| n5
n6 -->|Yes| n7
n6 -->|No| n8
n7 -->|No| n8
n7 -->|Yes| n11
n8 -->|No| n5
n8 -->|Yes| n9
n11 -->|No| n10
n11 -->|Yes| n8
```
Reminder: Flowcharts are provided as a visual aid, but do not capture all necessary considerations. Refer to accompanying text when using this flowchart.
Refer to Section E as directed by the text for additional recommendations on use of risk assessment.</figure>

Figure 4 - Flowchart C: Materials Changes

33

<!-- doc_id=parse-01mad7n6y9q7dpj6xxb25xybpd -->