# Custom GLSL Shader Sandbox

A small live editor for fragment shaders. Write GLSL on the right, hit Run (or Ctrl/Cmd + Enter), and it compiles and plays on the canvas right there in the browser.

Your shader gets three uniforms: `uTime` in seconds, `uRes` for the canvas size, and `uMouse` following your pointer. Five presets ship with it — plasma, kaleidoscope, tunnel, metaballs, and a blank starter — and if your code has a typo, the error log points at the line while the last working shader keeps running. Pause or restart time, change the speed, or save a PNG of the current frame.

Single `index.html`, raw WebGL, nothing to install.

Built by Shimran Alam.

Play: https://shimrana00-ux.github.io/glsl-shader-sandbox/

![Custom GLSL Shader Sandbox demo](demo.svg)
