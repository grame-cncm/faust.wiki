### Synchronising web tools

- rebase `wasm2-june23-rebase` branch on `master-dev`
- recompile `wasm2-june23-rebase` branch in WebAssembly with `make wasm`
- manually copy the generated `libfaust-wasm.wasm`, `libfaust-wasm.js` and `libfaust-wasm.data` files form `build/lib/` folder in [faustwasm](https://github.com/grame-cncm/faustwasm/tree/master/libfaust-wasm) project
- update, build `faustwasm` and publish it on NPM (with `npm publish`)
- update [Faust Editor](https://github.com/grame-cncm/fausteditor) and deploy it (done with a GitHub action when pushing)
- update [FaustPlayground](https://github.com/grame-cncm/faustplayground) and deploy (done with a GitHub action when pushing)
- update [Faust Web IDE](https://github.com/grame-cncm/faustide) and deploy (done with a GitHub action when pushing)
- update [faust-web-component](https://github.com/grame-cncm/faust-web-component) and publish it on NPM (with `npm publish`) and examples [here](https://codepen.io/St-phane-Letz/pen/YzdZZoK) and [here](https://codepen.io/St-phane-Letz/pen/LYMWybP).