签名引擎自托管文件（勿改相对目录结构）
- dist/ + binary/zsign-wasm.min.js：zsign-wasm@0.0.4（MIT，见 LICENSE-zsign-wasm），runtime.js 以相对路径引用 ../binary/zsign-wasm.min.js
- jszip.js：JSZip 3.10.1 ESM 构建（MIT/GPLv3 双授权，见 LICENSE-jszip）
独立文件便于浏览器缓存：引擎不变时二次打开不重复下载，页面更新也不必重下 3.5MB。
