# XNote for Thunderbird

XNote is a Thunderbird add-on that allows you to attach notes to individual e-mail messages. Initially released by StarXpert, the original developers of XNote ended development of it. Lorenz Froihofer ported XNote to Thunderbird 3 in December 2009 and sent them an e-mail containing the first version of the port, but did not get an answer. Consequently, he has been been maintaining XNote since Thunderbird 3. In 2020, Klaus Bücher joined development efforts and did the port to Thunderbird 78 after [support for legacy extensions has been dropped](https://developer.thunderbird.net/add-ons/updating/tb78).

Work on XNote is performed in our free time. If you run in troubles on Windows or Linux or have a feature request, please check the FAQs below and the [list of open issues](https://github.com/xnotepp/xnote/issues) whether the issue is already known. If not, you may report them in the hope that they might get fixed some time (better report patches ;-) ). Please verify that the issue is reproducible on a clean Thunderbird profile and include your operating system, XNote, and Thunderbird version number in the details. If you have troubles on a Mac, you are on your own if the issue is not reproducible on Windows or Linux as we do not have access to that platform.

Testing with a clean/new Thunderbird profile: [Create a new profile](http://kb.mozillazine.org/Profile_manager) and check whether the issue is reproducible with the newly created profile. You don't have to migrate/configure all your data and accounts to the new profile. For testing it is usually sufficient to just copy the old "Mail/Local Folders/Inbox" file to the new profile while Thunderbird is closed, delete the corresponding Inbox.msf file of the new profile, and start Thunderbird to see whether your issue is reproducible.

**Download**: Please download from the [Mozilla Add-on Website](https://addons.thunderbird.net/en-US/thunderbird/addon/xnotepp/).

## Contact points
* **New issues**: should be [reported as a GitHub issue](https://github.com/xnotepp/xnote/issues)
* **General questions**: can be directed towards xnote-users@googlegroups.com - archive: https://groups.google.com/g/xnote-users

# FAQ, open issues, requested features

This section lists some issues gathered so far along with some comments or workarounds.

* *Question*: I cannot see the **XNote column** with the icon indicating an attached note.  
  *Solution*: You have to add that column manually via a (left-)click on the rightmost icon in the column headers of the e-mail list (above the scrollbar).

* *Question*: If I try to add XNote++ to Thunderbird, **it says that XNote requires unrestricted access** to Thunderbird and your computer. Why does XNote require such extensive permissions.  
  *Answer*: I guess the reason why Thunderbird says that the add-on requires unrestricted access is that it has to use so called Web experiments to access Thunderbird internals that are not available through the Web extension API. There is no other way currently to get this done. The permissions on the add-ons page show what standard APIs are used. However, the source code is fully available here in GitHub so that you are free to review it in case of any doubts.

* *Question*: How can I get enable **message highlighting (message tags)** for e-mails with attached notes?  
  *Solution*: Select the check box "Use tag?" in the XNote++ options dialogue: Tools → Add-ons → XNote++ → Options. Currently, this needs a restart of TB in order to be applied.

* *Question*: Could you **store the notes directly in the e-mail** so that the notes can be used across different computers when using IMAP?  
  *Possible workarounds*:
  * Starting with version 2.2.1, you can configure the storage path for your notes. By default, notes are stored in the "XNote" folder in your [Thunderbird profile directory](http://kb.mozillazine.org/Profile_folder_-_Thunderbird). In order to access the notes on a different computer or to share them with other users, configure the storage path to a mounted network drive, e.g., using WebDAV, Windows Share / Samba, or NFS. Beware that this might have a negative impact on the performance of the message list (scrolling) due to the network latency and the way how the XNote column is implemented. Another solution is to save the notes in a [Dropbox](http://www.dropbox.com/) folder.  
  You can *change the storage location* via the XNote++ options dialogue: Tools → Add-ons → XNote++ → Options – and configure it with your desired path. If you already had some notes, don't forget to move them to the new location.
  * Similar to the previous option, you can store your whole Thunderbird profile on a shared network drive (requires appropriate configuration of "[profiles.ini](http://kb.mozillazine.org/Profiles.ini_file)" in your Thunderbird user directory). Beware that this might have a big performance impact – depending on your network and the amount of data stored in your profile directory.

* *Question*: Can I **view the notes outside Thunderbird**?  
  *Answer*: The notes can be viewed in any text editor. The beginning of the file contains some control information. After that follows the text. However, the text is URL-encoded. Therefore, you need a [URL-decoder](https://www.google.at/search?q=url+decoder) for better reading.

* *Question*: After I activate the **tagging feature**, the messages with attached notes don't have the XNote tag assigned.
  *Answer*: Changing this parameter does not automatically lead to an update of all your messages (could take quite some time anyway). The XNote tag is only assigned when opening a message with a note or creating a new note. To just search all messages containing a note, sort by the XNote column

* *Question*: Is it safe to allow several users to modify notes stored on a shared drive, possibly simultaneously?
  *Answer*: Short answer: no. If two users edit the note for the same e-mail, they risk overwriting each other's changes.

* *Issue*: If you **resize the note** so that the marker for resizing at the bottom right corner disappears, you can no longer resize the note after you released the mouse button.  
  *Comment*: To reset the notes window to the default size and position, right-click on the mail in the message list and select "XNote – Reset note window".

* Issue: If an XNote is added to a **draft e-mail**, the **note disappears after sending the e-mail**.  
  *Comment and workaround*: Unfortunately, Thunderbird changes the Message-ID at the time it sends the message. This has the effect that the note is still there, but the association of the message to the XNote file is broken. The manual fix for this issue is to copy the content of the note, delete the note, send the message, create a new note for the sent message, and paste the copied content.  
  If you already sent the note, you can manually rename the notes file (located in the XNote directory of your [Thunderbird profile directory](http://kb.mozillazine.org/Profile_folder_-_Thunderbird] – unless you changed it). For this you have to identify the note via the date of the last change and inspecting the notes file or searching for some known content within the files. If you identified the file, change its filename to the correct message ID. To find out the message ID, select the sent message, select "View – Message Source" from the menu, and lookup the Message-ID header.

* *Issue*: If you use a **theme like PitchDark with white text**, the text on the yellow notes becomes unreadable.  
  *Solution 1*: This should be fixed with XNote version 2.3.0.  
  *Solution 2*: (posted by Cocinero in the XNote reviews): Add the following to your userChrome.css file (in the chrome directory within the TB's profile directory – create file and folder if necessary):

      /* XNote: set text color to black */
        .boite-de-texte, #xnote-titre {
        color: black !important;
      }
  → This will set all text in the notes boxes to black.
    
* *Question*: Is it possible to change the font size of the notes?  
  *Solution*: Similar to the solution above, you can specify a font size in userChrome.css:

      /* XNote: set font size to 12pt */  
        .boite-de-texte, #xnote-titre {  
        font-size: 12pt !important;  
      }

The following link takes you to the [list of open known issues and feature requests](https://github.com/xnotepp/xnote/issues).

# Contributors

Below follows a list of people who contributed to XNote++ in one or the other way:

## Developers

* Klaus Büchner (active): since update for TB78 in 2020
* [Lorenz Froihofer](https://www.froihofer.net/) (active): support for TB >= 3.0, since Dec. 2009
* Pierre-André Galmes (inactive): TB2 port, until Apr. 2008
* Hugo Smadja (inactive): seems to be the original developer

## Translators

* de: Lorenz Froihofer, Björn Milcke
* en-US: Lorenz Froihofer, Björn Milcke
* fr-FR: Armand Sanier
* gl: Daniel Muñiz Fontoira (trasno.net) - inactive, new translator needed
* it-IT: Gabriele Gamba, Julien Buratto - inactive, new translator needed
* ja-JP: Ryuji Sugino - inactive, new translator needed
* nl-NL: Bernhard Deeterink, Maarten van Vliet - inactive, new translator needed
* pl-PL: Paweł Sikora - inactive, new translator needed
* pt-BR: Walter \[tabax\] Tabacniks

# Starting XNote/Thunderbird add-on development

Unfortunately, we cannot provide too much guidance to you due to time constraints, but can give you some pointers to resources for Thunderbird add-on development:

* General information: https://developer.thunderbird.net/add-ons/about-add-ons
* Thunderbird discussion forums and mailing lists, including some dedicated to add-on development: https://www.thunderbird.net/en-US/get-involved/#communication
* XNote source code: https://github.com/xnotepp/xnote
  Note: all the sources are also contained in the add-on download that is installed into Thunderbird.

To get started, it's sufficient to copy the sources of an add-on into the extensions directory within the Thunderbird profile directory. The sources for installed add-ons are usually already there. See kb.mozillazine.org/Profile_folder_-_Thunderbird for the location of your profile directory. If you see .xpi files in the extension directory, these are regular ZIP-files and can be extracted with any program capable of the ZIP compression format.

If you need some specific tasks to get you started, just look at the "FAQ, open issues, requested features" section on this page.

----

### Outdated information for older add-on technology and Thunderbird versions up to about 60.

* http://brainflush.wordpress.com/2008/01/17/mozilla-thunderbird-extension-development-environment-setup/
* https://developer.mozilla.org/en/Setting_up_extension_development_environment
* Debugging: https://developer.mozilla.org/en-US/docs/Tools/Remote_Debugging/Thunderbird (the details on the other pages are outdated).

Generally, a Mozilla add-on consists of XUL (XML for UI definition) and JavaScript that controls the UI and uses the API of the Mozilla application - Thunderbird in the case of XNote. The UI of a Mozilla application itself also builds on XUL and JavaScript - an add-on extends/overwrites these definitions.
