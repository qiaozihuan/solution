秒了。

题面已经提示了，带老哥。

考虑一个类似线段树的结构，同一组内不要求连边，相邻两组间两两配对，容易发现这样恰好能满足题目要求，于是考虑怎么实装，直接倍增构造，显然 $1,2$ 是简单的，$4$ 的时候我们要尽量压缩，于是可以直接让其中一个 $2$ 在原位，另一个向上移动 $0.0001$，并调整横坐标使得两个 $2$ 的起点匹配，其他点保持平行关系也可以做到匹配。后续以此类推即可，不要让点撞上就行。代码很简单。

```cpp
int n;
vector <pdd> cul(int x){
  if (x == 1) return vector <pdd> ({pdd(0,0)});
  int a = (1 << __lg(x));
  vector <pdd> l, r;
  int wide;
  if (a == x) l = r = cul(x / 2), wide = x / 4;
  else l = cul(a), r = cul(x - a), wide = a / 2;
  double ofsty = wide * (double)0.00010001, ofstx = sqrt(1 - ofsty * ofsty);
  for (auto [x, y] : r) l.pb(x + ofstx, y + ofsty);
  return l;
}
void solve(){
  cin >> n;
  auto v = cul(n);
  // for (auto [x, y] : v) cout << fixed << setprecision(13) << x << ' ' << y << '\n';
  for (auto [x, y] : v) cout << (int)(x * 1e13) << ' ' << (int)(y * 1e13) << '\n';
}
```
