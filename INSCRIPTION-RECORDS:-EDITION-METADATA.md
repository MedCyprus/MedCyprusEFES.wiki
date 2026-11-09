# INSCRIPTION RECORDS: EDITION METADATA {#inscription-records:-edition-metadata}

## teiHeader elements {#teiheader-elements}

### origPlace {#origplace}

**\<origPlace\>**: the name of the monument where the inscription is located, e.g.,  
```
<origPlace ref="locations.xml\#Asinou" n="6th"\>Niketari, Panagia Phorbiotissa or Asinou\</origPlace\>
```
NB: The @ref attribute serves as a link to the relevant entry in the locations.xml authority list. In EFES, the name of the monument is a live link that leads to the relevant entry in Locations, where the user can find general information on the monument and its mural decoration (see Appendix 2).

### repository {#repository}

**\<repository\>**: here, for inscription-bearing mural fragments removed from a monument and kept in a museum or another repository, we indicate the name of the repository, followed by the relevant inventory number ascribed to the mural fragment by the museum if such a number exists \<idno\>. For inscriptions that remain in situ, which is the majority, we simply state “n/a".  
NB: in EFES, the name of the repository is a live link that leads to the relevant entry in Locations (locations.xml authority list), where the user can find general information on the repository in question (see Appendix 2). On the other hand, when the value is n/a, then the Repository field is hidden.  
When in museum:  
\<msIdentifier\>  
\<repository ref="locations.xml\#rep1"\>Byzantine Museum of the Cultural Foundation Archbishop Makarios III\</repository\>  
\<idno\>71-157\</idno\>  
\</msIdentifier\>

When in situ:  
\<msIdentifier\>  
\<msName\>n/a\</msName\>  
\</msIdentifier\>

### provenance {#provenance}

**\<provenance\>**: here we record whether we were able to study the inscriptions in situ, either in a monument or a museum, or not. The recorded information includes the date of the visit as well as the person responsible for the documentation. E.g.,   
\<provenance when="2022"\>  
\</provenance\>  
\<provenance type="observed" resp="\#tp"\>31/08/2022  
\</provenance\>  
In those instances, where we were not able to access and study in situ, then this is likewise indicated here, along with the reason why. E.g.,   
\<provenance type="not-observed"\>Currently inaccessible (located in a Turkish military zone in occupied north Cyprus)\</provenance\>

### origDate {#origdate}

**\<origDate\>**: the date or date range to which the inscription is ascribed, as a rule dependent on the dating of the painting layer or phase to which the mural bearing it belongs.  
NB: the dating corresponds to the date ascribed to the painting layers/phases of each monument in Locations (locations.xml authority list).  
We indicate when or notBefore/notAfter, according to the available information, as well as precision (medium or low) and evidence on which the given date is based.   
For the correspondence between date ranges and the values assigned to notBefore/notAfter, see examples in the table below: 

| Date | notBefore | notAfter |
| :---- | :---- | :---- |
| Tenth century | 0901 | 1000 |
| Late tenth century | 0967 | 1000 |
| Mid-tenth century | 0934 | 0966 |
| Early tenth century | 0901 | 0933 |
| First half tenth century | 0901 | 0950 |
| Second half tenth century | 0951 | 1000 |
| Late tenth to early eleventh century | 0967 | 1033 |
| Mid-tenth to early eleventh century | 0934 | 1033 |
| First quarter tenth century | 0901 | 0925 |
| Second quarter tenth century | 926 | 950 |
| Third quarter tenth century | 0951 | 0975 |
| Last quarter tenth century | 0976 | 1000 |

e.g.   
\<origDate notBefore="0967" notAfter="1000" precision="medium"\>  
Late tenth century  
\</origDate\>  
NB: @precision="low" means a *circa* date  
@precision="medium" means a century or similar where figures in attributes are arbitrary

If there are alternative views on the dating of a monument or painted layer to which an inscription belongs, we provide them, both in Locations and in the relevant inscription records.   
\- in Locations (locations.xml authority list) conflicting dates of painting layers appear like this:   
\<desc type="mural"\>  
\<desc type="layer" n="1"\>\<date notBefore="1101" notAfter="1200" precision="medium" evidence="artistic-style" source="bibliography.xml\#Papageorgiou2012a"\>Papageorgiou: 12th century\</date\>; \<date notBefore="1251" notAfter="1300" precision="medium" evidence="artistic-style" source="bibliography.xml\#Perdiki2023"\>Perdiki: second half of 13th century\</date\>\</desc\>  
\</desc\>  
\- in inscription records conflicting dates appear like this:  
\<origDate notBefore="1101" notAfter="1300" precision="medium" evidence="artistic-style"\>12th century or second half of 13th century\</origDate\>  
\- precise dates appear like this:  
\<origDate when="1183" evidence="internal-date"\>1183\</origDate\>

