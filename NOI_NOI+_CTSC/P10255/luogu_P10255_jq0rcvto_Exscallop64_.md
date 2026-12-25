根号分治真牛。

首先要维护的答案在区间加时看着就很不好维护，因此考虑差分。设 $d_i=a_i-a_{i-1}$，变成单点修改。那么一个区间 $[l,r]$ 合法当且仅当 $\forall l \le i \le r$ 均 $d_i \neq 0$。

$0$ 把整个 $d$ 划分为了若干极长不含 $0$ 的段，不妨设分成了 $k$ 个不同长度的段长度依次为 $l_1,l_2,\dots,l_k$（不妨认为从小到大），出现次数为 $c_1,c_2,\dots,c_k$（为方便起见，后文可能采取 $(l_i,c_i)$ 的二元组形式）。则 $l_i$ 会对 $\forall 1 \le j \le l_i$ 的 $b_j$，造成 $(l_i-j+1)c_i$ 的贡献。而这个贡献，就是一个首项为 $l_ic_i$，公差为 $-c_i$ 的等差数列。

这些长度把 $b$ 分成了若干段，$[1,l_1],(l_1,l_2],(l_2,l_3],\dots,(l_{k-1},l_k],(l_k,n]$。对于同一个段中的所有位置，能对它们造成贡献的 $(l_j,c_j)$ 都是一致的。根据经典结论，$k$ 至多是 $O(\sqrt{n})$ 的，所以我们只会把 $b$ 分成 $O(\sqrt{n})$ 段。

以下我们称段 $i$ 代表 $(l_{i-1},l_i]$ 这一段。特别的，段 $1$ 表示 $[1,l_1]$，段 $k+1$ 表示 $(l_k,n]$，$l_0=0$，$l_{k+1}=n$。

考虑计算一个段的答案，显然这个段的 $b$ 是一个公差一定的等差数列。从后往前扫每个段我们可以得到当前段 $i$ 的公差 $d=\sum\limits_{j=i}^{k} c_j$，项数 $t=l_i-l_{i-1}$。同时可以根据段 $i+1$ 的首项 $h'$ 得到段 $i$ 的首项 $h=h'+t \times d$，现在我们需要快速计算 $h \oplus (h-d) \oplus (h-2d) \oplus \dots \oplus (h-td)$，根号分治。

因为首项至多为 $n$，所以对公差根号分治。设定阈值 $B$，$d \le B$ 时我们可以 $O(nB)$ 递推预处理出 $f_{i,j}$ 表示 $h=i$，$d=j$ 时 $h \oplus (h-d) \oplus \dots \oplus (h-\lfloor \frac{h}{d} \rfloor d)$ 的值，询问时 $O(1)$ 差分即可；$d > B$ 时，直接暴力，因为 $h$ 在从后往前时不降，而 $h \le n$，故 $d > B$ 的所有段加起来的时间复杂度是 $O(\frac{n}{B})$。

至于 $l$ 的维护，使用 `set`。考虑修改 $d_i$ 时会新增或减少 $O(1)$ 个极长不含 $0$ 段，对应地修改出现次数、在 `set` 中删插入/删除即可。

调整阈值 $B = \sqrt{n}$，做到 $O((n+q)\sqrt{n})$。搞笑的是 $B=2$ 比 $B = \sqrt{n}$ 跑得快 /lengh。

```cpp
#include<bits/stdc++.h>

using namespace std;

using ll = long long;
using i128 = __int128;

const int MAXN = 2e5 + 5, B = 450;

int n, q, a[MAXN], cnt[MAXN], f[MAXN][B];
set<int, greater<int>> s;
set<int> zero;

void Del(int x){
  cnt[x]--;
  if(cnt[x] == 0) s.erase(x);
}

void Add(int x){
  cnt[x]++;
  if(cnt[x] == 1) s.insert(x);
}

void Modify(int p, int k){
  if(!a[p]){
    auto pl = prev(zero.lower_bound(p)), pr = zero.upper_bound(p);
    int lenl = p - (*pl), lenr = (*pr) - p;
    Del(lenl), Del(lenr), Add(lenl + lenr);
    zero.erase(p);
  }
  a[p] += k;
  if(!a[p]){
    zero.insert(p);
    auto pl = prev(zero.lower_bound(p)), pr = zero.upper_bound(p);
    int lenl = p - (*pl), lenr = (*pr) - p;
    Del(lenl + lenr), Add(lenl), Add(lenr);
  }
}

int Query(){
  vector<int> vec;
  for(int x : s) vec.push_back(x);
  vec.push_back(0);
  int ans = 0;
  //d 公差，h 首项，c 项数
  for(int i = 0, d = 0, h = 0; i < (int)vec.size() - 1; i++){
    int c = vec[i] - vec[i + 1];
    d += cnt[vec[i]];
    int new_h = h + d * c;
    if(d < B){
      ans ^= f[new_h][d] ^ f[h][d];
    }else{
      for(int j = 1; j <= c; j++) ans ^= h + d * j;
    }
    h = new_h;
  }
  return ans;
}

int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> q;
  for(int i = 1; i <= n; i++) cin >> a[i];
  for(int i = n; i >= 2; i--) a[i] -= a[i - 1];
  zero.insert(1);
  zero.insert(n + 1);
  for(int i = 1; i <= n; i++){
    for(int j = 1; j < B; j++) f[i][j] = i ^ (i > j ? f[i - j][j] : 0);
  }
  for(int i = 2; i <= n; i++){
    if(!a[i]) zero.insert(i);
  }
  for(auto it = next(zero.begin()); it != zero.end(); it = next(it)) Add(*it - *prev(it));
  cout << Query() << '\n';
  for(int l, r, x; q; q--){
    cin >> l >> r >> x;
    if(l != 1) Modify(l, x);
    if(r != n) Modify(r + 1, -x);
    cout << Query() << '\n';
  }
  return 0;
}
``````
