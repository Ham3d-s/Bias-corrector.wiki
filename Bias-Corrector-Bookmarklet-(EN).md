# Bias Corrector Bookmarklet Wiki

## Overview
The **Bias Corrector Bookmarklet** is a JavaScript tool designed to extract text from web articles, simplify it, and provide a structured method for identifying bias in the original content. The bookmarklet automatically copies extracted text, along with a pre-configured preamble and optional image descriptions, to your clipboard for further analysis. In case of errors, it generates a user-friendly error message along with the bookmarklet's code.

## Table of Contents
1. [Project Structure](#project-structure)
2. [How the Bookmarklet Works](#how-the-bookmarklet-works)
3. [Setup and Usage](#setup-and-usage)
4. [Development Roadmap](#development-roadmap)
5. [Contributing](#contributing)
6. [License](#license)

---

## Project Structure

The repository contains three primary files:
- **Bookmarklet.js**: The JavaScript code for the bookmarklet. 
- **LICENSE.txt**: The project's license (MIT).
- **README.md**: Documentation describing the bookmarklet's functionality, setup instructions, and contribution guidelines.

### Files and Directories:
- **/Bookmarklet.js**: Contains the JavaScript code responsible for extracting article text, copying it to the clipboard, and handling errors.
- **/LICENSE.txt**: The MIT License file detailing legal permissions for using and modifying the bookmarklet.
- **/README.md**: Detailed documentation covering the bookmarklet's purpose, functionality, and future development plans.

---

## How the Bookmarklet Works

The Bias Corrector Bookmarklet performs the following steps:

1. **Text Extraction**: It scans the webpage for common HTML elements used to hold article content (e.g., `<article>`, `.post`, `.entry`). When a match is found, it extracts the text from these elements.
   
2. **Formatting**: It inserts a newline after heading tags (H1-H6), paragraphs, list items, and div elements for improved readability. Image alt text is also extracted to ensure accessibility.

3. **Preamble Addition**: A pre-configured preamble is prefixed to the extracted text. This preamble contains instructions for improving the article in three key areas:
   - **Clarity**: Simplify and clarify complex language.
   - **Neutrality**: Remove biases and present balanced viewpoints.
   - **Truth-Focus**: Fact-check the article's claims for accuracy.

4. **Copy to Clipboard**: Once the text and preamble are ready, they are copied to the user's clipboard.

5. **Error Handling**: In case of failure (e.g., no content found), the bookmarklet copies an error message and its own source code to the clipboard for debugging purposes.

---

## Setup and Usage

### Adding the Bookmarklet to Your Browser
1. **Step 1**: Open your web browser (Chrome, Firefox, or Safari).
2. **Step 2**: Right-click the bookmarks bar and select "Add Page" (Chrome) or "New Bookmark" (Firefox).
3. **Step 3**: In the "URL" field, paste the entire JavaScript code found in the `Bookmarklet.js` file.
4. **Step 4**: Save the bookmarklet.

### Using the Bookmarklet on a Webpage
1. Navigate to a webpage with an article you'd like to analyze.
2. Click the bookmarklet in your browser’s bookmarks bar.
3. The extracted text and preamble will be copied to your clipboard.
4. Paste the clipboard contents into a text editor for analysis.

---

## Development Roadmap

Future improvements to the Bias Corrector Bookmarklet include:

- **Enhanced Error Messages**: Include more detailed error reports and page-specific data (e.g., URL) in case of failures.
- **Additional Content Selectors**: Expand the range of HTML elements the bookmarklet can target to ensure compatibility with a wider range of websites.
- **Improved Text Formatting**: Optimize text extraction for complex layouts (e.g., nested elements) and image caption handling.
- **User-Configurable Preamble**: Allow users to customize the preamble without modifying the underlying code.
- **Cross-Browser Support**: Ensure full compatibility with all major browsers.

---

## Contributing

Contributions to this project are welcome! Here’s how you can help:

- **Bug Reports**: If you encounter any issues, open an issue with details such as error messages and the webpage URL where the issue occurred.
- **Feature Suggestions**: If you have ideas for improving the bookmarklet, feel free to suggest them by opening an issue.
- **Code Contributions**: If you've made improvements to the code, open a pull request with a detailed explanation of your changes.

---

## License

The Bias Corrector Bookmarklet is open-source and available under the MIT License. This allows users to freely use, modify, and distribute the bookmarklet. For full license terms, refer to the [LICENSE.txt](LICENSE.txt) file in the repository. 

Key points:
- **Freedom**: Use, modify, and distribute the bookmarklet for personal or commercial purposes.
- **Inclusion of License**: Any distributed versions of the bookmarklet must include the original MIT License.
- **Liability**: The software is provided "as-is," and the authors are not liable for any damages resulting from its use. 

For full license details, see the LICENSE.txt file.

---