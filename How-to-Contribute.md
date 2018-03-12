## Contributing to Jane

There are many ways to contribute to the Jane theme: submitting pull requests, reporting issues, support language translations, and creating suggestions.


## Build and Run

If you want to understand how Jane works, you'll want to get the source, build it, and run locally.

### Getting the sources

```bash
git clone https://github.com/xianmin/hugo-theme-jane.git
```

### Prerequisites

- Hugo >= 0.31.1
- Git
- Node.JS, >= 8.9.1
- Npm >= 5.5.1

Finally, install all dependencies using `npm` :
```bash
cd hugo-theme-jane
npm install
```

### Watch example Site

- run `npm run dev`
- open http://localhost:1313/hugo-theme-jane/ 

**Tip!** `npm run dev` will run `webpack --watch` and `hugo server` together.

**Tip!** You don't need to stop and restart the `npm run dev` command after each change. The browser should be LiveReload. If the browser doesn't show your change, you can use keyboard shortcut `CTRL+SHIFT+R` to force reload.
