## Party and representation parser (parseRepresentation.js)

This parser extracts
* Participants in a proceeding (parties)
* Names of people representing participants (representation)

## Introduction - Parties

Case law usually involves two or more people.

Participants can be one of two options:
1. The appellant, applicant or plaintiff is the person bringing the application. In the parser code we call this the "initiation". A case must have at least one initiator.
1. The respondent or defendant is the person defending the application. In code we call this the "response". A case usually has at least one response party but sometimes has zero.

Sometimes there can be more than one of each type. For example:

![](https://user-images.githubusercontent.com/3869728/70504371-86400200-1b8a-11ea-892b-592536dcba9e.png)

If there are more than one of a type then they appear in the case numbered (for example, First Plaintiff, Second Plaintiff). The OpenLaw NZ parser is only interested in the type, not the number. The database stores only that party's type, which is one of:

* applicant
* plaintiff
* appellant
* respondent
* defendant

There can also be many names inside each party (e.g. “First Appellant” could include 5 people, or 10 people – no upper limit). The group of names is that party.

## Introduction - Representation

Parties sometimes have lawyers. If they have a lawyer or lawyers, we attempt to extract the lawyers name(s).

Parties sometimes don't have lawyers. These are called "self represented parties". The fact that a party is self-represented is useful for research.

We attempt to extract the "representation" of a party. That is, the name of the lawyer, or any other comment recorded where the lawyer's name would normally appear. This will also capture parties that appear self-represented.

**NB - Multiple name fields (names or appearance) may be a single long string or separated into array items. The database schema of the table is text arrays for both names and appearance.**

## Example 1

![image](https://user-images.githubusercontent.com/3869728/92093438-76a6ce80-ee27-11ea-8ab1-3120dae7a933.png)

Expected result for this case:
| party_type | names | appearance |
| --- | --- | --- | 
|appellant | "MARK ARNOLD CLAYTON" | "M J McCartney QC and K  E Sullivan" |
| respondent | "MELANIE ANN CLAYTON" | "J R Hosking" |

## Example 2

![image](https://user-images.githubusercontent.com/3869728/92094079-2bd98680-ee28-11ea-8ea9-bd6030e59a11.png)

Expected result for this case:
| party_type | names | appearance |
| --- | --- | --- | 
| applicant | "DAVID IAN HENDERSON" | "in person" | 

Alternatively, it would be satisfactory for the parser to return "Applicant in person" for the appearance.