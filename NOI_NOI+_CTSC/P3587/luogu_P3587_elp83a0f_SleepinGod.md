一句话题意：选一个区间 $[l,r]$ 使得所有颜色要么不出现，要么全出现在这个区间上。

---


考虑一种颜色 $i$ 记 $lx_i$ 为 $i$ 第一次出现的位置 $rx_i$ 为 $i$ 最后一次出现的位置。考虑一个合法区间 $[l,r]$ 需要满足什么。

两种情况：

 - 记 $i$ 这种颜色出现了 $k$ 次，出现的标号为 $b_1$ 到 $b_k$ 那么存在一个 $j \in [1,k]$ 使得 $b_{j} < l \le r < b_{j+1}$ 首尾特判即可。
 - $l \le lx_i \le rx_i \le r$ 的情况。

---

枚举右端点 $r$ 然后线段树维护合法的 $l$ 我们将每个颜色合法的区间加 1 那么一个左端点合法当且仅当它的值为 $k$ 那么我们在线段树上维护区间最大值和最大值的个数即可。实现细节见代码。注意当我们选的区间是 $[1,n]$ 是不合法的，要减掉。若选的区间的左端点为 1 或右端点为 $n$ 是会重复的。最后需要减一下。

---


```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e6 + 5;

char *p1,*p2,buf[100000];
#define nc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
int read()
{
    int x=0,f=1;
    char ch=nc();
    while(ch<48||ch>57)
    {
        if(ch=='-')
            f=-1;
        ch=nc();
    }
    while(ch>=48&&ch<=57)
        x=x*10+ch-48,ch=nc();
   	return x*f;
} // 快读板子。

struct S {
  int mx, sum = 1, tag;
} tr[N * 4];

int n, k, a[N], st[N], lst[N], nxt[N], len[N];

void pushup(int x, int l, int r) {
  tr[x].mx = max(tr[l].mx, tr[r].mx);
  tr[x].sum = 0;
  if (tr[l].mx == tr[x].mx) {
    tr[x].sum += tr[l].sum;
  }
  if (tr[r].mx == tr[x].mx) {
    tr[x].sum += tr[r].sum;
  }
}

void pushdown(int x) {
  tr[2 * x].tag += tr[x].tag;
  tr[2 * x + 1].tag += tr[x].tag;
  tr[2 * x].mx += tr[x].tag;
  tr[2 * x + 1].mx += tr[x].tag;
  tr[x].tag = 0;
}

void update(int x, int l, int r, int sx, int ex, int o) {
  if (sx > ex) {
    return;
  }
  if (l == sx && r == ex) {
    tr[x].tag += o;
    tr[x].mx += o;
    return;    
  }
  int mid = (l + r) / 2;
  pushdown(x);
  if (sx <= mid) {
    update(2 * x, l, mid, sx, min(mid, ex), o);
  }
  if (mid + 1 <= ex) {
    update(2 * x + 1, mid + 1, r, max(sx, mid + 1), ex, o);
  }
  pushup(x, 2 * x, 2 * x + 1);
}

long long ss = 0;

void query(int x, int l, int r, int sx, int ex) {
  if (sx > ex) {
    return;
  }
  if (l == sx && r == ex) {
    if (tr[x].mx == k) {
      ss += tr[x].sum;
    }
    return;
  }
  int mid = (l + r) / 2;
  pushdown(x);
  if (sx <= mid) {
    query(2 * x, l, mid, sx, min(ex, mid));
  }
  if (mid + 1 <= ex) {
    query(2 * x + 1, mid + 1, r, max(sx, mid + 1), ex);
  }
}

int get_pre(int x, int l, int r, int sx, int ex, int o) {
  if (tr[x].mx != k) {
    return -1;
  }
  if (l == r) {
    return l;
  }
  int mid = (l + r) / 2;
  pushdown(x);
  if (mid >= ex) {
    return get_pre(2 * x, l, mid, sx, ex, o);
  }
  if (mid + 1 <= sx) {
    return get_pre(2 * x + 1, mid + 1, r, sx, ex, o);
  }
  if (mid + 1 <= o) {
    int cnt = get_pre(2 * x + 1, mid + 1, r, sx, ex, o);
    if (cnt != -1) {
      return cnt;
    }
    return get_pre(2 * x, l, mid, sx, ex, o);
  } else {
    int cnt = get_pre(2 * x, l, mid, sx, ex, o);
    if (cnt != -1) {
      return cnt;
    }
    return get_pre(2 * x + 1, mid + 1, r, sx, ex, o);
  }
}

int dis[N], vv[N], lx[N];

int main() {
  n = read(), k = read();
  for (int i = 1; i <= n; i++) {
    a[i] = read();
    if (len[a[i]] == 0) {
      update(1, 1, n, 1, i - 1, 1);
      lx[a[i]] = i;
    }
    lst[i] = vv[a[i]];
    nxt[vv[a[i]]] = i;
    vv[a[i]] = i;
    len[a[i]]++;
  }
  int ans = n;
  for (int i = 1; i <= k; i++) {
    nxt[vv[i]] = n + 1;
  }
  for (int i = 1; i <= n; i++) {
    int x = a[i];
    int cnt = lst[i], tmp = i;
    update(1, 1, n, cnt + 1, tmp - 1, -1);
    st[x]++;
    cnt = i, tmp = nxt[i];
    update(1, 1, n, cnt + 1, tmp - 1, 1);
    if (st[x] == len[x]) {
      update(1, 1, n, 1, lx[x], 1);
    }
    query(1, 1, n, 1, i);
    int o = max(1, i - (n / 2) + 1);
    cnt = get_pre(1, 1, n, 1, i, o);
    if (1 <= cnt && cnt <= i) {
      ans = min(ans, abs(n - (i - cnt + 1) - (i - cnt + 1)));
    }
  }
  int cnt = 0, tmp = 0;
  ss--;
  for (int i = 1; i < n; i++) {
    dis[a[i]]++;
    if (dis[a[i]] == 1) {
      tmp++;
    }
    if (dis[a[i]] == len[a[i]]) {
      tmp--;
    }
    if (tmp == 0) {
      cnt++;
    }
  }
  ss -= cnt;
  cout << ss << " " << ans;
  return 0;
}
