The base command that is used for all reddit-2-video generations is <br>
`reddit-2-video`<br>
This is the keyword that will allow for you to interface with any of the commands.

Another thing to note is that all flags can be disabled by adding *no* in front of it. For example,<br>
`--post-confirmation` can be disabled like so `--no-post-confirmation`.

### Commands
There are a total of 3 commands.
##### reddit-2-video 
The main command is <br>
`reddit-2-video`<br>
and requires no keyword afterwards.<br>
This is the command used to generate the video.<br>
##### Flags & Options
`--subreddit` is a **required** option that needs to be given to the command. It can be either a subreddit name such as *AskReddit* or a link directly to a reddit post, like *https://www.reddit.com/r/AskReddit/comments/15lfece/why_did_you_get_fired/*. This will be the subreddit or the post that the video is generated from. If a link is given, there will only be one post generated so is more suited to long form reddit posts like the posts from [r/nosleep](https://www.reddit.com/r/nosleep). Instead, if a subreddit is given multiple posts will be compiled into the video - either based off the [count]() option or the [post-confirmation]() option.
<br><br>
`--sort` or `-s` is used to determine the sort type when searching for posts on a subreddit.<br>
Valid options include: <br>
`hot`, `new`, `top`, `rising`. <br>
Default is `hot`.
<br><br>
`--comment-sort` is used to determine the sort type when searching for comments on a post.<br>
Valid options include: <br>
`top`, `best`, `new`, `controversial`, `old`, `q&a`. <br>
Default is `top`.
<br><br>
`--count` is used to determine the minimum number of comments required for a post to be used in the video. This option is omitted if `post-confirmation` is enabled. <br>
Default is `8`.
<br><br>
`--type` is an option that is used to determine the type of video that should be generated.<br>
This is particularly useful as some reddit posts do not need comments such as long form stories, or some posts only contain body text.<br>
Valid options include: <br>
`comments` - Creates a video that contains a post title, body and a set number of comments for that post.<br>
`post` - Creates a video that only contains a single post with the title and body.<br>
`multi` - Creates a video that contains multiple posts from a single subreddit, not including comments.<br>
Default is `comments`.
<br><br>
`--alternate` is used to enable alternation for tts, text colour and also change the title colour.<br>
This option requires a specific order split by a comma. The structure is as follows: <br>
`--alternate=alternate-tts(on/off),alternate-colour(on/off),title-colour(hex)`
The default values are: <br>
`--alternate=off,off,H0000FF`
A key thing to note is that ffmpeg uses the format **HBBGGRR** and not **HHRRGGBB** like most other programs. This is the format that is needed when passing the title colour.<br>
`alternate-tts` - Changes the voice/accent for each new commenter/poster so that not all comments sound like the same person is saying them.<br>
`alternate-colour` - Changes the colour of the text for each new comment/post that is shown on screen. This ensures that the text is broken up from each different comment.<br>
`title-colour` - Changes the title colour that is initially shown for each post. The default is a red colour.
<br><br>
`--post-confirmation` is a flag that allows for you to choose the post(s) that will be used for the video. Otherwise the posts will be chosen automatically.<br>
Default is disabled.
<br><br>
`--nsfw` is a flag that filters and removes any posts that are tagged with nsfw so that they are not included in the final video.<br>
Default is enabled.
<br><br>
`--spoiler` is a flag that adds a spoiler to the video which hides the body & title content before showing for 3 seconds. **This is currently not implemented.**<br>
Default is disabled.
<br><br>
`--ntts` is a flag that determines whether or not neural text-to-speech to used which involves text synthesis using SpeechT5 to generate TTS. This will generate the TTS locally, which can be beneficial if you have a powerful pc or you can use GTTS if your pc cannot handle it. GTTS uses googles own text-to-speech and is generated through requests to the internet. You need to have an internet connection in order to use GTTS but pc power does not matter.<br>
To use NTTS, the flag needs to be enabled or to use GTTS the flag needs to be disabled.<br>
Default is enabled.
<br><br>
`--accent` is only used when NTTS is disabled and affects the accent used for GTTS. It will have no affect is NTTS is enabled. It can use any of the google tlds to determine the accent.<br>
Valid options include: <br>
`com.mx`, `co.uk`, `com.au`, `us`, `ca`, `co.in`, `ie`, `co.za`. <br>
Default is `com.mx`.
<br><br>
`--voice` is only used when NTTS is enabled and affects the voice used during synthesis. You can use any of the SpeechT5 voices.<br>
Valid options include: <br>
`ScottishMale`, `USMale1`, `USFemale1`, `CanadianMale`, `IndianMale`, `USMale2`, `USFemale2`. <br>
Default is `USFemale2`.
<br><br>
`--video-path` or `-v` is used to give the absolute path to a video file that will be used in the background of the video. <br>
If you are using the developer build, the default option will not work unless you add a video file named *video1.mp4* inside of the defaults folder. <br>
Default is the video that is stored inside of the `reddit-2-video/defaults` folder.
<br><br>
`--music` is used to give the path of a music file (e.g. mp3) that will play in the background throughout the whole video. You can also change the volume of the music by adding a comma between the path like shown below:<br>
`--music=<path>,<volume>`<br>
By default, no music is played in the background.
<br><br>
`--output` or `-o` is a pointer to the directory where the final generated video will be stored. If it is not given then the video will save where the command was called from.
<br><br>
`--file-type` is used to determine the video file extension for the generated video. If there is a file extension given in the `-o` option, this will override it. <br>
Valid options include: <br>
`mp4`, `avi`, `mov`, `flv`<br>
Default is `mp4`.
<br><br>
`--framerate` is used to determine the final framerate of the generated video.<br>
Valid options include: <br>
`15`, `30`, `45`, `60`, `75`, `120`, `144` <br>
Default is `45`.
<br><br>
`--verbose` is a flag that allows for you to see a more detailed output, especially useful when running the ffmpeg command. This will allow for you to see the process in realtime and understand more clearly what is happening.<br>
Default is disabled.
<br><br>
`--override` is a flag that lets you override the video file if a video file already exists in the specified `-o` location. If not supplied, then you will need to confirm the override process.<br>
It is essentially the same as using the `-y` flag in ffmpeg.<br>
Default is disabled.
***
##### reddit-2-video flush
To delete any temporary files or clear the visited log, you can run the command <br>
`reddit-2-video flush`<br>
This command is not necessary, but will remove all temporary data - freeing up more space. Although, this is done automatically but may be required if you force exit reddit-2-video during video generation.<br>
The main purpose of this command is to remove any of the past reddit posts that have had videos generated for them, so that those videos can be regenerated again. This is explained more [here]().
##### Flags & Options
`--post` or `-p` can be used to specify a link to a reddit post to remove a single reddit post from the visited log.

***
##### reddit-2-video install
To install any of the dependencies you can run the command <br>
`reddit-2-video install`<br>
This will install ffmpeg and any of the python dependencies. You need to run this command in an *elevated shell* in order for ffmpeg to install properly. This process will use choco, scoop or winget on windows in order to install ffmpeg. Linux and MacOS clones the github repository in order to install ffmpeg, and this method is also a fallback for windows if choco, scoop or winget is not present.