***Contains Nonbinding Recommendations***

# **Deciding When to Submit a 510(k) for a Change to an Existing Device**

# Guidance for Industry and Food and Drug Administration Staff

**Document issued on October 25, 2017.**

**The draft of this document was issued on August 8, 2016.**

**This document supersedes *Deciding When to Submit a 510(k) for a Change to an Existing Device*, dated January 10, 1997.**

For questions about this document regarding CDRH-regulated devices, contact the 510(k) Staff at 301-796-5640.

For questions about this document regarding CBER-regulated devices, contact the Office of Communication, Outreach, and Development (OCOD) at 1-800-835-4709 or 240-402-8010.

**U.S. Department of Health and Human Services**
**Food and Drug Administration**

[logo: FDA U.S. FOOD & DRUG ADMINISTRATION]

**Center for Devices and Radiological Health**
**Center for Biologics Evaluation and Research**

1

<!-- PAGE BREAK -->

**Contains Nonbinding Recommendations**

Note that the first question is whether the change is being made with the intent to significantly improve the safety or effectiveness of the device, for example, to significantly improve clinical outcomes, to mitigate a known risk, in response to adverse events, etc. (Figure 1 - Main Flowchart). If so, the change likely could significantly affect safety or effectiveness and submission of a new 510(k) is likely required. If not, you should continue to follow the logic scheme shown in Figure 1, below.

<figure type="FLOWCHART">
Figure 1 - Main Flowchart

```diagram/mermaid
flowchart TD
n1{"Change made with intent to significantly improve the safety or effectiveness of the device"}
n2["New 510(k)"]
n3{"Labeling change?"}
n4(("Go to Chart A"))
n5{"Technology, engineering, or performance change?"}
n6(("Go to Chart B,<br>or Chart D if IVD"))
n7{"Materials change?"}
n8(("Go to Chart C,<br>or Chart D if IVD"))
n9["Documentation"]
n10(("Refer to Section E as directed by the text for additional recommendations on use of risk assessment."))
n11["Reminder: Flowcharts are provided as a visual aid, but do not capture all necessary considerations. Refer to accompanying text when using this flowchart."]
n1 -->|Yes| n2
n1 -->|No| n3
n3 -->|Yes| n4
n3 -->|No| n5
n5 -->|Yes| n6
n5 -->|No| n7
n7 -->|Yes| n8
n7 -->|No| n9
```

<description>Flowchart.</description></figure>

12

<!-- PAGE BREAK -->

