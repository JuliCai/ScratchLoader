# ScratchLoader
Zip Uploader for scratch
more to come, but for now, simply paste this js into the console while in the editor of a project where you can't save:
```
// ==UserScript==
// @name         Scratch lossless ZIP saves
// @namespace    solas-tools
// @version      1.0.0
// @description  Compress large project PUTs without changing JSON or assets.
// @match        https://scratch.mit.edu/projects/*
// @run-at       document-start
// @grant        none
// @sandbox      raw
// @noframes
// ==/UserScript==

(() => {
  'use strict';
  if (window.scratchZipUploads) return;
  const threshold = 4 * 1024 * 1024;
  const proto = XMLHttpRequest.prototype;
  const original = {open: proto.open, send: proto.send, header: proto.setRequestHeader};
  const requests = new WeakMap();
  const history = [];
  function eligible(context) {
    if (!context || context.method !== 'PUT' || context.async === false) return false;
    const url = new URL(context.url, location.href);
    return url.origin === 'https://projects.scratch.mit.edu' && /^\/\d+$/.test(url.pathname);
  }
  async function makeZip(bytes) {
    const packed = new Uint8Array(await new Response(new Blob([bytes]).stream()
      .pipeThrough(new CompressionStream('deflate-raw'))).arrayBuffer());
    let crc = 0xffffffff;
    for (const byte of bytes) {
      crc ^= byte;
      for (let i = 0; i < 8; i++) crc = (crc >>> 1) ^ ((crc & 1) ? 0xedb88320 : 0);
    }
    crc = (crc ^ 0xffffffff) >>> 0;
    const name = new TextEncoder().encode('project.json');
    const data = new Uint8Array(packed.length + 122);
    const view = new DataView(data.buffer);
    const u16 = (p, n) => view.setUint16(p, n, true);
    const u32 = (p, n) => view.setUint32(p, n, true);
    u32(0, 0x04034b50); u16(4, 20); u16(8, 8); u16(12, 33);
    u32(14, crc); u32(18, packed.length); u32(22, bytes.length); u16(26, 12);
    data.set(name, 30); data.set(packed, 42);
    const c = 42 + packed.length;
    u32(c, 0x02014b50); u16(c + 4, 20); u16(c + 6, 20); u16(c + 10, 8); u16(c + 14, 33);
    u32(c + 16, crc); u32(c + 20, packed.length); u32(c + 24, bytes.length); u16(c + 28, 12);
    data.set(name, c + 46);
    const e = c + 58;
    u32(e, 0x06054b50); u16(e + 8, 1); u16(e + 10, 1); u32(e + 12, 58); u32(e + 16, c);
    return data;
  }
  proto.open = function(method, url, async, ...rest) {
    requests.set(this, {method: String(method).toUpperCase(), url, async, contentTypes: []});
    return original.open.call(this, method, url, async === undefined ? true : async, ...rest);
  };
  proto.setRequestHeader = function(name, value) {
    const context = requests.get(this);
    if (eligible(context) && name.toLowerCase() === 'content-type') {
      context.contentTypes.push([name, value]);
      return;
    }
    return original.header.call(this, name, value);
  };
  proto.send = function(body) {
    const context = requests.get(this);
    if (!eligible(context)) return original.send.call(this, body);
    const raw = () => {
      for (const [name, value] of context.contentTypes) original.header.call(this, name, value);
      return original.send.call(this, body);
    };
    // The current editor sends JSON strings. Leave other protocols untouched.
    if (typeof body !== 'string') return raw();
    const bytes = new TextEncoder().encode(body);
    if (bytes.length < threshold) return raw();
    let cancelled = false;
    const cancel = () => { cancelled = true; };
    this.addEventListener('abort', cancel, {once: true});
    makeZip(bytes).then(zip => {
      this.removeEventListener('abort', cancel);
      if (cancelled || this.readyState !== 1) return;
      const entry = {jsonBytes: bytes.length, zipBytes: zip.length, status: null};
      history.push(entry);
      if (history.length > 20) history.shift();
      this.addEventListener('loadend', () => { entry.status = this.status; }, {once: true});
      original.header.call(this, 'Content-Type', 'application/zip');
      original.send.call(this, zip);
    }, error => {
      this.removeEventListener('abort', cancel);
      console.error('[Scratch ZIP saves] Compression failed; using the original save.', String(error));
      if (!cancelled && this.readyState === 1) raw();
    });
  };
  window.scratchZipUploads = {history};
})();

```
then try to save again.
Sorry that it's lwk sketchy
