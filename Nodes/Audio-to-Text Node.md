# 📘 Audio-to-Text Node

## **Description**
This node is used to extract text from audio files.

* input\_map is required and expects variables like:  
  * file1 \= variables.files.file1  
  * file2 \= variables.files.file2  
* output\_variable\_path is optional, but required if you want to use file's content in the next node.  
* The result of this node will be content of each file, that can be accessed as output\_variable.{key} where keys are provided input variables.

## **Example**

We have 2 files in our flow (audio_1, audio_2), let's say both of them are plain text files. To pass them inside Audio-to-Text node, we can create inputs like **audio_1 \= variables.files.audio_1** and **audio_2 \= variables.files.audio_2**. Now we set **output\_variable\_path** as **variables.files\_content**. After execution of Audio-to-Text node we will be able to access each file's content from **variables.files\_content.audio_1** and **variables.files\_content.audio_2** accordingly.

## **Supported File Extensions**

WAV (.wav)
MP3 (.mp3)
M4A (.m4a)
AAC (.aac)
OGG (.ogg) / Ogg Vorbis
Opus (.opus)
FLAC (.flac)
WMA (.wma)
AIFF (.aiff)
ALAC (.m4a, .caf)
MP4 (.mp4 — audio track)