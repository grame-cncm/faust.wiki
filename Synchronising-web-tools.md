### Synchronising web tools

- recompile `master-dev` branch
- manually copy the generated `libfaust-wasm.wasm`, `libfaust-wasm.js` and `libfaust-wasm.data` files from `build/lib/` folder in [faustwasm](https://github.com/grame-cncm/faustwasm/tree/master/libfaust-wasm) project
- update, build `faustwasm` and publish it on NPM (with `npm publish`)
- update [Faust Editor](https://github.com/grame-cncm/fausteditor) and deploy (done with a GitHub action when pushing)
- update [FaustPlayground](https://github.com/grame-cncm/faustplayground) and deploy (done with a GitHub action when pushing)
- update [Faust Web IDE](https://github.com/grame-cncm/faustide) and deploy (done with a GitHub action when pushing)
- update [faust-web-component](https://github.com/grame-cncm/faust-web-component) and publish it on NPM (with `npm publish`) and update examples [here](https://codepen.io/St-phane-Letz/pen/YzdZZoK) and [here](https://codepen.io/St-phane-Letz/pen/LYMWybP).
- update [faustdoc](https://github.com/grame-cncm/faustdoc) with the new faust-web-component, updating the CDN link.