<figure type="FLOWCHART">
Figure 2 - Flowchart A: Labeling Changes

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
n9["Documentation"]
n10["A1.3<br>Is it a change to the device name or to solely improve readability or clarity?"]
n11["A1.4<br>Does the change describe a new disease, condition, or pt pop that the device is intended in diagnosing, treating, preventing, curing or mitigating?"]
n12["A1.5<br>Does a risk-based assessment identify any new risks or significantly modified existing risks"]
n13["New 510(k) (If only adding a contraindication, submit CBE 510(k))"]
n1 --> n2
n2 -->|Yes| n3
n2 -->|No| n4
n3 -->|Yes| n8
n3 -->|No| n5
n5 -->|Yes| n8
n5 -->|No| n10
n4 -->|Yes| n13
n4 -->|No| n6
n6 -->|Yes| n2
n6 -->|No| n7
n7 -->|Yes| n2
n7 -->|No| n9
n10 -->|Yes| n9
n10 -->|No| n11
n11 -->|Yes| n13
n11 -->|No| n12
n12 -->|Yes| n13
n12 -->|No| n9
```

Contains Nonbinding Recommendations

Reminder: Flowcharts are provided as a visual aid, but do not capture all necessary considerations. Refer to accompanying text when using this flowchart.

Refer to Section E as directed by the text for additional recommendations on use of risk assessment.

<description>Process flowchart with a reminder box and a standalone note circle; it has no connections. The flow runs top to bottom with decision diamonds for A1 through A1.5 and several terminal outcomes.</description></figure>

16

<!-- PAGE BREAK -->

***Contains Nonbinding Recommendations***

<figure type="FLOWCHART">

```diagram/mermaid
flowchart TD
n1["From Main Chart"]
n2["B1<br>Is the device an IVD?"]
n3["Go to Chart D"]
n4["B2<br>Is it a control mechanism, operating principle, or energy type change?"]
n5["New 510(k)"]
n6["B3<br>Is it a change in sterilization, cleaning, or disinfection?"]
n7["B3.1<br>Is it a change to a Cat. B or novel method, does it lower the SAL, or is it a change to how the device is provided?"]
n8["B3.2<br>Could the change significantly affect performance/biocompatibility?"]
n9["B4<br>Is there a change in packaging or expiration dating?"]
n10["B4.1<br>Is the same method or protocol, described in previous 510(k), used to support change?"]
n11["Documentation"]
n12["B5<br>Is it any other change in design (e.g., dimensions, performance specifications, wireless communications, components or accessories, patient/user interface)?"]
n13["B5.1<br>Does the change significantly affect the use of the device?"]
n14["Documentation"]
n15["B5.2<br>Does a risk assessment identify any new or significantly modified risks?"]
n16["B5.3<br>Is clinical data necessary?"]
n17["B5.4<br>Any unexpected issues from V&V activities?"]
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
n12 -->|Yes| n13
n12 -->|No| n14
n13 -->|Yes| n5
n13 -->|No| n15
n15 -->|Yes| n5
n15 -->|No| n16
n16 -->|Yes| n5
n16 -->|No| n17
n17 -->|Yes| n5
n17 -->|No| n14
```

Reminder: Flowcharts are provided as a visual aid, but do not capture all necessary considerations. Refer to accompanying text when using this flowchart.

Refer to Section E as directed by the text for additional recommendations on use of risk assessment.

Process flowchart of IVD and design-change decision steps (B1 to B5.4), with no printed title; the flow runs top to bottom with a Yes/No branch at each decision.

<description>Flowchart.</description></figure>

**Figure 3 - Flowchart B: Technology, Engineering, and Performance Changes**

24

<!-- PAGE BREAK -->

***Contains Nonbinding Recommendations***

<figure type="FLOWCHART">
```diagram/mermaid
flowchart TD
n1["From Main Chart"]
n2["C1<br>Is the device an IVD?"]
n3["Go to Chart D"]
n4["C2<br>Change in material type, formulation, chemical composition, or the material’s processing?"]
n5["C3<br>Will the changed material directly or indirectly contact body tissues or fluids?"]
n6["Documentation"]
n7["C4<br>Does a risk assessment identify any new or increased biocompatibility concerns?"]
n8["C5<br>Could the change affect performance specifications?"]
n9["Go to B5"]
n10["Reminder: Flowcharts are provided as a visual aid, but do not capture all necessary considerations. Refer to accompanying text when using this flowchart."]
n11["Refer to Section E as directed by the text for additional recommendations on use of risk assessment."]
n12["C4.1<br>Has the manufacturer used the same material in a similar legally marketed device (including formulation, processing, type and duration of contact, etc.)?"]
n13["New 510(k)"]
n1 --> n2
n2 -->|Yes| n3
n2 -->|No| n4
n4 -->|Yes| n5
n4 -->|No| n6
n5 -->|Yes| n7
n5 -->|No| n8
n7 -->|Yes| n12
n7 -->|No| n8
n12 -->|No| n13
n12 -->|Yes| n8
n8 -->|No| n6
n8 -->|Yes| n9
```

<description>Process flowchart with no printed title. Two boxed notes (Reminder and Refer to Section E) are not connected to any node.</description>
</figure>

**Figure 4 - Flowchart C: Materials Changes**

33

<!-- doc_id=parse-01mad5771zr6h96ppbvtpaagy7 -->