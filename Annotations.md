## Description

Situated annotations (tied to a particular spot in a document, video, or audio -- more generally, in a resource)

## Project Details

* [Course proposal from Prof. Henderson](https://www.dropbox.com/sh/e1dei7wyt8aqxqh/AACmCoAw4NtfneuM0YIvR8Xma/proposal/proposal_shakespeare.docx?preview=proposal_shakespeare.docx)
* [Initial spec from Prof. Mahan](https://docs.google.com/document/d/1nh2fhqlBAz_hNgW3tn_ewBU1Oi70GqB3aYeiom_VW00/edit?usp=sharing)
* [Invision designs](https://invis.io/Q64MC5EKR)
* Analysis of Persistence API options by @justinabrahms
* Draft [Architecture](https://docs.google.com/document/d/1x_2B67ginbyYbWgf5vkECavXMe8AshYQGFDsY_YVLP0/edit?usp=sharing)


## Status

* Developing video annotations prototype built on existing edX services
  * evaluating Student Notes API for annotation store
  * evaluating Discussion API for comments

## Prior art in edX

* [edX "Annotation Problem"](http://edx.readthedocs.org/projects/edx-partner-course-staff/en/latest/exercises_tools/annotation.html)
  * course author shares annotations with students
* ["Harvard Annotations" on edX](http://annotation.chs.harvard.edu/)
  * students share annotations with each other and instructor
  * allows annotations on text, image and video
  * Harvard moving away from this towards an LTI solution (needs link)
  * uses grails-based annotation store CATCHA
* [edX Student Notes](http://edx.readthedocs.org/projects/open-edx-building-and-running-a-course/en/named-release-birch/exercises_tools/student_notes.html)
  * private student annotations
  * limited to annotating text only
  * annotation tool is screenreader- and keyboard-accessible
  * uses custom [edx-notes-api](https://github.com/edx/edx-notes-api) for annotation store

## Other prior art
* <a href="http://slides.jamiefolsom.com/annotation/" target="_blank">An overview of other efforts</a>
* TheAnnotator
* W3C Annotation spec
* HyperStudio (MIT)
* NB (MIT)

