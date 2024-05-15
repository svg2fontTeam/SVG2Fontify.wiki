# 📖 Meeting Notes

## 🗓 240408
Date: April 8th, 21:30

Location: ZEP

Attendees: Donguk Kim, Jina Kim, Hyojin Jung

21:30 ~ 23:00 - Idea brainstorming session

***

## 🗓 240409
Date: April 9th, 20:00

Location: ZEP

Attendees: Donguk Kim, Jina Kim, Seungho Yoon

20:00 ~ 21:00 - Mentoring session with Coach Nayoung Kim

21:00 ~ 23:00 - Idea brainstorming session

***

## 🗓 240410
Date: April 10th, 21:00

Location: ZEP

Attendees: Donguk Kim, Jina Kim, Seungho Yoon, Hyojin Jung

***

## 🗓 240413
Date: April 13th, 17:00

Location: Icon Building 12th Floor

Attendees: Donguk Kim, Jina Kim, Seungho Yoon

Content:

Deciding on the development environment:

Seungho Yoon: It might be better not to use React.
→ Since it's almost always used, it would be good to experience it this time.

Jina Kim: No preference, no boilerplate.
→ Worried since the existing source is vanilla.

Donguk Kim: No preference, no boilerplate.
→ Agrees with the opinion.

Set up: Vanilla (TypeScript) + basic setup (Test library jest)

Tasks:
1. Everyone to design UI/features + create TDD capable useCases and align development environments by Monday, upload to repo.
2. Write TDD individually by Wednesday.
3. Write about team culture.

Issues needing consideration:
- How to test files? How to run after conversion?
- Limitations of icon fonts if CSS has gradients; exceptions need to be handled.

***

## 🗓 240415

