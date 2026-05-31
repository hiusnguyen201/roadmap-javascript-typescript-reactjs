# 📘 Roadmap JavaScript, TypeScript & ReactJS — 2026

> Tài liệu hệ thống hóa kiến thức từ **Fresher → Senior** cho JavaScript, TypeScript và ReactJS.
> Bao gồm: định nghĩa, ví dụ code chạy được, link tài liệu chính thức, câu hỏi phỏng vấn theo cấp độ.

**Ký hiệu cấp độ:** 🟢 Fresher | 🔵 Junior | 🟡 Mid-level | 🔴 Senior

---

## 📑 Mục lục

- [Phần A — JavaScript](#phần-a--javascript)
  - [A1. Tổng quan Roadmap JS](#a1-tổng-quan-roadmap-js)
  - [A2. Thẻ Khái niệm JS](#a2-thẻ-khái-niệm-js)
- [Phần B — TypeScript](#phần-b--typescript)
  - [B1. Tổng quan Roadmap TS](#b1-tổng-quan-roadmap-ts)
  - [B2. Thẻ Khái niệm TS](#b2-thẻ-khái-niệm-ts)
- [Phần C — ReactJS](#phần-c--reactjs)
  - [C1. Tổng quan Roadmap React](#c1-tổng-quan-roadmap-react)
  - [C2. Thẻ Khái niệm React](#c2-thẻ-khái-niệm-react)
- [Phần D — Bảng tổng hợp Phỏng vấn](#phần-d--bảng-tổng-hợp-phỏng-vấn)
- [Phần E — Tài nguyên tham khảo](#phần-e--tài-nguyên-tham-khảo)

---

# Phần A — JavaScript

## A1. Tổng quan Roadmap JS

```
📘 JavaScript Roadmap 2026
├── 🟢 Cơ bản (Fresher)
│   ├── Variables & Data Types (var, let, const)
│   ├── Operators & Expressions
│   ├── Control Flow (if/else, switch, loops)
│   ├── Functions (declaration, expression, arrow)
│   ├── Arrays & Array Methods cơ bản
│   ├── Objects cơ bản
│   └── String Methods
├── 🔵 Trung cấp (Junior)
│   ├── Scope & Hoisting
│   ├── Closures
│   ├── this keyword & Context
│   ├── Prototypes & Prototype Chain
│   ├── ES6+ Features (destructuring, spread, rest, template literals)
│   ├── DOM Manipulation & Events
│   ├── Error Handling (try/catch)
│   └── Modules (import/export)
├── 🟡 Nâng cao (Mid)
│   ├── Asynchronous JS (Callbacks, Promises, Async/Await)
│   ├── Event Loop & Call Stack
│   ├── Higher-Order Functions & Functional Programming
│   ├── Design Patterns (Module, Observer, Factory)
│   ├── Regular Expressions
│   ├── Web APIs (Fetch, Storage, Intersection Observer)
│   ├── Generators & Iterators
│   └── WeakMap, WeakSet, Symbol
└── 🔴 Chuyên sâu (Senior)
    ├── Memory Management & Garbage Collection
    ├── Performance Optimization
    ├── V8 Engine Internals
    ├── Web Workers & Service Workers
    ├── Proxy & Reflect
    ├── Security (XSS, CSRF, CSP)
    └── Meta-programming
```

## A2. Thẻ Khái niệm JS

---

<details>
<summary>🟢 <strong>Variables & Data Types</strong></summary>

### Định nghĩa
JavaScript có 3 cách khai báo biến: `var` (function-scoped, có hoisting), `let` (block-scoped, có hoisting nhưng TDZ), `const` (block-scoped, không gán lại). Các kiểu dữ liệu gồm: Primitive (`string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`) và Reference (`object`, `array`, `function`).

### Ví dụ Code
```javascript
// Khai báo biến
let ten = "Nguyễn Văn A";      // string - có thể gán lại
const tuoi = 25;                // number - không thể gán lại
var daDangKy = true;            // boolean - function-scoped (tránh dùng)

// Kiểu dữ liệu primitive
let soLuong = 100;              // number
let giaTri = 99.99;             // number (JS không phân biệt int/float)
let tenSP = "iPhone 16";        // string
let conHang = true;             // boolean
let diaChi = null;              // null - giá trị rỗng có chủ đích
let soDienThoai;                // undefined - chưa gán giá trị
let id = Symbol("id");          // symbol - giá trị duy nhất
let soLon = 9007199254740991n;  // bigint - số nguyên lớn

// Kiểu dữ liệu reference
let mang = [1, 2, 3];                          // array
let doi_tuong = { ten: "A", tuoi: 25 };        // object
let hamTinh = (a, b) => a + b;                 // function

// Kiểm tra kiểu dữ liệu
console.log(typeof ten);        // "string"
console.log(typeof tuoi);       // "number"
console.log(typeof mang);       // "object" (array là object trong JS)
console.log(Array.isArray(mang)); // true (cách kiểm tra array đúng)
```

### Tài liệu tham khảo
- [MDN — JavaScript data types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
- [MDN — let, const, var](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟢 Fresher | `let`, `const`, `var` khác nhau thế nào? |
| 🟢 Fresher | Kể tên các kiểu dữ liệu primitive trong JS? |
| 🔵 Junior | Tại sao `typeof null` trả về `"object"`? |
| 🔵 Junior | `Symbol` dùng để làm gì? Cho ví dụ thực tế? |

</details>

---

<details>
<summary>🟢 <strong>Operators & Expressions</strong></summary>

### Định nghĩa
Operators (toán tử) cho phép thực hiện các phép tính, so sánh, logic trên các giá trị. JS có: Arithmetic (`+`, `-`, `*`, `/`, `%`, `**`), Comparison (`==`, `===`, `!=`, `!==`, `>`, `<`), Logical (`&&`, `||`, `!`, `??`), Assignment (`=`, `+=`, `-=`) và các toán tử đặc biệt.

### Ví dụ Code
```javascript
// So sánh == vs === (loose vs strict equality)
console.log(5 == "5");    // true — chỉ so sánh giá trị, tự ép kiểu
console.log(5 === "5");   // false — so sánh cả giá trị VÀ kiểu dữ liệu

// Nullish Coalescing (??) — chỉ fallback khi null/undefined
let ten = null;
console.log(ten ?? "Ẩn danh");     // "Ẩn danh"
console.log(0 ?? "Ẩn danh");      // 0 (0 không phải null/undefined)
console.log(0 || "Ẩn danh");      // "Ẩn danh" (|| coi 0 là falsy)

// Optional Chaining (?.) — truy cập an toàn vào property
let user = { profile: { name: "Lan" } };
console.log(user.profile?.name);      // "Lan"
console.log(user.address?.street);    // undefined (không lỗi)

// Ternary operator
let diem = 75;
let ketQua = diem >= 50 ? "Đậu" : "Rớt";
console.log(ketQua); // "Đậu"

// Logical Assignment (ES2021)
let a = null;
a ??= "Giá trị mặc định";  // gán nếu a là null/undefined
console.log(a); // "Giá trị mặc định"
```

### Tài liệu tham khảo
- [MDN — Expressions and operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators)
- [MDN — Nullish coalescing](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟢 Fresher | `==` và `===` khác nhau thế nào? |
| 🔵 Junior | `??` khác `\|\|` ở điểm nào? Khi nào dùng cái nào? |
| 🔵 Junior | Optional chaining `?.` hoạt động ra sao? |

</details>

---

<details>
<summary>🟢 <strong>Control Flow</strong></summary>

### Định nghĩa
Control Flow điều khiển thứ tự thực thi code: rẽ nhánh (`if/else`, `switch`) và vòng lặp (`for`, `while`, `do...while`, `for...of`, `for...in`). ES6+ bổ sung các phương thức lặp mảng (`forEach`, `map`, `filter`, `reduce`).

### Ví dụ Code
```javascript
// for...of — lặp qua giá trị (dùng cho array, string, iterable)
const fruits = ["Táo", "Cam", "Xoài"];
for (const fruit of fruits) {
  console.log(fruit); // "Táo", "Cam", "Xoài"
}

// for...in — lặp qua key (dùng cho object)
const user = { ten: "Lan", tuoi: 22, thanhPho: "HCM" };
for (const key in user) {
  console.log(`${key}: ${user[key]}`);
}

// switch với nhiều case
const ngay = "T2";
switch (ngay) {
  case "T2":
  case "T3":
  case "T4":
  case "T5":
  case "T6":
    console.log("Ngày làm việc");
    break;
  case "T7":
  case "CN":
    console.log("Cuối tuần");
    break;
  default:
    console.log("Không hợp lệ");
}

// Kết hợp break/continue trong vòng lặp
for (let i = 0; i < 10; i++) {
  if (i === 3) continue; // bỏ qua số 3
  if (i === 7) break;    // dừng khi tới 7
  console.log(i);        // 0, 1, 2, 4, 5, 6
}
```

### Tài liệu tham khảo
- [MDN — Loops and iteration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟢 Fresher | `for...in` và `for...of` khác nhau thế nào? |
| 🟢 Fresher | `break` và `continue` dùng khi nào? |

</details>

---

<details>
<summary>🟢 <strong>Functions</strong></summary>

### Định nghĩa
Function là khối code có thể tái sử dụng. JS có 3 dạng chính: Function Declaration (được hoisted), Function Expression (không hoisted), Arrow Function (cú pháp ngắn, không có `this` riêng). Hàm là first-class citizen — có thể gán cho biến, truyền làm tham số, trả về từ hàm khác.

### Ví dụ Code
```javascript
// Function Declaration — được hoisted (gọi trước khi khai báo được)
console.log(cong(2, 3)); // 5
function cong(a, b) {
  return a + b;
}

// Function Expression — KHÔNG hoisted
// console.log(tru(5, 2)); // ❌ ReferenceError
const tru = function(a, b) {
  return a - b;
};

// Arrow Function — cú pháp ngắn gọn
const nhan = (a, b) => a * b;
const chao = ten => `Xin chào ${ten}!`;    // 1 param, bỏ ()
const layNgay = () => new Date();           // 0 param, cần ()

// Default parameters
function taoUser(ten, role = "viewer", active = true) {
  return { ten, role, active };
}
console.log(taoUser("Lan"));
// { ten: "Lan", role: "viewer", active: true }

// Rest parameters — gom các tham số còn lại thành array
function tongTatCa(...soHang) {
  return soHang.reduce((tong, so) => tong + so, 0);
}
console.log(tongTatCa(1, 2, 3, 4, 5)); // 15

// Immediately Invoked Function Expression (IIFE)
(function() {
  const biMatNoi = "Không truy cập được từ bên ngoài";
  console.log(biMatNoi);
})();
```

### Tài liệu tham khảo
- [MDN — Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
- [MDN — Arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟢 Fresher | Arrow function khác function thường ở điểm nào? |
| 🔵 Junior | "First-class function" nghĩa là gì? |
| 🔵 Junior | IIFE là gì? Dùng khi nào? |

</details>

---

<details>
<summary>🟢 <strong>Arrays & Array Methods</strong></summary>

### Định nghĩa
Array là cấu trúc dữ liệu dạng danh sách, có thứ tự, cho phép lưu nhiều giá trị. JS cung cấp hệ thống method phong phú: biến đổi (`map`, `filter`, `reduce`), kiểm tra (`some`, `every`, `includes`), tìm kiếm (`find`, `findIndex`), sắp xếp (`sort`), và phẳng hóa (`flat`, `flatMap`).

### Ví dụ Code
```javascript
const sanPham = [
  { ten: "Áo", gia: 200000, tonKho: 5 },
  { ten: "Quần", gia: 350000, tonKho: 0 },
  { ten: "Giày", gia: 800000, tonKho: 3 },
  { ten: "Mũ", gia: 120000, tonKho: 10 },
];

// filter — lọc sản phẩm còn hàng
const conHang = sanPham.filter(sp => sp.tonKho > 0);
console.log(conHang.length); // 3

// map — lấy danh sách tên
const danhSachTen = sanPham.map(sp => sp.ten);
console.log(danhSachTen); // ["Áo", "Quần", "Giày", "Mũ"]

// reduce — tính tổng giá trị tồn kho
const tongGiaTri = sanPham.reduce((tong, sp) => {
  return tong + sp.gia * sp.tonKho;
}, 0);
console.log(tongGiaTri); // 200000*5 + 0 + 800000*3 + 120000*10 = 4_600_000

// find — tìm sản phẩm đầu tiên giá > 300k
const spDat = sanPham.find(sp => sp.gia > 300000);
console.log(spDat.ten); // "Quần"

// some / every — kiểm tra điều kiện
console.log(sanPham.some(sp => sp.tonKho === 0));  // true (có SP hết hàng)
console.log(sanPham.every(sp => sp.gia > 100000)); // true (tất cả > 100k)

// Chaining — kết hợp nhiều method
const ketQua = sanPham
  .filter(sp => sp.tonKho > 0)
  .map(sp => ({ ...sp, gia: sp.gia * 0.9 }))  // giảm giá 10%
  .sort((a, b) => a.gia - b.gia);              // sắp xếp giá tăng dần
console.log(ketQua);

// flat & flatMap (ES2019)
const mangLongNhau = [[1, 2], [3, [4, 5]]];
console.log(mangLongNhau.flat(2)); // [1, 2, 3, 4, 5]
```

### Tài liệu tham khảo
- [MDN — Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟢 Fresher | `map`, `filter`, `reduce` khác nhau thế nào? |
| 🔵 Junior | `find` và `filter` khác gì? Khi nào dùng cái nào? |
| 🟡 Mid | Giải thích cách hoạt động của `reduce`. Viết hàm `groupBy` dùng `reduce`. |

</details>

---

<details>
<summary>🔵 <strong>Scope & Hoisting</strong></summary>

### Định nghĩa
**Scope** là phạm vi truy cập biến: Global Scope, Function Scope, Block Scope. **Hoisting** là cơ chế JS "đưa" khai báo lên đầu scope trước khi chạy code. `var` được hoisted với giá trị `undefined`, `let/const` được hoisted nhưng nằm trong Temporal Dead Zone (TDZ) — truy cập trước khai báo sẽ lỗi.

### Ví dụ Code
```javascript
// Hoisting với var
console.log(x); // undefined (hoisted, giá trị chưa gán)
var x = 10;

// Hoisting với let — Temporal Dead Zone
// console.log(y); // ❌ ReferenceError: Cannot access 'y' before initialization
let y = 20;

// Block Scope vs Function Scope
function testScope() {
  if (true) {
    var a = 1;   // function-scoped — truy cập được ngoài if
    let b = 2;   // block-scoped — chỉ trong {}
    const c = 3; // block-scoped — chỉ trong {}
  }
  console.log(a); // 1
  // console.log(b); // ❌ ReferenceError
  // console.log(c); // ❌ ReferenceError
}
testScope();

// Hoisting function declaration vs expression
sayHi();  // ✅ "Hi!" — function declaration được hoisted hoàn toàn
// sayBye(); // ❌ TypeError — function expression chỉ hoisted biến, không hoisted giá trị
function sayHi() { console.log("Hi!"); }
var sayBye = function() { console.log("Bye!"); };

// Lexical Scope — hàm con truy cập biến hàm cha
function outer() {
  const message = "Tôi từ outer";
  function inner() {
    console.log(message); // ✅ truy cập được nhờ lexical scope
  }
  inner();
}
outer();
```

### Tài liệu tham khảo
- [MDN — Hoisting](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)
- [MDN — Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Giải thích sự khác biệt giữa function scope và block scope? |
| 🔵 Junior | Temporal Dead Zone (TDZ) là gì? |
| 🟡 Mid | Lexical scope là gì? Tại sao JS dùng lexical scope thay vì dynamic scope? |

</details>

---

<details>
<summary>🔵 <strong>Closures</strong></summary>

### Định nghĩa
Closure là khi một hàm "nhớ" và truy cập được biến từ scope bên ngoài nơi nó được khai báo, ngay cả khi hàm cha đã thực thi xong. Closure cho phép tạo private state, factory functions, và là nền tảng của nhiều design pattern trong JS.

### Ví dụ Code
```javascript
// Closure cơ bản — hàm nhớ biến từ scope cha
function taoBodem() {
  let dem = 0; // biến private, không truy cập từ bên ngoài
  return {
    tang: () => ++dem,
    giam: () => --dem,
    layGiaTri: () => dem,
  };
}

const bodem = taoBodem();
console.log(bodem.tang());      // 1
console.log(bodem.tang());      // 2
console.log(bodem.giam());      // 1
console.log(bodem.layGiaTri()); // 1
// console.log(dem); // ❌ ReferenceError — dem là private

// Closure thực tế: Rate limiter
function taoRateLimiter(maxLan, thoiGianMs) {
  let danhSachGoiLan = [];
  return function(...args) {
    const hienTai = Date.now();
    danhSachGoiLan = danhSachGoiLan.filter(t => hienTai - t < thoiGianMs);
    if (danhSachGoiLan.length >= maxLan) {
      console.log("Quá giới hạn! Thử lại sau.");
      return null;
    }
    danhSachGoiLan.push(hienTai);
    console.log(`Lần gọi thứ ${danhSachGoiLan.length}`);
    return true;
  };
}

const limiter = taoRateLimiter(3, 10000); // tối đa 3 lần / 10 giây

// Lỗi kinh điển: closure trong vòng lặp
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 100); // 3, 3, 3 (cùng reference)
}
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let:", j), 100); // 0, 1, 2 (block-scoped)
}
```

### Tài liệu tham khảo
- [MDN — Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Closure là gì? Cho ví dụ thực tế? |
| 🟡 Mid | Giải thích output của `for (var i=0; i<3; i++) { setTimeout(()=>console.log(i), 0) }` |
| 🟡 Mid | Làm sao tạo biến private trong JS bằng closure? |
| 🔴 Senior | Closure ảnh hưởng thế nào đến garbage collection và memory leak? |

</details>

---

<details>
<summary>🔵 <strong>this keyword & Context</strong></summary>

### Định nghĩa
`this` tham chiếu đến object đang thực thi hàm. Giá trị của `this` phụ thuộc vào **cách hàm được gọi**, không phải nơi hàm được khai báo. Có thể thay đổi `this` bằng `call`, `apply`, `bind`. Arrow function không có `this` riêng — kế thừa `this` từ scope cha.

### Ví dụ Code
```javascript
// this trong object method
const user = {
  ten: "Lan",
  chao() {
    console.log(`Xin chào, tôi là ${this.ten}`);
  },
};
user.chao(); // "Xin chào, tôi là Lan"

// Mất this khi tách method ra
const chaoRef = user.chao;
// chaoRef(); // ❌ this.ten = undefined (this = global/undefined strict)

// Sửa bằng bind
const chaoBound = user.chao.bind(user);
chaoBound(); // ✅ "Xin chào, tôi là Lan"

// call vs apply vs bind
function gioiThieu(chucVu, congTy) {
  console.log(`${this.ten} - ${chucVu} tại ${congTy}`);
}
const nhanVien = { ten: "Minh" };
gioiThieu.call(nhanVien, "Dev", "FPT");      // truyền từng arg
gioiThieu.apply(nhanVien, ["Dev", "FPT"]);   // truyền array
const boundFn = gioiThieu.bind(nhanVien, "Dev", "FPT");
boundFn(); // gọi sau

// Arrow function — KHÔNG có this riêng
const team = {
  ten: "Team Alpha",
  thanhVien: ["A", "B", "C"],
  lietKe() {
    // Arrow function kế thừa this từ lietKe()
    this.thanhVien.forEach(tv => {
      console.log(`${tv} thuộc ${this.ten}`); // ✅ this = team
    });
  },
};
team.lietKe();
```

### Tài liệu tham khảo
- [MDN — this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
- [MDN — Function.prototype.bind](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | `this` trong arrow function khác function thường thế nào? |
| 🔵 Junior | Phân biệt `call`, `apply`, `bind`? |
| 🟡 Mid | Viết polyfill cho `Function.prototype.bind`? |

</details>

---

<details>
<summary>🔵 <strong>ES6+ Features</strong></summary>

### Định nghĩa
ES6 (2015) và các phiên bản sau mang đến cú pháp hiện đại: Destructuring, Spread/Rest, Template Literals, Default Parameters, Enhanced Object Literals, `for...of`, `Map`/`Set`, và nhiều hơn nữa. Đây là nền tảng bắt buộc cho React và các framework hiện đại.

### Ví dụ Code
```javascript
// Destructuring — object
const { ten, tuoi, diaChi: { thanhPho } = {} } = {
  ten: "Lan", tuoi: 25, diaChi: { thanhPho: "HCM" }
};
console.log(ten, thanhPho); // "Lan" "HCM"

// Destructuring — array (đổi giá trị 2 biến không cần temp)
let a = 1, b = 2;
[a, b] = [b, a];
console.log(a, b); // 2, 1

// Spread — sao chép và merge
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5]; // [1, 2, 3, 4, 5]
const obj1 = { x: 1, y: 2 };
const obj2 = { ...obj1, z: 3, y: 99 }; // { x: 1, y: 99, z: 3 } — y bị ghi đè

// Template Literals — chuỗi nội suy và multi-line
const html = `
  <div class="card">
    <h2>${ten}</h2>
    <p>Tuổi: ${tuoi}</p>
    <p>Năm sinh: ${2026 - tuoi}</p>
  </div>
`;

// Map & Set
const cache = new Map();
cache.set("user:1", { ten: "Lan" });
cache.set("user:2", { ten: "Minh" });
console.log(cache.get("user:1")); // { ten: "Lan" }
console.log(cache.size);          // 2

const uniqueTags = new Set(["js", "react", "js", "node"]);
console.log([...uniqueTags]); // ["js", "react", "node"] — tự loại trùng

// Optional chaining + Nullish coalescing (ES2020)
const config = { db: { host: "localhost" } };
const port = config.db?.port ?? 3306;
console.log(port); // 3306
```

### Tài liệu tham khảo
- [MDN — Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [MDN — Spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Destructuring là gì? Cho ví dụ với object lồng nhau? |
| 🔵 Junior | `Map` khác `Object` ở điểm nào? Khi nào nên dùng `Map`? |
| 🟡 Mid | Spread operator tạo shallow copy hay deep copy? Giải thích? |

</details>

---

<details>
<summary>🔵 <strong>DOM Manipulation & Events</strong></summary>

### Định nghĩa
DOM (Document Object Model) là biểu diễn dạng cây của HTML. JS thao tác DOM để thêm/sửa/xóa phần tử, thay đổi style, xử lý sự kiện. Event propagation gồm 3 pha: Capture → Target → Bubble. Hiểu Event Delegation giúp tối ưu hiệu năng.

### Ví dụ Code
```javascript
// Chọn phần tử
const btn = document.querySelector("#submitBtn");
const items = document.querySelectorAll(".item");

// Tạo và thêm phần tử
const div = document.createElement("div");
div.textContent = "Phần tử mới";
div.classList.add("card", "active");
div.setAttribute("data-id", "123");
document.body.appendChild(div);

// Event Listener với options
btn.addEventListener("click", function(e) {
  e.preventDefault();
  console.log("Button clicked!", e.target);
}, { once: true }); // chỉ chạy 1 lần rồi tự remove

// Event Delegation — 1 listener cho nhiều phần tử con
document.querySelector("#todoList").addEventListener("click", (e) => {
  // Dù click vào bất kỳ <li> nào, chỉ cần 1 listener ở parent
  if (e.target.matches("li")) {
    e.target.classList.toggle("completed");
    console.log("Toggled:", e.target.textContent);
  }
});

// MutationObserver — theo dõi thay đổi DOM
const observer = new MutationObserver((mutations) => {
  mutations.forEach(m => console.log("DOM changed:", m.type));
});
observer.observe(document.body, { childList: true, subtree: true });
```

### Tài liệu tham khảo
- [MDN — DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
- [MDN — EventTarget.addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Event Bubbling và Event Capturing khác nhau thế nào? |
| 🔵 Junior | Event Delegation là gì? Tại sao nên dùng? |
| 🟡 Mid | `e.stopPropagation()` và `e.preventDefault()` khác nhau sao? |

</details>

---

<details>
<summary>🔵 <strong>Modules (import/export)</strong></summary>

### Định nghĩa
ES Modules cho phép chia code thành các file riêng biệt, mỗi file là một module với scope riêng. Dùng `export` để xuất và `import` để nhập. Có 2 loại: Named Export (nhiều exports mỗi file) và Default Export (1 export chính mỗi file).

### Ví dụ Code
```javascript
// math.js — Named exports
export const PI = 3.14159;
export function cong(a, b) { return a + b; }
export function nhan(a, b) { return a * b; }

// logger.js — Default export
export default class Logger {
  log(msg) { console.log(`[LOG] ${msg}`); }
  error(msg) { console.error(`[ERROR] ${msg}`); }
}

// app.js — Import
import Logger from "./logger.js";             // default — tên tuỳ đặt
import { cong, nhan, PI } from "./math.js";    // named — đúng tên
import { cong as add } from "./math.js";       // rename
import * as MathUtils from "./math.js";        // import tất cả

// Dynamic import — lazy loading
async function loadChart() {
  const { Chart } = await import("./chart.js");
  const chart = new Chart("#container");
  chart.render();
}
// Chỉ load module khi cần → giảm bundle size ban đầu
```

### Tài liệu tham khảo
- [MDN — import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
- [MDN — export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Named export và Default export khác nhau thế nào? |
| 🟡 Mid | Dynamic import dùng khi nào? Lợi ích gì cho performance? |
| 🟡 Mid | CommonJS (`require`) khác ES Modules (`import`) ở điểm nào? |

</details>

---

<details>
<summary>🟡 <strong>Asynchronous JavaScript</strong></summary>

### Định nghĩa
JS là single-threaded nhưng xử lý bất đồng bộ thông qua Event Loop. Có 3 pattern chính: **Callback** (cổ điển, dễ callback hell), **Promise** (chuỗi `.then/.catch`), **Async/Await** (syntax giống đồng bộ, dễ đọc). Hiểu async là kỹ năng bắt buộc cho mọi JS developer.

### Ví dụ Code
```javascript
// 1. Callback — pattern cũ, dễ bị callback hell
function layDuLieu(url, callback) {
  setTimeout(() => {
    callback(null, { data: "result from " + url });
  }, 1000);
}

// 2. Promise — tránh callback hell
function layDuLieuPromise(url) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (url) resolve({ data: "result from " + url });
      else reject(new Error("URL không hợp lệ"));
    }, 1000);
  });
}

layDuLieuPromise("/api/users")
  .then(result => console.log(result))
  .catch(err => console.error(err))
  .finally(() => console.log("Xong!"));

// 3. Async/Await — syntax hiện đại, dễ đọc nhất
async function layThongTinUser() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");
    const user = await response.json();
    console.log(user.name);
    return user;
  } catch (error) {
    console.error("Lỗi:", error.message);
  }
}

// Promise.all — chạy song song, đợi tất cả xong
async function layNhieuNguon() {
  const [users, posts, comments] = await Promise.all([
    fetch("/api/users").then(r => r.json()),
    fetch("/api/posts").then(r => r.json()),
    fetch("/api/comments").then(r => r.json()),
  ]);
  console.log({ users, posts, comments });
}

// Promise.allSettled — chạy song song, không fail nếu 1 cái lỗi
const results = await Promise.allSettled([
  fetch("/api/ok"),
  fetch("/api/404"),
  fetch("/api/ok2"),
]);
// results: [{status: "fulfilled", value: ...}, {status: "rejected", reason: ...}, ...]

// Promise.race — lấy kết quả nhanh nhất
const nhanh = await Promise.race([
  fetch("/api/server1"),
  fetch("/api/server2"),
]);
```

### Tài liệu tham khảo
- [MDN — async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [MDN — Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟡 Mid | `Promise.all` và `Promise.allSettled` khác nhau thế nào? |
| 🟡 Mid | Giải thích Microtask Queue vs Macrotask Queue? |
| 🔴 Senior | Viết hàm `promisePool(tasks, concurrency)` giới hạn số promise chạy đồng thời? |

</details>

---

<details>
<summary>🟡 <strong>Event Loop & Call Stack</strong></summary>

### Định nghĩa
**Call Stack** là cấu trúc LIFO (Last In, First Out) theo dõi thứ tự thực thi hàm. **Event Loop** liên tục kiểm tra: nếu Call Stack trống → lấy callback từ Queue đưa vào Stack. Có 2 queue: **Microtask Queue** (Promise, MutationObserver — ưu tiên cao) và **Macrotask Queue** (setTimeout, setInterval, I/O — ưu tiên thấp hơn).

### Ví dụ Code
```javascript
// Thứ tự thực thi: Sync → Microtask → Macrotask
console.log("1. Sync đầu tiên");

setTimeout(() => {
  console.log("4. Macrotask (setTimeout)");
}, 0);

Promise.resolve().then(() => {
  console.log("3. Microtask (Promise)");
});

console.log("2. Sync cuối cùng");

// Output:
// 1. Sync đầu tiên
// 2. Sync cuối cùng
// 3. Microtask (Promise)     ← microtask chạy TRƯỚC macrotask
// 4. Macrotask (setTimeout)

// Ví dụ phức tạp hơn
setTimeout(() => console.log("A: setTimeout"), 0);

Promise.resolve()
  .then(() => {
    console.log("B: promise 1");
    setTimeout(() => console.log("D: setTimeout trong promise"), 0);
  })
  .then(() => console.log("C: promise 2"));

// Output: B → C → A → D
// Giải thích: Microtask queue chạy HẾT trước khi Event Loop xử lý macrotask tiếp theo
```

### Tài liệu tham khảo
- [MDN — Event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)
- [JavaScript Visualizer 9000](https://www.jsv9000.app/) — công cụ trực quan hóa Event Loop

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟡 Mid | Giải thích thứ tự output của đoạn code mix setTimeout/Promise? |
| 🟡 Mid | Tại sao `setTimeout(fn, 0)` không chạy ngay lập tức? |
| 🔴 Senior | `queueMicrotask()` khác `setTimeout(() => {}, 0)` thế nào? |

</details>

---

<details>
<summary>🟡 <strong>Design Patterns</strong></summary>

### Định nghĩa
Design Patterns là các giải pháp tái sử dụng cho các vấn đề phổ biến trong lập trình. Trong JS, các pattern quan trọng nhất: **Module** (đóng gói), **Observer/PubSub** (sự kiện), **Factory** (tạo object), **Singleton** (instance duy nhất), **Strategy** (thay đổi hành vi runtime).

### Ví dụ Code
```javascript
// 1. Observer Pattern — hệ thống event tùy chỉnh
class EventEmitter {
  #listeners = new Map();

  on(event, callback) {
    if (!this.#listeners.has(event)) this.#listeners.set(event, []);
    this.#listeners.get(event).push(callback);
    return () => this.off(event, callback); // trả về hàm unsubscribe
  }

  off(event, callback) {
    const cbs = this.#listeners.get(event);
    if (cbs) this.#listeners.set(event, cbs.filter(cb => cb !== callback));
  }

  emit(event, ...args) {
    (this.#listeners.get(event) || []).forEach(cb => cb(...args));
  }
}

const bus = new EventEmitter();
const unsubscribe = bus.on("user:login", (user) => {
  console.log(`${user.ten} đã đăng nhập`);
});
bus.emit("user:login", { ten: "Lan" }); // "Lan đã đăng nhập"
unsubscribe(); // hủy đăng ký

// 2. Factory Pattern — tạo object theo điều kiện
function createNotification(type, message) {
  const base = { message, timestamp: Date.now() };
  switch (type) {
    case "success": return { ...base, icon: "✅", color: "green" };
    case "error":   return { ...base, icon: "❌", color: "red" };
    case "warning": return { ...base, icon: "⚠️", color: "yellow" };
    default:        return { ...base, icon: "ℹ️", color: "blue" };
  }
}

// 3. Singleton Pattern
class Database {
  static #instance = null;
  static getInstance() {
    if (!Database.#instance) Database.#instance = new Database();
    return Database.#instance;
  }
  query(sql) { console.log("Executing:", sql); }
}

const db1 = Database.getInstance();
const db2 = Database.getInstance();
console.log(db1 === db2); // true — cùng một instance
```

### Tài liệu tham khảo
- [patterns.dev — JavaScript Patterns](https://www.patterns.dev/vanilla/observer-pattern)
- [Refactoring Guru — Design Patterns](https://refactoring.guru/design-patterns)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟡 Mid | Observer pattern và PubSub pattern khác nhau thế nào? |
| 🟡 Mid | Khi nào dùng Factory pattern thay vì constructor trực tiếp? |
| 🔴 Senior | Implement một EventEmitter hỗ trợ `once`, `off`, wildcard event? |

</details>

---

<details>
<summary>🔴 <strong>Memory Management & Performance</strong></summary>

### Định nghĩa
JS dùng Garbage Collection tự động (Mark-and-Sweep). Memory leak xảy ra khi object không còn dùng nhưng vẫn bị reference giữ lại. Các nguồn leak phổ biến: global variables, closures không cần thiết, event listeners không remove, DOM references lỗi thời, timers bị quên.

### Ví dụ Code
```javascript
// ❌ Memory leak: closure giữ reference không cần thiết
function createLeak() {
  const hugeData = new Array(1_000_000).fill("data");
  return function() {
    // Closure giữ toàn bộ hugeData dù chỉ cần length
    console.log(hugeData.length);
  };
}

// ✅ Fix: chỉ giữ dữ liệu cần thiết
function noLeak() {
  const hugeData = new Array(1_000_000).fill("data");
  const length = hugeData.length; // copy giá trị cần
  // hugeData sẽ được GC thu hồi
  return function() {
    console.log(length);
  };
}

// ❌ Memory leak: quên remove event listener
class Component {
  constructor() {
    this.handleScroll = this.handleScroll.bind(this);
    window.addEventListener("scroll", this.handleScroll);
  }
  handleScroll() { /* ... */ }
  // ❌ Không có destroy() → listener tồn tại mãi mãi
}

// ✅ Fix: AbortController để dễ cleanup
class BetterComponent {
  #controller = new AbortController();
  constructor() {
    window.addEventListener("scroll", this.#handleScroll, {
      signal: this.#controller.signal
    });
  }
  #handleScroll = () => { /* ... */ };
  destroy() {
    this.#controller.abort(); // remove tất cả listeners cùng lúc
  }
}

// WeakRef & FinalizationRegistry (ES2021) — cho cache không gây leak
const cache = new Map();
function getCachedUser(id) {
  const ref = cache.get(id);
  if (ref) {
    const user = ref.deref(); // lấy giá trị, trả null nếu đã bị GC
    if (user) return user;
  }
  const user = { id, name: `User ${id}` }; // fetch từ API
  cache.set(id, new WeakRef(user));
  return user;
}
```

### Tài liệu tham khảo
- [MDN — Memory management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_management)
- [Chrome DevTools — Memory profiling](https://developer.chrome.com/docs/devtools/memory-problems)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟡 Mid | Kể 3 nguyên nhân gây memory leak trong JS? |
| 🔴 Senior | WeakRef và WeakMap khác nhau thế nào? Dùng khi nào? |
| 🔴 Senior | Làm sao phát hiện memory leak bằng Chrome DevTools? |

</details>

---

<details>
<summary>🔴 <strong>Proxy & Reflect</strong></summary>

### Định nghĩa
**Proxy** cho phép tạo "bẫy" (trap) để can thiệp vào các thao tác cơ bản trên object (get, set, delete, has...). **Reflect** cung cấp các phương thức tương ứng với các trap của Proxy. Kết hợp hai API này cho phép meta-programming: validation, logging, reactive data, virtual properties.

### Ví dụ Code
```javascript
// Reactive data — tự động phản ứng khi dữ liệu thay đổi (giống Vue.js)
function reactive(obj, onChange) {
  return new Proxy(obj, {
    set(target, prop, value) {
      const oldValue = target[prop];
      const result = Reflect.set(target, prop, value);
      if (oldValue !== value) {
        onChange(prop, value, oldValue);
      }
      return result;
    },
    get(target, prop) {
      const value = Reflect.get(target, prop);
      // Deep reactive: nếu value là object, wrap nó luôn
      if (typeof value === "object" && value !== null) {
        return reactive(value, onChange);
      }
      return value;
    },
  });
}

const state = reactive({ count: 0, user: { name: "Lan" } }, (prop, newVal) => {
  console.log(`[State] ${prop} changed to ${newVal}`);
});
state.count = 1;           // [State] count changed to 1
state.user.name = "Minh";  // [State] name changed to Minh

// Validation Proxy
function createValidated(schema) {
  return new Proxy({}, {
    set(target, prop, value) {
      if (schema[prop]) {
        const { type, required, min, max } = schema[prop];
        if (type && typeof value !== type) throw new TypeError(`${prop} phải là ${type}`);
        if (min && value < min) throw new RangeError(`${prop} phải >= ${min}`);
        if (max && value > max) throw new RangeError(`${prop} phải <= ${max}`);
      }
      return Reflect.set(target, prop, value);
    },
  });
}

const user = createValidated({
  tuoi: { type: "number", min: 0, max: 150 },
  ten: { type: "string" },
});
user.ten = "Lan";  // ✅
user.tuoi = 25;    // ✅
// user.tuoi = -5; // ❌ RangeError: tuoi phải >= 0
```

### Tài liệu tham khảo
- [MDN — Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
- [MDN — Reflect](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟡 Mid | Proxy dùng để làm gì? Kể 2-3 use case thực tế? |
| 🔴 Senior | Vue 3 reactivity system dùng Proxy thế nào? So với Object.defineProperty của Vue 2? |
| 🔴 Senior | Proxy có hạn chế gì? (performance, private fields, built-in objects) |

</details>

---

# Phần B — TypeScript

## B1. Tổng quan Roadmap TS

```
📘 TypeScript Roadmap 2026
├── 🟢 Cơ bản (Fresher)
│   ├── Type Annotations (string, number, boolean)
│   ├── Arrays & Tuples
│   ├── Enums
│   ├── Union Types & Literal Types
│   ├── Type Aliases vs Interfaces
│   └── tsconfig.json cơ bản
├── 🔵 Trung cấp (Junior)
│   ├── Generics
│   ├── Type Narrowing & Type Guards
│   ├── Utility Types (Partial, Required, Pick, Omit, Record)
│   ├── Function Overloads
│   ├── Classes & Access Modifiers
│   └── Module System & Declaration Files (.d.ts)
├── 🟡 Nâng cao (Mid)
│   ├── Conditional Types
│   ├── Mapped Types
│   ├── Template Literal Types
│   ├── Infer keyword
│   ├── Discriminated Unions
│   └── Strict Mode & Advanced tsconfig
└── 🔴 Chuyên sâu (Senior)
    ├── Type-Level Programming
    ├── Covariance & Contravariance
    ├── Declaration Merging
    ├── Custom Transformer / Compiler Plugins
    └── Performance Tuning cho Type-checker
```

## B2. Thẻ Khái niệm TS

---

<details>
<summary>🟢 <strong>Type Annotations & Primitive Types</strong></summary>

### Định nghĩa
TypeScript bổ sung hệ thống kiểu tĩnh lên JavaScript. Type Annotation cho phép khai báo kiểu cho biến, tham số, giá trị trả về. Compiler kiểm tra lỗi kiểu tại build-time, giúp phát hiện bug sớm và cải thiện developer experience (autocomplete, refactor an toàn).

### Ví dụ Code
```typescript
// Khai báo kiểu cơ bản
let ten: string = "Lan";
let tuoi: number = 25;
let dangHocTS: boolean = true;

// Kiểu cho hàm: tham số + return type
function tinhTong(a: number, b: number): number {
  return a + b;
}

// Union Type — biến chấp nhận nhiều kiểu
let id: string | number;
id = "abc";  // ✅
id = 123;    // ✅
// id = true; // ❌ Type 'boolean' is not assignable

// Literal Type — giới hạn giá trị cụ thể
type TrangThai = "active" | "inactive" | "pending";
let status: TrangThai = "active";
// status = "deleted"; // ❌ Type '"deleted"' is not assignable

// Array & Tuple
let diem: number[] = [9, 8, 7];
let diem2: Array<number> = [9, 8, 7]; // cách viết khác

// Tuple — array cố định kiểu và số lượng phần tử
let coord: [number, number] = [10.5, 106.7]; // [lat, lng]
let record: [string, number, boolean] = ["Lan", 25, true];

// Enum
enum VaiTro {
  Admin = "ADMIN",
  Editor = "EDITOR",
  Viewer = "VIEWER",
}
let role: VaiTro = VaiTro.Admin;

// any vs unknown vs never
let batKy: any = "gì cũng được";      // ❌ tránh dùng, mất type safety
let chuaBiet: unknown = "an toàn hơn"; // ✅ phải kiểm tra kiểu trước khi dùng
if (typeof chuaBiet === "string") {
  console.log(chuaBiet.toUpperCase()); // ✅ OK sau khi narrowing
}
// never — hàm không bao giờ return (throw error hoặc loop vô hạn)
function throwError(msg: string): never {
  throw new Error(msg);
}
```

### Tài liệu tham khảo
- [TypeScript Handbook — Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟢 Fresher | `any`, `unknown`, `never` khác nhau thế nào? |
| 🟢 Fresher | Khi nào dùng `type` alias, khi nào dùng `interface`? |
| 🔵 Junior | Tại sao nên tránh dùng `any`? Dùng gì thay thế? |

</details>

---

<details>
<summary>🟢 <strong>Type Aliases vs Interfaces</strong></summary>

### Định nghĩa
**Type Alias** dùng `type` để đặt tên cho bất kỳ kiểu nào (primitive, union, tuple, object). **Interface** dùng `interface` để mô tả shape của object, hỗ trợ declaration merging và extends. Cả hai gần như tương đương cho object types, nhưng khác ở tính mở rộng.

### Ví dụ Code
```typescript
// Interface — mô tả shape object, có thể extend
interface User {
  id: number;
  ten: string;
  email: string;
}

interface Admin extends User {
  quyen: string[];
}

// Declaration merging — interface cùng tên tự động merge
interface User {
  avatar?: string; // tự thêm vào interface User ở trên
}

// Type Alias — linh hoạt hơn, dùng cho union, intersection, tuple
type ID = string | number;
type Response<T> = {
  data: T;
  status: number;
  message: string;
};

// Intersection Type (dùng type)
type WithTimestamp = { createdAt: Date; updatedAt: Date };
type UserWithTime = User & WithTimestamp;

// Khi nào dùng cái nào?
// ✅ Interface: khi định nghĩa shape cho object/class, cần extends hoặc merging
// ✅ Type: khi cần union, intersection, mapped types, hoặc kiểu phức tạp

// Implements — class implement interface
class NhanVien implements User {
  constructor(
    public id: number,
    public ten: string,
    public email: string
  ) {}
}
```

### Tài liệu tham khảo
- [TypeScript Handbook — Interfaces](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [TypeScript Handbook — Type Aliases](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-aliases)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟢 Fresher | `type` và `interface` khác nhau thế nào? |
| 🔵 Junior | Declaration merging là gì? Tại sao chỉ `interface` hỗ trợ? |
| 🟡 Mid | Khi nào chọn `interface`, khi nào chọn `type`? Cho ví dụ? |

</details>

---

<details>
<summary>🔵 <strong>Generics</strong></summary>

### Định nghĩa
Generics cho phép viết code tái sử dụng mà vẫn giữ type safety. Thay vì hardcode kiểu cụ thể, dùng "biến kiểu" (type parameter) để hàm/class/interface linh hoạt với nhiều kiểu dữ liệu. Generic có thể có constraints (`extends`) và giá trị mặc định.

### Ví dụ Code
```typescript
// Generic function — T là biến kiểu
function wrapInArray<T>(item: T): T[] {
  return [item];
}
const nums = wrapInArray(42);        // number[]
const strs = wrapInArray("hello");   // string[]

// Generic với constraint — giới hạn kiểu chấp nhận
interface HasId {
  id: number;
}
function findById<T extends HasId>(items: T[], id: number): T | undefined {
  return items.find(item => item.id === id);
}

const users = [{ id: 1, ten: "Lan" }, { id: 2, ten: "Minh" }];
const found = findById(users, 1); // { id: 1, ten: "Lan" }

// Generic interface — API Response wrapper
interface ApiResponse<T> {
  data: T;
  pagination: {
    page: number;
    total: number;
  };
  error?: string;
}

type UserListResponse = ApiResponse<User[]>;
type SingleUserResponse = ApiResponse<User>;

// Multiple type parameters
function zipArrays<A, B>(arr1: A[], arr2: B[]): [A, B][] {
  return arr1.map((item, i) => [item, arr2[i]]);
}
const zipped = zipArrays(["a", "b"], [1, 2]); // [["a", 1], ["b", 2]]

// Generic class
class DataStore<T extends HasId> {
  private items: Map<number, T> = new Map();

  add(item: T): void { this.items.set(item.id, item); }
  get(id: number): T | undefined { return this.items.get(id); }
  getAll(): T[] { return [...this.items.values()]; }
}

const store = new DataStore<User>();
store.add({ id: 1, ten: "Lan", email: "lan@mail.com" });
```

### Tài liệu tham khảo
- [TypeScript Handbook — Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Generics là gì? Tại sao dùng Generic thay vì `any`? |
| 🔵 Junior | Generic constraint (`extends`) dùng khi nào? |
| 🟡 Mid | Viết generic function `groupBy<T>(arr: T[], key: keyof T): Record<string, T[]>` |

</details>

---

<details>
<summary>🔵 <strong>Utility Types</strong></summary>

### Định nghĩa
TypeScript cung cấp sẵn nhiều Utility Types để biến đổi kiểu: `Partial<T>` (tất cả optional), `Required<T>` (tất cả required), `Pick<T,K>` (chọn một số field), `Omit<T,K>` (bỏ một số field), `Record<K,V>` (object từ keys→values), `Readonly<T>`, `ReturnType<T>`, `Parameters<T>`.

### Ví dụ Code
```typescript
interface User {
  id: number;
  ten: string;
  email: string;
  avatar: string;
  role: "admin" | "user";
}

// Partial — tất cả fields thành optional (dùng cho update)
function updateUser(id: number, changes: Partial<User>): void {
  // changes có thể chỉ có { ten: "Lan mới" }
  console.log(`Updating user ${id}`, changes);
}
updateUser(1, { ten: "Lan mới" }); // ✅ không cần truyền hết fields

// Pick — chỉ lấy một số fields
type UserPreview = Pick<User, "id" | "ten" | "avatar">;
// = { id: number; ten: string; avatar: string }

// Omit — bỏ một số fields
type CreateUserDTO = Omit<User, "id">; // id do server tạo
// = { ten: string; email: string; avatar: string; role: ... }

// Record — tạo object type từ keys và value type
type UsersByRole = Record<User["role"], User[]>;
// = { admin: User[]; user: User[] }

const grouped: UsersByRole = {
  admin: [{ id: 1, ten: "Admin", email: "a@a.com", avatar: "", role: "admin" }],
  user: [],
};

// Readonly — tất cả fields thành readonly
type FrozenUser = Readonly<User>;
// const u: FrozenUser = { ... };
// u.ten = "new"; // ❌ Cannot assign to 'ten' because it is a read-only property

// ReturnType & Parameters — lấy kiểu từ hàm
function fetchData(url: string, timeout: number): Promise<User[]> {
  return fetch(url).then(r => r.json());
}
type FetchReturn = ReturnType<typeof fetchData>; // Promise<User[]>
type FetchParams = Parameters<typeof fetchData>; // [string, number]

// Extract & Exclude — lọc union types
type AllEvents = "click" | "scroll" | "keydown" | "keyup";
type KeyEvents = Extract<AllEvents, `key${string}`>; // "keydown" | "keyup"
type NonKeyEvents = Exclude<AllEvents, `key${string}`>; // "click" | "scroll"
```

### Tài liệu tham khảo
- [TypeScript Handbook — Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Khi nào dùng `Partial<T>`? Cho ví dụ thực tế? |
| 🟡 Mid | Viết utility type `DeepPartial<T>` cho nested object? |
| 🔴 Senior | Implement `Pick<T,K>` và `Omit<T,K>` từ scratch? |

</details>

---

<details>
<summary>🟡 <strong>Conditional & Mapped Types</strong></summary>

### Định nghĩa
**Conditional Types** dùng cú pháp `T extends U ? X : Y` để chọn kiểu dựa trên điều kiện — giống ternary cho types. **Mapped Types** dùng `{ [K in keyof T]: ... }` để biến đổi từng property của type. Kết hợp `infer` để "trích xuất" kiểu con từ type phức tạp.

### Ví dụ Code
```typescript
// Conditional Type cơ bản
type IsString<T> = T extends string ? true : false;
type A = IsString<"hello">; // true
type B = IsString<42>;      // false

// infer — trích xuất kiểu từ bên trong
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;
type X = UnwrapPromise<Promise<string>>; // string
type Y = UnwrapPromise<number>;          // number

// Lấy kiểu phần tử của array
type ElementOf<T> = T extends (infer E)[] ? E : never;
type Item = ElementOf<string[]>; // string

// Mapped Type — biến đổi từng property
type Optional<T> = {
  [K in keyof T]?: T[K];
};

type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};

// Mapped Type với modifier removal
type Mutable<T> = {
  -readonly [K in keyof T]: T[K]; // bỏ readonly
};

type Concrete<T> = {
  [K in keyof T]-?: T[K]; // bỏ optional (giống Required)
};

// Template Literal Types — tạo string types dynamic
type EventName = "click" | "focus" | "blur";
type HandlerName = `on${Capitalize<EventName>}`;
// "onClick" | "onFocus" | "onBlur"

// Kết hợp tất cả: Deep Readonly
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object
    ? T[K] extends Function
      ? T[K]
      : DeepReadonly<T[K]>
    : T[K];
};
```

### Tài liệu tham khảo
- [TypeScript Handbook — Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)
- [TypeScript Handbook — Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟡 Mid | `infer` keyword dùng để làm gì? Cho ví dụ? |
| 🔴 Senior | Viết type `DeepRequired<T>` biến tất cả nested properties thành required? |
| 🔴 Senior | Giải thích distributive conditional types? |

</details>

---

<details>
<summary>🟡 <strong>Discriminated Unions</strong></summary>

### Định nghĩa
Discriminated Union (Tagged Union) là pattern dùng một property chung (discriminant) để phân biệt các variant trong union type. TypeScript tự động narrow kiểu khi kiểm tra discriminant, giúp xử lý từng case an toàn. Rất phổ biến trong Redux actions, API responses, state machines.

### Ví dụ Code
```typescript
// Discriminated Union cho API Response
type ApiResult<T> =
  | { status: "success"; data: T; timestamp: number }
  | { status: "error"; error: string; code: number }
  | { status: "loading" };

function handleResult(result: ApiResult<User[]>) {
  switch (result.status) {
    case "success":
      // TS tự biết result.data là User[] ở đây
      console.log(`Có ${result.data.length} users`);
      break;
    case "error":
      // TS tự biết result.error và result.code ở đây
      console.error(`Lỗi ${result.code}: ${result.error}`);
      break;
    case "loading":
      console.log("Đang tải...");
      break;
  }
}

// Discriminated Union cho Shape (ví dụ kinh điển)
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "rectangle"; width: number; height: number }
  | { kind: "triangle"; base: number; height: number };

function tinhDienTich(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rectangle":
      return shape.width * shape.height;
    case "triangle":
      return (shape.base * shape.height) / 2;
  }
}

// Exhaustive check — đảm bảo handle hết mọi case
function assertNever(x: never): never {
  throw new Error(`Unhandled case: ${x}`);
}

function processShape(shape: Shape) {
  switch (shape.kind) {
    case "circle": return "tròn";
    case "rectangle": return "chữ nhật";
    case "triangle": return "tam giác";
    default: return assertNever(shape);
    // Nếu thêm kind mới mà quên handle → compile error ở đây
  }
}
```

### Tài liệu tham khảo
- [TypeScript Handbook — Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Discriminated Union là gì? Tại sao dùng? |
| 🟡 Mid | Exhaustive check pattern hoạt động thế nào? |
| 🟡 Mid | So sánh Discriminated Union với class inheritance? Khi nào dùng cái nào? |

</details>

---

# Phần C — ReactJS

## C1. Tổng quan Roadmap React

```
📘 ReactJS Roadmap 2026
├── 🟢 Cơ bản (Fresher)
│   ├── JSX & Rendering
│   ├── Components (Functional)
│   ├── Props & Children
│   ├── State (useState)
│   ├── Event Handling
│   ├── Conditional Rendering
│   └── Lists & Keys
├── 🔵 Trung cấp (Junior)
│   ├── useEffect & Side Effects
│   ├── useRef
│   ├── useContext & Context API
│   ├── Custom Hooks
│   ├── Forms (Controlled vs Uncontrolled)
│   ├── React Router
│   └── Component Composition Patterns
├── 🟡 Nâng cao (Mid)
│   ├── useReducer & Complex State
│   ├── useMemo & useCallback (Performance)
│   ├── React.memo & Re-render Optimization
│   ├── Error Boundaries
│   ├── Suspense & Lazy Loading
│   ├── State Management (Zustand, Redux Toolkit, Jotai)
│   └── Data Fetching (TanStack Query / SWR)
└── 🔴 Chuyên sâu (Senior)
    ├── React Server Components
    ├── React Compiler (React 19+)
    ├── Concurrent Rendering & Transitions
    ├── Architecture Patterns (Feature-Sliced, Compound Components)
    ├── Testing (Jest, React Testing Library, Playwright)
    ├── Performance Profiling & Bundle Optimization
    └── Next.js / Framework Integration
```

### Hệ sinh thái React 2026

| Lĩnh vực | Thư viện phổ biến |
|-----------|-------------------|
| Routing | React Router v7, TanStack Router |
| State Management | Zustand, Jotai, Redux Toolkit, Valtio |
| Data Fetching | TanStack Query, SWR, RTK Query |
| Forms | React Hook Form, Zod (validation) |
| UI Components | shadcn/ui, Radix UI, Chakra UI, MUI |
| Styling | Tailwind CSS, CSS Modules, Panda CSS |
| Testing | Vitest, React Testing Library, Playwright |
| Framework | Next.js, Remix, Vite |
| Animation | Framer Motion, React Spring |

## C2. Thẻ Khái niệm React

---

<details>
<summary>🟢 <strong>JSX & Rendering</strong></summary>

### Định nghĩa
JSX (JavaScript XML) là cú pháp mở rộng cho phép viết HTML-like code trong JavaScript. JSX không phải HTML — nó được compile thành `React.createElement()` calls. Mọi expression JS hợp lệ đều dùng được trong `{}`. Component phải trả về một root element duy nhất (dùng `<>...</>` Fragment nếu cần).

### Ví dụ Code
```jsx
// JSX cơ bản — expressions trong {}
function Greeting({ name, hour }) {
  const isEvening = hour >= 18;

  return (
    <div className="greeting">
      {/* className thay cho class (vì class là reserved word) */}
      <h1>Xin chào, {name}!</h1>
      <p>Bây giờ là {hour} giờ — {isEvening ? "Buổi tối" : "Ban ngày"}</p>

      {/* Render có điều kiện */}
      {isEvening && <p>🌙 Chúc ngủ ngon!</p>}

      {/* Style inline dùng object */}
      <p style={{ color: isEvening ? "navy" : "orange", fontWeight: "bold" }}>
        Trạng thái: {isEvening ? "Tối" : "Sáng"}
      </p>
    </div>
  );
}

// Fragment — không thêm DOM node thừa
function UserInfo({ user }) {
  return (
    <>
      <h2>{user.ten}</h2>
      <p>{user.email}</p>
    </>
  );
}

// Render list với key
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id} className={todo.done ? "completed" : ""}>
          {todo.text}
        </li>
      ))}
    </ul>
  );
}
```

### Tài liệu tham khảo
- [React Docs — Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
- [React Docs — JavaScript in JSX](https://react.dev/learn/javascript-in-jsx-with-curly-braces)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟢 Fresher | JSX là gì? Có phải HTML không? |
| 🟢 Fresher | Tại sao dùng `className` thay vì `class` trong JSX? |
| 🔵 Junior | Tại sao cần `key` khi render list? Dùng index làm key có tốt không? |

</details>

---

<details>
<summary>🟢 <strong>Props & State (useState)</strong></summary>

### Định nghĩa
**Props** là dữ liệu truyền từ component cha xuống con (read-only, one-way data flow). **State** là dữ liệu nội bộ của component, quản lý bằng `useState` hook — khi state thay đổi, component re-render. Props chảy xuống, events chảy lên — đây là nguyên tắc cốt lõi của React.

### Ví dụ Code
```jsx
import { useState } from "react";

// Props — dữ liệu từ parent, read-only
function ProductCard({ product, onAddToCart }) {
  return (
    <div className="card">
      <h3>{product.ten}</h3>
      <p>{product.gia.toLocaleString()}đ</p>
      <button onClick={() => onAddToCart(product)}>
        Thêm vào giỏ
      </button>
    </div>
  );
}

// State — dữ liệu nội bộ, thay đổi được
function ShoppingCart() {
  const [items, setItems] = useState([]);       // array state
  const [isOpen, setIsOpen] = useState(false);   // boolean state

  // Cập nhật state dựa trên giá trị trước đó — dùng callback
  const addItem = (product) => {
    setItems(prev => {
      const existing = prev.find(i => i.id === product.id);
      if (existing) {
        return prev.map(i =>
          i.id === product.id ? { ...i, soLuong: i.soLuong + 1 } : i
        );
      }
      return [...prev, { ...product, soLuong: 1 }];
    });
  };

  const removeItem = (id) => {
    setItems(prev => prev.filter(i => i.id !== id));
  };

  const tongTien = items.reduce((sum, i) => sum + i.gia * i.soLuong, 0);

  return (
    <div>
      <button onClick={() => setIsOpen(!isOpen)}>
        🛒 Giỏ hàng ({items.length})
      </button>

      {isOpen && (
        <div className="cart">
          {items.map(item => (
            <div key={item.id}>
              <span>{item.ten} x{item.soLuong}</span>
              <button onClick={() => removeItem(item.id)}>Xóa</button>
            </div>
          ))}
          <p><strong>Tổng: {tongTien.toLocaleString()}đ</strong></p>
        </div>
      )}

      {/* Truyền callback xuống con qua props */}
      <ProductCard
        product={{ id: 1, ten: "Áo", gia: 200000 }}
        onAddToCart={addItem}
      />
    </div>
  );
}
```

### Tài liệu tham khảo
- [React Docs — State: A Component's Memory](https://react.dev/learn/state-a-components-memory)
- [React Docs — Passing Props](https://react.dev/learn/passing-props-to-a-component)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟢 Fresher | Props và State khác nhau thế nào? |
| 🟢 Fresher | Tại sao không nên mutate state trực tiếp (`state.push(...)`)? |
| 🔵 Junior | Khi nào dùng callback form của setState (`setX(prev => ...)`)? |
| 🔵 Junior | Lifting state up là gì? Khi nào cần? |

</details>

---

<details>
<summary>🔵 <strong>useEffect & Side Effects</strong></summary>

### Định nghĩa
`useEffect` cho phép thực hiện side effects trong functional component: gọi API, đăng ký event, thao tác DOM, timers. Effect chạy sau mỗi render (mặc định) hoặc khi dependencies thay đổi. **Cleanup function** trả về từ effect dùng để hủy subscription/timer khi component unmount hoặc trước khi effect chạy lại.

### Ví dụ Code
```jsx
import { useState, useEffect } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Effect chạy khi userId thay đổi
  useEffect(() => {
    let cancelled = false; // flag tránh update state sau unmount
    setLoading(true);
    setError(null);

    fetch(`https://api.example.com/users/${userId}`)
      .then(res => {
        if (!res.ok) throw new Error("Không tìm thấy user");
        return res.json();
      })
      .then(data => {
        if (!cancelled) {
          setUser(data);
          setLoading(false);
        }
      })
      .catch(err => {
        if (!cancelled) {
          setError(err.message);
          setLoading(false);
        }
      });

    // Cleanup — chạy khi userId thay đổi hoặc component unmount
    return () => {
      cancelled = true;
    };
  }, [userId]); // dependency array — chỉ chạy lại khi userId thay đổi

  if (loading) return <p>Đang tải...</p>;
  if (error) return <p>Lỗi: {error}</p>;
  return <h1>{user?.name}</h1>;
}

// Effect không có dependency — chạy 1 lần khi mount
function WindowSize() {
  const [size, setSize] = useState({ w: window.innerWidth, h: window.innerHeight });

  useEffect(() => {
    const handleResize = () => {
      setSize({ w: window.innerWidth, h: window.innerHeight });
    };
    window.addEventListener("resize", handleResize);

    // Cleanup: remove listener khi unmount
    return () => window.removeEventListener("resize", handleResize);
  }, []); // [] = chỉ chạy 1 lần

  return <p>Cửa sổ: {size.w} x {size.h}</p>;
}
```

### Tài liệu tham khảo
- [React Docs — Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [React Docs — You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Dependency array trong `useEffect` hoạt động thế nào? |
| 🔵 Junior | Cleanup function dùng để làm gì? Khi nào nó chạy? |
| 🟡 Mid | Tại sao cần `cancelled` flag khi fetch data trong useEffect? |
| 🟡 Mid | Kể 3 trường hợp KHÔNG nên dùng useEffect? |

</details>

---

<details>
<summary>🔵 <strong>Custom Hooks</strong></summary>

### Định nghĩa
Custom Hook là hàm JS bắt đầu bằng `use`, cho phép tái sử dụng logic stateful giữa các component. Custom Hook có thể gọi các hook khác (`useState`, `useEffect`, v.v.) bên trong. Đây là cách chính để chia sẻ logic trong React mà không cần HOC hay render props.

### Ví dụ Code
```jsx
import { useState, useEffect, useCallback } from "react";

// Custom hook: useFetch — tái sử dụng logic fetch data
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const refetch = useCallback(() => {
    setLoading(true);
    setError(null);
    fetch(url)
      .then(res => res.json())
      .then(setData)
      .catch(err => setError(err.message))
      .finally(() => setLoading(false));
  }, [url]);

  useEffect(() => { refetch(); }, [refetch]);

  return { data, loading, error, refetch };
}

// Custom hook: useLocalStorage — state đồng bộ với localStorage
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// Custom hook: useDebounce — trì hoãn giá trị
function useDebounce(value, delay = 500) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}

// Sử dụng custom hooks trong component
function SearchPage() {
  const [query, setQuery] = useLocalStorage("search", "");
  const debouncedQuery = useDebounce(query, 300);
  const { data, loading, error } = useFetch(
    debouncedQuery ? `/api/search?q=${debouncedQuery}` : null
  );

  return (
    <div>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      {loading && <p>Đang tìm...</p>}
      {data?.map(item => <div key={item.id}>{item.title}</div>)}
    </div>
  );
}
```

### Tài liệu tham khảo
- [React Docs — Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🔵 Junior | Custom Hook là gì? Tại sao tên phải bắt đầu bằng `use`? |
| 🟡 Mid | Viết custom hook `useDebounce`? |
| 🟡 Mid | Custom Hook khác HOC và Render Props thế nào? Ưu/nhược? |

</details>

---

<details>
<summary>🟡 <strong>Performance Optimization</strong></summary>

### Định nghĩa
React re-render component khi state hoặc props thay đổi, và re-render cascades xuống tất cả component con. Tối ưu bằng: `React.memo` (skip re-render nếu props không đổi), `useMemo` (cache kết quả tính toán nặng), `useCallback` (cache reference hàm). React 19+ Compiler tự động thêm memoization, giảm nhu cầu optimize thủ công.

### Ví dụ Code
```jsx
import { useState, useMemo, useCallback, memo } from "react";

// React.memo — skip re-render nếu props không thay đổi
const ExpensiveList = memo(function ExpensiveList({ items, onItemClick }) {
  console.log("ExpensiveList render"); // chỉ log khi items hoặc onItemClick thay đổi
  return (
    <ul>
      {items.map(item => (
        <li key={item.id} onClick={() => onItemClick(item.id)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
});

function Dashboard() {
  const [search, setSearch] = useState("");
  const [items] = useState([
    { id: 1, name: "Item A", category: "tech" },
    { id: 2, name: "Item B", category: "food" },
    { id: 3, name: "Item C", category: "tech" },
  ]);

  // useMemo — cache kết quả filter (chỉ tính lại khi items hoặc search thay đổi)
  const filtered = useMemo(() => {
    console.log("Filtering...");
    return items.filter(i =>
      i.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [items, search]);

  // useCallback — giữ reference hàm ổn định (tránh ExpensiveList re-render)
  const handleItemClick = useCallback((id) => {
    console.log("Clicked item:", id);
  }, []); // [] = hàm không bao giờ thay đổi

  return (
    <div>
      <input
        value={search}
        onChange={e => setSearch(e.target.value)}
        placeholder="Tìm kiếm..."
      />
      <ExpensiveList items={filtered} onItemClick={handleItemClick} />
    </div>
  );
}

// Lazy Loading với Suspense — code splitting
import { lazy, Suspense } from "react";
const HeavyChart = lazy(() => import("./HeavyChart"));

function App() {
  const [showChart, setShowChart] = useState(false);
  return (
    <div>
      <button onClick={() => setShowChart(true)}>Hiện biểu đồ</button>
      {showChart && (
        <Suspense fallback={<p>Đang tải biểu đồ...</p>}>
          <HeavyChart />
        </Suspense>
      )}
    </div>
  );
}
```

### Tài liệu tham khảo
- [React Docs — useMemo](https://react.dev/reference/react/useMemo)
- [React Docs — useCallback](https://react.dev/reference/react/useCallback)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟡 Mid | `useMemo` và `useCallback` khác nhau thế nào? |
| 🟡 Mid | `React.memo` hoạt động ra sao? Khi nào KHÔNG nên dùng? |
| 🔴 Senior | React Compiler (React 19+) tự động optimize gì? Còn cần memo thủ công không? |

</details>

---

<details>
<summary>🟡 <strong>State Management</strong></summary>

### Định nghĩa
Khi app phức tạp, state cần chia sẻ giữa nhiều component. Các giải pháp phổ biến 2026: **Context API** (built-in, cho global state đơn giản), **Zustand** (nhẹ, API đơn giản), **Redux Toolkit** (robust, cho app lớn), **Jotai** (atomic state), **TanStack Query** (server state). Nguyên tắc: phân biệt client state vs server state.

### Ví dụ Code
```jsx
// 1. Zustand — đơn giản, phổ biến nhất 2026
import { create } from "zustand";

const useCartStore = create((set, get) => ({
  items: [],
  addItem: (product) =>
    set((state) => ({
      items: [...state.items, { ...product, qty: 1 }],
    })),
  removeItem: (id) =>
    set((state) => ({
      items: state.items.filter((i) => i.id !== id),
    })),
  totalPrice: () =>
    get().items.reduce((sum, i) => sum + i.price * i.qty, 0),
}));

// Sử dụng trong component — không cần Provider
function CartButton() {
  const itemCount = useCartStore((s) => s.items.length); // selector tránh re-render thừa
  return <button>🛒 ({itemCount})</button>;
}

function CartTotal() {
  const total = useCartStore((s) => s.totalPrice());
  return <p>Tổng: {total.toLocaleString()}đ</p>;
}

// 2. TanStack Query — quản lý server state
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

function UserList() {
  const { data: users, isLoading, error } = useQuery({
    queryKey: ["users"],
    queryFn: () => fetch("/api/users").then((r) => r.json()),
    staleTime: 5 * 60 * 1000,  // cache 5 phút
  });

  const queryClient = useQueryClient();
  const deleteMutation = useMutation({
    mutationFn: (id) => fetch(`/api/users/${id}`, { method: "DELETE" }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["users"] }); // refresh list
    },
  });

  if (isLoading) return <p>Đang tải...</p>;
  if (error) return <p>Lỗi: {error.message}</p>;

  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>
          {u.name}
          <button onClick={() => deleteMutation.mutate(u.id)}>Xóa</button>
        </li>
      ))}
    </ul>
  );
}
```

### Tài liệu tham khảo
- [Zustand — GitHub](https://github.com/pmndrs/zustand)
- [TanStack Query Docs](https://tanstack.com/query/latest/docs/react/overview)
- [Redux Toolkit Docs](https://redux-toolkit.js.org/)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟡 Mid | Client state và Server state khác nhau thế nào? |
| 🟡 Mid | Zustand khác Redux Toolkit ở điểm nào? Khi nào chọn cái nào? |
| 🔴 Senior | TanStack Query quản lý cache và stale data ra sao? |

</details>

---

<details>
<summary>🔴 <strong>React Server Components</strong></summary>

### Định nghĩa
React Server Components (RSC) cho phép render component trên server, gửi kết quả (không phải JS) xuống client. Giảm bundle size, truy cập database trực tiếp, cải thiện performance. Component mặc định là Server Component; dùng `"use client"` để đánh dấu Client Component. RSC là kiến trúc cốt lõi của Next.js App Router.

### Ví dụ Code
```jsx
// Server Component (mặc định) — chạy trên server
// app/users/page.tsx (Next.js App Router)
import { db } from "@/lib/database";

export default async function UsersPage() {
  // ✅ Truy cập database TRỰC TIẾP — không cần API endpoint
  const users = await db.query("SELECT * FROM users ORDER BY created_at DESC");

  return (
    <div>
      <h1>Danh sách người dùng</h1>
      {/* Server Component render HTML, KHÔNG gửi JS xuống client */}
      <ul>
        {users.map(user => (
          <li key={user.id}>
            {user.name} — {user.email}
          </li>
        ))}
      </ul>

      {/* Client Component cho phần cần interactivity */}
      <SearchFilter />
    </div>
  );
}

// Client Component — cần "use client" directive
// components/SearchFilter.tsx
"use client";
import { useState } from "react";

export function SearchFilter() {
  // ✅ useState, onClick, event handlers — chỉ dùng trong Client Component
  const [query, setQuery] = useState("");

  return (
    <input
      value={query}
      onChange={e => setQuery(e.target.value)}
      placeholder="Tìm kiếm..."
    />
  );
}

// Server Action — xử lý form submit trên server
// app/actions.ts
"use server";
import { db } from "@/lib/database";
import { revalidatePath } from "next/cache";

export async function createUser(formData: FormData) {
  const name = formData.get("name") as string;
  const email = formData.get("email") as string;

  await db.query("INSERT INTO users (name, email) VALUES ($1, $2)", [name, email]);
  revalidatePath("/users"); // refresh trang
}
```

### Tài liệu tham khảo
- [React Docs — Server Components](https://react.dev/reference/rsc/server-components)
- [Next.js Docs — App Router](https://nextjs.org/docs/app)

### Câu hỏi phỏng vấn

| Cấp độ | Câu hỏi |
|--------|---------|
| 🟡 Mid | Server Component và Client Component khác nhau thế nào? |
| 🔴 Senior | Khi nào KHÔNG nên dùng Server Component? |
| 🔴 Senior | Giải thích cách RSC streaming hoạt động với Suspense? |
| 🔴 Senior | Server Actions là gì? So với API Routes truyền thống? |

</details>

---

# Phần D — Bảng tổng hợp Phỏng vấn

## JavaScript

| Cấp độ | Nhóm chủ đề | Câu hỏi | Độ khó |
|--------|-------------|---------|--------|
| 🟢 Fresher | Variables | `let`, `const`, `var` khác nhau thế nào? | Dễ |
| 🟢 Fresher | Data Types | Kể tên các kiểu dữ liệu primitive trong JS? | Dễ |
| 🟢 Fresher | Operators | `==` và `===` khác nhau thế nào? | Dễ |
| 🟢 Fresher | Control Flow | `for...in` và `for...of` khác nhau thế nào? | Dễ |
| 🟢 Fresher | Functions | Arrow function khác function thường ở điểm nào? | Dễ |
| 🟢 Fresher | Arrays | `map`, `filter`, `reduce` khác nhau thế nào? | Dễ |
| 🔵 Junior | Scope | Giải thích sự khác biệt giữa function scope và block scope? | Trung bình |
| 🔵 Junior | Scope | Temporal Dead Zone (TDZ) là gì? | Trung bình |
| 🔵 Junior | Closures | Closure là gì? Cho ví dụ thực tế? | Trung bình |
| 🔵 Junior | this | `this` trong arrow function khác function thường thế nào? | Trung bình |
| 🔵 Junior | this | Phân biệt `call`, `apply`, `bind`? | Trung bình |
| 🔵 Junior | ES6+ | Destructuring là gì? Cho ví dụ? | Trung bình |
| 🔵 Junior | DOM | Event Delegation là gì? Tại sao nên dùng? | Trung bình |
| 🔵 Junior | Modules | Named export và Default export khác nhau thế nào? | Trung bình |
| 🟡 Mid | Async | `Promise.all` và `Promise.allSettled` khác nhau thế nào? | Khó |
| 🟡 Mid | Event Loop | Giải thích thứ tự output của code mix setTimeout/Promise? | Khó |
| 🟡 Mid | Closures | Giải thích output `for (var i=0; i<3; i++) { setTimeout(...) }` | Khó |
| 🟡 Mid | Patterns | Observer pattern và PubSub khác nhau thế nào? | Khó |
| 🟡 Mid | Proxy | Proxy dùng để làm gì? Kể use case? | Khó |
| 🔴 Senior | Memory | Kể nguyên nhân gây memory leak? Cách phát hiện? | Rất khó |
| 🔴 Senior | Async | Viết `promisePool(tasks, concurrency)` giới hạn concurrency? | Rất khó |
| 🔴 Senior | Patterns | Implement EventEmitter hỗ trợ `once`, `off`, wildcard? | Rất khó |
| 🔴 Senior | Proxy | Vue 3 dùng Proxy thế nào? So với Vue 2 dùng defineProperty? | Rất khó |

## TypeScript

| Cấp độ | Nhóm chủ đề | Câu hỏi | Độ khó |
|--------|-------------|---------|--------|
| 🟢 Fresher | Types | `any`, `unknown`, `never` khác nhau thế nào? | Dễ |
| 🟢 Fresher | Types | Khi nào dùng `type`, khi nào dùng `interface`? | Dễ |
| 🔵 Junior | Generics | Generics là gì? Tại sao dùng thay vì `any`? | Trung bình |
| 🔵 Junior | Utility | Khi nào dùng `Partial<T>`? Cho ví dụ? | Trung bình |
| 🔵 Junior | Union | Discriminated Union là gì? Tại sao dùng? | Trung bình |
| 🔵 Junior | Interface | Declaration merging là gì? | Trung bình |
| 🟡 Mid | Advanced | `infer` keyword dùng để làm gì? | Khó |
| 🟡 Mid | Utility | Viết `DeepPartial<T>` cho nested object? | Khó |
| 🟡 Mid | Union | Exhaustive check pattern hoạt động thế nào? | Khó |
| 🔴 Senior | Types | Implement `Pick<T,K>` và `Omit<T,K>` từ scratch? | Rất khó |
| 🔴 Senior | Advanced | Giải thích distributive conditional types? | Rất khó |
| 🔴 Senior | Types | Viết `DeepRequired<T>` cho nested properties? | Rất khó |

## ReactJS

| Cấp độ | Nhóm chủ đề | Câu hỏi | Độ khó |
|--------|-------------|---------|--------|
| 🟢 Fresher | JSX | JSX là gì? Có phải HTML không? | Dễ |
| 🟢 Fresher | Core | Props và State khác nhau thế nào? | Dễ |
| 🟢 Fresher | Lists | Tại sao cần `key` khi render list? | Dễ |
| 🔵 Junior | Hooks | Dependency array trong `useEffect` hoạt động thế nào? | Trung bình |
| 🔵 Junior | Hooks | Custom Hook là gì? Tại sao tên bắt đầu bằng `use`? | Trung bình |
| 🔵 Junior | State | Lifting state up là gì? Khi nào cần? | Trung bình |
| 🟡 Mid | Perf | `useMemo` và `useCallback` khác nhau thế nào? | Khó |
| 🟡 Mid | State | Client state và Server state khác nhau thế nào? | Khó |
| 🟡 Mid | Effects | Kể 3 trường hợp KHÔNG nên dùng useEffect? | Khó |
| 🟡 Mid | RSC | Server Component và Client Component khác nhau thế nào? | Khó |
| 🔴 Senior | Perf | React Compiler tự động optimize gì? Còn cần memo? | Rất khó |
| 🔴 Senior | RSC | RSC streaming hoạt động với Suspense thế nào? | Rất khó |
| 🔴 Senior | State | TanStack Query quản lý cache và stale data ra sao? | Rất khó |
| 🔴 Senior | RSC | Server Actions là gì? So với API Routes truyền thống? | Rất khó |

---

# Phần E — Tài nguyên tham khảo

## JavaScript
- [MDN Web Docs — JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [javascript.info](https://javascript.info/) — Tutorial hiện đại, chi tiết
- [roadmap.sh/javascript](https://roadmap.sh/javascript) — Roadmap tương tác
- [patterns.dev](https://www.patterns.dev/) — Design Patterns & Best Practices

## TypeScript
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/) — Tài liệu chính thức
- [TypeScript Playground](https://www.typescriptlang.org/play) — Thử code online
- [roadmap.sh/typescript](https://roadmap.sh/typescript) — Roadmap tương tác
- [Type Challenges](https://github.com/type-challenges/type-challenges) — Bài tập TypeScript nâng cao

## ReactJS
- [React Docs](https://react.dev/) — Tài liệu chính thức (2024+)
- [roadmap.sh/react](https://roadmap.sh/react) — Roadmap tương tác
- [Next.js Docs](https://nextjs.org/docs) — Framework React phổ biến nhất
- [TanStack Query Docs](https://tanstack.com/query/latest) — Server state management
- [Zustand GitHub](https://github.com/pmndrs/zustand) — Client state management

---

> **Cập nhật lần cuối:** Tháng 5, 2026
> **Tác giả:** Được tạo bởi Claude AI — Roadmap Architect
