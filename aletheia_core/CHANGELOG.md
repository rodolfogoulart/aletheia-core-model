## 0.0.1

* Creation of the package

## 0.0.2
* Fix model import

## 0.0.3
* enum translation strings

## 0.0.4
* add field [List<Reference>? references] to UserNotes
    * Field is used to store the references of the note

## 0.0.5
* changed the field tags [String?] on UserNotes to [List<String>? tags]

## 0.0.6
* Add [List<WordsHighlighted>? wordsHighlighted] to UserNotes
  * Add [WordsHighlighted] class
* verse folder for user

## 0.0.7
* Add [List<WordsHighlighted>? wordsHighlighted] to [VerseView]

## 0.0.8
* Add [highlight] type to the enum [TypeAttributes]

## 0.0.9
* Change the VerseView to use UserVerse, all fields will be on the class

## 0.0.10
* Add json generation to AnalizeGrammar
* Removed some old code

## 0.0.11
* Add [NlpVerse] class
* Add to BibleVersion field [hash]
  * Default value 'pt-br' to language
* Commentary on fields

## 0.0.12
* Fix field type on [hashBibleVersion] on [NlpVerse]

## 0.0.12
* change [analysisGrammar] on [NlpVerse] to [List<AnalizeGrammar>]

## 0.0.13
* add [WordPartOfSpeechView]
* add Enum to [WordPartOfSpeech] variables result 

## 0.0.14
* Add to Export
* Add Extensions for Enum
* Add commentary on enum
* Add Enum to [WordDependencyEdge] variables result

## 0.0.15
* Add Extension for [TypeWordDependencyEdgeLabel]
* Add title to all type.word.part.of.speech Enums

## 0.0.16
* Add Custom Extension for Enum
* Add AnalizeText (Response from Google cloud NLP)

## 0.0.17
* Add NlpChapter
* Deprecated NlpVerse (to remove next version of bible aletheia)

## 0.0.18
* Fix parser fromMap

## 0.0.19
* Fix parser fromMap for Enum

## 0.0.20
* Remove NlpVerse

## 0.0.21
* Add List<Reference>? references; to UserVerse
  * User can add personal references to verse
* Add String? description; to References
  * Can be used to store some information about the reference

## 0.0.22
* Add interface for the repository. This will create a interface between the repository and the database acess


## 0.0.23
* Upgrade pubspec
  * Upgrade sdk version

## 0.0.24
* add Equalizer to BookView

## 0.0.25
* Add searchVerse on RepositoryVerse
  * Search for words on verse, 
    * filter by: division? book? bibleVersion?
    * limit request and do pagination

## 0.0.26
* Add to TypeAttributes {underlineColor,  underlineThickness,  underlineStyle} 

## 0.0.27
* Add Model SearchVerse
* Organize the View on separete paste
* Add getVersesByLexico (get the verses that belong to the lexico)

## 0.0.28
* Change from Flutter package to Dart package
* Remove the Interface from this package and moved to the aletheia_core_interface_repository and aletheia_core_interface_controller
* Add json encoding to VerseView and ViewCrossReference

## 0.0.29
* Add UserChapter, Pericope, Tag
  * this give the option to add pericope to the chapter
  * Tag will give the option to add tag to the pericope, and future to add tag to the verse/user notes
* add TypeSearchVerse to define the type of search, if is on the DATABASE or throw AI

## 0.0.30
* Change package name, add interface to the core

## 0.0.31
* Add field local on UserNotes
* Add Class UserNotesLocal that refer to the local where the note is preached

## 0.0.32
* Interface, flag useIsolate

## 0.0.33
* Add Json Map to BibleVersionBooksView, BookView

## 0.0.34
* Add ResultSearch to store the results of the search
* Add Json serialization to SearchVerse
* Change interface InterfaceControllerVerseSearch

## 0.0.35
* Add MeiliSearchConfig model
* Use MeiliSearchConfig on InterfaceControllerVerseSearch.searchVerse

## 0.0.36
* Changes to API interface
* Add Footnote class
* Change footnote on Content to be List<Footnote>?

## 0.0.37
* Add getByOriginalWord on Lexico Controller and Repository

## 0.0.38
* Add extraData to VerseView to allow more flexibility for future features without changing the model

## 0.0.39
* Add class BackupStorage
  * Store information about the backup made by the user

## 0.0.40
* Change toMap() on Book Division enum to return the index of the enum instead of the name

## 0.0.41
* Fix deprecated field texts on VerseContent
  * Changed to use KEY [Ts] instead of [ts]
  * Removed the deprecated field
  * Updated related comments and documentations
* Add folder functions
  * Add verse.content.text.dart to store functions related to VerseContent text manipulation
  * Added function setAttributesOnPosition to set attributes on specific positions of the text
* Exported functions on aletheia_core.dart

## 0.0.42
* Add VerseAudio model for verse audio payload
  * Includes Transcription and WordTimestamp structures
  * Includes toMap/fromMap and toJson/fromJson serialization helpers
* Add getVerseAudio on InterfaceControllerVerse
* Add getVersesHasWordWithLexico on verse contracts
  * Available on InterfaceControllerVerse
  * Available on InterfaceRepositoryVerse
* Add CountWord

## 0.0.43
* Add TypeModules enum to define the types of modules available in the application  

## 0.0.44
* Add UserNotesMetaData to store additional information about the note
* Add field [metadata] to UserNotesMetaData to store the metadata as a map of key-value pairs

## 0.0.45
* Add createAt, updateAt to BibleVersion