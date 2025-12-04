# Fullscreen Image to Video

A simple, elegant web page that displays a fullscreen image and transitions to a fullscreen video on any user interaction.

## Features

- **Fullscreen Image Display**: Starts with a beautiful landscape image covering the entire viewport
- **Interactive Trigger**: Click, tap, or press any key to transition to video
- **Smooth Transitions**: Fade effect between image and video
- **Auto-loop Video**: Video plays continuously once started
- **Responsive Design**: Works on all screen sizes and devices
- **Visual Hint**: Subtle pulsing text prompts user interaction

## How It Works

1. Page loads with a fullscreen image
2. User clicks anywhere, taps the screen, or presses any key
3. Image fades out smoothly
4. Video fades in and begins playing automatically
5. Video loops continuously

## Customization

### Change the Image

Replace the image URL in the `<img>` tag:

```html
<img id="image" src="YOUR_IMAGE_URL_HERE" alt="Fullscreen Image">
```

### Change the Video

Replace the video URL in the `<source>` tag:

```html
<source src="YOUR_VIDEO_URL_HERE" type="video/mp4">
```

### Adjust Transition Speed

Modify the CSS transition duration (default is 0.5s):

```css
#image, #video {
    transition: opacity 0.5s ease;
}
```

### Customize Video Behavior

Remove the `loop` attribute from the `<video>` tag if you don't want the video to repeat:

```html
<video id="video" preload="auto">
```

## Browser Compatibility

Works on all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

## Usage

Simply open the HTML file in a web browser. No build process or dependencies required!

## Notes

- The video is preloaded for smooth playback
- Uses `object-fit: cover` to maintain aspect ratio while filling the screen
- Fallback error handling for video playback issues
- Optimized for performance with minimal JavaScript
