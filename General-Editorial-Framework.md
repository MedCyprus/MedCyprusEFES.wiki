# Paradigm
We are using the following inscription as a “complete” example, which has all features encoded in EpiDoc, so we can use it to implement new decisions and test code and infrastructure changes:

[**MedCY.044.053**](https://medcyprus.ucy.ac.cy/en/inscriptions/MedCY.044.053.html)

Any changes or decisions that we make, please implement them in this EpiDoc file first!

# XML Editing

We use the [Oxygen XML Editor](https://www.oxygenxml.com/) to encode our inscriptions in EpiDoc XML.

_See below, Appendix 1, for a template for the record (i.e. the type of information) that is included in the corpus for each inscription (MedCY.044.053) and Appendix 2, for a draft of the template for the record that is included in the corpus for each monument (locations.xml)._

<u>Availability / License:</u> Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (https://creativecommons.org/licenses/by-nc-sa/4.0/)
 
N.B.: This license applies to the MedCyprus project deliverable. Images included in the corpus may be subject to separate copyright and reproduction restrictions, as stipulated by the institutions that granted permission for their use.

<u>Authority:</u> University of Cyprus – MedCyprus

<u>Identification number `<idno>`:</u> each inscription in the corpus has a unique identification number which consists of three elements:
1. The project’s identifier, MedCY
1. A number referring to the monument, from a numbered list where the monuments were originally listed in alphabetical order according to locality (001–064, at present). NB: Any new additions to the list are added at the end, outside the alphabetical sequence, as there is no function for automated (re)numbering. Monument numbers can be seen in the locations.xml file, e.g: <place xml:id="Choirokoitia" n="9"> (which appears as **9. Choirokoitia, Panagia tou Kampou**).
1. The assigned number of each inscription in the specific monument (001-XXX). Inscriptions are as a rule numbered beginning from the dome (where there is one), and then moving to the sanctuary, the naos, and finally the narthex, from the upper registers of the wall surfaces to the lower.
 
For example: **MedCY.009.010**

<u>Title of Document:</u> A name we ascribe to each inscription, which as a rule reflects the inscription’s iconographic context. In the display of the list of Inscriptions in EFES, the following information appears, along with the title, so that the user can distinguish between inscriptions with similar or identical titles from different monuments/periods: Inscription ID no. - title - location - date

_Image Here_

# Editors
```
<editor xml:id="tp" role="author encoding">Theocharis Petrou</editor>
<editor xml:id="ds" role="author encoding">Deniz Sever Georgousakis</editor>
<editor xml:id="dk" role="author encoding">Dora Konstantellou</editor>
<editor xml:id="mgp" role="author">Maria Parani</editor>
<editor xml:id="mx" role="consultant">Maria Xenaki</editor>
<editor xml:id="cr" role="consultant">Charlotte Roueché</editor>
<editor xml:id="iv" role="technical-design encoding">Irene Vagionakis</editor>
<editor xml:id="em" role="technical-design encoding">Elli Mylonas</editor>
<editor xml:id="gb" role="consultant encoding">Gabriel Bodard</editor>
```