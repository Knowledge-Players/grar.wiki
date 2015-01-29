# Creating the structure
First step for your GRAR module: creating a structure file.
## Example
Here's an example:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Grar>
    <Parameters>
        <!-- LMS mode : AICC/SCORM -->
        <Mode>MANUAL</Mode>
        <!-- Module title -->
        <Id>my_sample_project</Id>
        <!-- State of the local save -->
        <State tracking="on">en@0@0@@@0</State>
        <!-- Paths to the langages files -->
        <Languages file="lang.xml"/>
        <InterfaceLocale file="content/interface.xml"/>
    </Parameters>
    <!-- Structure of the application -->
    <Structure>
        <Part id="intro" name="introTitle" file="content/intro.xml" ref="introMod.html#contentLayout1"/>
        <Part id="video" name="videoTitle" file="content/video.xml" ref="video.html#contentLayout1"/>
        <Part id="debrief" name="debrief" file="content/debrief.xml" ref="debrief.html#contentLayout1"/>
    </Structure>
</Grar>
```
## In details
The `Grar`tag is the root of all, that's all. Next, the parameters: 
* Mode: Let you choose the way you'll connect with the tracking system (supporting SCORM/SCORM2004/AICC/MANUAL). Manual mode let you write your own function to connect with the platform.
* Id: ID of the module, useful for tracking purpose.
* State: Initial tracking state, composed with `LOCALE@CURRENT_PART@COMPLETION_P1-COMPLETION_P2....`. This accept a `tracking` argument to switch tracking on/off.
* Languages: Accept one argument `file` with the URL of the file listing all supported language and the path to the localized content.
* InterfaceLocale: Accept one argument `file` with the URL of the file containing the localized content for the interface (everything outside parts)

Now that the module is set up, we can build our structure. Here we start with 3 basic parts, with some arguments:
* id: ID of the part, must be unique!
* name: A key to the localized name of the part. It's often used for menu or headers.
* file: URL to the XML file describing the structure of the part. GRAR will look for this name in the locale folder to get the localized content for this part.
* ref: Reference to the HTML template that will be use to render the part. You can indicate the id of the container for this template after a `#`

# Creating a part
## Example
Here's how we're going to tell GRAR what to do with our intro.
`intro.xml`
```xml
<?xml version="1.0"?>
<Part>
    <Text content="firstText" ref="title"/>
    <Group>
        <Text content="titleIntro" ref="title"/>
		<Text content="number" ref="number"/>
        <Text content="content" ref="rightContent">
            <Image src="img/random_img.png" ref="moduleImg"/>
        </Text>
    </Group>
    <Button action="next" ref="buttonStart" content="start"/>
</Part>
```
## In details
Here too we get a root part pretty straight forward: `Part`. You can add here all the argument you pass to the Part tag in the structure.
Next, you can add a bunch of content tags:
* Text: Basic text, with a `content` attribute referencing a key to the localized content and a `ref` argument with the ID of the HTML element in the template where the content will be placed.
* Video: Video content, with a `src` attribute that link to the video file, a `ref` pointing to the videoplayer that will be used (you can use a custom player, but we'll come back on it later) and an `autoplay` which accept a boolean.
* Sound: Same as video, but without the image.
* Pattern: pseudo-block of content, it will be use for navigation purpose (e.g. pointing on a pattern instead of a single content).
* Part: Yes, a part in part! You can go as deep as you want! The attributes are still the same.
* Group: Unlike the previous tags, which are displayed one by one, the group tag allows you to display a group of content at the same time. Every content tag that you put in a group will be display when the group's turn come.

# Localisation
## Example
Here the localized content, in English, for our intro `en/intro.xml`:
```xml
<?xml version="1.0"?>
<Localisation>
    <Element>
        <key>chapterName</key>
        <value>First Chapter</value>
    </Element>
     <Element>
        <key>titleIntro</key>
        <value>My Nice Title!</value>
    </Element>
     <Element>
        <key>start</key>
        <value>Start</value>
    </Element>
    <Element>
        <key>content</key>
        <value>Lorem Ipsum</value>
    </Element>
</Localisation>
```
## In details
Pretty explanatory key/value association. We only reference the keys in the structure, which are the same on all languages.

# Folder overview
```
./content/debrief.xml
./content/intro.xml
./content/structure.xml
./content/video.xml

./content/en
./content/en/debrief.xml
./content/en/interface.xml
./content/en/intro.xml
./content/en/video.xml

./content/videos
./content/videos/video_example.ogv

./img/random_img.png

./index.html
./introMod.html
./video.html
./debrief.html
```

# Start GRAR
To start GRAR from your HTML page, you'll need a bit of JavaScript:
```javascript
// Get the iframe
var iframe = document.getElementById('lightBoxContent');
// Give the URL to the index of the module (not a template)
iframe.src = 'index.html';
// Set the attribute to link with our structure file
iframe.setAttribute("data-grar-structure", "content/structure.xml");
// For video streaming, you can set a bitrate (optionnal)
iframe.setAttribute("data-grar-bitrate", "400");
// When everything loaded and ready, start GRAR
iframe.onload = function(_) {
    // Init GRAR with two argument: the ID of the iframe, and the root URI of your module
    grar.init('lightBoxContent', ".");
}
```
And you're done!