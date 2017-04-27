# Welcome to the regs-consult-wet wiki!
This is the start of the documentation for this open-source project. 

## Terms and structure of Regs-consult
-A **Document** is the combined (RIAS and Regulatory Text)(or any set of html documents, a publishing and source management convenience) ready for comments that are combined into a "Document"
-Each Document has **Sections** that have had a title associated with them by the program team to identify them. A ‘Last thoughts’ comment field can be created by adding an empty section at the end with a comment with a ‘Last thoughts’ title.
-A section has a Comment field associated with it
-Each Document has a set of  **Commentaries** attached to it as they arrive – each commentary is equivalent to an email from a person
-Each Commentary is made up of **Comments** associated with a Section (See Note association below) (Sections where the person did not enter any text into the Comment do not create a Comment entity; how this is shown is a presentation option.)
- A **Note** is an item that can be associated with a Document by Users that have access to that document (access control future).
- A Note has a shared and user piece that are associated by being in the same note entity with the intention that they are related but have a portion that can be "private" to the User.

## Variables
var id: Node?
	unique ID for database linking
	
var document: Node?
	a reference to the Document
	
var commentary: Node?
	an optional reference to a Commentary
		 if absent it is independent of a particular Commentary and is thus a direct note on the Document.
		 if present then the (commentary,reference) is used to link it to a Comment
		  
var user: Node?
	the User that owns the Note
	
var linenumber: Int
	actual line of html in the piece of html source used for sorting
	
var reference: String?
	A string with a prefix (e.g. "ris-" for RIAS piece of html source; "reg-" for Regulation piece of html source) and a string that is used a human comprehendable short form for the "Section" which can be a title, but can be different from the document text.
			A specification example:	{
			"type":"comment",
			"line-eng": 39,
			"line-fra": 39,
			"ref":"Alignment of DIN Provisions",
			"prompt-eng":"Add your comments on Alignment of DIN Provisions",
			"prompt-fra":"Ajoutez vos commentaires sur l’harmonisation des dispositions concernant le DIN"
			},			
			creates a ris-Alignment of DIN Provisions as the reference and linenumber = 39.
			
var textshared: String?
	A pubic note text
	
var statusshared: String?
	a status string for the public note (tbd utility)
	
var textuser: String?
	A private user only note text

var statususer: String?
	a status string for the private user note (tbd utility)
	
var status: String?
	a status string for the whole note (tbd utility)