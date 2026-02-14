# Valentine's Day Project - Flattened Structure

## Changes Made

This is a restructured version of your Valentine's Day project with the following changes:

### 1. **No Folder Structure**
   - All files now live in the root directory
   - Removed `css/`, `js/`, and `resources/` folders
   - All assets should be placed in the same directory as the HTML files

### 2. **Updated File References**
   - All file paths have been changed to reference files in the root directory
   - HTML files now link to CSS and JS without folder prefixes
   - JavaScript files now reference images without `../resources/` paths

### 3. **GIF References Replaced**
   - Changed `.gif` file extensions to `.jpg` throughout the code
   - Updated alt text from "gif" to "image" for semantic accuracy
   - Class name `.gif` retained for styling consistency

## File Structure

```
root/
├── index.html              (main valentine page)
├── love-matcher.html       (love matcher page)
├── app.js                  (main valentine logic)
├── matcher.js              (matcher logic)
├── style.css               (main valentine styles)
├── matcher.css             (matcher styles)
├── fav.png                 (favicon - you need to add this)
├── heart.webm              (background video - you need to add this)
├── dogsassy.jpg            (you need to add these images)
├── dogsus.jpg
├── dogsad.jpg
├── deadinside.jpg
├── mebruhpri.jpg
└── bruhmestraw.jpg
```

## Files You Need to Add

Place these image files in the root directory:
- `dogsassy.jpg`
- `dogsus.jpg`
- `dogsad.jpg`
- `deadinside.jpg`
- `mebruhpri.jpg`
- `bruhmestraw.jpg`

(The favicon and background video references have been removed since you'll link to them externally)

## How to Use

1. Copy all the generated files to your project root directory
2. Add your image files (listed above) to the same directory
3. Open `index.html` in your browser to start the valentine experience
4. The flow: `index.html` → `love-matcher.html`

## Notes

- The code still works the same way functionally
- All styling and animations are preserved
- Image preloading still functions correctly
- Responsive design remains intact
