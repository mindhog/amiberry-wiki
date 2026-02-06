# Amiberry Shader Support

## Overview

Amiberry supports GPU shaders for post-processing the emulated Amiga output. In addition to the built-in CRT shaders, you can use external GLSL shader files and multi-pass shader presets (`.glslp`). This allows you to use shaders from the [libretro/glsl-shaders](https://github.com/libretro/glsl-shaders) repository and other sources.

## Quick Start

1. **Create the shaders directory** (if it doesn't exist):
   ```
   <xdg_config_home>/shaders/
   ```

2. **Copy shader files** into this directory:
   ```
   shaders/crt-pi.glsl
   shaders/crt-aperture.glsl
   shaders/zfast_crt.glsl
   ```

   For multi-pass presets, place them in subdirectories:
   ```
   shaders/crt/crt-aperture.glslp
   shaders/crt/crt-aperture.glsl
   shaders/bloom/bloom.glslp
   shaders/bloom/bloom-pass1.glsl
   shaders/bloom/bloom-pass2.glsl
   ```

3. **Configure Amiberry** to use a shader:
   Edit `amiberry.conf` and set:
   ```
   shader=crt-pi.glsl
   ```

   For a multi-pass preset:
   ```
   shader=crt/crt-aperture.glslp
   ```

   Or for RTG mode:
   ```
   shader_rtg=crt-pi.glsl
   ```

4. **Launch Amiberry** - the shader will be loaded automatically!

## Built-in vs External Shaders

### Built-in Shaders
These are the original crtemu shaders, specified by name:
- `tv` - TV CRT effect with heavy scanlines and curvature
- `pc` - PC monitor effect with lighter scanlines
- `lite` - Lightweight CRT effect
- `1084` - Commodore 1084 monitor emulation
- `none` - No shader (fastest)

Built-in shaders support an optional CRT bezel frame overlay.

### External Single-Pass Shaders (.glsl)
Any `.glsl` file placed at the top level of the `shaders/` directory can be used. Simply specify the filename:
- `shader=crt-pi.glsl`
- `shader=crt-aperture.glsl`
- `shader=zfast_crt.glsl`

Note: `.glsl` files inside subdirectories are treated as shader components (used by presets) and are not listed as standalone shaders.

### Multi-Pass Shader Presets (.glslp)

Amiberry supports `.glslp` shader preset files, which define multi-pass rendering pipelines. These are compatible with the RetroArch/Libretro `.glslp` preset format and allow complex effects that chain multiple shader passes together.

Preset files and their associated shader components should be placed in subdirectories under the `shaders/` directory:

```
shaders/
├── my-shader.glsl              (single-pass, listed directly)
├── crt/
│   ├── crt-aperture.glslp      (preset, listed as "crt/crt-aperture.glslp")
│   └── crt-aperture.glsl       (component, not listed separately)
└── bloom/
    ├── bloom.glslp
    ├── bloom-pass1.glsl
    └── bloom-pass2.glsl
```

#### Supported .glslp features

- **Multiple shader passes** with configurable scale type and factor per pass
- **Scale types**: `source` (relative to input), `viewport` (relative to output), `absolute` (fixed pixel size)
- **LUT textures**: look-up table textures referenced by sampler name (e.g., for color grading)
- **Texture filtering**: linear or nearest-neighbor per pass
- **Wrap modes**: `clamp_to_edge`, `repeat`, `clamp_to_border`, `mirrored_repeat`
- **sRGB and float framebuffers** for HDR-capable pipelines
- **Mipmap generation** on pass inputs
- **Frame count modulo** for animated effects
- **Pass aliases** for cross-referencing between passes
- **`#reference` directive** for inheriting values from a base preset
- **`#pragma parameter`** directives for runtime-adjustable uniforms

#### Example .glslp preset

```ini
shaders = 2

shader0 = shaders/crt/phosphor.glsl
filter_linear0 = true
scale_type0 = source
scale0 = 2.0

shader1 = shaders/crt/scanlines.glsl
filter_linear1 = true
scale_type1 = viewport
scale1 = 1.0

textures = SamplerLUT1
SamplerLUT1 = shaders/crt/lut.png
SamplerLUT1_linear = true
```

## Compatible Shaders

### Single-pass (.glsl)

External shaders must be **single-pass GLSL shaders** compatible with the RetroArch/libretro format.

**Fully Compatible** (tested and working):
- `crt-pi.glsl` - Raspberry Pi optimized CRT shader
- `crt-aperture.glsl` - CRT with aperture grille
- `crt-easymode.glsl` - Easy-to-configure CRT
- `zfast_crt.glsl` - Fast CRT shader

**May Need Adaptation**:
- `crt-geom.glsl` - Geometric CRT (complex)
- `crt-lottes.glsl` - Lottes CRT (advanced)

### Multi-pass (.glslp)

Most RetroArch `.glslp` presets should work, including complex multi-pass pipelines like CRT-Royale. Presets that rely on Cg or Slang shader formats are not supported — only GLSL presets (`.glslp` referencing `.glsl` files) are compatible.

## Shader Parameters

Many external shaders define runtime-adjustable parameters via `#pragma parameter` directives. These allow you to customize the shader's appearance without editing the source.

### Example from crt-pi.glsl:
```glsl
#pragma parameter CURVATURE_X "Screen curvature - horizontal" 0.10 0.0 1.0 0.01
#pragma parameter SCANLINE_WEIGHT "Scanline weight" 4.0 0.0 15.0 0.1
#pragma parameter MASK_BRIGHTNESS "Mask brightness" 0.70 0.0 1.0 0.05
```

Parameters are exposed in the GUI via the **Shader Parameters** button in the Filter panel. Each parameter appears as a labeled slider with its valid range, and changes take effect immediately in real time. Click **Reset to Defaults** to restore all parameters to the values defined in the shader source.

Parameters are supported for both single-pass `.glsl` shaders and multi-pass `.glslp` presets. For presets, parameters from all passes are collected and shown together.

## Troubleshooting

### Shader Not Loading

If your shader fails to load, check the Amiberry log for error messages:

```
Loading external shader: crt-pi.glsl
Shader file not found: /path/to/shaders/crt-pi.glsl
Failed to load external shader, falling back to no shader
```

**Solutions**:
- Verify the shader file exists in the `shaders/` directory
- Check the filename spelling in `amiberry.conf`
- Ensure the file has `.glsl` or `.glslp` extension
- Check file permissions

### Preset Loading Errors

For `.glslp` presets, common issues include:

```
Loading shader preset: crt/crt-royale.glslp
Failed to load shader preset, falling back to built-in shaders
```

**Solutions**:
- Verify all shader files referenced in the preset exist at the expected relative paths
- Check that LUT texture images referenced in the preset are present
- Look at the log for specific pass compilation errors

### Compilation Errors

If the shader compiles but doesn't work correctly:

```
Shader compilation failed:
ERROR: 0:42: 'unknown_uniform' : undeclared identifier
```

**Solutions**:
- The shader may not be compatible with Amiberry's uniform naming
- Try a different shader from the recommended list
- Check the shader's requirements (some need specific uniforms)

### Black Screen

If you see a black screen after loading a shader:

1. The shader may have crashed - check the log
2. Try setting `shader=none` to disable shaders
3. Verify the shader works with other emulators first

## Shader Development

### Creating Custom Single-Pass Shaders

External shaders must follow this structure:

```glsl
#pragma parameter PARAM_NAME "Description" default min max step

// Uniforms
uniform vec2 TextureSize;
uniform vec2 InputSize;
uniform vec2 OutputSize;
uniform int FrameCount;
uniform mat4 MVPMatrix;
uniform sampler2D Texture;

#if defined(VERTEX)
attribute vec4 VertexCoord;
attribute vec2 TexCoord;
varying vec2 TEX0;

void main() {
    gl_Position = MVPMatrix * VertexCoord;
    TEX0 = TexCoord;
}

#elif defined(FRAGMENT)
varying vec2 TEX0;

void main() {
    vec4 color = texture2D(Texture, TEX0);
    gl_FragColor = color;
}
#endif
```

### Available Uniforms

**Single-pass shaders:**
- `TextureSize` - Size of the input texture (vec2)
- `InputSize` - Size of the emulated screen (vec2)
- `OutputSize` - Size of the output window (vec2)
- `FrameCount` - Current frame number (int)
- `MVPMatrix` - Model-View-Projection matrix (mat4)
- `Texture` - Input texture sampler (sampler2D)

**Multi-pass presets** additionally provide per-pass uniforms:
- `PassPrevN.texture` / `PassPrevN.video_size` / `PassPrevN.texture_size` - Previous pass outputs
- `OriginalHistory.texture` / `OriginalHistory.video_size` - Original unprocessed input
- Aliased pass references (e.g., `BloomPass.texture` if a pass has `alias = BloomPass`)
- LUT sampler uniforms by name (e.g., `SamplerLUT1`)

## Performance Tips

1. **Use simple shaders on low-end hardware** (Raspberry Pi 3/4)
   - `zfast_crt.glsl` is the fastest
   - `crt-pi.glsl` is optimized for Pi

2. **Multi-pass presets are more demanding** - each pass adds GPU work. On low-end devices, prefer single-pass shaders.

3. **Disable shaders for maximum performance**
   - Set `shader=none` in amiberry.conf

4. **Test different shaders** to find the best balance of quality and performance.

## Further Reading

- [libretro/glsl-shaders GitHub](https://github.com/libretro/glsl-shaders)
- [RetroArch Shader Documentation](https://docs.libretro.com/shader/introduction/)
- [Amiberry Documentation](https://github.com/BlitterStudio/amiberry/wiki)

## Support

If you encounter issues with shaders:

1. Check the Amiberry log file
2. Try a different shader from the recommended list
3. Report issues on the [Amiberry GitHub](https://github.com/BlitterStudio/amiberry/issues)
