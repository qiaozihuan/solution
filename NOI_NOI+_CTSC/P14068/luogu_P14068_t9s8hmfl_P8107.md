原题的模型实在是有点不太形象，其实上相当于：每一根无线电桅杆能够保护以它为直角顶点，斜边平行于水平面的一个等腰直角三角形，然后所有保留的塔就是这些等要直角三角形并起来的那部分里的塔。

具体的，对于无线电桅杆 $x,h$，它能保护的范围是对于 $i\in[x-h,x+h]$，保护 $h-|x-i|$ 的高度。

然后，如果保留无线电桅杆 $x_i,h_i$ 和 $x_j,h_j$，如果一个能够完全覆盖另一个的保护区间（等价于 $|h_i-h_j|\geq |x_i-x_j|$），另一个可以看作被移除掉，且为了使下文做法正确**一定要看作被移除掉**。

那么此时保留的每一根无线电桅杆都一定保护了至少一个位置（不管这个位置有没有塔），且如果选择留下无线电桅杆 $i,j,k(x_i<x_j<x_k)$，则 $i,k$ 二者之间没有任何关联。

于是就可以考虑 dp 了，将所有无线电桅杆按照 $x$ 从小到大排序，设 $f_{i}$ 表示考虑前 $i$ 个无线电桅杆，且第 $i$ 个保留，所能保护的最大权值。转移需要考虑 $f_j\to f_i$，即无线电桅杆 $j,i$ 之间到底能保护多少权值。

发现 $h\leq 10^4$，所以我们可以预处理 $le_{i,j}$ 表示无线电桅杆 $i$ 在 $[x_i-j,x_i]$ 处保护的权值，$ri_{i,j}$ 同理，那么 $j,i$ 之间保护的权值就形如 $ri_{j,p-\min(d_j,x_j)}+le_{i,\min(d_i,x_i-p-1)}$，其中 $p$ 可以通过简单推式子得到。

最后就是最左侧的无线电桅杆左边、最右侧的右边需要在 dp 初始状态、末尾状态考虑，以及对于无线电桅杆 $i$，$x_i$ 这个位置可能会重复算，要减掉。

复杂度 $O(m^2+md)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

int A, B, M;
struct tower{
  int x, f, h;
} a[2010], b[2010];
int pri[1000010], hei[1000010];
struct wg{
  int x, h;
} m[2010];
bool cmp(wg a, wg b){
  return a.x < b.x;
}

long long tr[2010][2010];
long long st[2010], ed[2010];
long long f[2010];
long long le[2010][10010], ri[2010][10010];

int main(){
  scanf("%d%d%d", &A, &B, &M);
  for(int i = 1; i <= A; ++ i){
    scanf("%d%d%d", &a[i].x, &a[i].f, &a[i].h);
    hei[a[i].x] = a[i].h;
    pri[a[i].x] = a[i].f;
  }
  for(int i = 1; i <= B; ++ i){
    scanf("%d%d%d", &b[i].x, &b[i].f, &b[i].h);
    hei[b[i].x] = b[i].h;
    pri[b[i].x] = -b[i].f;
  }
  for(int i = 1; i <= M; ++ i){
    scanf("%d%d", &m[i].x, &m[i].h);
  }
  sort(m + 1, m + M + 1, cmp);
  memset(tr, 0xcf, sizeof(tr));
  for(int i = 1; i <= M; ++ i){
    for(int k = m[i].x - 1; m[i].h - m[i].x + k >= 0; -- k){
      if(k > 0){
        st[i] += min(hei[k], m[i].h - m[i].x + k) * pri[k];
      }
      le[i][m[i].x-k] = st[i];
    }
    for(int k = m[i].x; m[i].h + m[i].x - k >= 0; ++ k){
      if(k <= 1000000){
        ed[i] += min(hei[k], m[i].h + m[i].x - k) * pri[k];
      }
      ri[i][k-m[i].x] = ed[i];
    }
  }
  for(int i = 1; i <= M; ++ i){
    for(int j = i + 1; j <= M; ++ j){
      if(abs(m[j].h - m[i].h) >= m[j].x - m[i].x){
        continue;
      }
      tr[i][j] = 0;
      int p = (m[i].h - m[j].h + m[i].x + m[j].x) / 2;
      tr[i][j] += ri[i][min(p-m[i].x, m[i].h)];
      tr[i][j] += le[j][min(m[j].x-p-1, m[j].h)];
    }
  }
  memset(f, 0xcf, sizeof(f));
  long long ans = 0;
  for(int i = 1; i <= M; ++ i){
    f[i] = st[i];
    for(int j = 1; j < i; ++ j){
      f[i] = max(f[i], f[j] + tr[j][i]);
    }
    ans = max(ans, f[i] + ed[i]);
  }
  printf("%lld\n", ans);
  return 0;
}
```
