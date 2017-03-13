# # Under construction !!!!

# # The general description
The IBM Streams supports the message concept, that provides messages with unique message IDs. 
Each toolkit can use this concept to implement it's own set of messages. The messages are collected in resource files. There are 2 kinds of resources:
* * ****XLF resources**** - You can use this message interface in SPL, perl and C/C++ code
* * ****.properties resources**** - You can use this message interface in java code
You can load and format string resources for different locales using the tools that are provided with IBM Streams.

# # The message IDs
The message IDs are described in IBM Knowledge Center: https://www.ibm.com/support/knowledgecenter/SSCRJU_4.2.0/com.ibm.streams.msg.doc/doc/rnamingmessageids.html
The message IDs must be unique. The commiter must verify the message IDs and he can suggest the range of the messages, that the contributor has to use.

# # XLF resources
The ****spl-make-toolkit**** tool use the XLF files and it generates a header file (*.h), a perl module (*.pm) and a data file (*.dat)