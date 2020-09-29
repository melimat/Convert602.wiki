# T602 file #
This page is supposed to reveal T602 file structure.

## Suffix ##
T602 text editor uses *.602* suffix.

## Encoding ##
All T602 documents use *cp852* encoding, because the T602 software was made by Czech company called Software602 and was used mainly in Czech Republic.

## File structure ##
All T602 files have two sections *head* section and let's say *document text* section and the files are all plain text. There is no XML-like structure like for example when viewing raw DOCX file.
- **Head** contains definitions of some important values for T602 to operate correctly with the document - for example tab length or margin widths. Head is visible only when the document is opened in other text editor than T602. It can be seen for example when opening the file in Notepad++ or similar text editors. T602 does not present the head to user, it only reads the parameters from there
- **Document text** section contains the text of document

### Example document ###
`
@CT 1

@LM 5

@RM 70

@PL 60

@TB -----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T-----T
@MT 1

@MB 2

@PO 5

@PN 2

    Sample T602 document. Hello from T602 DOS text editor. :-)
`

