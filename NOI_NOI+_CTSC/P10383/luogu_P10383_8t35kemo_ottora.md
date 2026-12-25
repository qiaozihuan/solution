考虑用浮点数算出答案的近似值，最后在 Stern-Brocot 上二分出答案。使用 __float128 精细实现可过。

分析相对误差：令浮点数的舍入误差为 $\varepsilon = 2^{-64}$，则 $n$ 次乘除法的误差不超过 $\left(1 + \varepsilon\right)^n-1\approx n\varepsilon \approx 2.5 \times 10^{-23}$，而任意两个分子分母不超过 $m$ 的分数之差 $\left|\frac{a/b-c/d}{a/b}\right| = \left|\frac{ad-bc}{ad}\right| \ge \frac{1}{m^2} \approx 10^{-19}$，因此可过。

代码：

```cpp
// 省略快读
constexpr uint32_t P1 = 1011451423, P2 = 1019260817, LIM = 3000000000;
uint32_t u1 = 1, u2 = 1, d1 = 1, d2 = 1;
bool check(uint32_t u, uint32_t d, __float128 f){
  if((uint64_t)u * d1 % P1 == (uint64_t)u1 * d % P1 && (uint64_t)u * d2 % P2 == (uint64_t)u2 * d % P2)
    cout << u << ' ' << d << '\n', exit(0);
  return u < f * d;
}
void work(__float128 f, uint32_t a, uint32_t b, uint32_t c, uint32_t d){
  if(check(a + c, b + d, f)){
    uint32_t l = 1, r = min(c? (LIM - a) / c: UINT32_MAX, d? (LIM - b) / d: UINT32_MAX);
    while(l < r){
      uint32_t mid = l + (r - l + 1) / 2;
      if(check(a + c * mid, b + d * mid, f)) l = mid; else r = mid - 1;
    } work(f, a + c * l, b + d * l, c, d);
  } else {
    uint32_t l = 1, r = min(a? (LIM - c) / a: UINT32_MAX, b? (LIM - d) / b: UINT32_MAX);
    while(l < r){
      uint32_t mid = l + (r - l + 1) / 2;
      if(check(a * mid + c, b * mid + d, f)) r = mid - 1; else l = mid;
    } work(f, a, b, a * l + c, b * l + d);
  }
}
int n, m, _, x, y; __float128 u = 1, d = 1;
int main(){
  cin.tie(nullptr)->sync_with_stdio(false);
  read(n, m, _);
  while(n--){
    uint64_t v; read(v), u *= v;
    while(u > 0x1p10000L) u /= 0x1p10000L, x += 10000;
    u1 = v % P1 * u1 % P1, u2 = v % P2 * u2 % P2;
  }
  while(m--){
    uint64_t v; read(v), d *= v;
    while(d > 0x1p10000L) d /= 0x1p10000L, y += 10000;
    d1 = v % P1 * d1 % P1, d2 = v % P2 * d2 % P2;
  }
  cerr << (double)clock() / CLOCKS_PER_SEC << endl;
  __float128 f = u / d * exp2l(x - y);
  work(f, 0, 1, 1, 0);
  return 0;
}
```