1. Monday: Everyone to design UI/features + create TDD capable useCases and align development environments by uploading to the repo.
    1. UI Design (Jina Kim)
    
    ![Untitled (1)](https://github.com/svg2fontTeam/SVG2Fontify/assets/70363769/6609f19d-1536-4141-97c4-77a763cd7861)
    
    ![Untitled](https://github.com/svg2fontTeam/SVG2Fontify/assets/70363769/b107dac7-12be-4bca-9f43-eb0d11a4a579)
    
    b. Creating useCases + Assignment A (Seungho Yoon)
    
    ![Untitled (2)](https://github.com/svg2fontTeam/SVG2Fontify/assets/70363769/a3740962-4855-457f-99bc-09e5aacef372)
    
    [Issues](https://github.com/svg2fontTeam/SVG2Fontify/issues)
    
    ![Untitled (3)](https://github.com/svg2fontTeam/SVG2Fontify/assets/70363769/595e9d8b-b4d2-4eb5-953d-38bb6fca5c44)
    
    [Projects](https://github.com/svg2fontTeam/SVG2Fontify/projects?query=is%3Aopen)
    
    c. Repo upload (Donguk Kim)
    
    [SVG2Fontify Repository](https://github.com/svg2fontTeam/SVG2Fontify)
    
    Documentation

2. Write test cases by Wednesday.
3. Write about team culture.

***

## 🗓 240420

1. **Tasks for Today**
- [x] Divide work in detail
    - Roles:
        - Donguk Kim: Create version-specific pages + notify
        - Seungho Yoon: Drag SVG
        - Jina Kim: Embed generated fonts into pages → attach within frames
        
    Common: Write test codes based on ui.HTML file (for individual learning)
    
    Validation check hooks
    
    (Due by Friday)
    
- [x] Set up CI
    - Using GitHub Actions for CI setup
    - Target: trunk branch
    
        - npm install
        - npm run test
        - npm run build
        - npm run lint

1. **Weekly Tasks**
- [ ] Assignments D, F
- [ ] Each person to push/pr detailed tasks
- [ ] Write about team culture
> Splitting tasks is logical but focusing on learning, splitting might be a better method.

- Figma plugin form
    - Everyone to write test codes based on HTML
    - Separate test codes for technical details
- Figma API integration
    - Each person to create function files in the utility directory and implement them
        
![Screenshot 2024-04-20 at 6.27 PM](https://github.com/svg2fontTeam/SVG2Fontify/assets/70363769/dd1c56e4-890f-4756-88b1-8ad339068f7d)

 **Parts**

1. **Figma Plugin Form**
    1. Create state management functions for form submission. (If you want to review what you learned…)
        1. Manage the text state in the form.
        2. Separate business logic and UI.
2. **Figma API Integration**
    1. Drag SVG fetching.
    2. Create version-specific pages.
    3. Generate notify.
    4. Generate fonts on pages.
3. **SVG Font File Conversion**
    1. Convert to .ttf
    2. Convert .ttf to .woff and .woff2
    3. Convert .ttf to .otf
    4. Create a CSS file containing font information.
    5. Generate a preview HTML for the converted fonts.
    6. If Vue option is selected, generate a Vue template.
    7. If React option is selected, generate a React template.
    8. Create a folder and move all generated files into the folder.
    9. Compress all files into a .zip file with the entered font name.

***

## 🗓 240422

 **Testing Strategy**

```markdown
## Purpose

Enable users to convert SVG files to iconfont files using the plugin in Figma so that they can be used in the code.

## Targets

### `inputText`

- **Testing Level and Type**
    - Unit test / Function test
- **Scenarios**
    1. If special characters like '<', '>', ':', '/', '\', |, ?, *, ' ', #, %, &, ', ", ;, -- (SQL comment), '\n', '\t', and '\r' are entered in any inputText, a warning alert appears saying "Special characters such as (<, >, : /, \, |, ?, *, ' ', #, %, &, ', ", ;, -, \n, \t, \r) are not allowed."
    2. The maximum length for Font Name inputText is 255 characters.
    3. The maximum length for prefix and suffix inputText is 50 characters.
    4. If values other than numbers and '.' are entered in the Version inputText, the border color of the inputText changes to red and a warning alert appears saying 'Only numbers and '.' are allowed as input'.
    
- **Environment and Tools**
    - Jest
- **Responsibility**
    - Donguk Kim

### `Button`

- **Testing Level and Type**
    - Unit test / Function test
- **Scenarios**
    1. If an image or object that is not an SVG file is selected and the button is pressed, a warning alert appears saying 'Only SVG files can be converted to font format. Please upload an SVG file'.
    2. If a duplicate SVG file name is selected and the button is pressed, a warning alert appears saying 'Duplicate file name detected'.
    3. If mandatory input values are not entered and the button is pressed, focus is placed on the unentered mandatory input items, and the border color is shown in red.
    
- **Environment and Tools**
    - Jest
- **Responsibility**
    - Donguk Kim

### `IconDrag`
- **Testing Level and Type**
    - Unit test / Function test
- **Scenarios**
    - Dragged SVG files are reflected in the created plugin.
    - The number of selected SVG files is displayed on the generate button.
- **Environment and Tools**
    - Jest
- **Responsibility**
    - Seungho Yoon

### `FontGeneration`
- **Testing Level and Type**
    - Unit test / Function test
- **Scenarios**
    - Convert dragged SVG files to .ttf and generate a file with the entered font name.
    - Convert .ttf files to .woff and generate a file with the entered font name.
    - Convert .ttf files to .otf and generate a file with the entered font name.
    - Generate a CSS file containing font information and generate a file with the entered font name.
    - Generate a demo markup page for the converted fonts.
    - If the Vue option is selected, generate a Vue template.
    - If the React option is selected, generate a React template.
    - Create a folder and move all generated files into the folder.
    - Compress all files into a .zip file with the entered font name.
- **Environment and Tools**
    - Jest
- **Responsibility**
    - Seungho Yoon

### `VersionPage`

- **Testing Level and Type**
    - Function test
- **Scenarios**
    - Generate a page with the entered version name.
    - Copy the converted SVGs into the page so that they are displayed.

- **Environment and Tools**
    - Jest
- **Responsibility**
    - Jina Kim
```

***

## 🗓 240511
- [x] Write about

- [x] Set license

- [ ] Release notes

- [x] Write README

- [x] Versioning

* Filtering of draggable nodes needs modification

* CSS adjustments

* Limit on number of items

* Enhance test codes

* Visual regression testing?

***

## 🗓 240513
1. Create presentation materials
* Select topic → Summarize content from team notes (@Donguk Kim)

* Explain features → Use diagrams for presentation and speak well (@Seungho Yoon)

* Capture UI screenshots (@Jina Kim)

* Demo video (@Jina Kim)

* Write about technical challenges and troubleshooting (@Donguk Kim, @Seungho Yoon)
* ****worker, Window.postMessage

2. GIT WIKI
* Introduce service (@Donguk Kim)

* Culture/conventions/branch strategy (@Donguk Kim)

* Figma link (@Donguk Kim)

* Team member links (@Donguk Kim)

* Compile and write meeting notes (@Donguk Kim)

* Additional content?..

3. Modify ReadMe (Intermediate save complete)