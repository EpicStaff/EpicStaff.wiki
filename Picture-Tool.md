# Picture Tool

## What this tool does

This AI image generation tool makes images from text prompts using an AI model. 

Describe what you want to see, and the text to image AI agent will generate for your agentic workflows.  

## Inputs

The prompt to image tool requires:

1. **Prompt**
   - A text description of the image you want
   - Example: “A futuristic city skyline at sunset”

Optional settings:

2. **Model**
   - The AI model to use for generation
   - Default: `dall-e-3`

3. **Size**
   - Dimensions of the image
   - Default: `"1024x1024"`
   - Examples: `"512x512"`, `"2048x2048"`

4. **Quality**
   - Image quality level
   - Default: `"standard"`
   - Can affect detail and rendering

5. **Number of images (`n`)**
   - How many images to generate
   - Default: `1`

⚠️ You also need to define next variable inside flow's domain:
```
{
    "OPENAI_API_KEY":"your-openai-key"
}
```

## What this tool can do

- Make AI generated images for business from natural language prompts
- Run as AI art generator to create many pictures at once
- Return image URLs for download or display
- Support different sizes and quality settings

## What this tool cannot do

- Guarantee perfect image realism
- Understand extremely abstract or vague prompts
- Modify or edit existing images
- Generate copyrighted material without permission
- Control every detail of image content

## Examples (conceptual)

Generating one image:

```
Prompt: "A red dragon flying over mountains at sunrise"
Output: ["https://...image1.png
"]
```

Generating three images of the same prompt:

```
Prompt: "A cute robot in a garden"
Output: [
"https://...image1.png
",
"https://...image2.png
",
"https://...image3.png
"
]
```

## Possible errors and what they mean

### Generation failure

**Message:**
```
Failed to generate image: <error message>
```

**Meaning:**
- There was a problem communicating with the AI service
- Possible causes:
  - Invalid API key
  - Service outage
  - Incorrect model or parameters

### Invalid prompt or parameters

**Message:**
```
Failed to generate image: <error message>
```

**Meaning:**
- The prompt may be too long or empty
- Size, quality, or number of images may be invalid

## Safety notes

- Do not ask the image generation tool for harmful, illegal, or sensitive content
- Generated images are created by AI and may be unpredictable
- Image URLs point to hosted results, download carefully

## When to use this tool

Use this tool when you:
- Want to generate AI images from a description
- Need multiple image variations
- Want quick creative visualizations
- Are experimenting with AI-assisted artwork

## When NOT to use this tool

Avoid using this tool when you:
- Need guaranteed photo-realistic images
- Want precise control over every visual element
- Need to edit existing images
- Require images for commercial use without checking rights