Both in Locations (locations.xml authority list) and in individual inscription records, we provide information on the type of evidence on which the dating of painted phases is provided, using the following values (adapted from [TEI element origDate (origin date)](https://epidoc.stoa.org/gl/latest/ref-origDate.html)):

* Archaeological-context  
  * Dated by the archaeological context, stratigraphy or associated finds  
* Artistic-style  
  * Dated by the painterly style of the murals  
* Internal-date  
  * Dated by explicit internal date, including dates cited in inscriptions  
* Lettering  
  * Dated by the palaeography of the painted inscriptions  
* Material-context  
  * Dated by the material, iconographic or other physical context of the murals  
* Nomenclature  
  * Dated by nomenclature or onomastics mentioned in inscriptions  
* Office  
  * Dated by an office or rank, e.g. the reign of an emperor or other ruler, mentioned in inscriptions  
* Prosopography  
  * Dated by known persons named or implied within inscriptions  
* Textual-context  
  * Dated via textual or linguistic context (other than explicit date or titles) of the inscription  
* Titulature  
  * Dated by the use of official titles in inscriptions  
* Written evidence  
  * Dated by information provided by written sources (e.g., historiographical works, archival documents, hagiographic texts, etc.)

NB: The conventional term “layer” is employed to identify successive phases or different episodes of painted decoration in individual monuments for which there are extant, visible remains. Ascription of murals to a single layer, especially when the proposed dating is of low or medium precision, does not necessarily imply that they were all executed at the same time within the layer’s assigned date range.  
Concordance between Locations (locations.xml authority list) and individual inscription records: the painting phase (layer) to which an inscription is ascribed, on the basis of the above evidence, is indicated in individual inscription records, e.g.  
EFES:  
Location: Kato Lefkara, Archangel Michael  
Painting phase: 1st layer  
Date: Late 12th century-Early 13th century (artistic style)  
Mark-up  
 \<origPlace ref="locations.xml\#KatoLefkara" **n="1st"**\>Kato Lefkara, Archangel Michael\</origPlace\>  
 \<origDate notBefore="1167" notAfter="1233" precision="medium" evidence="artistic-style"\>Late 12th century-Early 13th century\</origDate\>  
When there is only one identified painting phase in a monument, this is marked-up as n=”single” (displayed as Painting phase: n/a).

### objectDesc: supportDesc and layoutDesc {#objectdesc:-supportdesc-and-layoutdesc}

**\<objectDesc\>**: here we provide information related to the materiality of the inscription (support, placement within the building, layout on the painted wall surface). Within \<objectDesc\>, the following elements are included:   
**\<supportDesc\>**: information on the material support of the inscription, its state of preservation, its placement within the building, and its dimensions, e.g.  
\<supportDesc\>  
\<support\>\<rs type="inscription-support"\>\<rs type="execution"\>Painted\</rs\> on a \<material\>plastered\</material\> \<objectType\>wall surface. \</objectType\>Well preserved.\</rs\>  
\<rs type="placement-building" ref="\#bema"\>Bema, apse, semicylindrical wall, north half, lower register, first figure on the right\</rs\>  
\<dimensions unit= "cm" scope="scroll"\>\<height\>60\</height\>\<width\>14\</width\>\</dimensions\>  
\</support\>  
\</supportDesc\>  
Notes:  
\-Given the nature of the corpus, for the material support, we almost always have the same text, i.e., painted on a plastered wall surface  
\-\<rs type="placement-building"\>: the description begins with the part of the building where the inscription is located (from a controlled vocabulary list, placement.xml), followed by its precise location on the wall surface.  
\-Dimensions: where relevant and feasible, we provide the dimensions of the panel containing the inscription (scope \= scroll / panel / codex / inscription field). Measuring unit “cm”. When no measurements are available: n/a.   
\-The dimensions in \<support\> refer to the dimensions of the inscribed panel, not to those of the entire wall or building. In other EpiDoc projects these dimensions are tagged in \<layoutDesc\>, but this is not a useful distinction for this corpus.

**\<layoutDesc\>**: information on the articulation of the inscription in relation to the painted decoration, figural or other, e.g., on either side of the figure’s head / on scroll, held by the figure with both hands / at the top centre of the scene, etc., e.g.  
\<layoutDesc\>  
\<layout\>On either side of the figure's head\</layout\>  
\</layoutDesc\>

### handDesc {#handdesc}

**\<handDesc\>**: description of the letters and information on letter height, where this information is available (height unit=”cm”); if there is no available information, then we do not mention letter height. Descriptions are concise and brief and concern: colour of letters and colour of background against which they are painted; the presence of ruled guidelines; use of majuscules or minuscules; use of special characters, ligatures, abbreviations, superscript/subscript, accents and breathings; punctuation. NB: if reference is made to a specific word from the inscription, no quotation marks. E.g.,   
\<handDesc\>  
\<handNote\>White majuscule letters against blue background. Character size varies. The word ἅγιος is abbreviated inside an omicron which indicates the article ὁ. ΟS joined in ligature. Accents and breathings systematic. Letter height: \<height unit="cm"\>3-4\</height\>  
\</handNote\>  
\</handDesc\>

### decoDesc: iconography {#decodesc:-iconography}

**\<decoDesc\>**: Here we provide summary information on the imagery (\<rs type="iconography"\>) depicted on the painted wall surface alongside the inscription. The \<ref\> attributes serve as links to the relevant entries in the iconography.xml authority list. E.g.,   
\<decoDesc\>  
\<p\>\<rs type="iconography" ref="\#TheodosiosCenobiarch"\>Theodosios the Cenobiarch\</rs\>  
\<rs type="iconography" ref="\#monastic"\>\</rs\>  
\<rs type="iconography" ref="\#male"\>\</rs\>\</p\>  
\</decoDesc\>  
NB: Only the first entry, containing the prose description, is displayed in EFES. The remaining elements are encoded to enable faceted searches (see below, Search). MedCyprus does not provide detailed iconographic commentary or iconographic analysis of the wall paintings  
When an inscription is not associated with a figural representation, then  
	\<rs type="iconography"\>None\</rs\>

### profileDesc {#profiledesc}

**\<profileDesc\>**: here we provide information on aspects of the inscription (text-profile), namely the text category to which it belongs and the sources from which the text of the edition was constituted. Within \<profileDesc\> the following elements are included:   
**\<textClass\>**: here we indicate the text category or categories to which an inscription may belong, using a controlled vocabulary elaborated specifically for the needs of MedCyprus (text-types.xml). Where applicable, correspondences with other epigraphic vocabularies / ontologies are also indicated here. E.g.,  
\<textClass\>  
\<keywords\>  
\<term type="textType" key="doc1" ref="https\://ontology.inscriptiones.org/type\_of\_inscription/Dedication https\://www\.eagle-network.eu/voc/typeins/lod/88.html https\://ark.mom.fr/ark:/76609/epv1sbdf33tz7 https\://www\.wikidata.org/wiki/Q125323760"\>dedicatory\</term\>  
\<term type="textType" key="doc12" ref="https\://www\.eagle-network.eu/voc/typeins/lod/368.html"\>metrical\</term\>  
\</keywords\>  
\</textClass\>  
Note: For the text categories employed by MedCyprus, see Appendix 3.

**\<creation\>**: i.e., text constituted from (in EFES). In the case of inscriptions transcribed in situ, here the name of the person responsible is provided; for inscriptions we have not seen in situ, “archival photos (name of archive)”, if we relied on archival images, and/or “publication”, if we relied on published information. E.g.,   
\<creation\>transcription (Th. Petrou), publications\</creation\>

NB: The inscriptions that are included in the corpus are those that survive either in situ or in old photographs (published or archival) to which we have access. As a rule, we do not include lost inscriptions for which there is no documentation (photograph, drawing, or edition) that we can ourselves check. On the other hand, even if only a few letters survive on the wall surface, these are included in the corpus.

## Text-related metadata {#text-related-metadata}

### Apparatus criticus {#apparatus-criticus}

(1) An automatically generated (“mini-apparatus”) section immediately beneath the text displays all instances of \<choice\>\<sic\>x\</sic\>\<corr\>y\</corr\>\</choice\> in the text, *i.e.* any substituted letters, irregular/phonetic spellings or grammatical endings, errors that are kept as written in the interpretative text. E.g.,  
\<choice\>\<sic\>ΜΑΡΗΑ\</sic\>\<corr\>ΜΑΡΙΑ\</corr\>\</choice\>. The sic version appears in the interpretative text, as normal. The corr version appears beneath the text, in the form:  
1: ΜΑΡΙΑ

(2) In an “external”, separate apparatus, \<div type="apparatus"\>, we indicate variant readings by other editors, starting from the earlier edition. We do not indicate the ligatures or differences in the final sigma. If there exists an earlier edition, with a great number of misreadings, rather than identifying each and every one, here, we simply note this fact and that we are not relying on it for our own edition. If we are following an earlier edition, this will also be indicated here. If there are two editions by the same author, but with a different edition date, they will be treated as separate entries.  
We consider both the editor’s diplomatic and interpretative editions, because some elements of the diplomatic may be interpreted differently in the minuscule script (interpretative) transcription, e.g. Moutoullas’ dedicatory inscription (MedCY.043.020). In such cases, the edition will be entered in apparatus twice, first the editor’s diplomatic reading and then the interpretative.  
If there is a scheme that does not agree with any transcription, we mention it. In case the reading is bad, we ignore it and state this at the end of the apparatus.  
E.g.,   
\<app loc="1"\>\<rdg source="\#Stylianou1960"\>ΘΕΙΟΣ ΚΑΙ ΠΑΝ\</rdg\>\<rdg source="\#Mouriki1984"\>ΘΕΙΟC ΚΑΙ ΠΑ\</rdg\>\</app\>  
\<app loc="2"\>\<rdg source="\#Stylianou1960"\>Σ ΤΗΣ ΥΠΕΡΑΓΙΑΣ\</rdg\>\<rdg source="\#Mouriki1984"\>C THC ΥΠΕΡΑΓΙΑC\</rdg\>\</app\>

NB: general notes that concern the entirety of the inscription and not a specific line/word, will appear at the beginning of the Apparatus, as is currently the default in EFES. 

### Translation {#translation}

**\<div type="translation"\>**: here we provide an English translation of the text. Unless otherwise indicated, translations are by the MedCyprus editors. If our translation reproduces an earlier published translation, this is clearly stated, e.g.   
(after \<ptr target="\#Ševčenko2012"/\>, 79\)   
NB: \<ptr target\> links reference to the full citation in the MedCyprus Bibliography (bibliography.xml authority list).  
Translation is limited to the content of the inscription on the wall surface.  
In the case of metrical inscriptions, the translation reproduces the lineation of the inscription on the wall surface.  
If the meaning of the inscription is unclear, then we state, “Not usefully translated”.  
If the meaning of part of the inscription is unclear, then, e.g.  
Line 1-2: Not usefully translated  
Line 3-4: *translation*  
For missing or illegible characters, then, \[..?..\]

### Commentary {#commentary}

**\<div type="commentary"\>**: brief and concise comments on the language and the content of the inscription. Interesting linguistic, grammatical and syntactical phenomena are pointed out (without the use of quotation marks for cited words). It is here that we identify the source of quotations, liturgical or other, with relevant bibliographic references. Examples:   
Text: Prayer of Prothesis / Ezek. 37:12 (for exact quotations)  
Text: Adapted from…. (for adaptations)  
For these, we make use of the *TLG* and the *The Cambridge Grammar of Medieval and Early Modern Greek* (ed. Holton et al.).  
Biblical references are cited according to the conventions of the Chicago Manual of Style.  
References to historical figures are linked to the Persons Attested Index (persons.xml authority list) or, if not included in our corpus, to other prosopographies (e.g., [https\://pbw2016.kdl.kcl.ac.uk/](https://pbw2016.kdl.kcl.ac.uk/)).

### Bibliography {#bibliography}

**\<div type="bibliography"\>**: here are listed all the bibliographical references to earlier editions of the inscription, including the specific page(s) and fig/pl/drawing no., e.g.,  
\<listBibl\>  
\<bibl\>\<ptr target="\#Buckler1933"/\>, \<citedRange\>342-43\</citedRange\>\</bibl\>  
\<bibl\>\<ptr target="\#Stylianou1960"/\>, \<citedRange\>98\</citedRange\>\</bibl\>    
\<bibl\>\<ptr target="\#Papageorgiou1965a"/\>, \<citedRange\>16-17\</citedRange\>\</bibl\>  
\</listBibl\>  
NB: \<ptr target\> links the reference to the full citation in the MedCyprus Bibliography (bibliography.xml authority list).