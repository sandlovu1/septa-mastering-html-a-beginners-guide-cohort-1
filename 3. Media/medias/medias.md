# Adding Media/Video's
>
> Adding media elements like images, audio, and video to your web pages enhances user engagement and provides a richer experience

## Images `(<img>)`

- `<img>` : tag is used to embed images in an HTML document. It is a self-closing tag and has essential attributes to specify the image source, alternative text, and dimensions.

> Usage:

- `<img src="path/to/image.jpg" alt="Description of the image">`

> Attributes:

- src: Specifies the path to the image file. This can be an absolute or rel`ative URL.

> 1. `<img src="https://www.example.com/image.jpg" alt="Example image">` (Absolute)

> 2. `<img src="photo.jpg" alt="A beautiful scenery" width="500" height="300">`(Relative)

- `alt`: Provides alternative text for the image,  It is also used by screen readers for accessibility.
- `width` and `height`: Define the dimensions of the image. These can be specified in pixels or as a percentage of the containing element.

# Audio `(<audio>)`

- `<audio>` tag allows you to embed audio content in your web pages. It supports various audio formats like <strong>MP3, WAV, and OGG.</strong>

1. Attributes:
    - controls: Displays audio controls like play, pause, and volume.

1. Basic Usage: Audio/Video

    - `<audio controls>`
        <source src="path/to/audio.mp3" type="audio/mpeg">
        Your browser does not support the audio element.
    `</audio>`

    - `autoplay`: Automatically plays the audio when the page is loaded. `<audio autoplay>
    <source src="background.mp3" type="audio/mpeg">
    </audio>`

    - `loop`: Repeats the audio when it ends.

    - `muted`: Starts playing the audio in a muted

    - `width` and `heigh`t: Define the dimensions of the video.
    > - `<video controls width="800" height="450">
    <source src="videos/tutorial.mp4" type="video/mp4"> Your browser does not support the video tag.
</video>`

Embedding Content

- Embedding external content allows you to incorporate various resources from other websites directly into your web pages

1. Embedding External Content
    -  `<iframe>` (Inline Frame) tag is used to embed another HTML document within the current document.
    - `<iframe src="URL"></iframe>`

1.  `<embed>` Tag:
    - is used to embed external content like PDFs, Flash, or videos that are not HTML documents
>
> - Working with Iframes for Maps, Videos, and More
