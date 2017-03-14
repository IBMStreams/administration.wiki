# Under construction !!!!

# The general description
The IBM Streams supports a concept, that provides globalized messages with unique message IDs. 
Each toolkit can use this concept to implement it's own set of messages. The messages are collected in resource files in the toolkit file structure. 
There are 2 kinds of resources:
*  **XLF resources** - You can use this message interface in SPL, perl and C/C++ code
*  **.properties resources** - You can use this message interface in java code

You can load and format string resources for different locales using the tools that are provided with IBM Streams.

# What is the message
The messages are present at different outputs of IBM Streams, for example in Streams Console or Streams Studio. But not each message is the part of the resource specification for globalizing. 
The application trace is an example of the messages that does not need the resource specification. 

The messages are addressed to application users and administrators. 
The application LOGs for operation teams, the help pages or the compiler outputs in Streams Studio are the examples of messages that must be defined in the resource files.

#  The message IDs
The message ID is the unique identifier that is a global resource in the IBM Streams application. The format of the message IDs are described in IBM Knowledge Center: https://www.ibm.com/support/knowledgecenter/SSCRJU_4.2.0/com.ibm.streams.msg.doc/doc/rnamingmessageids.html

#  XLF resources
Each resource file needs an entry in the info.xml file. One of them, usual the English, must have the default attribute.
The XLF file must be located in the following sub-folder of the toolkit directory:

    &lt;toolkit-directory&gt;/impl/nl/&lt;language&gt;/

The **spl-make-toolkit** tool uses references from the info.xml, to generate a header file (.h), a perl module (.pm) and a binary data file (.dat) from the resource files.
The binary data file is located to directory:

    &lt;toolkit-directory&gt;/impl/nl/

The perl module and the header file are located to directory:

    &lt;toolkit-directory&gt;/impl/nl/include

The details are described in IBM Knowledge Center:
https://www.ibm.com/support/knowledgecenter/en/SSCRJU_4.2.0/com.ibm.streams.dev.doc/doc/creatingatoolkitforglobalization.html

An example of the message implementation is the *Localization* sample, that is installed in the
    $STREAMS_INSTALL/samples/spl/features/Localization
directory
