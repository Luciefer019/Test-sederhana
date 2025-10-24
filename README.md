# Test-sederhana
mkdir -p test cat > test/test-hello.js &lt;&lt;'JS' const assert = require('assert'); const { hello } = require('../src/app'); assert.strictEqual(hello(), "Hello, World!"); console.log("test passed"); JS git add test/test-hello.js git commit --author="Lucifer019 &lt;luciefer019+github@users.noreply.github.com>" -m "test: tambah test sederhana untuk hello()"
